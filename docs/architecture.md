# ResearchRoot — Architecture

## 1. Overview

ResearchRoot is a web application built around Agent Runtime & Harness SDK.

It separates the user-facing application, backend application services, agent execution, and external infrastructure.

## 2. High-Level Architecture

```text
                  USER
                   |
                   v
          Vue 3 + TypeScript
                   |
                HTTP API
                   |
                   v
             FastAPI Backend
                   |
          Application Services
                   |
        +----------+-----------+
        |                      |
        v                      v
  Persistence Layer       Agent Factory
        |                      |
        v                      v
  SQLAlchemy / SQLite     Agent Runtime SDK
                               |
              +----------------+----------------+
              |                |                |
              v                v                v
         Model Layer       Tool Engine       Context Engine
              |                |
              v                v
         LLM Providers     Research Tools
                               |
                               v
                         External Sources
```

## 3. Application Layers

### Frontend
Responsible for:
- Research interaction.
- Conversation display.
- Research progress.
- Source presentation.
- Report presentation.
- Application settings.

The frontend communicates with the backend through HTTP APIs and later Server-Sent Events.

### API Layer
Responsible for:
- HTTP request validation.
- Response serialization.
- Authentication dependencies when introduced.
- Calling application services.
- Mapping application errors to HTTP responses.

API routes must not contain agent orchestration logic.

### Application Services
Responsible for:
- Research use cases.
- Chat execution.
- Conversation management.
- Research pipeline coordination.
- Application-level validation.

### Agent Factory
Responsible for:
- Creating and configuring model registries.
- Configuring context building.
- Creating tool registries and executors.
- Constructing AgentExecutor instances.
- Providing configured agents to application services.

SDK initialization should have a controlled application lifecycle.

### Agent Runtime SDK
Provides reusable runtime capabilities:
- Context management.
- Model abstraction.
- Tool execution.
- Agent execution.
- Memory.
- Observability.
- Security.
- MCP.
- Workflows.
- Multi-agent delegation.

ResearchRoot consumes these capabilities rather than reimplementing them.

### Persistence
Initially uses SQLite with SQLAlchemy and Alembic.

Initial records:
- Conversations.
- Messages.

Additional records will be introduced when research jobs, sources, documents, and reports are implemented.

### External Integrations
Potential integrations include:
- LLM providers.
- Web search services.
- MCP servers.
- Document extraction.
- Embedding providers.
- Vector storage.

Integrations must be isolated behind application-specific interfaces where useful.

## 4. Research Agent Architecture

The planned research pipeline contains four specialized roles:

1. Researcher — gathers information and evidence.
2. Analyst — interprets and compares findings.
3. Reviewer — evaluates evidence quality and identifies gaps.
4. Report Writer — produces the final report.

The initial implementation uses sequential delegation through the SDK's AgentCoordinator.

The application is responsible for defining task boundaries, passing outputs between agents, and validating the final result.

## 5. Data Flow

Initial chat flow:

```text
User
 |
 v
Frontend Chat
 |
 v
POST /api/v1/chat
 |
 v
Chat API Route
 |
 v
Chat Service
 |
 v
Configured AgentExecutor
 |
 v
Model Provider
 |
 v
AgentRunResult
 |
 v
API Response
 |
 v
Frontend Message
```

Future research flow:

```text
Research Request
 |
 v
Research Planning
 |
 v
Researcher
 |
 v
Source Collection
 |
 v
Analyst
 |
 v
Reviewer
 |
 v
Report Writer
 |
 v
Research Report + Sources
```

## 6. Design Constraints

- SDK APIs must be consumed through their public interfaces.
- Multi-agent delegation is initially sequential.
- The application owns research-specific logic.
- External search and document extraction are application integrations.
- Source attribution must be based on actual collected source metadata.
- The initial database is SQLite.
- Distributed processing is not part of the initial architecture.

## 7. Future Architecture Evolution

The architecture may evolve to include:
- PostgreSQL for production persistence.
- Redis and Celery for background research execution.
- ChromaDB for document retrieval.
- SSE for live research updates.
- Authentication and authorization.
- Additional research providers and MCP integrations.

These additions should be driven by concrete requirements.