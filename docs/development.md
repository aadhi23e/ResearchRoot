# ResearchRoot — Development Guide

## 1. Prerequisites

Install the following:

- Python 3.14+
- uv
- Node.js
- npm
- Git

You also need access to a configured LLM provider before testing agent generation.

## 2. Clone the Repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/ResearchRoot.git
cd ResearchRoot
```

## 3. Backend Setup

```bash
cd backend
uv sync
```

Create the backend environment file using the root `.env.example` as a reference.

```bash
cp ../.env.example .env
```

Start the backend:

```bash
uv run uvicorn researchroot.main:app --reload
```

The local API documentation will be available at:

```text
http://127.0.0.1:8000/docs
```

## 4. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite will display the local development URL.

## 5. Backend Quality Checks

Run from the backend directory:

```bash
uv run ruff format .
uv run ruff check .
uv run pytest
```

## 6. Frontend Quality Checks

Run from the frontend directory:

```bash
npm run lint
npm run type-check
npm run build
```

These scripts must be defined in `frontend/package.json`.

## 7. SDK Dependency

ResearchRoot consumes Agent Runtime & Harness SDK as an external Git dependency.

The dependency is configured in `backend/pyproject.toml` and currently targets `v0.9.0`.

Do not use a local editable SDK path for the normal application setup. The application should be testable as an independent consumer.

To update the SDK version:
1. Verify the target SDK release.
2. Update the Git tag in the dependency configuration.
3. Run `uv lock`.
4. Run `uv sync`.
5. Run SDK integration tests.

## 8. Environment Configuration

Use `.env.example` as the configuration reference.

Never commit `.env` or real API credentials.

## 9. Troubleshooting

### SDK installation fails
- Verify the Git repository URL.
- Verify the `v0.9.0` tag exists.
- Verify the Git repository is accessible.
- Check the SDK distribution name and Python version requirements.

### Backend cannot connect to the model provider
- Verify provider configuration.
- Verify credentials where required.
- Verify the provider is running and reachable.
- Inspect backend logs.

### Frontend cannot connect to the backend
- Verify the backend is running.
- Verify the API base URL.
- Verify CORS configuration.

## 10. Development Workflow

Use feature branches:

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/<feature-name>
```

After implementation and validation:

```bash
git add .
git diff --cached --check
git commit -m "feat: describe the feature"
git push -u origin feature/<feature-name>
```

Merge completed feature branches into `main` after review and validation.