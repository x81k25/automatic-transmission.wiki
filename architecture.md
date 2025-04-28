### system architecture
#### System Context Diagram (C4 model)
This diagram:
-   Shows your entire system as a single box
-   Illustrates external users and systems that interact with yours
-   Depicts major data flows between components
-   Provides the highest-level view of your architecture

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
    plex([Plex])
    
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
    media-network -->|"media
        data"| at
    
    %% user connection interfaces
    at -->|"content"| plex
        
    classDef system fill:#1168bd,stroke:#0b4884,color:white;
    classDef external fill:#91cb7a,stroke:#5a8149,color:white;
    classDef user fill:#feb185,stroke:#cc6d2e,color:white;
    classDef internal fill:#d7a3ff,stroke:#9069b0,color:white;
    
    class at system;
    class k3s internal;
    class rss-feeds,omdb,anthropic,media-network external;
    class plex user;
```

### GKE Service Flow Diagram
-   Stateless service design with clear separation of concerns between ingest, processing, and API layers
-   Well-structured data flow using PubSub messaging for reliable asynchronous communication
-   Proper isolation of ML workloads (training/inference) from core processing
-   Scalable database strategy with Cloud SQL for structured data and Cloud Storage for media
-   Robust monitoring implementation with complementary tools (Prometheus, Grafana, DataDog)
-   API-first approach with multiple access points (API Gateway and Cloud Endpoints)
-   Orchestration through Airflow allowing for scheduled, reliable workflow management
-   Cloud-native design leveraging GKE for containerization and orchestration benefits
-   Clear external service integration pattern with OpenAI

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

#### Data Flow Diagram (Level 0)
Depicts major data flows between systems without implementation details

#### Sequence Diagram

```mermaid
sequenceDiagram
    participant airflow as Airflow
    participant kafka as Kafka
    
    
    participant rss_ingest as RSS Ingest
    participant collect_media as Collection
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
