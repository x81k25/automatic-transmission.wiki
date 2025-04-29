### system architecture
#### System Context Diagram 
- all services operating within the automatic-transmission platform are contained with k3s cluster
- multiple external data sources feed the automatic transmission platform
  - RSS feeds are used to automatically pull in new media elements as they are published from various entities
  - OMBD is used to collect media metadata
  - the Anthropic API is used to assist in metadata collection when traditional approaches fail
  - the global media network is the source of the actual media files ingested into the system
- the media downloads are migrated to and read from the media library
  - the media library location is defined by hostpaths within the automatic-transmission k8s-manifests
  - by design the media library is independent of the k3s cluster
  - if the entire cluster were to fail, or to be wiped, the media library would be intact and would still be accessible via traditional means on the host server
  - in addition to being written, the media library is read from for various services contained within the cluster
- the services within the cluster are broken down in multiple diagrams below

```mermaid
flowchart TD
    %% incoming data sources
    rss-feeds(["RSS 
        Feeds"])
    omdb([OMDB])
    anthropic([Anthropic])
    media-network(["media 
        network"])
    
    %% user interfaces
    media-library[media library]
        
    subgraph at["automatic transmission platform"]
        k3s["k3s cluster"]
    end
    
    %% incoming data connections
    rss-feeds -->|"new media 
        hash links"| at
    omdb -->|"media
        metadata"| at
    anthropic -->|"media
        metadata"| at
    media-network <-->|"media
        data"| at
    
    %% user connection interfaces
    at <-->|"content"| media-library
        
    classDef system fill:#1168bd,stroke:#0b4884,color:white;
    classDef external fill:#91cb7a,stroke:#5a8149,color:white;
    classDef user fill:#feb185,stroke:#cc6d2e,color:white;
    classDef internal fill:#d7a3ff,stroke:#9069b0,color:white;
    
    class at system;
    class k3s internal;
    class rss-feeds,omdb,anthropic,media-network external;
    class plex user;
```

### service layer diagram
- the below diagram contains a high level view of the system architecture within the cluster at the namespace level

#### processing layer
- it can quickly be ascertained that the data processing layer is the heart of the automatic transmission
- all services in the processing layer are written in Python
- the processing layer consists of multiple services that do the lifting and shifting of media metadata
- all services in the processing layer are triggered by or via the orchestration layer

#### orchestration layer
- utilizes Airflow and Airflow workers for scheduled jobs
- utilizes Kafka for highly reliable services event based tiggers
- Airflow is also used to conduct regular model retraining in the ML layer 

#### machine learning layer
- delivers model inferences as a service via API
- container MFLow containers for MLOps
- currently contains the MinIO containers for storing model objects
- machine learning uses PostgreSQL for storing
- the machine learning also consists of the service to retrain models, log performance in MFLow, and log model objects in MinIO

#### automatic-transmission daemon
- connects to the media network to perform the media downloads

#### PostgreSQL
- contains containerized PostgreSQL database utilized by multiply other layers
- also contain PGAdmin4 container for accessing media elements via GUI SQL client

#### monitoring layer
- will consist of Grafana and Prometheus

#### user interface layer
- the primary component of the UI layer is a plex media server connected to the media-library
- the UI layer will also contain GUI apps for easily performing common interactions with the media library metadata  

```mermaid
flowchart LR   
    %% external data connections
    rss-feeds(["RSS 
        Feeds"])
    omdb([OMDB])
    anthropic([Anthropic])
    media-network(["media 
        network"])
        
    %% external data stores
    media-library

    %% Middle - GKE Cluster
    subgraph gke["GKE cluster"]
        %% gke namespaces
        monitoring[monitoring layer]
        processing["data processing layer"]
        atd["automatic-transmission daemon"]
        orchestration[orchestration layer]
        db[PostgreSQL]
        ui([user interface layer])
        ml[machine learning layer]

        %% internal interactions
        orchestration --> ml
        processing <--> orchestration
        processing <--> atd
        processing <--> db
        processing <--> ml    
        processing --> ui
        ml <--> db
        db <--> ui
    end
        
    %% external service ingest
    rss-feeds --> processing
    omdb --> processing
    anthropic --> processing
    media-network --> atd
    media-library --> ui
    
    %% data output
    atd --> media-library
    atd --> media-library
```

### data flow diagram
- demonstrates how data flows throughout the processing layer

```mermaid
flowchart LR   
    %% external data connections
    rss-feeds(["RSS 
        Feeds"])
    omdb([OMDB])
    anthropic([Anthropic])
    media-network(["media 
        network"])
        
    %% external data stores
    media-library

    %% user interface connections
    plex([Plex])

    %% Middle - GKE Cluster
    subgraph GKECluster["GKE Cluster"]
        subgraph atd["automatic transmission daemon"]
            atd-service["automatic 
                transmission
                daemon service"]
            media-cache
            atd-service <--> media-cache
        end
                
        %% Orchestration
%%        subgraph Orchestration["Orchestration"]
%%            airflow["Airflow"]
%%            workers["Airflow workers"]
%%            airflow --- workers
%%            kafka
%%        end

        %% Monitoring
%%        subgraph Monitoring["Monitoring"]
%%            Grafana --- Prometheus --- DataDog
%%        end

        %% Data processing 
        subgraph DataLayer["Data Processing Layer"]
            rss-ingest
            media-collection
            metadata-collection
            filtering
            download-initiation
            download-check
            transfer
            cleanup
            
            %% main flow
            rss-ingest -->|kafka| metadata-collection
            media-collection -->|kafka| metadata-collection
            metadata-collection -->|kafka| filtering
            filtering -->|kafka| download-initiation
            download-initiation -->|airflow| download-check
            download-check -->|kafka| transfer
            transfer -->|aiflow| cleanup
            
        end

        %% internal connections
        download-initiation --> atd-service
        download-check <--> atd-service
        media-cache --> transfer
        cleanup --> atd

    end

    %% data ingests
    rss-feeds -->|airflow| rss-ingest
    omdb --> metadata-collection
    anthropic --> metadata-collection
    media-network --> atd-service
    
    %% other external interactions
    transfer --> media-library
    media-library --> plex
```

#### data processing sequence diagram

```mermaid
sequenceDiagram
    participant airflow as Airflow
    participant kafka as Kafka
        
    participant rss_ingest as RSS Ingest #LightBlue
    participant collect_media as Collection #Red
    participant collect_metadata as Metadata Collection
    participant filter_media as Filter
    participant reel_driver as reel-driver
    participant initiate_media_download as Initiate Download
    participant check_downloads as Download Check
    participant transfer_media as Transfer
    participant cleanup_media as Cleanup
    
    participant atd as Transmission
    participant pgsql as PostgreSQL
    participant media_library as Media Library

    Note over airflow,kafka: orchestration layer
    Note over rss_ingest, cleanup_media: services layer
    Note over atd,media_library: data stores
    
    airflow->>rss_ingest: trigger ingest
    activate rss_ingest
    Note right of airflow: scheduled trigger 
    rss_ingest->>pgsql: insert records
    rss_ingest->>kafka: transmit hashes
    deactivate rss_ingest
    
    airflow->>collect_media: trigger collection
    activate collect_media
    Note right of airflow: scheduled trigger
    pgsql->>collect_media: return rejected records
    collect_media->>pgsql: insert new or rejected records
    collect_media->>kafka: transmit hashes
    deactivate collect_media
    
    kafka->>collect_metadata: transmit hashes
    activate collect_metadata
    pgsql->>collect_metadata: read records
    collect_metadata->>pgsql: update records
    collect_metadata->>kafka: transmit hashes
    deactivate collect_metadata
    
    kafka->>filter_media: transmit hashes
    activate filter_media
    pgsql->>filter_media: read records
    filter_media->>reel_driver: submit API request
    reel_driver->>filter_media: return alogirthm response
    filter_media->>pgsql: update records
    filter_media->>kafka: transmit hashes
    deactivate filter_media
    
    kafka->>initiate_media_download: transmit hashes
    activate initiate_media_download
    initiate_media_download->>atd: transmit download links
    initiate_media_download->>pgsql: update records
    deactivate initiate_media_download
    
    airflow->>check_downloads: trigger check
    activate check_downloads
    Note right of airflow: scheduled trigger
    atd->>check_downloads: return complete hashes and filenames
    check_downloads->>pgsql: update records
    check_downloads->>kafka: transmit hashes
    deactivate check_downloads
    
    kafka->>transfer_media: transmit hashes
    activate transfer_media
    transfer_media->>atd: initiate file transfer
    atd->> media_library: transfer completed downloads
    transfer_media->>pgsql: update records
    airflow->>cleanup_media: trigger cleanup
    deactivate transfer_media
    
    cleanup_media->>atd: clean items
    activate cleanup_media
    Note right of airflow: scheduled trigger
    cleanup_media->>pgsql: update records
    deactivate cleanup_media
```

### deployment pattern
- all necessary code to deploy the system is contained in the multiple repositories listed on the Home page

#### host server dependancies
- several dependencies, contained within the k3s-baremetal-terraform readme, must be installed as the first step
- the platform was configured to run on an ubuntu server, but any cloud or bare metal server may be used, although some alterations may be required dependending on the linux system in use

#### Terraform
- the terraform k3s module must be applied first
- after the k3s module is deployed, all other services may be deployed
- any other dependencies are hard-coded in the terraform deployment
- all initial managements service credentials can be set in .tfvars

#### individual service repositories & GHCR
- several repositories are currently required for this platform to function
- the repositories are all public GitHub repositories
- all GitHub build container images via GitHub actions, and deposit the container images in GHCR
- with edits to the Terraform script, this could be altered to utilize a different container repository
- the GHCR containers are designed with the intent, that as many variable as reasonable can be controlled by the k8s-manifests repository downstream

#### k8s-manifests
- this is the only repository that is a hard requirement for the platform
- this repository contains the manifests to deploy all pods not deployed by Terraform
- a majority of the deployment configuration variables are set in the k8s-manifests repository
- ArgoCD must have access to a repository of manifest to function
- ArgoCD could be pointed to a different repository by altering the Terraform config

#### Rancher
- Rancher is deployed by Terraform primarily for cluster observability

#### ArgoCD
- handles the deployment and management of all cluster services not deployed by Terraform
- all ArgoCD services by default, will attempt to deploy at launch via Terraform config
- ArgoCD will pick up changes to the k8s-manifest repository and alter deployments as needed

#### monitoring layer
- Prometheus and Grafana are used to monitor cluster health
- ArgoCD and Rancher are also good places to look for cluster health and general monitoring

```mermaid
flowchart TD
    %% components
    dep[host server dependencies]
    tform_1[Terraform - k3s]
    tform_2[Terraform - all other modules]
    manifests[k8s manifests]
    rancher[Rancher]
    argo[ArgoCD]
    git[individual service repositories]
    ghcr[GitHub Container Registry]
    
    %% deployment flow
    dep --> tform_1
    git --> ghcr
    tform_1 --> tform_2
    tform_2 --> rancher
    tform_2 --> argo
    manifests --> argo
    ghcr --> argo

    subgraph Monitoring Layer 
        grafana[Grafana]
        prometheus[Prometheus]
    end


```