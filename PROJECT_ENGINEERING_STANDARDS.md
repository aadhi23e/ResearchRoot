# ResearchRoot — Project Engineering Standards

These standards define the architecture, coding conventions, testing expectations, and development practices for ResearchRoot.

## 1. Architecture Principles

### SDK independence
- Agent Runtime & Harness SDK is an external dependency.
- Import only documented public SDK APIs.
- Do not copy SDK source code into ResearchRoot.
- Do not modify SDK internals to implement application features.
- Report SDK limitations explicitly.

### Separation of responsibilities
- API routes handle HTTP concerns.
- Services implement application use cases.
- Agent factories configure SDK components.
- Infrastructure handles databases and external integrations.
- Schemas define API contracts.
- Frontend components handle presentation and interaction.

### Avoid unnecessary complexity
- Introduce abstractions when they solve an actual problem.
- Prefer simple sequential execution where appropriate.
- Add infrastructure only when application requirements justify it.
- Avoid premature distributed architecture.

## 2. Backend Standards

- Python 3.14+.
- Use type annotations for public functions and important internal contracts.
- Use Pydantic for configuration and API validation.
- Use SQLAlchemy for database access.
- Use Alembic for schema migrations.
- Keep API routes thin.
- Keep business logic in services.
- Use dependency injection for shared application resources.
- Do not hardcode credentials or environment-specific values.
- Use asynchronous interfaces where appropriate.
- Avoid blocking operations inside asynchronous request handlers.

### Naming
- Modules and functions: `snake_case`.
- Classes: `PascalCase`.
- Constants: `UPPER_SNAKE_CASE`.
- Private implementation details: leading underscore.

### Error handling
- Use explicit application exceptions.
- Return consistent API error responses.
- Do not expose internal stack traces or secrets to clients.
- Preserve useful diagnostic information in server logs.

## 3. Frontend Standards

- Vue 3 Composition API.
- TypeScript strict mode.
- Reusable components with clear responsibilities.
- Pinia for shared application state.
- Keep API access in service modules.
- Define types for API requests and responses.
- Handle loading, empty, success, and error states.
- Support responsive layouts.
- Avoid unnecessary global state.

## 4. SDK Integration Standards

- Initialize SDK components through a dedicated application factory or lifespan-managed service.
- Avoid constructing AgentExecutor independently in every endpoint.
- Keep model configuration outside business logic.
- Register application tools through the SDK's public Tool Registry.
- Use the common Tool Executor path.
- Use SDK security and observability capabilities where applicable.
- Treat SDK execution results and events according to their actual contracts.
- Do not invent SDK capabilities that are not implemented.

## 5. Testing Standards

### Backend
- Unit tests for services and application logic.
- API tests for routes and request validation.
- Integration tests for SDK interactions.
- Tests for invalid configuration and provider failures.
- Tests for tool execution and failure paths.
- Database tests using isolated test databases.

### Frontend
- Component tests for important UI behavior.
- Type checking.
- Linting.
- Production build validation.

### General
- Test normal, invalid, and failure cases.
- Avoid tests that only reproduce implementation details.
- Use mocks for external services where appropriate.
- Maintain deterministic tests where possible.
- Add regression tests for discovered defects.

## 6. Code Quality

Backend commands:

```bash
uv run ruff format .
uv run ruff check .
uv run pytest
```

Frontend commands:

```bash
npm run lint
npm run type-check
npm run build
```

Use the project's configured scripts when available.

## 7. Configuration and Secrets

- Store local secrets in `.env`.
- Commit `.env.example`, never real credentials.
- Validate configuration at application startup.
- Separate development and production configuration.
- Never log API keys, access tokens, or sensitive document contents unnecessarily.

## 8. Database Standards

- Use SQLAlchemy models.
- Manage schema changes through Alembic migrations.
- Avoid destructive migrations without an explicit data migration plan.
- Use transactions for multi-step persistence operations.
- Keep database access out of API route handlers.

## 9. Git Standards

Use the following workflow:

```text
main
  └── feature/<feature-name>
        └── merge into main
```

Commit message conventions:

- `feat:` new functionality.
- `fix:` bug fixes.
- `test:` test changes.
- `docs:` documentation changes.
- `refactor:` internal restructuring.
- `chore:` maintenance and configuration.

Keep commits focused and meaningful.

## 10. Documentation Standards

Update relevant documentation when:
- An architectural decision changes.
- A new major component is introduced.
- An API contract changes.
- A milestone is completed.
- Setup or configuration changes.

Documentation should describe implemented behavior, not planned behavior as if it already exists.

## 11. Definition of Done

A feature is complete when:
- Implementation is finished.
- Relevant tests pass.
- Formatting and linting pass.
- Error paths are considered.
- Documentation is updated where necessary.
- No unintended files or secrets are committed.
- The change is committed using an appropriate message.