# Agentic Chatbot Using LangGraph

An agentic AI chatbot built with **Streamlit**, **LangGraph**, **LangChain**, and **Groq**. It supports multi-turn conversations, persistent chat threads, PDF document question-answering, web search, calculations, stock information, real-time weather, and human approval before simulated stock purchases.

## Features

- **Streaming chat interface** using Streamlit
- **LangGraph agent orchestration** with a chat node and tool node
- **Conversation memory** persisted in SQLite
- **Multiple chat threads** with thread selection in the sidebar
- **PDF retrieval-augmented generation (RAG)** using FAISS
- **Human-in-the-loop approval** for stock purchases
- **Tool status indicators** while tools are running
- **LangSmith tracing support** for observability
- **Docker support** and a GitHub Actions workflow for Docker Hub and AWS EC2 deployment

## Available Tools

| Tool | Purpose |
|---|---|
| `rag_tool` | Searches uploaded PDF content with semantic similarity |
| `search_tool` | Searches the web for current or recent information |
| `calculator` | Evaluates supported Python math expressions |
| `get_stock_price` | Retrieves a stock quote through Alpha Vantage |
| `get_current_weather` | Retrieves current weather through OpenWeather |
| `purchase_stock` | Simulates a purchase and pauses for human approval |

## Architecture

```mermaid
flowchart LR
    U[User] --> S[Streamlit UI]
    S --> G[LangGraph Agent]

    G -->|Answer directly| L[Groq Chat Model]
    G -->|Needs tool| T[ToolNode]

    T --> R[RAG Tool]
    T --> W[Web Search]
    T --> C[Calculator]
    T --> SP[Stock Price]
    T --> CW[Weather]
    T --> P[Stock Purchase / HITL]

    R --> F[FAISS Vector Store]
    F --> R

    L --> G
    T --> G
    G --> S

    G --> DB[(SQLite Checkpoints)]
    S --> DB
```

### LangGraph Flow

```mermaid
flowchart TD
    START([START]) --> C[chat_node]
    C --> D{Tool call requested?}
    D -->|No| END([END])
    D -->|Yes| T[ToolNode]
    T --> C
    C --> H{Purchase tool interrupted?}
    H -->|Yes| I[Wait for human approval]
    I -->|Approve| P[Resume purchase]
    I -->|Reject| X[Cancel purchase]
    P --> C
    X --> C
```

### PDF Upload Flow

```mermaid
flowchart TD
    A[Upload PDF in chat input] --> B[Save to temporary file]
    B --> C[PyPDFLoader reads PDF]
    C --> D[Split into chunks]
    D --> E[Generate Hugging Face embeddings]
    E --> F[Create or replace FAISS index]
    F --> G[Delete temporary PDF]
    G --> H[Ask a question]
    H --> I[rag_tool retrieves top 4 chunks]
    I --> J[Groq generates answer]
```

### Conversation Flow

```mermaid
sequenceDiagram
    participant User
    participant Streamlit
    participant LangGraph
    participant SQLite
    participant Tool

    User->>Streamlit: Send message
    Streamlit->>LangGraph: Stream HumanMessage with thread_id
    LangGraph->>SQLite: Load checkpoint state
    LangGraph->>LangGraph: Decide direct answer or tool call
    alt Tool required
        LangGraph->>Tool: Execute selected tool
        Tool-->>LangGraph: Return tool result
    end
    LangGraph->>SQLite: Persist updated state
    LangGraph-->>Streamlit: Stream assistant response
    Streamlit-->>User: Display result
```

## Project Structure

```text
.
|-- app.py                         # Streamlit interface and HITL controls
|-- backend.py                     # LangGraph agent, tools, RAG, and SQLite memory
|-- requirements.txt               # Python dependencies
|-- Dockerfile                     # Container configuration
|-- chatbot.db                     # SQLite conversation checkpoints
|-- .env                           # Local environment variables (not commit)
|-- .github/workflows/cicd.yaml    # GitHub Actions build and deployment pipeline
|-- .gitignore
`-- .dockerignore
```

## Requirements

- Python 3.11 or later
- A Groq API key
- A Tavily API key
- An OpenWeather API key
- Internet access for model calls, web search, weather, and stock quotes
- Optional: LangSmith credentials for tracing

## Environment Variables

Create a `.env` file in the project root:

```dotenv
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
OPENWEATHER_API_KEY=your_openweather_api_key

# Optional LangSmith tracing
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=agentic-chatbot
```

The `.env` file is ignored by Git. Never commit real API keys or credentials.

## Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/Joyeshkaushik/Agentic-Chatbot-Using-LangGraph.git
cd Agentic-Chatbot-Using-LangGraph
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create `.env` and add the required keys described above.

### 5. Start Streamlit

```bash
streamlit run app.py
```

Open `http://localhost:8501` in a browser.

## Docker

### Build the image

```bash
docker build -t agentic-chatbot .
```

### Run the container

Pass the required keys as container environment variables:

```bash
docker run -d \
  --name agentic-chatbot \
  -p 8501:8501 \
  -e GROQ_API_KEY=your_groq_api_key \
  -e TAVILY_API_KEY=your_tavily_api_key \
  -e OPENWEATHER_API_KEY=your_openweather_api_key \
  agentic-chatbot
```

Open `http://localhost:8501`.

## Usage

1. Start a new chat from the sidebar.
2. Enter a normal question, calculation, weather request, stock request, or web-search request.
3. Optionally attach a PDF and ask a document-related question.
4. Use the sidebar to switch between saved conversation threads.
5. When a purchase tool is invoked, approve or reject it using the displayed controls.

Example prompts:

```text
What is 25 * 18 + 40?
What is the weather in London?
Get the latest stock price for AAPL.
Summarize the PDF I uploaded.
What are the latest developments in artificial intelligence?
Buy 5 shares of TSLA.
```

## Persistent State

- **Conversation checkpoints:** stored in `chatbot.db` using `SqliteSaver`
- **FAISS document index:** stored in a generated `faiss_db/` directory
- **Streamlit UI state:** stored in the Streamlit session for the active browser session

SQLite and FAISS data may grow over time. Persist or back up these directories when deploying to a container or ephemeral host.

## CI/CD

The GitHub Actions workflow in `.github/workflows/cicd.yaml` performs:

1. Repository checkout
2. Placeholder integration steps
3. Docker image build and push to Docker Hub
4. Deployment to an AWS EC2 self-hosted runner
5. Container health and Streamlit endpoint verification

Configure the workflow secrets in GitHub repository settings, including Docker Hub credentials and the application API keys. The application currently initializes ChatGroq, so Docker deployments must provide `GROQ_API_KEY` in addition to the other runtime keys.

## Notes

- The stock purchase is simulated; it does not place a real financial order.
- PDF upload replaces the existing FAISS index currently stored at `faiss_db/`.
- The embedding model `sentence-transformers/all-MiniLM-L6-v2` may be downloaded on first use.
- Human approval controls are tied to the active LangGraph thread and can be recovered after reruns or page refreshes.
- API usage may incur provider charges.

## Security

- Keep API keys outside source control.
- Use GitHub Actions secrets for CI/CD.
- Rotate any key that has already been exposed.
- Restrict network access and API quotas for public deployments.
- Review third-party API usage before exposing the application to untrusted users.
