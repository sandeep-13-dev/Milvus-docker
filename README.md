# Milvus Vector Database Docker Environment

## Overview

This repository provides a production-ready, containerized Milvus vector database deployment with Attu web interface using Docker Compose. The setup emphasizes security, maintainability, and operational simplicity while following industry best practices for vector database and AI/ML workloads.

### Key Features

- **Vector Similarity Search**: Optimized for high-dimensional vector data and similarity search
- **Data Persistence**: Configured with Docker volumes for reliable data retention
- **Network Isolation**: Dedicated Docker network for secure inter-container communication
- **Web Administration**: Attu GUI for visual collection management and query execution
- **Scalable Architecture**: MinIO for object storage, etcd for metadata management
- **AI/ML Ready**: Perfect for embeddings from OpenAI, Sentence Transformers, etc.
- **Production-Ready**: Suitable for development and production ML/AI applications

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Attu GUI Access](#attu-gui-access)
- [Collection Operations](#collection-operations)
- [Connection Management](#connection-management)
- [Python Integration](#python-integration)
- [Vector Search Examples](#vector-search-examples)
- [Backup and Recovery](#backup-and-recovery)
- [Monitoring and Logging](#monitoring-and-logging)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [Architecture](#architecture)
- [Contributing](#contributing)
- [License](#license)

---

## Prerequisites

### Required Software

- **Docker Desktop**: Version 20.10 or higher
- **Docker Compose**: Version 2.0 or higher
- **Operating System**: Windows 10/11, macOS 10.15+, or Linux (Ubuntu 20.04+)
- **PowerShell**: 5.1 or higher (Windows) or Bash (Linux/macOS)

### System Requirements

- **Memory**: Minimum 8GB RAM allocated to Docker (Milvus is memory-intensive)
- **Storage**: At least 20GB available disk space
- **Network Ports**: 19530 (Milvus), 3010 (Attu), 9001 (MinIO Console)

---

## Installation

### Initial Setup

1. **Clone or Navigate to Repository**

   ```powershell
   cd /path/to/Milvusdb-docker
   ```

2. **Configure Environment Variables**

   The `.env` file contains default configuration:

   ```env
   # Milvus Configuration
   MILVUS_PORT=19530
   MILVUS_METRICS_PORT=9091

   # Attu (Milvus GUI) Configuration
   ATTU_PORT=3010

   # MinIO Configuration
   MINIO_PORT=9001
   MINIO_API_PORT=9000
   ```

3. **Start Milvus and Dependencies**

   ```powershell
   docker-compose up -d
   ```

   This starts: etcd (metadata), MinIO (object storage), Milvus (vector DB), and Attu (GUI)

4. **Verify Deployment**

   ```powershell
   docker-compose ps
   ```

   All containers should be in `Up` state.

### Post-Installation Verification

Wait ~30 seconds for Milvus to initialize, then test:

```powershell
# Check Milvus health
docker logs milvus --tail=20
```

Look for: "Milvus Proxy successfully started"

---

## Configuration

### Environment Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `MILVUS_PORT` | Milvus gRPC port | `19530` | Yes |
| `MILVUS_METRICS_PORT` | Prometheus metrics | `9091` | Yes |
| `ATTU_PORT` | Attu web interface | `3010` | Yes |
| `MINIO_PORT` | MinIO console | `9001` | No |
| `MINIO_API_PORT` | MinIO API | `9000` | No |

> **Note**: Milvus standalone doesn't require authentication by default. Enable auth for production.

---

## Attu GUI Access

### Accessing Attu

1. **Open Attu Web Interface**

   Navigate to: `http://localhost:3010`

2. **Connect to Milvus**

   - Click "Connect"
   - **Milvus Address**: `http://milvus:19530`
   - (No authentication required for standalone)
   - Click "Connect"

3. **Attu Features**

   - Create/manage collections
   - Insert/query vectors visually
   - View collection statistics
   - Execute searches
   - Monitor system health

---

## Collection Operations

### Container Lifecycle Management

```powershell
# Start all services
docker-compose up -d

# Stop services (preserves data)
docker-compose down

# Restart
docker-compose restart

# Remove all data (⚠️ destructive)
docker-compose down -v
```

### Basic Collection Operations

Collections in Milvus store vectors with schema definitions.

**Create Collection via Python:**

```python
from pymilvus import connections, Collection, CollectionSchema, FieldSchema, DataType

# Connect
connections.connect("default", host="localhost", port="19530")

# Define schema
fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
    FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=128)
]
schema = CollectionSchema(fields, description="Example collection")

# Create collection
collection = Collection("example_collection", schema)
```

---

## Connection Management

### Connection String Format

```python
# Python connection
host = "localhost"
port = "19530"

# For Docker internal network
host = "milvus"
port = "19530"
```

---

## Python Integration

### Installation

```bash
# Install pymilvus (official Python SDK)
pip install pymilvus

# For embedding generation
pip install sentence-transformers  # Optional
pip install openai  # Optional
```

### Example 1: Basic Connection

```python
from pymilvus import connections, utility

# Connect to Milvus
connections.connect(
    alias="default",
    host="localhost",
    port="19530"
)

# List collections
print(f"Collections: {utility.list_collections()}")

# Disconnect
connections.disconnect("default")
```

### Example 2: Create Collection and Insert Vectors

```python
from pymilvus import connections, Collection, CollectionSchema, FieldSchema, DataType
import random

# Connect
connections.connect("default", host="localhost", port="19530")

# Define schema
fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
    FieldSchema(name="text", dtype=DataType.VARCHAR, max_length=200),
    FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=128)
]
schema = CollectionSchema(fields, description="Text embeddings")

# Create collection
collection = Collection("text_search", schema)

# Prepare data
texts = ["Hello world", "Machine learning", "Vector database"]
embeddings = [[random.random() for _ in range(128)] for _ in range(3)]

# Insert data
entities = [
    texts,
    embeddings
]
insert_result = collection.insert(entities)
print(f"Inserted IDs: {insert_result.primary_keys}")

# Create index for fast search
index_params = {
    "metric_type": "L2",
    "index_type": "IVF_FLAT",
    "params": {"nlist": 1024}
}
collection.create_index("embedding", index_params)

# Load collection to memory
collection.load()

print("Collection created and loaded!")
```

### Example 3: Vector Similarity Search

```python
from pymilvus import connections, Collection
import random

# Connect
connections.connect("default", host="localhost", port="19530")

# Get collection
collection = Collection("text_search")
collection.load()

# Prepare search query (random vector for demo)
search_vectors = [[random.random() for _ in range(128)]]

# Search parameters
search_params = {
    "metric_type": "L2",
    "params": {"nprobe": 10}
}

# Search
results = collection.search(
    data=search_vectors,
    anns_field="embedding",
    param=search_params,
    limit=5,
    output_fields=["text"]
)

# Print results
for hits in results:
    for hit in hits:
        print(f"ID: {hit.id}, Distance: {hit.distance}, Text: {hit.entity.get('text')}")
```

### Example 4: Using Sentence Transformers for Real Embeddings

```python
from pymilvus import connections, Collection, CollectionSchema, FieldSchema, DataType
from sentence_transformers import SentenceTransformer

# Load embedding model
model = SentenceTransformer('all-MiniLM-L6-v2')

# Connect to Milvus
connections.connect("default", host="localhost", port="19530")

# Define schema (384 dimensions for all-MiniLM-L6-v2)
fields = [
    FieldSchema(name="id", dtype=DataType.INT64, is_primary=True, auto_id=True),
    FieldSchema(name="text", dtype=DataType.VARCHAR, max_length=500),
    FieldSchema(name="embedding", dtype=DataType.FLOAT_VECTOR, dim=384)
]
schema = CollectionSchema(fields)
collection = Collection("semantic_search", schema)

# Insert data with real embeddings
documents = [
    "Python is a programming language",
    "Machine learning with Python",
    "Natural language processing",
    "Vector databases for AI"
]

embeddings = model.encode(documents).tolist()

entities = [documents, embeddings]
collection.insert(entities)

# Create index
index_params = {
    "metric_type": "COSINE",
    "index_type": "IVF_FLAT",
    "params": {"nlist": 128}
}
collection.create_index("embedding", index_params)
collection.load()

# Search with query
query = "Python ML frameworks"
query_embedding = model.encode([query]).tolist()

results = collection.search(
    data=query_embedding,
    anns_field="embedding",
    param={"metric_type": "COSINE", "params": {"nprobe": 10}},
    limit=3,
    output_fields=["text"]
)

print("Search Results:")
for hit in results[0]:
    print(f"  {hit.entity.get('text')} (score: {hit.score})")

collection.release()
```

### Example 5: Batch Operations

```python
from pymilvus import connections, Collection
import random

connections.connect("default", host="localhost", port="19530")
collection = Collection("text_search")

# Batch insert
batch_size = 1000
texts = [f"Document {i}" for i in range(batch_size)]
embeddings = [[random.random() for _ in range(128)] for _ in range(batch_size)]

entities = [texts, embeddings]
insert_result = collection.insert(entities)
collection.flush()

print(f"Inserted {len(insert_result.primary_keys)} vectors")

# Query by ID
ids = insert_result.primary_keys[:5]
results = collection.query(
    expr=f"id in {ids}",
    output_fields=["id", "text"]
)

for result in results:
    print(result)
```

### Example 6: Delete and Update Operations

```python
from pymilvus import connections, Collection

connections.connect("default", host="localhost", port="19530")
collection = Collection("text_search")

# Delete by expression
delete_expr = "id in [0, 1, 2]"
collection.delete(delete_expr)

# Note: Milvus doesn't support direct updates
# To update: delete old + insert new

# Query to verify deletion
results = collection.query(
    expr="id < 10",
    output_fields=["id", "text"]
)
print(f"Remaining documents: {results}")
```

---

## Vector Search Examples

### Similarity Metrics

Milvus supports multiple similarity metrics:

- **L2 (Euclidean Distance)**: Lower is more similar
- **IP (Inner Product)**: Higher is more similar
- **COSINE**: Cosine similarity (normalized IP)

### Index Types

- **IVF_FLAT**: Inverted file, good balance
- **IVF_SQ8**: Scalar quantization, saves memory
- **IVF_PQ**: Product quantization, most memory-efficient
- **HNSW**: Hierarchical navigable small world, fastest search

### Search Example with Filtering

```python
from pymilvus import connections, Collection

connections.connect("default", host="localhost", port="19530")
collection = Collection("semantic_search")
collection.load()

# Search with filter
search_params = {"metric_type": "COSINE", "params": {"nprobe": 10}}
results = collection.search(
    data=[[0.1] * 384],  # Query vector
    anns_field="embedding",
    param=search_params,
    limit=10,
    expr="id > 100",  # Filter condition
    output_fields=["text"]
)
```

---

## Backup and Recovery

### Backup Collections

```python
from pymilvus import connections, utility

connections.connect("default", host="localhost", port="19530")

# List all collections
collections = utility.list_collections()
print(f"Collections to backup: {collections}")

# Export each collection (implement custom logic)
```

### Volume Backup

```powershell
# Stop Milvus
docker-compose down

# Backup volumes
docker run --rm -v milvusdb-docker_milvus_data:/data -v D:\backups:/backup \
  alpine tar czf /backup/milvus_backup_$(Get-Date -Format "yyyyMMdd").tar.gz /data

# Restart
docker-compose up -d
```

---

## Monitoring and Logging

### Container Health

```powershell
# Check all containers
docker-compose ps

# View Milvus logs
docker-compose logs -f milvus

# View metrics
# Access Prometheus metrics at http://localhost:9091/metrics
```

### Collection Statistics

```python
from pymilvus import connections, Collection

connections.connect("default", host="localhost", port="19530")
collection = Collection("text_search")

# Get stats
stats = collection.num_entities
print(f"Total vectors: {stats}")
```

---

## Security Considerations

### Enable Authentication (Production)

Modify `docker-compose.yml`:

```yaml
milvus:
  environment:
    - ETCD_ENDPOINTS=etcd:2379
    - MINIO_ADDRESS=minio:9000
    - COMMON_SECURITY_AUTHORIZATIONENABLED=true
```

Then create users via API.

### Network Security

Bind to localhost only:

```yaml
ports:
  - "127.0.0.1:19530:19530"
```

---

## Troubleshooting

### Container Fails to Start

```powershell
# Check logs
docker-compose logs milvus
docker-compose logs etcd
docker-compose logs minio

# Clean restart
docker-compose down -v
docker-compose up -d
```

### Connection Refused

```powershell
# Verify containers
docker-compose ps

# Check Milvus is ready
docker logs milvus | grep "successfully started"

# Test connection
docker exec -it milvus ls /var/lib/milvus
```

### Out of Memory

Increase Docker Desktop memory allocation to 8GB+

---

## Architecture

### System Architecture

```mermaid
graph TB
    subgraph Clients["Client Layer"]
        A1[Attu Web UI<br/>Browser]
        A2[Python Application<br/>pymilvus]
        A3[AI/ML Pipeline<br/>Embeddings]
    end
    
    subgraph DockerHost["Docker Host Environment"]
        subgraph Network["Docker Network: milvus_network"]
            B[Port Mapping<br/>19530, 3010, 9001]
            
            subgraph MilvusContainer["Milvus Container"]
                C[Milvus Standalone<br/>v2.3.3]
                D[Vector Search Engine]
            end
            
            subgraph AttuContainer["Attu Container (GUI)"]
                E[Attu Web Server<br/>Port 3000]
            end
            
            subgraph EtcdContainer["etcd Container"]
                F[Metadata Store<br/>Port 2379]
            end
            
            subgraph MinioContainer["MinIO Container"]
                G[Object Storage<br/>Ports 9000, 9001]
            end
        end
        
        subgraph Storage["Persistent Storage Volumes"]
            H[(milvus_data<br/>Vector Data)]
            I[(etcd_data<br/>Metadata)]
            J[(minio_data<br/>Objects)]
        end
    end
    
    A1 -->|HTTP| B
    A2 -->|gRPC| B
    A3 -->|gRPC| B
    
    B -->|Port 3010| E
    B -->|Port 19530| D
    
    E -.->|Monitor| D
    D -->|gRPC| C
    
    C -->|Metadata| F
    C -->|Objects| G
    C -->|Vectors| H
    F -->|Store| I
    G -->|Store| J
    
    style Clients fill:#e1f5ff
    style DockerHost fill:#f0f0f0
    style Network fill:#fff4e6
    style MilvusContainer fill:#e8f5e9
    style AttuContainer fill:#e8f5e9
    style EtcdContainer fill:#fff3e0
    style MinioContainer fill:#fff3e0
    style Storage fill:#fce4ec
    style C fill:#00A1EA,color:#fff
    style E fill:#4CAF50,color:#fff
    style F fill:#419EDA,color:#fff
    style G fill:#C72E49,color:#fff
    style H fill:#2196f3,color:#fff
```

### Directory Structure

```
milvusdb-docker/
├── .env                      # Environment variables
├── .gitignore                # Git exclusions
├── docker-compose.yml        # Container orchestration
└── README.md                 # This documentation
```

### Data Volumes

| Volume Name | Purpose |
|-------------|---------|
| `milvus_data` | Vector indexes and data |
| `etcd_data` | Metadata and collection schemas |
| `minio_data` | Object storage for large data |

---

## Performance Tuning

### Index Selection

Choose index based on your use case:

- **Small dataset (<1M vectors)**: FLAT
- **Medium dataset**: IVF_FLAT
- **Large dataset**: IVF_PQ or HNSW
- **Memory constrained**: IVF_SQ8

### Search Optimization

```python
# For better recall, increase nprobe
search_params = {"metric_type": "L2", "params": {"nprobe": 128}}

# For better speed, decrease nprobe
search_params = {"metric_type": "L2", "params": {"nprobe": 16}}
```

---

## Use Cases

- **Semantic Search**: Find similar documents
- **Image Search**: Visual similarity
- **Recommendation Systems**: Similar items
- **Anomaly Detection**: Outlier vectors
- **Question Answering**: Retrieve relevant context
- **Chatbot Memory**: Store conversation embeddings

---

## Contributing

Contributions are welcome! Please submit pull requests or open issues.

---

## License

MIT License - See LICENSE file for details

---

## Quick Reference

### Essential Commands

```powershell
# Lifecycle
docker-compose up -d              # Start all services
docker-compose down               # Stop (keep data)
docker-compose down -v            # Stop and remove data

# Monitoring
docker-compose ps                 # Check status
docker-compose logs -f milvus     # View logs

# Access
http://localhost:3010             # Attu GUI
http://localhost:9001             # MinIO Console
```

### Python Quick Start

```python
from pymilvus import connections, Collection
import random

# Connect
connections.connect("default", host="localhost", port="19530")

# Create collection (once)
from pymilvus import CollectionSchema, FieldSchema, DataType
fields = [
    FieldSchema("id", DataType.INT64, is_primary=True, auto_id=True),
    FieldSchema("embedding", DataType.FLOAT_VECTOR, dim=128)
]
schema = CollectionSchema(fields)
collection = Collection("demo", schema)

# Insert vectors
vectors = [[random.random() for _ in range(128)] for _ in range(100)]
collection.insert([vectors])

# Create index and load
index = {"metric_type": "L2", "index_type": "IVF_FLAT", "params": {"nlist": 128}}
collection.create_index("embedding", index)
collection.load()

# Search
query = [[random.random() for _ in range(128)]]
results = collection.search(query, "embedding", {"metric_type": "L2", "params": {"nprobe": 10}}, limit=5)
print(results)
```

---

**Version**: 1.0.0  
**Last Updated**: 2026-01-12  
**Milvus Version**: 2.3.3  
**Attu Version**: 2.3.4  
**Standalone Mode**: Best for development and small-to-medium production workloads
