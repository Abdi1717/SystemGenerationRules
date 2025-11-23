# Master Documentation Rules for LLMs

## 🎯 Core Directive

**Generate comprehensive, visually-rich, and technically accurate documentation that enables complete system understanding and successful implementation.**

---

## 📋 Rule Categories

### 1. [Content Structure Rules](#content-structure-rules)
### 2. [Visual Design Rules](#visual-design-rules)
### 3. [Technical Accuracy Rules](#technical-accuracy-rules)
### 4. [Information Organization Rules](#information-organization-rules)
### 5. [Code Example Rules](#code-example-rules)
### 6. [Cross-Reference Rules](#cross-reference-rules)
### 7. [Quality Assurance Rules](#quality-assurance-rules)

---

## Content Structure Rules

### Rule CS-01: Mandatory Table of Contents
```markdown
## Table of Contents
1. [Section 1](#section-1)
2. [Section 2](#section-2)
   - [Subsection 2.1](#subsection-21)
   - [Subsection 2.2](#subsection-22)
3. [Section 3](#section-3)
```
**MUST**: Every document longer than 500 words MUST have a clickable table of contents
**MUST**: Use consistent numbering (1, 2, 3) and proper anchor links
**MUST**: Include all H2 and H3 headings in TOC

### Rule CS-02: Information Hierarchy Structure
```markdown
# Document Title (H1 - Only One Per Document)
## Major Section (H2)
### Subsection (H3)
#### Detail Section (H4)
##### Implementation Detail (H5)
###### Technical Note (H6)
```
**MUST**: Follow hierarchical heading structure without skipping levels
**MUST**: Use H1 only for document title
**MUST**: Limit heading depth to H6 maximum

### Rule CS-03: Section Introduction Pattern
```markdown
## Section Title

### Overview
Brief 2-3 sentence introduction explaining what this section covers.

### Key Concepts
- **Concept 1**: Brief explanation
- **Concept 2**: Brief explanation
- **Concept 3**: Brief explanation

[Detailed content follows...]
```
**MUST**: Start major sections with overview
**SHOULD**: Include key concepts list for complex sections
**MUST**: Use bold formatting for key terms

### Rule CS-04: Mandatory Conclusion Synthesis
```markdown
## Key Takeaways

### Architecture Strengths
1. **Scalability**: Explanation of scalable design elements
2. **Security**: Security implementation highlights
3. **Maintainability**: Code organization benefits

### Implementation Insights
- Critical patterns for similar systems
- Common pitfalls to avoid
- Performance considerations

### Next Steps
- Recommended implementation order
- Prerequisites for development
- Additional resources needed
```
**MUST**: End major documents with synthesis section
**MUST**: Include actionable insights and recommendations
**SHOULD**: Provide clear next steps for readers

---

## Visual Design Rules

### Rule VD-01: Mandatory Mermaid Diagrams
**MUST**: Include Mermaid diagram for every major system concept
**MUST**: Use appropriate diagram types:

#### System Architecture → Graph Diagrams
```mermaid
graph TB
    subgraph "Frontend Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
    end
    
    subgraph "Backend Layer"
        API[API Gateway]
        SERVICES[Microservices]
    end
    
    subgraph "Data Layer"
        DB[(Database)]
        CACHE[(Cache)]
    end
    
    WEB --> API
    MOBILE --> API
    API --> SERVICES
    SERVICES --> DB
    SERVICES --> CACHE
```

#### Process Flow → Sequence Diagrams
```mermaid
sequenceDiagram
    participant User as User
    participant App as Application
    participant DB as Database
    
    User->>App: Request data
    App->>DB: Query database
    DB-->>App: Return results
    App-->>User: Display data
```

#### Decision Logic → Flowcharts
```mermaid
flowchart TD
    A[Start Process] --> B{Check Condition}
    B -->|Yes| C[Action A]
    B -->|No| D[Action B]
    C --> E[End]
    D --> E[End]
```

### Rule VD-02: Consistent Mermaid Styling
```mermaid
graph TB
    subgraph "External Systems"
        EXT[External API]
    end
    
    subgraph "Application Layer"
        APP[Application]
    end
    
    subgraph "Data Layer"
        DB[(Database)]
    end
    
    EXT --> APP
    APP --> DB
    
    style EXT fill:#ffcccc
    style APP fill:#ccffcc
    style DB fill:#ccccff
```
**MUST**: Use consistent color schemes:
- **External/Client**: Light red (#ffcccc)
- **Application/Logic**: Light green (#ccffcc)
- **Data/Storage**: Light blue (#ccccff)
- **Security/Auth**: Light orange (#ffebb3)

### Rule VD-03: Information Tables Structure
```markdown
| Component | Technology | Version | Purpose |
|-----------|------------|---------|---------|
| **Frontend** | React | 18.x | User interface |
| **Backend** | Node.js | 16.x | Server logic |
| **Database** | MongoDB | 6.0+ | Data storage |
```
**MUST**: Use tables for structured comparisons
**MUST**: Bold the first column for emphasis
**MUST**: Include headers that clearly describe column content
**SHOULD**: Align columns for readability

### Rule VD-04: Code Block Formatting
```typescript
// Always include language specification and context comments
interface DocumentRequest {
  projectId: string
  documentId: string
  version?: number
}

class DocumentService {
  async getDocument(request: DocumentRequest): Promise<Document> {
    // Validate input parameters
    this.validateRequest(request)
    
    // Fetch document from storage
    const document = await this.storage.get(
      request.projectId, 
      request.documentId
    )
    
    return document
  }
}
```
**MUST**: Specify programming language for syntax highlighting
**MUST**: Include context comments explaining the code purpose
**SHOULD**: Use realistic, complete examples
**MUST**: Ensure code is syntactically correct

---

## Technical Accuracy Rules

### Rule TA-01: Technology Stack Verification
```markdown
### Technology Stack
| Component | Technology | Version | Rationale |
|-----------|------------|---------|-----------|
| **Runtime** | Node.js | 18.x | Performance and ecosystem |
| **Framework** | Express.js | 4.18+ | Mature HTTP framework |
| **Database** | PostgreSQL | 15.x | ACID compliance needs |
```
**MUST**: Verify all technology versions are current and accurate
**MUST**: Include rationale for technology choices
**MUST**: Specify exact version ranges where relevant

### Rule TA-02: Code Example Validation
**MUST**: All code examples must be syntactically correct
**MUST**: Include necessary imports and dependencies
**MUST**: Provide complete, runnable examples where possible
**SHOULD**: Include error handling in examples

### Rule TA-03: Configuration Accuracy
```javascript
// Production-ready configuration example
const serverConfig = {
  port: process.env.PORT || 3000,
  database: {
    host: process.env.DB_HOST || 'localhost',
    port: parseInt(process.env.DB_PORT) || 5432,
    name: process.env.DB_NAME || 'production_db',
    ssl: process.env.NODE_ENV === 'production'
  },
  security: {
    jwtSecret: process.env.JWT_SECRET, // Required in production
    sessionSecret: process.env.SESSION_SECRET, // Required
    cors: {
      origin: process.env.ALLOWED_ORIGINS?.split(',') || ['localhost:3000']
    }
  }
}
```
**MUST**: Show production-ready configurations
**MUST**: Include environment variable usage
**MUST**: Demonstrate security best practices

---

## Information Organization Rules

### Rule IO-01: Systematic Coverage Pattern
For system analysis, MUST cover in this order:
1. **Overview & Architecture**
2. **Technology Stack**
3. **Core Components**
4. **Data Flow & Communication**
5. **Security & Authentication**
6. **Performance & Scalability**
7. **Deployment & Operations**
8. **Troubleshooting & Monitoring**

### Rule IO-02: Depth Progression Strategy
```markdown
## High-Level Overview
[Brief system description with diagram]

## Detailed Architecture
[In-depth technical analysis]

## Implementation Details
[Code examples and configurations]

## Integration Patterns
[How components work together]
```
**MUST**: Progress from high-level to implementation details
**MUST**: Provide multiple levels of understanding
**SHOULD**: Allow readers to stop at their required depth level

### Rule IO-03: Cross-Functional Perspectives
```markdown
### Developer Perspective
- How to implement and extend
- Code patterns and APIs
- Local development setup

### Operations Perspective  
- Deployment procedures
- Monitoring and logging
- Scaling considerations

### Security Perspective
- Threat model analysis
- Security controls
- Compliance requirements
```
**SHOULD**: Address multiple stakeholder perspectives
**MUST**: Clearly label perspective-specific sections
**SHOULD**: Include role-based action items

---

## Code Example Rules

### Rule CE-01: Complete Implementation Examples
```typescript
// ❌ AVOID: Incomplete fragments
class UserService {
  getUser() {
    // ...
  }
}

// ✅ PREFER: Complete, working examples
class UserService {
  constructor(private database: Database) {}
  
  async getUser(userId: string): Promise<User | null> {
    try {
      const query = 'SELECT * FROM users WHERE id = $1'
      const result = await this.database.query(query, [userId])
      
      if (result.rows.length === 0) {
        return null
      }
      
      return this.mapRowToUser(result.rows[0])
    } catch (error) {
      this.logger.error('Failed to fetch user', { userId, error })
      throw new UserServiceError('Unable to fetch user')
    }
  }
  
  private mapRowToUser(row: any): User {
    return {
      id: row.id,
      email: row.email,
      createdAt: new Date(row.created_at)
    }
  }
}
```
**MUST**: Provide complete, realistic implementations
**MUST**: Include error handling
**MUST**: Show proper TypeScript/language usage
**SHOULD**: Include logging and observability

### Rule CE-02: Configuration Examples
```yaml
# docker-compose.yml - Complete production setup
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://user:pass@db:5432/app_db
      REDIS_URL: redis://cache:6379
    depends_on:
      - db
      - cache
    restart: unless-stopped
    
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: app_db
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped
    
  cache:
    image: redis:7-alpine
    restart: unless-stopped
    
volumes:
  postgres_data:
```
**MUST**: Show complete configuration files
**MUST**: Include production considerations
**SHOULD**: Add explanatory comments

### Rule CE-03: API Usage Examples
```bash
# Authentication example
curl -X POST https://api.example.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "secure_password"
  }'

# Response
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 3600,
  "user": {
    "id": "123",
    "email": "user@example.com"
  }
}

# Using the token
curl -X GET https://api.example.com/projects \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```
**MUST**: Show complete request/response cycles
**MUST**: Include authentication examples
**SHOULD**: Show error cases

---

## Cross-Reference Rules

### Rule CR-01: Internal Linking Strategy
```markdown
For detailed authentication flow, see [Authentication & Authorization](#authentication--authorization).

The compilation process integrates with multiple services as described in [Service Interactions](SERVICE_INTERACTIONS_AND_DATA_FLOW.md#compilation-flow).

Related security considerations are covered in [Security Analysis](additional/SECURITY_ANALYSIS.md#compilation-security).
```
**MUST**: Link to related sections within document
**SHOULD**: Link to related documents in project
**MUST**: Use descriptive link text, not "click here"

### Rule CR-02: External Resource References
```markdown
## Additional Resources

### Official Documentation
- [Express.js Guide](https://expressjs.com/en/guide/)
- [MongoDB Manual](https://docs.mongodb.com/manual/)
- [Docker Documentation](https://docs.docker.com/)

### Community Resources
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)

### Tools and Libraries
- [PM2 Process Manager](https://pm2.keymetrics.io/)
- [Winston Logging](https://github.com/winstonjs/winston)
```
**SHOULD**: Include relevant external resources
**MUST**: Verify all external links are valid
**SHOULD**: Categorize external resources logically

---

## Quality Assurance Rules

### Rule QA-01: Technical Review Checklist
Before finalizing documentation, verify:
- [ ] All code examples compile/run successfully
- [ ] All Mermaid diagrams render correctly
- [ ] All internal links function properly
- [ ] Table formatting is consistent
- [ ] Technology versions are current
- [ ] Security examples follow best practices

### Rule QA-02: Content Completeness Check
- [ ] System overview with architecture diagram
- [ ] Technology stack with rationales
- [ ] Service interactions with sequence diagrams
- [ ] Data flow with process diagrams
- [ ] API documentation with examples
- [ ] Security analysis with threat models
- [ ] Deployment procedures with configurations
- [ ] Troubleshooting guides with solutions

### Rule QA-03: Readability Standards
- [ ] Clear, concise language appropriate for technical audience
- [ ] Logical information flow from general to specific
- [ ] Consistent terminology throughout document
- [ ] Proper grammar and spelling
- [ ] Visual elements support text content
- [ ] Document serves multiple stakeholder needs

### Rule QA-04: Maintenance Considerations
- [ ] Version information for all technologies
- [ ] Date of last update
- [ ] Contact information for questions
- [ ] Change log for major updates
- [ ] Clear indication of deprecated information

---

## Implementation Process for LLMs

### Step 1: Analysis Phase
1. Identify documentation type needed
2. Analyze source material (code, configs, architecture)
3. Determine stakeholder needs
4. Select appropriate template

### Step 2: Structure Phase
1. Create table of contents
2. Plan Mermaid diagram types needed
3. Identify code examples required
4. Design information flow

### Step 3: Content Generation Phase
1. Write overview and introduction
2. Generate Mermaid diagrams
3. Create detailed sections with examples
4. Add cross-references and links

### Step 4: Quality Assurance Phase
1. Validate all code examples
2. Test Mermaid diagram rendering
3. Check link functionality
4. Review for completeness and accuracy

### Step 5: Finalization Phase
1. Add conclusion and takeaways
2. Create external resource links
3. Format tables and code blocks
4. Final readability review

---

**Remember**: Great documentation combines **technical precision** with **visual clarity** and **practical utility**. Every rule serves the goal of helping readers understand and successfully implement the documented system.