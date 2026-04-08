# Task Guide Agent

A simple FastAPI-based task and note assistant using Google ADK and Google Cloud Datastore. The app exposes a chat endpoint to process user requests through an agent workflow.

## Prerequisites

- Python 3.11+ installed
- Git installed (optional, for cloning)
- Google Cloud project with Datastore enabled
- Google Cloud SDK installed and authenticated, or appropriate service account credentials available

## Setup

1. Open a terminal in the project folder:
   ```bash
   cd "d:\<path>\<path>\task_guide_agent"
   ```

2. Create a Python virtual environment:
   ```bash
   python -m venv .venv
   ```

3. Activate the virtual environment:

   On Windows PowerShell:
   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   On Windows Command Prompt:
   ```cmd
   .\.venv\Scripts\activate.bat
   ```

4. Install dependencies:
   ```bash
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

## Environment Configuration

1. Create a `.env` file in the project root.
2. Add the following environment variables:
   ```env
   MODEL=gemini-1.5-flash
   PORT=8080
   ```
3. If you use Google Cloud credentials via a service account key file, set:
   ```env
   GOOGLE_APPLICATION_CREDENTIALS=C:\path\to\service-account.json
   ```

## Google Cloud Setup

1. Ensure Datastore is enabled in your Google Cloud project.
2. If you do not provide credentials explicitly, the app will use the default application credentials from your environment.
3. The app uses `google.cloud.datastore.Client()` to connect and store `Task` and `Note` entities.

## Run the App

Start the FastAPI server:

```bash
python agent.py
```

By default, the app listens on `http://0.0.0.0:8080`.

## API Usage

Send a POST request to:

```http
POST /api/v1/workspace/chat
Content-Type: application/json
```

Request body:

```json
{
  "prompt": "Add a new task: Finish the report"
}
```

Response:

```json
{
  "status": "success",
  "reply": "..."
}
```

## Project Structure

- `agent.py` - main application and agent workflow
- `requirements.txt` - Python dependencies
- `README.md` - project setup and usage guide

## Notes

- The app uses Google ADK and `mcp.server.fastmcp.FastMCP` to define tools and agents.
- If you need local testing without Google Cloud, configure a proper Datastore emulator or set up Google Cloud credentials.
- Adjust `MODEL` in `.env` if a different Gemini or Google model should be used.
