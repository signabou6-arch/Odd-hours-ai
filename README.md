# Odd Hours PPG AI — Android prototype 0.1.0

A mobile Android shell for the Odd Hours Studio PPG specialist assistant, plus a Python backend. The APK is only the client: the AI model, web search and project database run on a backend you control.

## What is included

- Native Android WebView wrapper with a mobile-first interface.
- Chat endpoint using an OpenAI-compatible API.
- Optional Tavily web search when the user enables web research.
- ZIP project ingestion with path-traversal checks, file inventory and text/source indexing.
- Query-based retrieval of relevant project files into chat context.
- ZIP export endpoint, with Android file-picker support for saving the returned archive.
- GitHub Actions workflow to build a debug APK remotely.
- ChatGPT handoff button that copies recent context for manual exchange.

## Important status

This is an **initial prototype**, not a finished autonomous coding agent. It does not yet compile or run user code, perform Unity builds, understand binary assets visually, or automatically connect this ChatGPT conversation to the app. Project understanding currently uses file inventory and keyword-based retrieval, not embeddings or a complete dependency graph. Those are future engineering tasks.

No API keys are embedded in the APK. The backend needs an AI provider key. Web research additionally needs a Tavily key. Resource caps are configurable because storage and memory are finite; they are not literally unlimited.

## Build the APK from your phone using GitHub

1. Create a GitHub account or sign in using the GitHub mobile app or browser.
2. Create a **private** repository, for example `odd-hours-ppg-ai`.
3. Upload the contents of this folder to the repository root. GitHub's web interface can upload files, but a multi-file project is easier with GitHub's web editor or a cloud development environment.
4. Open the repository's **Actions** tab.
5. Select **Build Android APK** and press **Run workflow**. It also runs automatically after a push to `main`.
6. When the run finishes, open it and download the artifact named `odd-hours-ppg-ai-debug-apk`.
7. Extract the artifact ZIP on your Android phone and install `app-debug.apk`. Android may ask you to allow installs from the browser or file manager you used.

The APK produced by this workflow is a debug build for testing, not a Play Store release.

## Run the backend

Use a trusted Python host or your own server. Do not expose the backend without HTTPS and a strong private token.

```bash
cd backend
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
# .venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
```

Set these environment variables in the host's secret settings (do not commit `.env`):

- `PPGAI_API_TOKEN`: a long random per-device token.
- `OPENAI_API_KEY`: key for an OpenAI-compatible chat-completions provider.
- `OPENAI_BASE_URL`: provider API base URL, default `https://api.openai.com/v1`.
- `OPENAI_MODEL`: provider model identifier.
- `TAVILY_API_KEY`: optional web search key.
- `MAX_UPLOAD_MB`, `MAX_EXTRACTED_MB`, `MAX_ARCHIVE_FILES`: resource limits.

Start with:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Set `DATABASE_PATH` to persistent disk on your host. Ephemeral hosting storage can erase uploaded projects after a restart. Add the public HTTPS backend URL and the device token in the app's Settings screen.

## Security notes

- Keep provider keys on the backend only.
- Use HTTPS; the Android wrapper blocks cleartext traffic.
- Use a private repository because project code may be proprietary.
- The prototype stores the app's device token in WebView local storage. Treat it as sensitive and use a dedicated, revocable token. A production version should move secrets into Android Keystore-backed storage. ZIP export currently buffers the downloaded archive in app memory while opening the Android save-file picker, so very large exports may be constrained by device memory.
- ZIP extraction never writes archive paths directly to the server filesystem. Upload, expansion and entry-count caps defend against resource exhaustion.
- Do not upload private third-party source code unless you have permission.

## ChatGPT collaboration

The current button creates a structured handoff of recent conversation messages that you can paste into ChatGPT. This is a manual bridge, not a live connection. An automated two-way bridge would require a separately deployed integration endpoint and an authorised connector; this chat cannot independently poll the app or run in the background.
