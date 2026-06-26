# n8n Google Drive to Pinecone RAG Sync Engine

This repository provides an automated workflow to sync documents from Google Drive into a Pinecone Vector Database using n8n. It is built as a production-ready, Dockerized deployment of n8n.

## Features

- **Automated Sync**: Seamlessly synchronize files from Google Drive.
- **RAG Ready**: Ingests and processes data directly into Pinecone for Retrieval-Augmented Generation.
- **Production Grade**: Pre-configured with PostgreSQL database for robustness.
- **Auto SSL**: Uses Caddy as a reverse proxy for automatic HTTPS provision.

## Architecture & Workflow Explanation

### Simplified Architecture Diagram
![Simplified Architecture Diagram](assets/simplified_diagram.svg)

### Actual n8n Workflow Diagram
![Actual n8n Workflow Diagram](assets/actual_diagram.png)

### How it Works
This workflow serves as the automated data ingestion pipeline for your Retrieval-Augmented Generation (RAG) system:
1. **Trigger/Source**: The workflow connects to Google Drive and fetches documents from specific folders or watches for new uploads.
2. **Document Loading**: It downloads the documents and extracts the raw text content. *(Note: Currently, this workflow exclusively supports 4 file types: `.xlsx`, `.pdf`, Google Docs, and Google Sheets)*.
3. **Chunking**: The extracted text is split into smaller, meaningful chunks to preserve context while adhering to the token limits of embedding models.
4. **Embedding Generation**: The text chunks are passed through an embedding model to convert them into high-dimensional mathematical vectors.
5. **Vector Database Sync**: The vectors and their associated metadata (like file name, source URL) are upserted into the Pinecone Vector Database.

The synchronized data is now ready to be queried by your LLM applications to generate grounded and context-aware responses.

### Included Workflows

Two workflows are provided in the `workflows/` directory:
- `detailed_annotations.json`: Contains step-by-step explanatory annotations for learning and understanding the workflow.
- `minimal_annotations.json`: A clean version of the workflow without excessive visual notes, ideal for production.

## Prerequisites

- Server or VPS with Docker and Docker Compose installed.
- A domain name pointing to your server's IP address (for Caddy auto-SSL).
- Credentials for Google Drive API and Pinecone API.

## Installation & Deployment

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd n8n-gdrive-rag-sync
   ```

2. **Configure Environment Variables:**
   Copy the example environment file and customize it.
   ```bash
   cp .env.example .env
   ```
   Open `.env` and fill in your details:
   - `DOMAIN_NAME` (e.g., `yourdomain.com`)
   - `SUBDOMAIN` (e.g., `n8n`)
   - Secure passwords for `POSTGRES_PASSWORD` and `POSTGRES_NON_ROOT_PASSWORD`.
   - Update `GENERIC_TIMEZONE` to your timezone.

3. **Set permissions for initialization script:**
   ```bash
   chmod +x init-data.sh
   ```

4. **Start the environment:**
   ```bash
   docker-compose up -d
   ```

   *Note: If you do not want to use Caddy and prefer to access n8n locally without HTTPS, you can comment out the Caddy service and its dependencies in `docker-compose.yml`, and expose the `5678:5678` port on the n8n service directly.*

## Importing the Workflow

1. Once the setup is complete, navigate to your n8n instance: `https://<subdomain>.<domain>`
2. Follow the prompt to set up your owner account.
3. In the n8n dashboard, click **Workflows** -> **Add Workflow**.
4. Click the options menu (top right) and select **Import from File**.
5. Choose either the `detailed_annotations.json` or `minimal_annotations.json` from the `workflows/` folder.
6. Configure your Credentials (Google Drive, Pinecone, and Google Gemini API) within the workflow nodes.
7. Save and activate the workflow.

## Configuring Pinecone & Gemini

To make the workflow function correctly, you must configure the vector database and the embedding model properly.

### 1. Gemini Embedding Model
The workflow uses Google's Gemini as the embedding model to convert text into vectors.
- Go to [Google AI Studio](https://aistudio.google.com/) and create an API key.
- Add a new credential in n8n for **Google Gemini API** using this key.
- The model used is typically `models/text-embedding-004` (or `models/embedding-001`), which produces vectors with **768 dimensions**.

### 2. Pinecone Vector Database
You must create a Pinecone index that matches the dimension size of the Gemini embedding model.
- Log in to your Pinecone account and create a new **Index**.
- **Dimensions**: Set this strictly to `768` (required by Gemini embeddings).
- **Metric**: Set to `cosine`.
- Create a Pinecone API Key and add it as a credential in your n8n workflow. Select the newly created index in the Pinecone node.
