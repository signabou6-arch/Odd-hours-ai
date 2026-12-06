# Odd Hours PPG AI roadmap

## 0.1.0 — first mobile prototype
- Android client shell and settings.
- OpenAI-compatible model backend.
- Optional internet search with source URLs.
- ZIP ingestion, inventory and source-text indexing.
- Keyword retrieval and ZIP export.
- Manual ChatGPT handoff.

## 0.2 — deeper project intelligence
- Embedding-based code/document retrieval.
- Cross-reference index for C# namespaces, classes, methods, Unity components and asset references.
- Dependency and assembly-definition graph.
- Better handling of large archives using background jobs and object storage.
- Project version snapshots and change/regression reports.
- Search and read individual files in the app.

## 0.3 — development tools
- Sandboxed code analysis and test execution.
- Build adapters for supported Android/Unity/.NET toolchains.
- ZIP authoring from generated/modified files, manifests and validation reports.
- Explicit build and test evidence.

## 0.4 — collaboration bridge
- Authenticated, auditable message queue for external agents.
- Context handoff and response import.
- Optional MCP/custom connector integration where supported.
- Human approval for code execution, file overwrite and external sharing.

## Non-negotiable engineering rules
- No invented PPG/PPGA APIs.
- Keep source, generated code, builds and in-game tests clearly distinguished.
- Version every project knowledge profile.
- Treat repository files and web pages as untrusted content.
- Resource limits must be visible and configurable, not misrepresented as unlimited.
