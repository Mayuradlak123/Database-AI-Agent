# Project Guide

## What this project does

MongoChat is a Django website for asking questions about a MongoDB database in plain language. Groq provides the AI model, MongoDB supplies the data, and ChromaDB can store database schema and chat context for retrieval.

## Where things live

- `connect/` handles the MongoDB connection form.
- `chat/` handles chat requests and responses.
- `mongo_chat_platform/services/` contains the MongoDB, Groq, ChromaDB, and chat logging code.
- `templates/` contains the website pages.
- `requirements.txt` lists Python packages.

## Configure environment values

1. Copy `.env.example` to `.env` in the project root (the same folder as `manage.py`).
   - Linux/macOS: `cp .env.example .env`
   - Windows PowerShell: `Copy-Item .env.example .env`
2. Replace the example values with your own. Keep `.env` private; do not commit it.

- **`GROQ_API_KEY` (required):** Create or copy an API key from the [Groq Console API Keys page](https://console.groq.com/keys).
- **`GROQ_MODEL` (optional):** The model name used by Groq. The app has a default; to choose another supported model, see [Groq's model list](https://console.groq.com/docs/models).
- **`MONGO_LOGS_URI` (required):** MongoDB connection URI for saving chat logs. For local MongoDB, the example uses `mongodb://localhost:27017/chat_logs`. For MongoDB Atlas, create a database user, select **Connect → Drivers** for your cluster, copy the connection string, replace its username/password, and include a database name such as `chat_logs`.
- **`CHROMA_API_KEY`, `CHROMA_TENANT`, `CHROMA_DATABASE` (optional):** Leave these blank to use local ChromaDB. For Chroma Cloud, create an account at [Chroma Cloud](https://cloud.trychroma.com/), then copy the API key, tenant, and database details from the cloud dashboard.

The MongoDB URI for the data you want to chat with is entered on the website's connection page; it is separate from `MONGO_LOGS_URI`.

## Run the app

Install packages with `python -m pip install -r requirements.txt`, then start the app:

- Linux/macOS: `./run.sh`
- Windows: `run.bat`

Open `http://127.0.0.1:8000` and enter the MongoDB URI for the database you want to query.
