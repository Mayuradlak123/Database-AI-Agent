# Project Guide

## What the project does

MongoChat is a Django web app that lets you ask questions about a MongoDB database in plain language. It can either retrieve database results for a question or show you how to write a MongoDB query.

The main pieces are:

- **Django** serves the website, connection form, and chat page.
- **MongoDB** holds the database you connect to and can also store audit/chat logs.
- **Groq** runs the large language model (LLM) that interprets questions and writes answers.
- **ChromaDB** stores database schema samples and chat interactions as searchable vector data. It can run locally or use Chroma Cloud.

## What happens when you use it

1. Enter a MongoDB connection URI on the connection page. The app pings the server to check that it can connect, then stores the URI in the Django session.
2. The chat page reads the connected database's collection names and a sample document from each collection. This gives the AI information about the database structure; it does not index every document.
3. ChromaDB searches for schema details and related past chat interactions. Those details are added to the prompt sent to Groq.
4. For a request asking for actual data, the AI can return a structured request for a MongoDB operation. The app supports `find`, `count`, `aggregate`, and `distinct`; `find` results are capped at 20 documents. Aggregations containing `$out` or `$merge` are rejected.
5. The app sends the database result back to the AI to produce a natural-language answer. Requests asking for query code instead are answered with code and do not run the query.
6. The conversation is kept in the Django session, written to the MongoDB log database, and added to ChromaDB chat history.

## Main folders and files

- `connect/` contains the MongoDB connection form and connect/disconnect views.
- `chat/` contains the chat view, request handling, and chat page templates.
- `mongo_chat_platform/settings.py` configures Django; `mongo_chat_platform/urls.py` routes requests.
- `mongo_chat_platform/services/mongo_service.py` connects to MongoDB, samples schema, and executes supported operations.
- `mongo_chat_platform/services/llm_service.py` calls Groq.
- `mongo_chat_platform/services/chroma_service.py` stores and retrieves schema and chat context.
- `mongo_chat_platform/services/logging_service.py` writes conversation audit entries to MongoDB.
- `templates/` contains shared page layout.
- `manage.py` is Django's command-line entry point. `run.sh` and `run.bat` run migrations and start the development server.

## Configure environment values

The app loads `.env` when started through `manage.py`. Put your private `.env` file in the project root (the same folder as `manage.py`):

```sh
# Linux/macOS
cp .env.example .env
```

```powershell
# Windows PowerShell
Copy-Item .env.example .env
```

Open `.env` and replace the sample values. `.env` is ignored by Git; do not commit it or share the keys. `.env.example` contains placeholders and is safe to commit.

### Groq settings

- **`GROQ_API_KEY` (required):** Sign in to the [Groq Console](https://console.groq.com/), open **API Keys**, create a key, and paste it here. Treat it like a password.
- **`GROQ_MODEL` (optional):** The model identifier sent to Groq. The source currently defaults to `mixtral-8x7b-32768`. If that model is unavailable to your account, choose an available model from [Groq's model list](https://console.groq.com/docs/models) and set its exact identifier here.

### MongoDB settings

- **`MONGO_LOGS_URI` (required):** URI for the app's own persistent conversation log database. The example `mongodb://localhost:27017/chat_logs` works when MongoDB is installed and running on your computer. For Atlas, create a database user, configure Network Access for your IP, then use **Connect → Drivers** on your cluster. Copy the URI, replace the username/password placeholders, and include a database name such as `chat_logs`. URL-encode special characters in the password if needed. The connection string needs a default database name because the app selects it from the URI.
- **Database-to-chat URI:** This is different from `MONGO_LOGS_URI`. Enter it on the website's connection page. In Atlas, copy the cluster's driver URI and set the database name for the data you want to explore.

### ChromaDB settings

- **`CHROMA_API_KEY`, `CHROMA_TENANT`, `CHROMA_DATABASE` (optional):** Leave all three blank to use local ChromaDB; its data is stored in `./chroma_db`. To use [Chroma Cloud](https://cloud.trychroma.com/), create a cloud database, then copy its API key, tenant, and database name from the cloud dashboard. Set all three values together; if an API key is present, the app attempts to use Chroma Cloud.

## Install and run

Use Python 3.10 or later. From the project root, install dependencies:

```sh
python -m pip install -r requirements.txt
```

Then start the app (the scripts apply Django migrations first):

- Linux/macOS: `./run.sh`
- Windows: `run.bat`

Open `http://127.0.0.1:8000`, connect to the database you want to query, and ask a question in the chat page.

## Notes for development

- The default Django database is SQLite and stores local app/session data; MongoDB is used separately for the data connection and optional conversation logging.
- The current `settings.py` has development defaults (including `DEBUG = True` and a hard-coded development secret key). Do not deploy the app publicly until production settings and secret handling are configured.
- If the first chat request takes longer than usual, ChromaDB may be initializing its default embedding model.
