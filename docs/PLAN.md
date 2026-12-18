# ResearchRoot — Project Plan

## 1. Project Overview

ResearchRoot is an agentic research and knowledge assistant built using the Agent Runtime & Harness SDK.

The application accepts research requests, gathers information through tools, analyzes evidence using specialized agents, and produces structured reports.

The primary goal is to demonstrate how an independently developed agent runtime SDK can power a practical AI application.

## 2. Project Goals

1. Build a usable research assistant.
2. Integrate the SDK as an external dependency.
3. Support multiple model providers.
4. Implement structured research workflows.
5. Coordinate specialized agents.
6. Maintain traceable sources and evidence.
7. Support personal document retrieval.
8. Provide execution observability.
9. Apply appropriate tool permissions and security controls.

## 3. Non-Goals

The initial project will not attempt to:

- Build a new agent framework.
- Reimplement the SDK internally.
- Support distributed agent execution.
- Build a general-purpose workflow designer.
- Implement autonomous unrestricted browsing.
- Support every possible model provider.
- Introduce infrastructure before there is a concrete requirement.

## 4. Application Components

### Research Interface
Chat-based research interaction, sessions, progress, and report viewing.

### Research Engine
Research planning, search, source collection, and evidence extraction.

### Agent Orchestration
Specialized agents for research, analysis, review, and report writing.

### Knowledge Base
Document upload, processing, indexing, and retrieval.

### Source Management
Source metadata, references, and traceability.

### Persistence
Conversations, messages, research jobs, reports, and source records.

### Observability
Execution events, tool calls, agent steps, errors, and durations.

### Security
Tool permissions, approvals, and controlled execution.

## 5. Development Roadmap

### M1 — Foundation
- Establish repository and project documentation.
- Create backend and frontend foundations.
- Integrate Agent Runtime & Harness SDK v0.9.0.
- Configure model provider initialization.
- Implement the initial chat API.
- Implement the initial chat interface.
- Establish database and migration infrastructure.
- Add tests and CI.
- Verify the end-to-end agent request flow.

Acceptance: A user can submit a message through the frontend and receive an LLM response generated through the SDK.

### M2 — Research Engine
- Research request contracts.
- Research tools and tool registration.
- Search provider integration.
- Source metadata contracts.
- Research execution service.
- Source collection and normalization.
- Research-specific tests.

Acceptance: The application can execute a research request using registered tools and return collected source information.

### M3 — Agent Orchestration
- Researcher agent.
- Analyst agent.
- Reviewer agent.
- Report writer agent.
- Agent task coordination.
- Workflow-based research pipeline.
- Failure handling and execution inspection.

Acceptance: A research request can pass through a structured, multi-agent research pipeline and produce a reviewed result.

### M4 — Knowledge Base
- Document upload.
- Document extraction.
- Chunking and metadata.
- Embedding generation.
- Vector storage.
- Retrieval tools.
- Context integration.
- Document references.

Acceptance: Users can query their uploaded documents and receive answers grounded in retrieved content.

### M5 — Research Workspace
- Chat and conversation history.
- Research progress.
- Source panel.
- Report viewer.
- Research history.
- Server-Sent Events for live progress.
- Responsive interface.

Acceptance: Users can manage and inspect complete research sessions through the application.

### M6 — Reliability and Security
- Authentication and authorization.
- Tool permission policies.
- Human approval flows.
- Execution cancellation and timeouts.
- Persistent research jobs.
- Error recovery.
- Integration tests.
- Observability improvements.

Acceptance: Research execution has appropriate access controls, failure handling, and operational visibility.

### M7 — Release and Deployment
- Production configuration.
- Deployment.
- Database migration strategy.
- Documentation completion.
- Security review.
- CI validation.
- Demo and portfolio presentation.

Acceptance: ResearchRoot can be installed, configured, deployed, and demonstrated independently.

## 6. Development Philosophy

Build the smallest complete implementation that satisfies each milestone.

Prefer clear component boundaries, practical testing, and explicit contracts over unnecessary abstractions.

The SDK remains independently maintained. Application-specific features belong in ResearchRoot.