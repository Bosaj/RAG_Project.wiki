# Getting Started

This page describes a reproducible local setup for RAG Project. The commands assume Ubuntu or another Unix-like environment, Python 3.12.2 or later, Docker with Compose support, and a shell at the repository root.

## Prerequisites

| Requirement | Purpose |
|---|---|
| Python 3.12.2 or later | Runs the FastAPI service and test suite. |
| Docker and Docker Compose | Runs the local MongoDB service. |
| MongoDB | Stores projects, uploaded-file metadata, and processed chunks. |
| A configured generation backend | Produces final RAG answers. |
| A configured embedding backend | Converts documents and queries into vectors. |
| Qdrant or another implemented vector provider | Stores and searches embeddings. |

The default repository configuration uses Qdrant and can use a local embedding provider, but the generation and embedding settings must still be reviewed before startup.

## Create the virtual environment

From the repository root:

```bash
cd src
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The dependency file includes FastAPI, Uvicorn, Pydantic Settings, Motor, `aiofiles`, LangChain components, PyMuPDF, Qdrant Client, and provider SDKs. Optional provider packages may still be required when their integrations are selected at runtime.

## Configure the application

The application loads `.env` from its current working directory. Because the entrypoint and template are inside `src`, create the environment file there:

```bash
cp .env.exemple .env
```

Edit `src/.env` and provide the required values. At minimum, verify the MongoDB URL and database name, generation and embedding backends, model identifiers, embedding size, vector database path, and any provider API keys. Never commit a real `.env` file or place credentials in a pull request.

See [[Configuration Reference]] for the complete variable table.

## Start MongoDB with Docker Compose

The repository includes a MongoDB 7 Compose service. From the repository root, create a local Docker environment file with non-empty development credentials:

```bash
cp docker/.env.example docker/.env
# Edit docker/.env and set MONGO_INITDB_ROOT_USERNAME and MONGO_INITDB_ROOT_PASSWORD.
docker compose --env-file docker/.env -f docker/docker.compose.yml up -d mongodb
```

The Compose file maps MongoDB’s container port `27017` to host port `27007` and stores data in the named `mongodata` volume. Configure `MONGODB_URL` in `src/.env` to match the credentials and host port used locally.

Stop the service while preserving the named volume with:

```bash
docker compose --env-file docker/.env -f docker/docker.compose.yml down
```

To remove the database volume as well, use `docker compose down --volumes`. Do this only when intentionally discarding local data.

## Start the API

Run the server from `src` so that the `.env` file is found:

```bash
cd src
source .venv/bin/activate
uvicorn main:app --reload --host 0.0.0.0 --port 5000
```

The service is available at `http://localhost:5000`. FastAPI’s interactive documentation is available at [`/docs`](http://localhost:5000/docs), and the lightweight liveness endpoint is:

```bash
curl --fail-with-body http://localhost:5000/api/v1/health
```

A successful liveness response is:

```json
{"status":"ok"}
```

This endpoint confirms that the FastAPI process is responding. It does not prove that MongoDB, Qdrant, or external model providers are healthy.

## Run the first RAG workflow

Use a project identifier such as `demo-project`. The upload endpoint returns a `file_id` that is used by the processing step.

### 1. Upload a document

```bash
curl --fail-with-body --request POST \
  'http://localhost:5000/api/v1/data/upload/demo-project' \
  --form 'file=@/absolute/path/to/document.pdf'
```

### 2. Process the document

Replace `<file_id>` with the identifier returned by the upload response:

```bash
curl --fail-with-body --request POST \
  'http://localhost:5000/api/v1/data/process/demo-project' \
  --header 'Content-Type: application/json' \
  --data '{
    "file_id": "<file_id>",
    "chunk_size": 100,
    "overlap_size": 20,
    "do_reset": 1
  }'
```

When `file_id` is omitted, all file assets in the project are processed. `do_reset: 1` deletes the project’s existing processed chunks before inserting the new set.

### 3. Push chunks into the vector index

```bash
curl --fail-with-body --request POST \
  'http://localhost:5000/api/v1/nlp/index/push/demo-project' \
  --header 'Content-Type: application/json' \
  --data '{"do_reset": 1}'
```

The indexing route reads chunks in pages and resets the vector collection only for the first page when requested, preserving later pages during large-project indexing.

### 4. Search the index

```bash
curl --fail-with-body --request POST \
  'http://localhost:5000/api/v1/nlp/index/search/demo-project' \
  --header 'Content-Type: application/json' \
  --data '{
    "text": "What is the main topic of the document?",
    "limit": 5
  }'
```

### 5. Generate an answer

```bash
curl --fail-with-body --request POST \
  'http://localhost:5000/api/v1/nlp/index/answer/demo-project' \
  --header 'Content-Type: application/json' \
  --data '{
    "text": "What is the main topic of the document?",
    "limit": 5
  }'
```

The answer response includes the generated answer, the full prompt assembled from the template and retrieved context, and the chat-history structure returned by the generation provider.

## Optional Ollama setup

If the environment selects Ollama, install Ollama using its [official installation guide](https://github.com/ollama/ollama/tree/main#ollama), download a compatible model, and start the local service:

```bash
ollama pull dolphin-phi
ollama serve
```

Configure the model and host values expected by the selected provider before starting RAG Project.

## Common setup mistakes

| Symptom | Likely cause | Resolution |
|---|---|---|
| Settings validation fails on startup | `.env` is missing or the server was launched outside `src`. | Create `src/.env` and run Uvicorn from `src`. |
| MongoDB connection errors | Compose is stopped, credentials do not match, or the URL still uses the wrong port. | Start the MongoDB service and align `MONGODB_URL` with `docker/.env`. |
| Provider import or authentication errors | A selected backend needs an SDK, API key, model, or local service that is not available. | Install/configure the selected backend and verify its environment variables. |
| Empty search or invalid limit | The request violates `SearchRequest` validation. | Supply non-empty text and a limit between 1 and 100. |
