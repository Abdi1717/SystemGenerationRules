# Mermaid Diagram Examples and Templates

## 🎨 Visual Communication Standards

This document provides **comprehensive examples** of Mermaid diagrams optimized for technical documentation. Each example follows our visual design standards and includes **context-specific styling**.

---

## 📊 System Architecture Diagrams

### 1. Microservices Architecture
```mermaid
graph TB
    subgraph "🌐 External Layer"
        USERS[👤 Users]
        PARTNERS[🤝 Partner APIs]
        MOBILE[📱 Mobile Clients]
    end
    
    subgraph "🚪 API Gateway Layer"
        NGINX[🔧 Nginx Load Balancer]
        API_GATEWAY[🚪 API Gateway]
        RATE_LIMITER[⏱️ Rate Limiter]
    end
    
    subgraph "🔐 Security Layer"
        AUTH_SERVICE[🔐 Authentication Service]
        AUTHZ_SERVICE[👮 Authorization Service]
        OAUTH_PROVIDER[🎫 OAuth Provider]
    end
    
    subgraph "⚙️ Business Logic Layer"
        USER_SERVICE[👥 User Management]
        ORDER_SERVICE[📦 Order Processing]
        INVENTORY_SERVICE[📊 Inventory Management]
        PAYMENT_SERVICE[💳 Payment Processing]
        NOTIFICATION_SERVICE[📧 Notification Service]
    end
    
    subgraph "🗄️ Data Layer"
        USER_DB[(👥 User Database)]
        ORDER_DB[(📦 Order Database)]
        INVENTORY_DB[(📊 Inventory Database)]
        REDIS[(⚡ Redis Cache)]
        ELASTICSEARCH[(🔍 Search Engine)]
    end
    
    subgraph "☁️ External Services"
        EMAIL_SERVICE[📧 Email Provider]
        SMS_SERVICE[📱 SMS Provider]
        PAYMENT_GATEWAY[💳 Payment Gateway]
        CLOUD_STORAGE[☁️ Cloud Storage]
    end
    
    %% Client connections
    USERS --> NGINX
    PARTNERS --> NGINX
    MOBILE --> NGINX
    
    %% Gateway layer
    NGINX --> API_GATEWAY
    API_GATEWAY --> RATE_LIMITER
    
    %% Security layer
    RATE_LIMITER --> AUTH_SERVICE
    AUTH_SERVICE --> AUTHZ_SERVICE
    AUTH_SERVICE --> OAUTH_PROVIDER
    
    %% Business logic connections
    AUTHZ_SERVICE --> USER_SERVICE
    AUTHZ_SERVICE --> ORDER_SERVICE
    AUTHZ_SERVICE --> INVENTORY_SERVICE
    AUTHZ_SERVICE --> PAYMENT_SERVICE
    
    %% Service to service communication
    ORDER_SERVICE --> INVENTORY_SERVICE
    ORDER_SERVICE --> PAYMENT_SERVICE
    PAYMENT_SERVICE --> NOTIFICATION_SERVICE
    USER_SERVICE --> NOTIFICATION_SERVICE
    
    %% Data layer connections
    USER_SERVICE --> USER_DB
    USER_SERVICE --> REDIS
    ORDER_SERVICE --> ORDER_DB
    ORDER_SERVICE --> REDIS
    INVENTORY_SERVICE --> INVENTORY_DB
    INVENTORY_SERVICE --> ELASTICSEARCH
    
    %% External service connections
    NOTIFICATION_SERVICE --> EMAIL_SERVICE
    NOTIFICATION_SERVICE --> SMS_SERVICE
    PAYMENT_SERVICE --> PAYMENT_GATEWAY
    USER_SERVICE --> CLOUD_STORAGE
    
    %% Styling
    style USERS fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style PARTNERS fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style MOBILE fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    
    style NGINX fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style API_GATEWAY fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style RATE_LIMITER fill:#fff3e0,stroke:#e65100,stroke-width:2px
    
    style AUTH_SERVICE fill:#ffebee,stroke:#c62828,stroke-width:2px
    style AUTHZ_SERVICE fill:#ffebee,stroke:#c62828,stroke-width:2px
    style OAUTH_PROVIDER fill:#ffebee,stroke:#c62828,stroke-width:2px
    
    style USER_SERVICE fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    style ORDER_SERVICE fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    style INVENTORY_SERVICE fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    style PAYMENT_SERVICE fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    style NOTIFICATION_SERVICE fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    
    style USER_DB fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    style ORDER_DB fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    style INVENTORY_DB fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    style REDIS fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    style ELASTICSEARCH fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    
    style EMAIL_SERVICE fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style SMS_SERVICE fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style PAYMENT_GATEWAY fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style CLOUD_STORAGE fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
```

### 2. Layered Architecture
```mermaid
graph TB
    subgraph "🖥️ Presentation Layer"
        WEB_UI[🌐 Web Interface]
        MOBILE_UI[📱 Mobile App]
        API_INTERFACE[🔗 API Interface]
    end
    
    subgraph "🎛️ Application Layer"
        USER_CONTROLLER[👥 User Controller]
        ORDER_CONTROLLER[📦 Order Controller]
        PRODUCT_CONTROLLER[🛍️ Product Controller]
    end
    
    subgraph "⚙️ Business Logic Layer"
        USER_LOGIC[👥 User Business Logic]
        ORDER_LOGIC[📦 Order Business Logic]
        PRODUCT_LOGIC[🛍️ Product Business Logic]
        INVENTORY_LOGIC[📊 Inventory Logic]
    end
    
    subgraph "🗄️ Data Access Layer"
        USER_REPOSITORY[👥 User Repository]
        ORDER_REPOSITORY[📦 Order Repository]
        PRODUCT_REPOSITORY[🛍️ Product Repository]
    end
    
    subgraph "💾 Data Layer"
        USER_TABLE[(👥 Users)]
        ORDER_TABLE[(📦 Orders)]
        PRODUCT_TABLE[(🛍️ Products)]
        INVENTORY_TABLE[(📊 Inventory)]
    end
    
    %% Presentation to Application
    WEB_UI --> USER_CONTROLLER
    WEB_UI --> ORDER_CONTROLLER
    WEB_UI --> PRODUCT_CONTROLLER
    MOBILE_UI --> USER_CONTROLLER
    MOBILE_UI --> ORDER_CONTROLLER
    API_INTERFACE --> USER_CONTROLLER
    API_INTERFACE --> ORDER_CONTROLLER
    API_INTERFACE --> PRODUCT_CONTROLLER
    
    %% Application to Business Logic
    USER_CONTROLLER --> USER_LOGIC
    ORDER_CONTROLLER --> ORDER_LOGIC
    ORDER_CONTROLLER --> INVENTORY_LOGIC
    PRODUCT_CONTROLLER --> PRODUCT_LOGIC
    
    %% Business Logic to Data Access
    USER_LOGIC --> USER_REPOSITORY
    ORDER_LOGIC --> ORDER_REPOSITORY
    ORDER_LOGIC --> USER_REPOSITORY
    PRODUCT_LOGIC --> PRODUCT_REPOSITORY
    INVENTORY_LOGIC --> PRODUCT_REPOSITORY
    
    %% Data Access to Data Layer
    USER_REPOSITORY --> USER_TABLE
    ORDER_REPOSITORY --> ORDER_TABLE
    ORDER_REPOSITORY --> USER_TABLE
    PRODUCT_REPOSITORY --> PRODUCT_TABLE
    PRODUCT_REPOSITORY --> INVENTORY_TABLE
    
    %% Layer styling
    style WEB_UI fill:#e3f2fd,stroke:#1976d2
    style MOBILE_UI fill:#e3f2fd,stroke:#1976d2
    style API_INTERFACE fill:#e3f2fd,stroke:#1976d2
    
    style USER_CONTROLLER fill:#fff3e0,stroke:#f57c00
    style ORDER_CONTROLLER fill:#fff3e0,stroke:#f57c00
    style PRODUCT_CONTROLLER fill:#fff3e0,stroke:#f57c00
    
    style USER_LOGIC fill:#e8f5e8,stroke:#1b5e20
    style ORDER_LOGIC fill:#e8f5e8,stroke:#1b5e20
    style PRODUCT_LOGIC fill:#e8f5e8,stroke:#1b5e20
    style INVENTORY_LOGIC fill:#e8f5e8,stroke:#1b5e20
    
    style USER_REPOSITORY fill:#f3e5f5,stroke:#7b1fa2
    style ORDER_REPOSITORY fill:#f3e5f5,stroke:#7b1fa2
    style PRODUCT_REPOSITORY fill:#f3e5f5,stroke:#7b1fa2
    
    style USER_TABLE fill:#fff8e1,stroke:#f57f17
    style ORDER_TABLE fill:#fff8e1,stroke:#f57f17
    style PRODUCT_TABLE fill:#fff8e1,stroke:#f57f17
    style INVENTORY_TABLE fill:#fff8e1,stroke:#f57f17
```

---

## 🔄 Process Flow Diagrams

### 1. User Authentication Sequence
```mermaid
sequenceDiagram
    participant U as 👤 User
    participant F as 🖥️ Frontend
    participant G as 🚪 API Gateway
    participant A as 🔐 Auth Service
    participant D as 🗄️ Database
    participant C as ⚡ Cache
    participant E as 📧 Email Service
    
    Note over U,E: Complete Authentication Flow
    
    U->>+F: 1. Submit Login Form
    Note right of U: Email & Password
    
    F->>+G: 2. POST /auth/login
    Note right of F: Credentials + CSRF Token
    
    G->>+A: 3. Validate Credentials
    Note right of G: Rate limiting applied
    
    A->>+D: 4. Query User Record
    Note right of A: Check user exists
    D-->>-A: 5. User Data
    
    A->>A: 6. Verify Password Hash
    Note right of A: bcrypt comparison
    
    alt Valid Credentials
        A->>+C: 7. Store Session
        Note right of A: Redis session storage
        C-->>-A: 8. Session ID
        
        A->>A: 9. Generate JWT Token
        Note right of A: Include user claims
        
        A-->>-G: 10. Auth Success + Token
        G-->>-F: 11. Login Response
        F-->>-U: 12. Redirect to Dashboard
        
        Note over U,F: User successfully authenticated
        
        par Audit Logging
            A->>E: Log Successful Login
            Note right of A: Security audit trail
        end
        
    else Invalid Credentials
        A->>A: 13. Increment Failed Attempts
        Note right of A: Track failed attempts
        
        A-->>-G: 14. Authentication Failed
        G-->>-F: 15. Error Response
        F-->>-U: 16. Show Error Message
        
        Note over U,F: Login attempt failed
        
        alt Too Many Failed Attempts
            A->>E: 17. Send Security Alert
            Note right of A: Notify about suspicious activity
        end
    end
    
    rect rgb(240, 248, 255)
        Note over U,E: Session established for 24 hours
    end
```

### 2. Order Processing Workflow
```mermaid
sequenceDiagram
    participant C as 👤 Customer
    participant W as 🛒 Web Store
    participant O as 📦 Order Service
    participant I as 📊 Inventory Service
    participant P as 💳 Payment Service
    participant N as 📧 Notification Service
    participant F as 🚚 Fulfillment Service
    
    Note over C,F: E-commerce Order Processing
    
    C->>+W: 1. Add Items to Cart
    W->>+I: 2. Check Item Availability
    I-->>-W: 3. Availability Confirmed
    W-->>-C: 4. Items Added to Cart
    
    C->>+W: 5. Proceed to Checkout
    W->>+O: 6. Create Order Draft
    O-->>-W: 7. Order ID Generated
    W-->>-C: 8. Show Checkout Form
    
    C->>+W: 9. Submit Payment Info
    W->>+O: 10. Process Order
    
    Note over O,F: Order validation and processing
    
    O->>+I: 11. Reserve Inventory
    I->>I: 12. Lock Inventory Items
    I-->>-O: 13. Reservation Confirmed
    
    O->>+P: 14. Process Payment
    P->>P: 15. Validate Card
    P->>P: 16. Charge Customer
    
    alt Payment Successful
        P-->>-O: 17. Payment Confirmed
        
        O->>O: 18. Finalize Order
        O->>+I: 19. Commit Inventory
        I-->>-O: 20. Inventory Updated
        
        O->>+F: 21. Create Fulfillment
        F-->>-O: 22. Fulfillment Scheduled
        
        O-->>-W: 23. Order Completed
        W-->>-C: 24. Order Confirmation
        
        par Notifications
            O->>N: Send Order Confirmation
            N->>C: Email Receipt
        and
            F->>N: Send Shipping Notification
            N->>C: Shipping Details
        end
        
        Note over C,F: Order successfully processed
        
    else Payment Failed
        P-->>-O: 17. Payment Declined
        
        O->>+I: 18. Release Inventory
        I-->>-O: 19. Inventory Released
        
        O-->>-W: 20. Order Failed
        W-->>-C: 21. Payment Error
        
        O->>N: Log Failed Payment
        N->>C: Payment Failed Email
        
        Note over C,F: Order processing failed
    end
```

---

## 🌊 Data Flow Diagrams

### 1. Real-time Data Pipeline
```mermaid
flowchart TD
    START([📡 Data Sources]) --> COLLECT[📥 Data Collection]
    
    COLLECT --> VALIDATE{✅ Valid Data?}
    VALIDATE -->|Yes| TRANSFORM[🔄 Data Transformation]
    VALIDATE -->|No| ERROR[❌ Log Error]
    
    TRANSFORM --> ENRICH[➕ Data Enrichment]
    ENRICH --> ROUTE{🛣️ Route Data}
    
    ROUTE -->|Real-time| STREAM[📊 Stream Processing]
    ROUTE -->|Batch| BATCH[📦 Batch Processing]
    ROUTE -->|Archive| STORAGE[📂 Cold Storage]
    
    STREAM --> ANALYTICS[📈 Real-time Analytics]
    BATCH --> WAREHOUSE[🏢 Data Warehouse]
    
    ANALYTICS --> DASHBOARD[📋 Live Dashboard]
    ANALYTICS --> ALERTS[🚨 Alert System]
    WAREHOUSE --> REPORTS[📊 Business Reports]
    
    ERROR --> RETRY{🔄 Retry?}
    RETRY -->|Yes| COLLECT
    RETRY -->|No| DLQ[💀 Dead Letter Queue]
    
    %% Styling
    style START fill:#e8f5e8,stroke:#2e7d32
    style COLLECT fill:#e3f2fd,stroke:#1976d2
    style VALIDATE fill:#fff3e0,stroke:#f57c00
    style TRANSFORM fill:#e3f2fd,stroke:#1976d2
    style ENRICH fill:#e3f2fd,stroke:#1976d2
    style ROUTE fill:#fff3e0,stroke:#f57c00
    style STREAM fill:#f3e5f5,stroke:#7b1fa2
    style BATCH fill:#f3e5f5,stroke:#7b1fa2
    style STORAGE fill:#fff8e1,stroke:#f57f17
    style ANALYTICS fill:#e8f5e8,stroke:#1b5e20
    style WAREHOUSE fill:#fff8e1,stroke:#f57f17
    style DASHBOARD fill:#e8f5e8,stroke:#1b5e20
    style ALERTS fill:#ffebee,stroke:#c62828
    style REPORTS fill:#e8f5e8,stroke:#1b5e20
    style ERROR fill:#ffebee,stroke:#c62828
    style RETRY fill:#fff3e0,stroke:#f57c00
    style DLQ fill:#ffebee,stroke:#c62828
```

### 2. Document Processing Pipeline
```mermaid
flowchart LR
    subgraph "📥 Input Stage"
        UPLOAD[📤 File Upload]
        VALIDATE[✅ Validation]
        QUARANTINE[🔒 Quarantine]
    end
    
    subgraph "🔄 Processing Stage"
        SCAN[🛡️ Security Scan]
        EXTRACT[📝 Text Extraction]
        PARSE[🔍 Content Parsing]
        ANALYZE[🧠 Content Analysis]
    end
    
    subgraph "🗄️ Storage Stage"
        INDEX[📇 Search Indexing]
        STORE[💾 Document Storage]
        METADATA[📋 Metadata Store]
    end
    
    subgraph "📤 Output Stage"
        PREVIEW[👁️ Preview Generation]
        CONVERT[🔄 Format Conversion]
        SHARE[🔗 Sharing Setup]
    end
    
    UPLOAD --> VALIDATE
    VALIDATE -->|Valid| SCAN
    VALIDATE -->|Invalid| QUARANTINE
    
    SCAN -->|Clean| EXTRACT
    SCAN -->|Threat| QUARANTINE
    
    EXTRACT --> PARSE
    PARSE --> ANALYZE
    
    ANALYZE --> INDEX
    ANALYZE --> STORE
    ANALYZE --> METADATA
    
    STORE --> PREVIEW
    STORE --> CONVERT
    METADATA --> SHARE
    
    %% Status indicators
    QUARANTINE -.->|Manual Review| VALIDATE
    INDEX -.->|Search Ready| SHARE
    CONVERT -.->|Multi-format| SHARE
    
    %% Styling by stage
    style UPLOAD fill:#e3f2fd,stroke:#1976d2
    style VALIDATE fill:#e3f2fd,stroke:#1976d2
    style QUARANTINE fill:#ffebee,stroke:#c62828
    
    style SCAN fill:#fff3e0,stroke:#f57c00
    style EXTRACT fill:#fff3e0,stroke:#f57c00
    style PARSE fill:#fff3e0,stroke:#f57c00
    style ANALYZE fill:#fff3e0,stroke:#f57c00
    
    style INDEX fill:#f3e5f5,stroke:#7b1fa2
    style STORE fill:#f3e5f5,stroke:#7b1fa2
    style METADATA fill:#f3e5f5,stroke:#7b1fa2
    
    style PREVIEW fill:#e8f5e8,stroke:#1b5e20
    style CONVERT fill:#e8f5e8,stroke:#1b5e20
    style SHARE fill:#e8f5e8,stroke:#1b5e20
```

---

## 🔄 State Management Diagrams

### 1. Order State Machine
```mermaid
stateDiagram-v2
    [*] --> Draft : Create Order
    
    Draft --> Pending : Submit Order
    Draft --> Cancelled : Cancel Draft
    
    Pending --> PaymentProcessing : Process Payment
    Pending --> Cancelled : Cancel Order
    
    PaymentProcessing --> Paid : Payment Success
    PaymentProcessing --> PaymentFailed : Payment Failed
    
    PaymentFailed --> Pending : Retry Payment
    PaymentFailed --> Cancelled : Cancel Order
    
    Paid --> Processing : Start Fulfillment
    Processing --> Shipped : Ship Order
    Processing --> Cancelled : Cancel Before Ship
    
    Shipped --> Delivered : Delivery Confirmed
    Shipped --> InTransit : Tracking Update
    
    InTransit --> Delivered : Final Delivery
    InTransit --> Lost : Package Lost
    
    Delivered --> Completed : Order Complete
    Delivered --> Returned : Return Request
    
    Returned --> Refunded : Process Refund
    Lost --> Refunded : Insurance Claim
    
    Cancelled --> [*]
    Completed --> [*]
    Refunded --> [*]
    
    note right of Draft
        Order can be modified
        Items can be added/removed
        No payment required
    end note
    
    note right of Paid
        Payment captured
        Inventory committed
        Fulfillment triggered
    end note
    
    note right of Delivered
        Customer confirmation
        Satisfaction survey
        Review request
    end note
```

### 2. User Session States
```mermaid
stateDiagram-v2
    [*] --> Anonymous : Visit Site
    
    Anonymous --> Authenticating : Login Attempt
    Anonymous --> Registering : Sign Up
    
    Authenticating --> Authenticated : Valid Credentials
    Authenticating --> Anonymous : Invalid Credentials
    Authenticating --> Locked : Too Many Attempts
    
    Registering --> PendingVerification : Account Created
    Registering --> Anonymous : Registration Failed
    
    PendingVerification --> Authenticated : Email Verified
    PendingVerification --> Expired : Verification Timeout
    
    Authenticated --> Active : User Activity
    Authenticated --> Idle : No Activity
    Authenticated --> Anonymous : Logout
    
    Active --> Idle : Inactivity Timer
    Active --> Anonymous : Session Timeout
    Active --> Authenticated : Continue Session
    
    Idle --> Active : User Returns
    Idle --> Anonymous : Extended Inactivity
    
    Locked --> Anonymous : Lockout Expires
    Expired --> Anonymous : Account Cleanup
    
    note right of Authenticated
        Full system access
        Session tracking active
        Security monitoring
    end note
    
    note right of Locked
        Temporary security lock
        Admin intervention may be required
        Automatic unlock after timeout
    end note
    
    note right of Active
        User actively engaging
        All features available
        Performance tracking
    end note
```

---

## 🏗️ Database Design Diagrams

### 1. Entity Relationship Diagram
```mermaid
erDiagram
    User ||--o{ Order : places
    User ||--o{ Review : writes
    User ||--o{ Address : has
    
    Order ||--o{ OrderItem : contains
    Order ||--|| PaymentInfo : has
    Order ||--|| ShippingInfo : has
    
    Product ||--o{ OrderItem : included_in
    Product ||--o{ Review : receives
    Product ||--|| Category : belongs_to
    Product ||--o{ Inventory : tracked_in
    
    Category ||--o{ Product : contains
    Category ||--o{ Category : subcategory
    
    Address ||--o{ Order : shipped_to
    
    User {
        uuid id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        datetime created_at
        datetime updated_at
        boolean is_active
        json preferences
    }
    
    Order {
        uuid id PK
        uuid user_id FK
        decimal total_amount
        string status
        datetime created_at
        datetime updated_at
        uuid shipping_address_id FK
        uuid billing_address_id FK
    }
    
    Product {
        uuid id PK
        string sku UK
        string name
        text description
        decimal price
        uuid category_id FK
        json attributes
        boolean is_active
        datetime created_at
    }
    
    OrderItem {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        integer quantity
        decimal unit_price
        decimal total_price
    }
    
    Category {
        uuid id PK
        string name
        string slug UK
        uuid parent_id FK
        integer sort_order
        boolean is_active
    }
    
    Address {
        uuid id PK
        uuid user_id FK
        string type
        string line1
        string line2
        string city
        string state
        string postal_code
        string country
    }
    
    Review {
        uuid id PK
        uuid user_id FK
        uuid product_id FK
        integer rating
        text comment
        datetime created_at
        boolean is_verified
    }
    
    PaymentInfo {
        uuid id PK
        uuid order_id FK
        string payment_method
        string transaction_id
        decimal amount
        string status
        datetime processed_at
    }
    
    ShippingInfo {
        uuid id PK
        uuid order_id FK
        string carrier
        string tracking_number
        datetime shipped_at
        datetime delivered_at
        string status
    }
    
    Inventory {
        uuid id PK
        uuid product_id FK
        integer quantity_available
        integer quantity_reserved
        integer reorder_level
        datetime last_updated
    }
```

---

## 📊 Performance and Monitoring Diagrams

### 1. Performance Monitoring Dashboard
```mermaid
graph TB
    subgraph "📈 Performance Metrics"
        RESPONSE_TIME[⏱️ Response Time<br/>Target: < 200ms]
        THROUGHPUT[📊 Throughput<br/>Target: 1000 RPS]
        ERROR_RATE[❌ Error Rate<br/>Target: < 0.1%]
    end
    
    subgraph "💾 Resource Metrics"
        CPU_USAGE[🖥️ CPU Usage<br/>Target: < 70%]
        MEMORY_USAGE[💾 Memory Usage<br/>Target: < 80%]
        DISK_IO[💿 Disk I/O<br/>Monitor: IOPS]
    end
    
    subgraph "🗄️ Database Metrics"
        DB_CONNECTIONS[🔗 DB Connections<br/>Monitor: Pool Usage]
        QUERY_TIME[⚡ Query Time<br/>Target: < 50ms]
        SLOW_QUERIES[🐌 Slow Queries<br/>Alert: > 1s]
    end
    
    subgraph "🚨 Alerting Thresholds"
        WARNING[⚠️ Warning<br/>80% of target]
        CRITICAL[🚨 Critical<br/>95% of target]
        EMERGENCY[🆘 Emergency<br/>100% of target]
    end
    
    RESPONSE_TIME --> WARNING
    THROUGHPUT --> WARNING
    ERROR_RATE --> CRITICAL
    
    CPU_USAGE --> WARNING
    MEMORY_USAGE --> CRITICAL
    DISK_IO --> WARNING
    
    DB_CONNECTIONS --> CRITICAL
    QUERY_TIME --> WARNING
    SLOW_QUERIES --> EMERGENCY
    
    %% Color coding by severity
    style RESPONSE_TIME fill:#e8f5e8,stroke:#1b5e20
    style THROUGHPUT fill:#e8f5e8,stroke:#1b5e20
    style ERROR_RATE fill:#fff3e0,stroke:#f57c00
    
    style CPU_USAGE fill:#e3f2fd,stroke:#1976d2
    style MEMORY_USAGE fill:#e3f2fd,stroke:#1976d2
    style DISK_IO fill:#e3f2fd,stroke:#1976d2
    
    style DB_CONNECTIONS fill:#f3e5f5,stroke:#7b1fa2
    style QUERY_TIME fill:#f3e5f5,stroke:#7b1fa2
    style SLOW_QUERIES fill:#f3e5f5,stroke:#7b1fa2
    
    style WARNING fill:#fff3e0,stroke:#f57c00
    style CRITICAL fill:#ffebee,stroke:#c62828
    style EMERGENCY fill:#ffebee,stroke:#c62828
```

---

## 🎯 Decision Flow Diagrams

### 1. Error Handling Decision Tree
```mermaid
flowchart TD
    ERROR([🚨 Error Occurred]) --> CLASSIFY{🏷️ Classify Error Type}
    
    CLASSIFY -->|Client Error 4xx| CLIENT_ERROR[👤 Client Error]
    CLASSIFY -->|Server Error 5xx| SERVER_ERROR[🖥️ Server Error]
    CLASSIFY -->|Network Error| NETWORK_ERROR[🌐 Network Error]
    CLASSIFY -->|Database Error| DB_ERROR[🗄️ Database Error]
    
    CLIENT_ERROR --> LOG_CLIENT[📝 Log Client Error]
    LOG_CLIENT --> RESPOND_CLIENT[📤 Send Error Response]
    RESPOND_CLIENT --> END_CLIENT([✅ Complete])
    
    SERVER_ERROR --> CRITICAL{🚨 Critical Error?}
    CRITICAL -->|Yes| ALERT[🚨 Send Alert]
    CRITICAL -->|No| LOG_SERVER[📝 Log Error]
    
    ALERT --> ESCALATE[📞 Escalate to On-Call]
    ESCALATE --> LOG_SERVER
    LOG_SERVER --> RETRY_SERVER{🔄 Can Retry?}
    
    RETRY_SERVER -->|Yes| RETRY[🔄 Retry Operation]
    RETRY_SERVER -->|No| FALLBACK[🛡️ Use Fallback]
    RETRY --> SUCCESS{✅ Retry Success?}
    SUCCESS -->|Yes| END_SUCCESS([✅ Complete])
    SUCCESS -->|No| FALLBACK
    
    NETWORK_ERROR --> RETRY_NETWORK{🔄 Retry Network?}
    RETRY_NETWORK -->|Yes| BACKOFF[⏳ Exponential Backoff]
    RETRY_NETWORK -->|No| CIRCUIT_BREAKER[⚡ Circuit Breaker]
    BACKOFF --> RETRY_NET[🔄 Retry Request]
    RETRY_NET --> NET_SUCCESS{✅ Success?}
    NET_SUCCESS -->|Yes| END_NET([✅ Complete])
    NET_SUCCESS -->|No| CIRCUIT_BREAKER
    
    DB_ERROR --> CONNECTION{🔗 Connection Issue?}
    CONNECTION -->|Yes| RECONNECT[🔄 Reconnect DB]
    CONNECTION -->|No| QUERY_ERROR[❌ Query Error]
    RECONNECT --> DB_SUCCESS{✅ Success?}
    DB_SUCCESS -->|Yes| RETRY_QUERY[🔄 Retry Query]
    DB_SUCCESS -->|No| READ_REPLICA[📖 Use Read Replica]
    QUERY_ERROR --> READ_REPLICA
    RETRY_QUERY --> END_DB([✅ Complete])
    
    FALLBACK --> DEGRADE[⬇️ Graceful Degradation]
    CIRCUIT_BREAKER --> DEGRADE
    READ_REPLICA --> DEGRADE
    DEGRADE --> END_FALLBACK([⚠️ Degraded Service])
    
    %% Styling by error type
    style ERROR fill:#ffebee,stroke:#c62828
    style CLIENT_ERROR fill:#fff3e0,stroke:#f57c00
    style SERVER_ERROR fill:#ffebee,stroke:#c62828
    style NETWORK_ERROR fill:#e3f2fd,stroke:#1976d2
    style DB_ERROR fill:#f3e5f5,stroke:#7b1fa2
    
    %% Success and completion styling
    style END_CLIENT fill:#e8f5e8,stroke:#1b5e20
    style END_SUCCESS fill:#e8f5e8,stroke:#1b5e20
    style END_NET fill:#e8f5e8,stroke:#1b5e20
    style END_DB fill:#e8f5e8,stroke:#1b5e20
    style END_FALLBACK fill:#fff3e0,stroke:#f57c00
```

---

## 🎨 Styling Guidelines Summary

### Color Scheme Reference
```mermaid
graph LR
    subgraph "🎨 Standard Color Palette"
        EXTERNAL[🌐 External/Client<br/>#e1f5fe]
        GATEWAY[🚪 Gateway/Proxy<br/>#fff3e0]
        SECURITY[🔐 Security/Auth<br/>#ffebee]
        BUSINESS[⚙️ Business Logic<br/>#e8f5e8]
        DATA[🗄️ Data/Storage<br/>#fff8e1]
        MONITORING[📊 Monitoring<br/>#f3e5f5]
    end
    
    style EXTERNAL fill:#e1f5fe,stroke:#01579b
    style GATEWAY fill:#fff3e0,stroke:#e65100
    style SECURITY fill:#ffebee,stroke:#c62828
    style BUSINESS fill:#e8f5e8,stroke:#1b5e20
    style DATA fill:#fff8e1,stroke:#f57f17
    style MONITORING fill:#f3e5f5,stroke:#7b1fa2
```

### Icon Standards
- 👤 **Users/People**: User-related components
- 🖥️ **Interfaces**: Web/UI components  
- 🚪 **Gateways**: API gateways, entry points
- ⚙️ **Services**: Business logic services
- 🗄️ **Data**: Databases, storage systems
- 🔐 **Security**: Authentication, authorization
- 📊 **Analytics**: Monitoring, metrics
- ⚡ **Performance**: Caching, optimization
- 🔄 **Process**: Workflows, operations
- ❌ **Errors**: Error states, failures
- ✅ **Success**: Completed states

These examples provide a comprehensive foundation for creating consistent, professional, and highly informative Mermaid diagrams that enhance technical documentation and improve reader understanding.