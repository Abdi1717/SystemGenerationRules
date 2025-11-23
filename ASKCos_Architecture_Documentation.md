# ASKCos v2 Core Architecture Documentation

## Executive Summary

ASKCos (Automated Synthesis Knowledge & Chemical Optimization System) v2 is a comprehensive computer-aided synthesis planning (CASP) platform that leverages artificial intelligence and machine learning to assist chemists in retrosynthetic planning and chemical reaction prediction. This document provides a detailed analysis of the core architecture, technical components, and system design patterns.

## Table of Contents

1. [System Overview](#system-overview)
2. [Architecture Patterns](#architecture-patterns)
3. [Core Components](#core-components)
4. [Module Ecosystem](#module-ecosystem)
5. [Data Flow](#data-flow)
6. [API Design](#api-design)
7. [Deployment Infrastructure](#deployment-infrastructure)
8. [Machine Learning Pipeline](#machine-learning-pipeline)
9. [Technology Stack](#technology-stack)
10. [System Requirements](#system-requirements)

## System Overview

### Purpose
ASKCos v2 is designed to accelerate chemical synthesis planning by providing:
- **Retrosynthetic Analysis**: Breaking down target molecules into simpler precursors
- **Forward Reaction Prediction**: Predicting products from given reactants
- **Reaction Pathway Planning**: Multi-step synthesis route optimization
- **Chemical Property Prediction**: Solubility, selectivity, and complexity analysis
- **Reaction Context Recommendation**: Suggesting optimal reaction conditions

### Core Architecture Philosophy
The system follows a **microservices architecture** with:
- **API Gateway Pattern**: Central FastAPI gateway (`askcos2_core`)
- **Service Mesh**: Independent backend services for specialized ML models
- **Event-Driven Architecture**: Asynchronous task processing via Celery
- **Containerized Deployment**: Docker-based service orchestration

## Architecture Patterns

### 1. Microservices Architecture
```mermaid
graph TB
    A[Frontend Vue.js] --> B[API Gateway - FastAPI]
    B --> C[Service Registry]
    B --> D[Authentication Layer]
    B --> E[Caching Layer - Redis]
    
    B --> F[Retrosynthesis Services]
    B --> G[Forward Prediction Services]
    B --> H[Tree Search Services]
    B --> I[Utility Services]
    
    F --> F1[Augmented Transformer]
    F --> F2[Graph2SMILES]
    F --> F3[Template Relevance]
    F --> F4[RetroSim]
    
    G --> G1[WLDN5]
    G --> G2[Forward Transformer]
    
    H --> H1[MCTS]
    H --> H2[Retro*]
    
    I --> I1[Molecular Complexity]
    I --> I2[Solubility Predictor]
    I --> I3[Site Selectivity]
```

### 2. Controller Pattern
The system implements a **Controller Pattern** where:
- **Controllers** (`wrappers/*/controller.py`) orchestrate multiple backend services
- **Adapters** (`adapters/`) provide legacy compatibility
- **Wrappers** (`wrappers/`) encapsulate individual service endpoints

### 3. Registry Pattern
```python
# Service Discovery and Registration
class WrapperRegistry:
    def __init__(self):
        self._wrappers = {}
        # Auto-discovers and registers all wrapper services
        
    def get_wrapper(self, module: str):
        return self._wrappers.get(module)
```

## Core Components

### 1. API Gateway (`app.py`)
**Purpose**: Central entry point and request routing
**Technology**: FastAPI with Pydantic models
**Key Features**:
- Auto-generates OpenAPI documentation
- CORS middleware for cross-origin requests
- Custom routing with hyphen normalization
- OAuth2 authentication integration
- Request validation and error handling

```python
# Dynamic API route generation
for wrapper in wrapper_registry:
    for prefix in wrapper.prefixes:
        router = APIRouter(prefix=f"/api/{prefix_with_hyphen}")
        for method_name, bind_types in wrapper.methods_to_bind.items():
            router.add_api_route(
                path=f"/{method_name_with_hyphen}",
                endpoint=getattr(wrapper, method_name),
                methods=bind_types
            )
```

### 2. Service Registry System
**Components**:
- `WrapperRegistry`: Modern service registration
- `AdapterRegistry`: Legacy service compatibility
- `UtilRegistry`: Utility service management

**Configuration-Driven**: Services are defined in `configs/module_config_*.py`

### 3. Base Service Framework (`wrappers/base.py`)
**BaseWrapper Class** provides:
- Standardized service interface
- Synchronous and asynchronous operation modes
- Built-in logging and monitoring
- Response standardization
- Health check capabilities

```python
class BaseWrapper:
    def call_sync(self, input: BaseModel) -> BaseResponse
    async def call_async(self, input: BaseModel) -> str
    async def retrieve(self, task_id: str) -> BaseResponse
    def is_ready(self) -> bool
```

### 4. Task Queue System (`askcos2_celery/`)
**Technology**: Celery with RabbitMQ and Redis
**Purpose**: 
- Long-running computation handling
- Load balancing across workers
- Task prioritization and scheduling
- Result caching and retrieval

## Module Ecosystem

### Retrosynthesis Modules
| Module | Technology | Purpose |
|--------|------------|---------|
| `augmented_transformer` | Transformer Neural Network | SMILES-based retrosynthesis |
| `graph2smiles` | Graph Neural Network | Graph-based molecular representation |
| `template_relevance` | Template Matching + ML | Rule-based retrosynthesis with ML scoring |
| `exact_match` | Database Lookup | Direct reaction database matching |
| `retrosim` | Similarity Search | Reaction similarity-based prediction |

### Forward Prediction Modules
| Module | Technology | Purpose |
|--------|------------|---------|
| `wldn5` | WLDN Neural Network | Forward reaction prediction |
| `augmented_transformer` | Transformer | Forward synthesis prediction |
| `graph2smiles` | GNN | Graph-based forward prediction |

### Tree Search Modules
| Module | Algorithm | Purpose |
|--------|-----------|---------|
| `mcts` | Monte Carlo Tree Search | Multi-step synthesis planning |
| `retro_star` | Retro* Algorithm | Optimized retrosynthetic planning |
| `expand_one` | Single-step Expansion | One-step retrosynthetic expansion |

### Utility Modules
| Module | Purpose |
|--------|---------|
| `scscore` | Synthetic Complexity Scoring |
| `solubility` | Solubility Prediction |
| `site_selectivity` | Reaction Site Prediction |
| `fast_filter` | Reaction Feasibility Filtering |
| `reaction_classification` | Reaction Type Classification |
| `context_recommender` | Reaction Condition Suggestion |

## Data Flow

### 1. Request Processing Flow
```mermaid
sequenceDiagram
    participant Client
    participant Gateway as API Gateway
    participant Controller as Service Controller
    participant Backend as Backend Service
    participant Cache as Redis Cache
    participant Queue as Celery Queue
    
    Client->>Gateway: HTTP Request
    Gateway->>Controller: Route to Controller
    Controller->>Cache: Check Cache
    alt Cache Hit
        Cache-->>Controller: Return Cached Result
    else Cache Miss
        Controller->>Backend: Forward Request
        Backend-->>Controller: Return Response
        Controller->>Cache: Store Result
    end
    Controller-->>Gateway: Return Response
    Gateway-->>Client: HTTP Response
    
    Note over Client,Queue: Async Flow
    Client->>Gateway: Async Request
    Gateway->>Queue: Submit Task
    Queue-->>Gateway: Task ID
    Gateway-->>Client: Task ID
    Client->>Gateway: Retrieve Results
    Gateway->>Queue: Get Task Result
    Queue-->>Gateway: Task Result
    Gateway-->>Client: Final Response
```

### 2. Chemical Data Processing Pipeline
```mermaid
graph LR
    A[SMILES Input] --> B[Molecular Validation]
    B --> C[Canonicalization]
    C --> D[Feature Extraction]
    D --> E[ML Model Inference]
    E --> F[Result Scoring]
    F --> G[Response Formatting]
    G --> H[Client Response]
    
    I[Reaction Database] --> E
    J[Template Database] --> E
    K[Chemical Property DB] --> E
```

## API Design

### RESTful Endpoints Structure
```
/api/{service-category}/{service-name}/{method}
```

**Examples**:
- `/api/retro/controller/call-sync` - Synchronous retrosynthesis
- `/api/forward/wldn5/call-async` - Asynchronous forward prediction
- `/api/tree-search/mcts/call-sync` - Synthesis tree planning

### Standard HTTP Methods
- **POST**: Primary computation endpoints
- **GET**: Status, configuration retrieval
- **PUT/PATCH**: Configuration updates (admin)

### Response Format Standardization
```json
{
    "status_code": 200,
    "message": "Success",
    "result": [
        {
            "outcome": "CC(=O)O.CCO",
            "model_score": 0.95,
            "normalized_model_score": 0.85,
            "template": {...},
            "reaction_id": "rxn_12345"
        }
    ]
}
```

## Deployment Infrastructure

### Container Architecture
```yaml
services:
  web:          # Nginx + Vue.js Frontend
  app:          # FastAPI Gateway
  precompute:   # Background Data Processing
  mongo:        # Primary Database
  rabbitmq:     # Message Queue
  redis:        # Caching Layer
  celery_workers: # Task Processing Workers
```

### Network Configuration
- **Host Networking**: All services use host networking for performance
- **Port Allocation**: Services use predefined port ranges (9000-9999)
- **SSL/TLS**: Optional HTTPS support with certificate management

### Data Persistence
- **MongoDB**: Primary data storage (reactions, templates, results)
- **Redis**: Caching and session management
- **Volume Mounts**: Persistent data and model storage

## Machine Learning Pipeline

### Model Integration Pattern
1. **Model Encapsulation**: Each ML model runs in isolated containers
2. **Standardized API**: All models expose consistent REST endpoints
3. **Version Management**: Model versions managed through configuration
4. **Hot Swapping**: Models can be updated without system downtime

### Supported Model Types
- **Transformer Models**: SMILES sequence-to-sequence
- **Graph Neural Networks**: Molecular graph processing
- **Template-Based**: Rule-based chemical transformations
- **Similarity Algorithms**: Chemical fingerprint matching

### Training and Deployment
- **Offline Training**: Models trained on chemical reaction databases
- **Model Artifacts**: Serialized models deployed as Docker images
- **Performance Monitoring**: Built-in accuracy and latency tracking

## Technology Stack

### Core Technologies
- **Backend Framework**: FastAPI (Python)
- **Frontend**: Vue.js with Nginx
- **Database**: MongoDB (primary), Redis (cache)
- **Message Queue**: RabbitMQ
- **Task Queue**: Celery
- **Containerization**: Docker + Docker Compose

### Scientific Computing
- **Chemistry Libraries**: RDKit, Indigo
- **Machine Learning**: PyTorch, scikit-learn
- **Numerical Computing**: NumPy, SciPy
- **Data Processing**: Pandas

### Development Tools
- **API Documentation**: OpenAPI/Swagger
- **Testing**: Pytest
- **Code Quality**: Pre-commit hooks
- **Version Control**: Git with GitLab

## System Requirements

### Hardware Requirements
- **CPU**: x86-64, ≥4 cores
- **Memory**: ≥32 GB RAM (recommended for full deployment)
- **Storage**: ≥100 GB for models and databases
- **GPU**: Optional, ≥8 GB VRAM for model training

### Software Requirements
- **Operating System**: Ubuntu ≥20.04 (recommended)
- **Docker**: ≥20.0
- **Python**: ≥3.8
- **CUDA**: ≥11.3 (for GPU acceleration)

### Network Requirements
- **Internet Access**: For initial setup and model downloads
- **Port Availability**: 9000-9999 range for services
- **SSL Certificates**: Optional for HTTPS deployment

## Performance Characteristics

### Scalability
- **Horizontal Scaling**: Add more Celery workers for increased throughput
- **Service Isolation**: Individual services can be scaled independently
- **Database Sharding**: MongoDB supports horizontal scaling

### Response Times
- **Simple Queries**: <1 second (cached results)
- **Complex Predictions**: 1-30 seconds (depending on model)
- **Tree Search**: 30 seconds - 20 minutes (configurable timeout)

### Reliability
- **Service Health Checks**: Built-in readiness probes
- **Graceful Degradation**: System continues with partial service failures
- **Data Consistency**: MongoDB ensures ACID compliance
- **Task Recovery**: Failed tasks can be retried automatically

## Security Considerations

### Authentication & Authorization
- **OAuth2**: Token-based authentication
- **Role-Based Access**: Different permission levels
- **Session Management**: Redis-based session storage

### Data Security
- **Input Validation**: Pydantic models ensure data integrity
- **SQL Injection Prevention**: NoSQL database reduces risk
- **Container Security**: Minimal attack surface with isolated containers

### Network Security
- **CORS Configuration**: Controlled cross-origin access
- **HTTPS Support**: SSL/TLS encryption available
- **Firewall Configuration**: Only necessary ports exposed

## Conclusion

ASKCos v2 represents a sophisticated, production-ready platform for computer-aided synthesis planning. Its microservices architecture provides flexibility, scalability, and maintainability while delivering powerful chemical intelligence capabilities. The system's modular design allows for easy extension with new ML models and chemical databases, making it a robust foundation for advancing computational chemistry applications.

The architecture effectively balances performance, reliability, and ease of use, making it suitable for both research environments and industrial applications. The comprehensive API design and thorough documentation support ensure that developers can integrate and extend the platform according to their specific needs.