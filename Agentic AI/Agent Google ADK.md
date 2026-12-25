# Marketplace AI – Complete Technical Playbook

## 1. Project Overview

### What are we building?

We are building an AI-powered assistant for our local-store marketplace application.

The marketplace application is built using Spring Boot. The AI layer is built using Python and Google ADK.

The AI assistant should be able to:

1. Answer general marketplace-related questions.
2. Retrieve information from internal documentation using RAG.
3. Retrieve live products from our Spring Boot backend.
4. Update products through our Spring Boot backend.
5. Remember user-specific information in the future.
6. Support additional tools and agents as the application grows.

### Technologies used

| Technology | Purpose |
|---|---|
| Python | Programming language for the AI application |
| uv | Python package and project manager |
| Google ADK | Framework for building AI agents |
| LiteLLM | Connects ADK to different LLM providers |
| NVIDIA NIM | Hosted inference provider for Nemotron |
| Qdrant | Vector database |
| Sentence Transformers | Converts text into embeddings |
| FastAPI | Python web API framework |
| Uvicorn | ASGI server |
| MCP | Standard protocol for exposing tools to AI applications |
| httpx | HTTP client for calling Spring Boot APIs |
| python-dotenv | Loads environment variables from `.env` |

### High-level architecture

```text
                    USER
                      |
                      v
             Marketplace Mobile App
                      |
                      v
              Spring Boot Backend
                      |
                      v
                AI API Layer
                      |
                      v
                GOOGLE ADK
                      |
                      v
                 ROOT AGENT
                      |
              +-------+-------+
              |               |
              v               v
          LITELLM           ADK TOOLS
              |               |
              v          +----+-----+
          NVIDIA NIM      |          |
              |           v          v
              v        RAG Tool   MCP Toolset
          NEMOTRON         |          |
                           v          v
                        QDRANT    MCP SERVER
                                      |
                                      v
                              SPRING BOOT API
                                      |
                                      v
                               MARKETPLACE DB
```

The important distinction:

- Qdrant provides knowledge retrieval.
- MCP provides access to external operations and services.
- LiteLLM provides model-provider integration.
- ADK coordinates the agent, model, and tools.

---

# PART 1 – PYTHON PROJECT MANAGEMENT

## 2. What is Python?

Python is a programming language.

We use Python for our AI application because its ecosystem has libraries for:

- LLM integration.
- AI agents.
- Embeddings.
- Vector databases.
- RAG.
- MCP.
- Machine learning.

Our marketplace backend remains in Java/Spring Boot. Python runs the AI application separately.

The two applications communicate through APIs and MCP.

## 3. What is uv?

`uv` is a Python package and project manager developed by Astral.

It helps us:

1. Create Python projects.
2. Install Python packages.
3. Manage Python versions.
4. Create virtual environments.
5. Resolve package dependencies.
6. Lock dependency versions.
7. Run Python applications.

Think of uv as a combination of tools that handle many tasks traditionally performed using:

- pip
- venv
- pip-tools
- pyenv
- virtualenv

### Why did we choose uv?

Without a project manager, we would need to manage Python packages and virtual environments manually.

With uv, we can use commands such as:

```bash
uv init
uv add google-adk
uv add qdrant-client
uv run python agent.py
```

It also maintains dependency consistency through `uv.lock`.

## 4. How did we install uv?

On macOS, we used the official installer:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

This downloads and executes the official uv installation script.

After installation, verify:

```bash
uv --version
```

We installed uv version:

```text
uv 0.14.0
```

Check available Python versions:

```bash
uv python list
```

If your terminal cannot find `uv` immediately after installation, restart the terminal or reload the shell configuration.

## 5. How did we create our project?

Our project directory:

```text
/Users/eshwarprasad/marketplace-ai
```

We initially created the project using:

```bash
uv init --python 3.13.7 marketplace-ai
```

This command:

- Creates a directory named `marketplace-ai`.
- Initializes a Python project.
- Configures Python 3.13.7.
- Creates the initial project files.

Navigate into the project:

```bash
cd marketplace-ai
```

Check Python:

```bash
python3 --version
```

Our Python version:

```text
Python 3.13.7
```

### Install Google ADK

```bash
uv add google-adk
```

This installs Google Agent Development Kit and its dependencies.

We later needed the extensions package:

```bash
uv add "google-adk[extensions]"
```

This enabled additional integrations, including LiteLLM support.

### Install additional dependencies

Our project also uses these packages:

```bash
uv add qdrant-client
uv add sentence-transformers
uv add httpx
uv add python-dotenv
uv add "mcp>=1,<2"
```

For the hosted NVIDIA model, we use LiteLLM through ADK's integration.

We also investigated a LiteLLM/MCP dependency compatibility problem and tested this pin:

```bash
uv add "litellm==1.105.1"
```

The installed versions we last checked were:

```text
google-adk: 2.17.1
litellm: 1.106.2
mcp: 1.30.0
```

The downgrade to LiteLLM 1.105.1 was a proposed compatibility fix, not a confirmed installed version in our project.

### Useful uv commands

```bash
# Display uv version
uv --version

# Display installed Python versions
uv python list

# Create a project
uv init marketplace-ai

# Add a dependency
uv add google-adk

# Add a specific dependency version
uv add "litellm==1.105.1"

# Remove a dependency
uv remove package-name

# Update dependencies
uv sync

# Run Python
uv run python main.py

# Run a Python module
uv run python -m marketplace_agent.agent

# Run ADK CLI
uv run adk web

# Show installed packages
uv pip list

# Show dependency tree
uv tree
```

---

## 6. What is a virtual environment?

A virtual environment is an isolated Python environment for a project.

Imagine we have two projects:

```text
Project A:
    google-adk version A
    qdrant-client version A

Project B:
    google-adk version B
    qdrant-client version B
```

Without isolated environments, package versions can conflict.

For example:

- Project A requires library version 1.
- Project B requires library version 2.
- Installing one version globally could break the other project.

A virtual environment solves this problem.

Each project gets its own Python interpreter and installed packages.

### Our virtual environment

Our project has:

```text
marketplace-ai/
    .venv/
```

The `.venv` directory contains the isolated environment created for this project.

We normally do not commit `.venv` to Git.

### What is bin/activate?

Inside `.venv`, there is a `bin` directory.

On macOS/Linux:

```text
.venv/
    bin/
        activate
        python
        pip
```

The `activate` script modifies the current shell environment so that commands such as `python` and `pip` resolve to the project's virtual environment.

Activate:

```bash
source .venv/bin/activate
```

After activation, your terminal typically displays:

```text
(.venv)
```

Deactivate:

```bash
deactivate
```

### Do we always need to activate it?

No.

With uv, we can run:

```bash
uv run python agent.py
```

uv automatically uses the project's environment.

This is often more convenient and avoids accidentally using the system Python.

### Important difference

| Command | Purpose |
|---|---|
| `source .venv/bin/activate` | Activates environment in current terminal |
| `uv run python app.py` | Runs command inside project environment |
| `deactivate` | Leaves activated environment |

---

## 7. What is pyproject.toml?

`pyproject.toml` is the main Python project configuration file.

It describes:

- Project name.
- Project version.
- Python requirement.
- Dependencies.
- Build configuration.
- Tool configuration.

Example:

```toml
[project]
name = "marketplace-ai"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
    "google-adk",
    "httpx",
    "python-dotenv",
    "qdrant-client",
    "sentence-transformers",
]
```

When we execute:

```bash
uv add qdrant-client
```

uv updates `pyproject.toml` with the dependency.

### Why is this important?

Suppose another developer clones our project.

They do not need to install every package manually.

They can execute:

```bash
uv sync
```

uv reads `pyproject.toml` and `uv.lock` and installs the required dependencies.

Think of `pyproject.toml` as the declaration of what our project needs.

---

## 8. What is uv.lock?

`uv.lock` is the dependency lock file.

There is an important difference between declaring dependencies and locking dependencies.

Suppose we declare:

```toml
dependencies = [
    "httpx>=0.27",
]
```

This allows compatible versions of httpx.

But different developers might install different versions depending on when they execute the installation.

The lock file records the exact resolved versions and their dependency information.

For example:

```text
httpx 0.x
httpcore 1.x
certifi ...
```

The actual file contains much more detailed information.

### pyproject.toml vs uv.lock

| File | Purpose |
|---|---|
| pyproject.toml | Declares project dependencies and configuration |
| uv.lock | Records exact resolved dependency versions |

### Important commands

```bash
# Resolve and synchronize dependencies
uv sync

# Add a package
uv add httpx

# Update dependency resolution
uv lock --upgrade
```

### Should we commit uv.lock?

Yes.

For an application project, commit:

```text
pyproject.toml
uv.lock
```

Do not commit:

```text
.venv/
.env
```

---

# PART 2 – ENVIRONMENT CONFIGURATION AND WEB SERVERS

## 9. What is .env?

A `.env` file stores environment-specific configuration.

For example:

```dotenv
NVIDIA_API_KEY=your_nvidia_api_key

MARKETPLACE_API_BASE_URL=http://localhost:8080

MARKETPLACE_ACCESS_TOKEN=your_jwt_token

QDRANT_URL=http://localhost:6333
```

Instead of writing secrets directly in Python:

```python
api_key = "secret-key"
```

we load them from environment variables.

### Why?

1. Prevent secrets from being hardcoded.
2. Keep configuration separate from application code.
3. Use different values for development, staging, and production.
4. Rotate credentials without modifying Python source code.

### How do we load .env?

We installed:

```bash
uv add python-dotenv
```

Example:

```python
import os
from pathlib import Path
from dotenv import load_dotenv

# Find the project root.
PROJECT_ROOT = Path(__file__).resolve().parent.parent

# Load environment variables from the .env file.
load_dotenv(PROJECT_ROOT / "marketplace_agent" / ".env")

# Read the NVIDIA API key.
NVIDIA_API_KEY = os.getenv("NVIDIA_API_KEY")

# Read marketplace backend URL.
MARKETPLACE_API_BASE_URL = os.getenv(
    "MARKETPLACE_API_BASE_URL"
)
```

Important:

Our `.env` file is located inside:

```text
marketplace_agent/.env
```

Our MCP server is located inside:

```text
mcp_servers/marketplace_server.py
```

Therefore, we explicitly construct the correct path.

### What is os.getenv()?

```python
os.getenv("NVIDIA_API_KEY")
```

It retrieves an environment variable.

If it doesn't exist, it returns `None` unless a default is provided.

Example:

```python
port = os.getenv("PORT", "8000")
```

### Security rules

Never commit `.env`.

Add this to the root `.gitignore`:

```gitignore
.env
**/.env
.venv/
__pycache__/
*.pyc
```

If a JWT or API key is exposed, rotate or revoke it.

---

## 10. What is FastAPI?

FastAPI is a Python framework for building HTTP APIs.

We use it when we need to expose Python functionality through HTTP endpoints.

For example:

```text
POST /api/ai/chat
POST /api/ai/upload
GET  /api/ai/health
```

### Why do we need an API framework?

Our Spring Boot application is written in Java.

Our AI application is written in Python.

We need a communication mechanism between them.

One possible architecture:

```text
Mobile App
    |
    v
Spring Boot Backend
    |
    v
Python FastAPI Application
    |
    v
Google ADK Agent
```

### Simple FastAPI example

```python
from fastapi import FastAPI

# Create the FastAPI application.
app = FastAPI()


# Define a GET endpoint.
@app.get("/health")
async def health():

    # Return a JSON response.
    return {
        "status": "UP",
        "application": "marketplace-ai"
    }
```

Run it:

```bash
uv add fastapi uvicorn
uv run uvicorn main:app --reload
```

Explanation:

- `uvicorn` is the ASGI server.
- `main` is the Python file name.
- `app` is the FastAPI object.
- `--reload` restarts the server when code changes.

Access:

```text
http://localhost:8000/health
```

### What is Uvicorn?

Uvicorn is an ASGI server.

FastAPI defines the application and its routes.

Uvicorn runs the application and handles incoming HTTP requests.

Think of:

```text
FastAPI = Application framework
Uvicorn = Server that runs the application
```

### Did we build our own FastAPI application?

We used ADK's web interface:

```bash
uv run adk web
```

ADK uses web-server infrastructure, including FastAPI and Uvicorn, for its development interface.

That is different from writing and deploying our own FastAPI service.

We can build our own API layer later when connecting the AI assistant to the Spring Boot application.

---

# PART 3 – LLM AND AGENT DEVELOPMENT

## 11. What is Google ADK?

Google ADK stands for Agent Development Kit.

It is a framework for building AI agents.

An AI agent is more than an LLM call.

An agent can:

1. Understand a user's request.
2. Decide which tool is required.
3. Call the tool.
4. Receive tool results.
5. Process the results.
6. Respond to the user.

### Basic agent

```python
from google.adk.agents import Agent

root_agent = Agent(
    name="root_agent",
    model="gemini-flash-latest",
    description="A helpful marketplace assistant.",
    instruction="Answer user questions helpfully."
)
```

### Important Agent arguments

| Argument | Purpose |
|---|---|
| `name` | Agent identifier |
| `model` | LLM used by the agent |
| `description` | Describes the agent |
| `instruction` | Defines agent behavior |
| `tools` | Functions or toolsets the agent can use |
| `sub_agents` | Other agents managed by this agent |
| `generate_content_config` | Model generation configuration where supported |
| `before_model_callback` | Callback before model invocation |
| `after_model_callback` | Callback after model invocation |
| `before_tool_callback` | Callback before tool execution |
| `after_tool_callback` | Callback after tool execution |

Not every argument is required. Exact options depend on the ADK version and model integration.

### Root agent

The root agent is the primary agent receiving user requests.

Example:

```python
root_agent = Agent(
    name="root_agent",
    model=nvidia_model,
    description="Marketplace AI assistant",
    instruction="""
    You are a helpful marketplace assistant.

    Use RAG for internal marketplace knowledge.

    Use MCP tools for live marketplace operations.

    Never invent product names or prices.
    """,
    tools=[
        general_knowledge,
        marketplace_mcp_toolset
    ]
)
```

---

## 12. What is LiteLLM?

LiteLLM is a library that provides a common interface to many LLM providers.

Without LiteLLM, every provider may have a different SDK and API.

For example:

- OpenAI
- Anthropic
- NVIDIA NIM
- Azure OpenAI
- Ollama
- Other compatible model providers

LiteLLM helps applications use a common completion interface.

### Why did we use LiteLLM?

Initially, we experimented with Google's Gemini models.

We encountered authentication and availability problems.

We then explored local Ollama and NVIDIA NIM.

We chose NVIDIA Nemotron for hosted inference.

ADK provides a LiteLLM integration, allowing us to use a model through `LiteLlm`.

### Install LiteLLM integration

```bash
uv add "google-adk[extensions]"
```

### NVIDIA NIM configuration

Our model:

```text
nvidia/nemotron-3-nano-omni-30b-a3b-reasoning
```

Provider:

```text
NVIDIA NIM
```

API base:

```text
https://integrate.api.nvidia.com/v1
```

Example configuration:

```python
import os

from google.adk.models.lite_llm import LiteLlm


# Read NVIDIA API key from environment.
NVIDIA_API_KEY = os.getenv("NVIDIA_API_KEY")


# Configure the NVIDIA model through LiteLLM.
nvidia_model = LiteLlm(
    model="nvidia_nim/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning",
    api_key=NVIDIA_API_KEY,
    api_base="https://integrate.api.nvidia.com/v1",
    temperature=0.6,
    top_p=0.95,
    max_completion_tokens=4096,
)
```

The provider prefix is important:

```text
nvidia_nim/
```

It tells LiteLLM which provider integration to use.

### Important LiteLLM arguments

| Argument | Meaning |
|---|---|
| `model` | Model name and provider |
| `api_key` | Provider authentication key |
| `api_base` | Provider API endpoint |
| `temperature` | Controls response randomness |
| `top_p` | Nucleus sampling parameter |
| `max_completion_tokens` | Maximum generated completion tokens |
| `timeout` | Request timeout, where supported |
| `retry` | Retry behavior, where supported by the integration |
| `num_retries` | Number of retries in applicable LiteLLM interfaces |

The exact accepted arguments depend on the LiteLLM version and ADK integration.

### Temperature

Temperature controls randomness.

Lower temperature:

```python
temperature=0.1
```

Generally produces more deterministic responses.

Higher temperature:

```python
temperature=0.9
```

Generally produces more varied responses.

For a marketplace assistant, we usually prefer controlled and consistent answers.

### Top P

Top P uses nucleus sampling.

It restricts token selection to a probability distribution containing the most likely tokens up to the specified cumulative probability.

Example:

```python
top_p=0.95
```

### Maximum completion tokens

```python
max_completion_tokens=4096
```

Controls the maximum output token budget.

A larger value allows longer responses but may increase cost and latency.

Do not automatically set the maximum model limit for every request.

### What is retry?

An LLM request can fail because of:

- Network problems.
- Temporary provider unavailability.
- HTTP 429 rate limits.
- HTTP 500/502/503 errors.
- Temporary timeouts.

Retries allow the application to try again.

A retry policy should include:

1. Maximum retry attempts.
2. Retryable error types.
3. Delay between attempts.
4. Exponential backoff.
5. Maximum total request time.

Example retry strategy:

```python
import asyncio
import random


async def call_with_retry(call, max_attempts=3):

    # Start with a one-second delay.
    delay = 1

    for attempt in range(max_attempts):

        try:

            # Execute the LLM request.
            return await call()

        except Exception:

            # Do not retry after the final attempt.
            if attempt == max_attempts - 1:
                raise

            # Add jitter to avoid synchronized retries.
            wait_time = delay + random.uniform(0, 0.5)

            await asyncio.sleep(wait_time)

            # Exponentially increase the next delay.
            delay *= 2
```

This is an educational example, not a production-ready retry policy. Production code should retry only appropriate transient failures, not every exception.

### ADK retry configuration vs LiteLLM retry configuration

We previously experimented with Google's model configuration:

```python
from google.genai import types

retry_options = types.HttpRetryOptions(
    initial_delay=1,
    attempts=2
)
```

This belongs to Google's GenAI model configuration.

It is not automatically the same as LiteLLM retry configuration.

When using LiteLLM, configure retries according to the LiteLLM integration and provider behavior.

Avoid adding retry mechanisms at every layer without considering the total number of attempts.

For example:

```text
ADK: 3 attempts
LiteLLM: 3 attempts
HTTP client: 3 attempts
```

Could result in many more requests than expected.

### Production considerations

For production agents:

- Use environment variables for keys.
- Set request timeouts.
- Configure bounded retries.
- Use exponential backoff with jitter.
- Log model, latency, request ID, and errors.
- Avoid logging secrets or sensitive prompts.
- Set appropriate token limits.
- Handle provider rate limits.
- Monitor token usage and cost.
- Validate tool outputs before using them.

---

# PART 4 – VECTOR DATABASE AND RAG

## 13. What is RAG?

RAG means Retrieval-Augmented Generation.

It allows an LLM to answer questions using information retrieved from an external knowledge source.

An LLM has general pretrained knowledge.

But it may not know:

- Our marketplace policies.
- Our internal documentation.
- Our store-specific information.
- Our return policies.
- Our private business data.

We solve this using RAG.

### RAG architecture

```text
                USER QUESTION
                      |
                      v
                AI AGENT
                      |
                      v
              EMBEDDING MODEL
                      |
                      v
               QUERY VECTOR
                      |
                      v
                  QDRANT
                      |
                      v
              SIMILAR DOCUMENTS
                      |
                      v
                AI AGENT
                      |
                      v
                  LLM
                      |
                      v
                FINAL ANSWER
```

The main idea:

1. Convert the user's question into a vector.
2. Search Qdrant for similar vectors.
3. Retrieve matching documents.
4. Pass retrieved content to the LLM.
5. Generate an answer using that context.

---

## 14. What is Qdrant?

Qdrant is a vector database.

Traditional databases primarily search structured data using:

- IDs.
- Exact values.
- Ranges.
- SQL conditions.

Vector databases allow similarity searches using numerical vectors.

For example, consider these questions:

```text
What is the return policy?

Can I return a product after purchasing it?

How many days do I have to send an item back?
```

These questions use different words but may have similar meanings.

A vector database can retrieve documents based on semantic similarity.

### Why do we need Qdrant?

Our marketplace AI needs to retrieve relevant knowledge from internal documentation.

Qdrant stores:

- Embeddings.
- Document identifiers.
- Text payloads.
- Metadata.
- Other vectors.

It then performs similarity searches.

### Our local Qdrant setup

We ran Qdrant locally using Docker.

The standard Qdrant ports are:

```text
6333 - HTTP API
6334 - gRPC API
```

Dashboard:

```text
http://localhost:6333/dashboard
```

We also used Qdrant's local web interface to inspect collections and points.

---

## 15. What is a Qdrant collection?

A collection is a logical group of points in Qdrant.

Think of it like a table in a relational database.

For example:

```text
PostgreSQL:
    products table
    users table
    orders table

Qdrant:
    marketplace_knowledge collection
    marketplace_products collection
    marketplace_user_memory collection
```

A collection stores points with compatible vector configurations.

Each collection defines:

- Vector dimensions.
- Distance metric.
- Vector names, if named vectors are used.
- Optional indexing configuration.

### Example collection

```python
from qdrant_client import QdrantClient, models


# Connect to the local Qdrant instance.
client = QdrantClient(
    url="http://localhost:6333"
)


# Create a collection.
client.create_collection(
    collection_name="marketplace_knowledge",

    vectors_config={
        "dense": models.VectorParams(
            size=384,
            distance=models.Distance.COSINE
        )
    }
)
```

Here:

- Collection name: `marketplace_knowledge`
- Vector name: `dense`
- Dimensions: `384`
- Distance metric: `COSINE`

The vector size must match the embedding model output.

---

## 16. What is a point in Qdrant?

A point is an individual record stored inside a collection.

A point generally contains:

1. ID.
2. Vector.
3. Payload.

Example:

```python
{
    "id": "document-101",

    "vector": {
        "dense": [0.12, 0.45, 0.89]
    },

    "payload": {
        "title": "Marketplace Return Policy",
        "text": "Customers can return eligible products...",
        "user_id": "user-123"
    }
}
```

The actual vector above is illustrative and shortened. A 384-dimensional vector contains 384 numbers.

### Point ID

Identifies the point.

It can be a UUID or an integer.

### Vector

The numerical representation of the text or other data.

### Payload

Additional information stored alongside the vector.

Payload can contain:

- Document text.
- Title.
- URL.
- Category.
- User ID.
- Product ID.
- Metadata.

### Points vs rows

| Relational database | Qdrant |
|---|---|
| Table | Collection |
| Row | Point |
| Column | Payload field |
| Primary key | Point ID |
| Indexed numerical/text values | Vector and payload indexes |

---

## 17. What are embeddings?

An embedding is a numerical representation of information.

For example:

```text
"Apple iPhone"
```

can be transformed into a vector:

```python
[0.12, 0.45, 0.89, 0.21, ...]
```

The vector captures semantic characteristics learned by the embedding model.

Similar meanings tend to have vectors that are close under the selected similarity metric.

Example:

```text
"How do I return an item?"
"Can I send a purchased product back?"
```

Their embeddings may be close to each other.

### Important

An embedding is not a database record.

It is a numerical representation of the input.

Qdrant stores and searches embeddings.

Sentence Transformers generates them.

---

## 18. What are dimensions?

Dimensions refer to the number of numerical values in an embedding vector.

Example:

```python
vector = [0.1, 0.2, 0.3, 0.4]
```

Dimensions:

```text
4
```

Another example:

```python
vector = [0.1, 0.2, 0.3, ..., 0.4]
```

If it contains 384 values:

```text
Dimensions = 384
```

Our intended embedding model:

```text
intfloat/multilingual-e5-small
```

Its embedding dimension is:

```text
384
```

Therefore, our Qdrant collection must use:

```python
size=384
```

### Very important rule

The dimensions of the Qdrant vector configuration must match the dimensions generated by the embedding model.

If the model returns 384 dimensions and Qdrant expects 768, insertion will fail.

Do not choose dimensions arbitrarily.

---

## 19. What is cosine similarity?

Cosine similarity measures the angle between two vectors.

It is used to determine how similar two vectors are in direction.

Formula:

cosine_similarity(A, B) = (A · B) / (||A|| × ||B||)

Where:

- A and B are vectors.
- A · B is the dot product.
- ||A|| and ||B|| are vector magnitudes.

General interpretation:

| Cosine similarity | Interpretation |
|---|---|
| Close to 1 | Similar direction |
| Around 0 | Approximately orthogonal |
| Close to -1 | Opposite direction |

For many embedding models, semantically similar texts tend to have higher cosine similarity.

Qdrant supports several distance metrics:

- Cosine.
- Dot product.
- Euclidean distance.

### Which one should we use?

We use cosine for our current multilingual-e5-small embedding setup.

The metric should be selected based on the embedding model's recommendations and the retrieval use case.

---

## 20. What is an index in Qdrant?

Qdrant supports indexes for efficient search.

There are two important concepts:

### Vector index

Used for approximate nearest-neighbor search.

It helps Qdrant search vectors efficiently.

### Payload index

Used for filtering based on metadata.

For example:

```text
user_id = user-123
category = returns
document_type = policy
```

Example:

```python
from qdrant_client import models


client.create_payload_index(
    collection_name="marketplace_knowledge",
    field_name="user_id",
    field_schema=models.PayloadSchemaType.KEYWORD
)
```

This allows efficient filtering on `user_id`.

---

## 21. How do we insert points into Qdrant?

Example:

```python
from qdrant_client import models


# Example embedding generated by our embedding model.
embedding = [0.1, 0.2, 0.3]  # Illustrative only.


# Insert a point into Qdrant.
client.upsert(
    collection_name="example_collection",

    points=[
        models.PointStruct(
            id="document-101",

            vector={
                "dense": embedding
            },

            payload={
                "title": "Return Policy",
                "text": "Eligible products can be returned...",
                "category": "returns"
            }
        )
    ]
)
```

The actual vector must have exactly the dimensions configured for the collection.

### What is upsert?

Upsert means:

- Insert the point if it doesn't exist.
- Update/replace the point if the ID already exists.

It is useful for ingestion pipelines that may process the same document more than once.

---

## 22. How do we query Qdrant?

First, convert the user's question into an embedding.

Then search for similar points.

Example:

```python
from qdrant_client import models


# Generate an embedding for the question.
query_vector = embedding_service.embed_query(
    "What is the return policy?"
)


# Search Qdrant.
results = client.query_points(
    collection_name="marketplace_knowledge",

    query=query_vector,

    using="dense",

    limit=5,

    with_payload=True
).points


# Print matching documents.
for point in results:

    print("ID:", point.id)

    print("Score:", point.score)

    print("Text:", point.payload.get("text"))
```

`query_points()` is the modern query API used in current Qdrant Python client versions.

### Important query arguments

| Argument | Purpose |
|---|---|
| `collection_name` | Collection to search |
| `query` | Query vector |
| `using` | Vector name |
| `limit` | Maximum number of results |
| `with_payload` | Whether to return payload |
| `query_filter` | Metadata filters |
| `score_threshold` | Minimum acceptable similarity score, where appropriate |

### What is top K?

Suppose:

```python
limit=5
```

Qdrant returns up to five nearest matching points.

This is often called top-K retrieval.

### How do we filter by user ID?

Example:

```python
query_filter=models.Filter(
    must=[
        models.FieldCondition(
            key="user_id",
            match=models.MatchValue(
                value="user-123"
            )
        )
    ]
)
```

Complete search:

```python
results = client.query_points(
    collection_name="marketplace_knowledge",

    query=query_vector,

    using="dense",

    limit=5,

    with_payload=True,

    query_filter=models.Filter(
        must=[
            models.FieldCondition(
                key="user_id",
                match=models.MatchValue(
                    value="user-123"
                )
            )
        ]
    )
).points
```

This is useful when we store private user-specific information.

### Important security rule

Never trust the LLM to choose the authenticated user's ID.

In production, obtain the identity from the authenticated backend context.

---

## 23. What is hybrid search?

Hybrid search combines different retrieval approaches.

For example:

1. Dense vector search.
2. Sparse keyword search.

Dense search understands semantic similarity.

Sparse search helps with exact words, terms, and identifiers.

Example:

```text
Query:
    "Find iPhone 20 Pro"

Dense search:
    Finds semantically related phone descriptions.

Sparse search:
    Finds exact occurrences of "iPhone 20 Pro".
```

Our existing `qdrant-test-data` collection had:

- 3593 points.
- Dense vectors of 384 dimensions.
- Cosine similarity.
- A BM25 full-text index.

BM25 is a keyword-based ranking approach.

We explored this existing Qdrant documentation dataset before building our marketplace knowledge collection.

### When should we use hybrid search?

Use it when both semantic relevance and exact keyword matching matter.

Examples:

- Product names.
- SKU numbers.
- Order IDs.
- Technical documentation.
- Policy documents.

---

# PART 5 – SENTENCE TRANSFORMERS

## 24. What is Sentence Transformers?

Sentence Transformers is a Python library for generating embeddings.

It provides pretrained models that transform sentences or documents into vectors.

We installed it using:

```bash
uv add sentence-transformers
```

Our selected model:

```text
intfloat/multilingual-e5-small
```

It generates 384-dimensional embeddings.

### Why do we need Sentence Transformers?

Qdrant does not understand raw text semantically by itself.

It searches numerical vectors.

Sentence Transformers converts text into those vectors.

The flow:

```text
Raw text
   |
   v
Sentence Transformer
   |
   v
Embedding vector
   |
   v
Qdrant
```

### How do we load the model?

```python
from sentence_transformers import SentenceTransformer


# Load the pretrained embedding model.
model = SentenceTransformer(
    "intfloat/multilingual-e5-small"
)


# Convert text into embeddings.
embeddings = model.encode(
    [
        "What is the return policy?",
        "How can I return an item?"
    ]
)

# Print the resulting shape.
print(embeddings.shape)
```

Expected shape:

```text
(2, 384)
```

Explanation:

- Two input sentences.
- Each sentence produces a vector of 384 dimensions.

### What are encode and encode_query?

Some embedding models distinguish between document embeddings and query embeddings.

For E5 models, prefixes are important.

Common convention:

```text
query: How do I return a product?
passage: Customers can return eligible products...
```

For example:

```python
query_embedding = model.encode(
    "query: How do I return a product?"
)

document_embedding = model.encode(
    "passage: Customers can return eligible products..."
)
```

For E5 models, follow the model's documented query/document formatting.

### When do we use Sentence Transformers?

Use it when:

- We want local embedding generation.
- We don't want to send document text to an external embedding API.
- We need repeatable embeddings for ingestion and retrieval.
- We want control over the embedding model.

### Important production rule

Use the same compatible embedding model and preprocessing strategy for both:

1. Document ingestion.
2. Query retrieval.

Otherwise, the query vectors may not be compatible with stored document vectors.

If the embedding model changes, existing vectors usually need to be regenerated into a new collection or reindexed.

---

# PART 6 – INGESTION AND RETRIEVAL PIPELINE

## 25. What is ingestion?

Ingestion is the process of loading external data into our knowledge system.

For example, we may have:

```text
return-policy.pdf
shipping-policy.pdf
marketplace-faq.pdf
seller-guidelines.pdf
```

We need to convert these files into searchable Qdrant points.

### Ingestion pipeline

```text
PDF / DOC / TXT
       |
       v
Document Processing
       |
       v
Text Extraction
       |
       v
Text Cleaning
       |
       v
Chunking
       |
       v
Sentence Transformer
       |
       v
Embedding Vectors
       |
       v
Qdrant Upsert
```

### Why do we chunk documents?

Suppose a PDF contains 100 pages.

Embedding the entire document as one vector is usually not useful.

Instead, divide it into smaller chunks.

Example:

```text
Document:
    Marketplace Return Policy

Chunk 1:
    General return policy.

Chunk 2:
    Eligible product categories.

Chunk 3:
    Return time limits.

Chunk 4:
    Refund processing.
```

Now Qdrant can retrieve the relevant section instead of returning an entire document.

### What is chunk overlap?

Suppose:

```text
Chunk 1:
    Words 1–500

Chunk 2:
    Words 450–950
```

The overlap is 50 words.

Overlap preserves context around chunk boundaries.

Without overlap, an important sentence split between two chunks could lose its meaning.

### Important ingestion considerations

- Keep document IDs stable.
- Store source metadata.
- Store document titles.
- Store page numbers when available.
- Use deterministic chunk IDs.
- Avoid duplicate ingestion.
- Keep the embedding model consistent.
- Reprocess documents when their source content changes.

---

## 26. Our RAG tool

We implemented a knowledge retrieval function named:

```python
general_knowledge
```

Its purpose is to retrieve relevant marketplace knowledge from Qdrant.

Conceptually:

```python
def general_knowledge(query: str, user_id: str):

    # Convert the question into a vector.
    query_vector = embedding_service.embed_query(query)

    # Search the marketplace knowledge collection.
    results = qdrant_client.query_points(
        collection_name="marketplace_knowledge",
        query=query_vector,
        using="dense",
        limit=5,
        with_payload=True
    ).points

    # Return relevant document content.
    return [
        point.payload["text"]
        for point in results
    ]
```

This is a simplified illustration of our retrieval flow.

Our actual implementation should also handle:

- User filters when necessary.
- Missing results.
- Relevance thresholds.
- Error handling.
- Source metadata.

### Why do we pass user_id?

We need to distinguish between:

1. Shared marketplace knowledge.
2. Private user-specific knowledge.

For example:

```text
Shared:
    Return policy
    Shipping policy
    Store information

Private:
    User preferences
    Personal chat history
    User-specific context
```

For private knowledge, we filter Qdrant using the authenticated user's ID.

For shared knowledge, we should not unnecessarily require a user ID.

In production, user identity should be injected by the trusted backend, not invented by the LLM.

---

# PART 7 – MCP

## 27. What is MCP?

MCP stands for Model Context Protocol.

It is an open protocol for connecting AI applications to external tools and context providers.

It provides a standardized way for AI applications to discover and invoke tools.

For example, our AI assistant needs to:

- Retrieve marketplace products.
- Update products.
- Search orders.
- Retrieve order details.
- Check inventory.

We could implement all these operations as custom functions inside the agent.

But that tightly couples the agent to the external systems.

MCP gives us a standardized tool interface.

### Without MCP

```text
ADK Agent
    |
    v
Custom Python Functions
    |
    v
Spring Boot APIs
```

Every agent might need its own custom integration code.

### With MCP

```text
ADK Agent
    |
    v
MCP Client
    |
    v
MCP Server
    |
    v
Spring Boot APIs
```

The MCP server exposes tools.

The MCP client discovers and invokes those tools.

### Why use MCP?

1. Standardized tool discovery.
2. Standardized tool invocation.
3. Separation between agent and business services.
4. Tool reuse across different compatible AI clients.
5. Easier integration with external services.

---

## 28. MCP architecture: Host, Client, Server

There are three important components.

### MCP Host

The AI application that uses MCP.

In our project:

```text
Google ADK application
```

### MCP Client

The component inside the host that connects to an MCP server.

In our project:

```text
ADK McpToolset
```

### MCP Server

The application exposing tools and resources.

In our project:

```text
mcp_servers/marketplace_server.py
```

Architecture:

```text
             MCP HOST
          Google ADK App
                |
                v
           MCP CLIENT
            McpToolset
                |
                v
           MCP SERVER
      marketplace_server.py
                |
                v
        Spring Boot Backend
                |
                v
          Marketplace DB
```

---

## 29. What is FastMCP?

FastMCP is a convenient Python interface for creating MCP servers.

It reduces the amount of boilerplate code needed to expose tools.

We installed the MCP SDK:

```bash
uv add "mcp>=1,<2"
```

Our installed version:

```text
mcp 1.30.0
```

### Create an MCP server

File:

```text
mcp_servers/marketplace_server.py
```

Example:

```python
from mcp.server.fastmcp import FastMCP


# Create the MCP server.
mcp = FastMCP("marketplace-mcp-server")


# Expose a Python function as an MCP tool.
@mcp.tool()
def say_hello(name: str) -> str:

    # Return a result to the MCP client.
    return f"Hello {name}!"


# Start the server using STDIO transport.
if __name__ == "__main__":

    mcp.run(transport="stdio")
```

### What does @mcp.tool() do?

It registers the decorated Python function as an MCP tool.

The MCP client can discover:

- Tool name.
- Description.
- Input schema.

For example:

```python
@mcp.tool()
def say_hello(name: str) -> str:
    ...
```

The MCP tool has:

```text
Name:
    say_hello

Input:
    name: string
```

The MCP SDK uses the function signature and type hints to describe the input schema.

### What is STDIO transport?

STDIO means standard input and standard output.

The MCP client launches the MCP server as a subprocess.

They communicate using:

- stdin
- stdout

Architecture:

```text
ADK Process
    |
    | launches subprocess
    v
MCP Server Process
    |
    | reads requests from stdin
    | writes protocol responses to stdout
    v
Tool execution
```

Important:

Do not print normal debugging messages to stdout in a STDIO MCP server.

Use stderr for debugging logs.

Otherwise, ordinary text can interfere with protocol communication.

---

## 30. Our first MCP client test

We created:

```text
test_mcp.py
```

The client code:

```python
import asyncio
import sys

from pathlib import Path

from mcp import ClientSession, StdioServerParameters

from mcp.client.stdio import stdio_client


# Locate the MCP server script.
SERVER_PATH = (
    Path(__file__).resolve().parent
    / "mcp_servers"
    / "marketplace_server.py"
)


# Configure how the server process should start.
server_params = StdioServerParameters(
    command=sys.executable,
    args=[str(SERVER_PATH)]
)


async def main():

    # Start the MCP server and create communication streams.
    async with stdio_client(server_params) as (
        read_stream,
        write_stream
    ):

        # Create an MCP client session.
        async with ClientSession(
            read_stream,
            write_stream
        ) as session:

            # Initialize the MCP connection.
            await session.initialize()

            # Discover available tools.
            tools_response = await session.list_tools()

            for tool in tools_response.tools:

                print("Tool:", tool.name)

                print("Description:", tool.description)

                print("Input schema:", tool.inputSchema)

            # Invoke a tool.
            result = await session.call_tool(
                "say_hello",
                arguments={
                    "name": "Eshwar"
                }
            )

            # Print text returned by the server.
            for content in result.content:

                if content.type == "text":

                    print(content.text)


if __name__ == "__main__":

    asyncio.run(main())
```

### Important MCP client operations

| Operation | Purpose |
|---|---|
| `initialize()` | Initialize MCP session |
| `list_tools()` | Discover available tools |
| `call_tool()` | Execute a tool |
| `list_resources()` | Discover resources |
| `read_resource()` | Read a resource |
| `list_prompts()` | Discover prompts |
| `get_prompt()` | Retrieve a prompt |

The exact operations available depend on the server's capabilities.

---

## 31. Our actual Marketplace MCP server

We replaced the hello-world tool with actual Spring Boot integration.

The Spring Boot backend runs at:

```text
http://localhost:8080
```

Our product endpoint:

```text
GET /api/products
```

Our update endpoint:

```text
PUT /api/products/{productId}
```

We use `httpx` to call these endpoints.

### Why httpx?

`httpx` is an HTTP client for Python.

It supports:

- GET
- POST
- PUT
- PATCH
- DELETE
- Async requests
- Timeouts
- Headers
- JSON request bodies

Install:

```bash
uv add httpx
```

### MCP get_all_products tool

The purpose is to retrieve the live product catalog.

Conceptual implementation:

```python
import os
import httpx

from mcp.server.fastmcp import FastMCP


# Create the MCP server.
mcp = FastMCP("marketplace-mcp-server")


# Read configuration.
API_BASE_URL = os.getenv(
    "MARKETPLACE_API_BASE_URL",
    "http://localhost:8080"
)

ACCESS_TOKEN = os.getenv("MARKETPLACE_ACCESS_TOKEN")


@mcp.tool()
async def get_all_products() -> dict:

    """
    Retrieve all available marketplace products.
    """

    # Verify that authentication is configured.
    if not ACCESS_TOKEN:

        return {
            "status": "ERROR",
            "message": "Marketplace authentication is not configured."
        }

    # Build the Spring Boot endpoint.
    url = f"{API_BASE_URL.rstrip('/')}/api/products"

    # Prepare authentication headers.
    headers = {
        "Accept": "application/json",
        "Authorization": f"Bearer {ACCESS_TOKEN}"
    }

    try:

        # Create an asynchronous HTTP client.
        async with httpx.AsyncClient(
            timeout=10.0
        ) as client:

            # Call Spring Boot.
            response = await client.get(
                url,
                headers=headers
            )

        # Handle unauthorized requests.
        if response.status_code == 401:

            return {
                "status": "UNAUTHORIZED"
            }

        # Handle forbidden requests.
        if response.status_code == 403:

            return {
                "status": "FORBIDDEN"
            }

        # Handle other HTTP failures.
        if not response.is_success:

            return {
                "status": "ERROR",
                "http_status": response.status_code
            }

        # Parse the response.
        products = response.json()

        # Validate the response format.
        if not isinstance(products, list):

            return {
                "status": "ERROR",
                "message": "Unexpected response format."
            }

        # Return live product data.
        return {
            "status": "SUCCESS",
            "count": len(products),
            "products": products
        }

    except httpx.TimeoutException:

        return {
            "status": "ERROR",
            "message": "Request timed out."
        }

    except httpx.RequestError:

        return {
            "status": "ERROR",
            "message": "Unable to connect to marketplace."
        }


if __name__ == "__main__":

    mcp.run(transport="stdio")
```

This illustrates the tool's responsibilities. Keep the additional invalid-JSON handling from our original implementation when using it in the project.

### MCP update_product tool

We added another tool to update existing products.

Its inputs:

```text
product_id
name
description
price
```

The MCP tool invokes:

```text
PUT /api/products/{productId}
```

Request body:

```json
{
    "id": "product-id",
    "name": "iphone 20 pro",
    "description": "latest iphone 20 pro",
    "price": 200000.0
}
```

Conceptual implementation:

```python
@mcp.tool()
async def update_product(
    product_id: str,
    name: str,
    description: str,
    price: float
) -> dict:

    """
    Update an existing marketplace product.
    """

    # Validate the product ID.
    if not product_id.strip():

        return {
            "status": "ERROR",
            "message": "Product ID is required."
        }

    # Validate the name.
    if not name.strip():

        return {
            "status": "ERROR",
            "message": "Product name is required."
        }

    # Validate the price.
    if price < 0:

        return {
            "status": "ERROR",
            "message": "Price cannot be negative."
        }

    # Construct the update endpoint.
    url = (
        f"{API_BASE_URL.rstrip('/')}"
        f"/api/products/{product_id}"
    )

    # Prepare authentication headers.
    headers = {
        "Accept": "application/json",
        "Content-Type": "application/json",
        "Authorization": f"Bearer {ACCESS_TOKEN}"
    }

    # Prepare the request body.
    payload = {
        "id": product_id,
        "name": name,
        "description": description,
        "price": price
    }

    try:

        # Create HTTP client.
        async with httpx.AsyncClient(
            timeout=10.0
        ) as client:

            # Execute PUT request.
            response = await client.put(
                url,
                headers=headers,
                json=payload
            )

        # Check HTTP response.
        if not response.is_success:

            return {
                "status": "ERROR",
                "http_status": response.status_code,
                "message": response.text[:500]
            }

        # Return the updated product.
        return {
            "status": "SUCCESS",
            "message": "Product updated successfully.",
            "product": response.json()
        }

    except httpx.RequestError:

        return {
            "status": "ERROR",
            "message": "Unable to connect to marketplace."
        }
```

The actual implementation should also handle authentication failures, timeouts, invalid JSON, and backend validation errors.

### Important security consideration

The current local integration uses a JWT stored in `.env`.

This is acceptable for local testing.

For production:

- Do not share one static user JWT across all marketplace users.
- Enforce authorization in Spring Boot.
- Validate which users can update products.
- Pass trusted user identity through a secure backend integration.
- Never let the LLM choose arbitrary authorization identities.
- Require confirmation before performing destructive or consequential operations.

---

## 32. What is McpToolset?

`McpToolset` is the ADK integration that connects an ADK agent to an MCP server.

It allows ADK to discover MCP tools and expose them to the agent.

Without `McpToolset`, we would need to write custom integration code between ADK and our MCP server.

### Install the required packages

```bash
uv add "google-adk[extensions]"
uv add "mcp>=1,<2"
```

### Connect ADK to our MCP server

In:

```text
marketplace_agent/agent.py
```

Example:

```python
import sys

from pathlib import Path

from mcp import StdioServerParameters

from google.adk.tools.mcp_tool import McpToolset

from google.adk.tools.mcp_tool.mcp_session_manager import (
    StdioConnectionParams
)


# Locate the MCP server.
MCP_SERVER_PATH = (
    Path(__file__).resolve().parent.parent
    / "mcp_servers"
    / "marketplace_server.py"
)


# Configure the MCP server process.
server_params = StdioServerParameters(
    command=sys.executable,
    args=[str(MCP_SERVER_PATH)]
)


# Create the ADK MCP toolset.
marketplace_mcp_toolset = McpToolset(
    connection_params=StdioConnectionParams(
        server_params=server_params
    ),

    # Only expose the tools we want this agent to use.
    tool_filter=[
        "get_all_products",
        "update_product"
    ]
)
```

### What happens internally?

When ADK initializes the MCP toolset:

1. ADK starts the MCP server process.
2. ADK establishes an MCP connection.
3. The MCP client initializes the session.
4. ADK discovers available tools.
5. The tools become available to the agent.
6. The agent can decide when to call them.

Conceptually:

```text
ADK Agent
    |
    v
McpToolset
    |
    v
MCP Client
    |
    v
MCP Server
    |
    v
get_all_products()
update_product()
    |
    v
Spring Boot API
```

### Register the toolset in the root agent

```python
root_agent = Agent(

    name="root_agent",

    model=nvidia_model,

    description="Marketplace AI assistant",

    instruction="""
    You are a helpful marketplace assistant.

    Use general_knowledge for internal marketplace knowledge.

    Use get_all_products for live product information.

    Use update_product to update an existing product.

    Never invent product names, IDs, descriptions, or prices.

    Ask for confirmation before making product updates.

    Never claim an update succeeded unless the tool returns SUCCESS.
    """,

    tools=[
        general_knowledge,
        marketplace_mcp_toolset
    ]
)
```

Important distinction:

```python
tools=[
    general_knowledge,
    marketplace_mcp_toolset
]
```

Both the RAG function and MCP toolset are registered as tools.

If we create another agent, we generally register it through `sub_agents`, rather than placing the agent itself in the `tools` list.

---

## 33. MCP concepts we should learn next

MCP is broader than tools.

These are the important concepts.

### A. Tools

Tools allow an AI application to execute operations.

Examples:

```text
get_all_products
update_product
search_products
get_order_details
check_inventory
```

Tools are appropriate when the AI needs to perform an action or retrieve dynamic information.

### B. Resources

Resources expose data that the client can read.

Examples:

```text
marketplace://policies/returns
marketplace://documentation/shipping
marketplace://store/123
```

Resources are useful for exposing contextual data through a standardized interface.

### C. Prompts

Prompts expose reusable prompt templates from an MCP server.

Example:

```text
product_description_template
customer_support_template
```

They are useful when multiple AI clients should share reusable prompt definitions.

### D. Transports

Transport describes how the MCP client communicates with the server.

Important transports:

- STDIO.
- Streamable HTTP.

STDIO is useful for a locally launched server.

Streamable HTTP is useful when the MCP server is deployed as a network service.

### E. Tool discovery

MCP clients can discover tools at runtime.

They don't need to hardcode every tool name and input schema.

### F. Tool input schema

The server describes what parameters a tool accepts.

For example:

```python
@mcp.tool()
def get_product(product_id: str) -> dict:
    ...
```

The client can discover that the tool requires:

```json
{
    "product_id": "string"
}
```

### G. Error handling

A tool should communicate failures clearly.

Examples:

```text
UNAUTHORIZED
FORBIDDEN
NOT_FOUND
VALIDATION_ERROR
TIMEOUT
INTERNAL_ERROR
```

The AI agent should not claim success if the tool fails.

### H. MCP security

Learn:

- Authentication.
- Authorization.
- Input validation.
- Transport security.
- Tool access restrictions.
- User identity propagation.
- Secret management.
- Audit logging.

### When should we use MCP?

Use MCP when we want to expose capabilities from an application or service to compatible AI clients.

For example:

```text
Marketplace MCP Server:
    get_all_products
    update_product
    search_products
    get_product_details
    get_order_details
    check_inventory
```

It is particularly useful when multiple agents or AI clients need to reuse the same integrations.

---

# PART 8 – OUR CURRENT PROJECT STRUCTURE

## 34. Folder structure

Our project currently follows this structure:

```text
marketplace-ai/
│
├── .venv/
│
├── .vscode/
│
├── marketplace_agent/
│   │
│   ├── .adk/
│   │
│   ├── .env
│   ├── .gitignore
│   ├── __init__.py
│   ├── agent.py
│   │
│   ├── embedding_service.py
│   ├── ingestion.py
│   ├── knowledge_search.py
│   ├── pdf_processor.py
│   ├── qdrant_connection.py
│   │
│   ├── test_embedding.py
│   ├── test_knowledge_search.py
│   └── upload_api.py
│
├── mcp_servers/
│   │
│   ├── __init__.py
│   └── marketplace_server.py
│
├── pyproject.toml
│
├── uv.lock
│
└── test_mcp.py
```

### Responsibilities of our files

| File | Responsibility |
|---|---|
| `agent.py` | Defines the root ADK agent and its tools |
| `embedding_service.py` | Loads embedding model and generates vectors |
| `ingestion.py` | Processes and stores knowledge in Qdrant |
| `knowledge_search.py` | Retrieves relevant knowledge from Qdrant |
| `pdf_processor.py` | Extracts content from PDFs |
| `qdrant_connection.py` | Establishes Qdrant connection |
| `test_embedding.py` | Tests embedding generation |
| `test_knowledge_search.py` | Tests retrieval |
| `upload_api.py` | Handles document upload functionality |
| `marketplace_server.py` | Exposes marketplace operations through MCP |
| `test_mcp.py` | Tests MCP client/server communication |

---

# PART 9 – HOW EVERYTHING WORKS TOGETHER

## 35. Example 1: User asks about return policy

User:

```text
What is the return policy for electronics?
```

Flow:

```text
User
 |
 v
Root Agent
 |
 v
Nemotron through LiteLLM
 |
 v
Agent identifies knowledge question
 |
 v
general_knowledge tool
 |
 v
Sentence Transformer
 |
 v
Query embedding
 |
 v
Qdrant
 |
 v
Relevant documents
 |
 v
Agent receives retrieved content
 |
 v
Nemotron generates answer
 |
 v
User
```

This is RAG.

The model generates the answer using retrieved context.

## 36. Example 2: User asks for all products

User:

```text
Show me all available products.
```

Flow:

```text
User
 |
 v
Root Agent
 |
 v
Nemotron
 |
 v
Agent selects get_all_products
 |
 v
McpToolset
 |
 v
MCP Client
 |
 v
MCP Server
 |
 v
httpx
 |
 v
Spring Boot GET /api/products
 |
 v
Marketplace Database
 |
 v
Product JSON
 |
 v
MCP Server
 |
 v
MCP Client
 |
 v
Nemotron
 |
 v
User response
```

This is live tool calling.

The product information comes from the backend, not from the LLM's pretrained knowledge.

## 37. Example 3: User asks to update a product

User:

```text
Update iPhone 20 Pro price to 210000.
```

Flow:

```text
User
 |
 v
Root Agent
 |
 v
Nemotron
 |
 v
get_all_products
 |
 v
Find product ID
 |
 v
Ask user for confirmation
 |
 v
User confirms
 |
 v
update_product
 |
 v
MCP Server
 |
 v
Spring Boot PUT /api/products/{id}
 |
 v
Database update
 |
 v
Success response
 |
 v
Agent confirms the update
```

Important:

The LLM decides which tool is appropriate, but the backend remains responsible for business validation and authorization.

---

# PART 10 – IMPORTANT DISTINCTIONS

## 38. Qdrant vs Sentence Transformers

| Sentence Transformers | Qdrant |
|---|---|
| Generates embeddings | Stores embeddings |
| Converts text to vectors | Searches vectors |
| Machine-learning library | Vector database |
| Runs embedding model | Runs retrieval queries |

They work together.

## 39. RAG vs MCP

| RAG | MCP |
|---|---|
| Retrieves relevant information | Connects AI to tools and context |
| Usually searches a knowledge base | Discovers and invokes capabilities |
| Uses embeddings and retrieval | Uses standardized protocol messages |
| Useful for documentation | Useful for external operations |

Examples:

```text
"What is our return policy?"
    -> RAG

"Show me current products."
    -> MCP

"Update product price."
    -> MCP
```

## 40. ADK vs LiteLLM

| Google ADK | LiteLLM |
|---|---|
| Agent framework | Model-provider integration |
| Manages agent behavior | Connects to LLM providers |
| Manages tool orchestration | Sends model requests |
| Supports sub-agents | Supports different model providers |

ADK manages the agent.

LiteLLM connects the agent to the model.

## 41. FastAPI vs MCP

| FastAPI | MCP |
|---|---|
| Web API framework | Protocol for AI integrations |
| Exposes HTTP endpoints | Exposes tools, resources, prompts |
| Used by general applications | Used by MCP-compatible AI clients |
| Defines REST APIs | Defines standardized AI client/server communication |

We can use both in the same system.

For example:

```text
Spring Boot
    |
    v
FastAPI AI Gateway
    |
    v
Google ADK
    |
    v
MCP Client
    |
    v
MCP Server
```

---

# PART 11 – PRODUCTION ARCHITECTURE AND NEXT STEPS

## 42. What should we improve before production?

Our current setup is a development integration.

For production, we need to address:

### Security

- Store API keys in a secret manager.
- Avoid static shared user JWTs.
- Enforce user-level authorization.
- Validate tool inputs.
- Require confirmation for sensitive operations.
- Audit product changes.
- Protect MCP transport connections.

### Reliability

- Add timeouts.
- Add bounded retries.
- Handle provider rate limits.
- Handle MCP server failures.
- Handle Qdrant unavailability.
- Implement graceful error handling.

### RAG quality

- Improve chunking.
- Add metadata filters.
- Tune top-K retrieval.
- Evaluate relevance.
- Add hybrid search where useful.
- Track source document versions.
- Prevent duplicate ingestion.

### Agent quality

- Write clear agent instructions.
- Register only required tools.
- Validate tool results.
- Prevent hallucinated product details.
- Add conversation/session management.
- Add evaluation tests.

### Observability

Track:

- Model latency.
- Token usage.
- Model errors.
- Tool calls.
- MCP execution time.
- Qdrant query latency.
- Retrieval scores.
- User request IDs.

---

## 43. Recommended next development steps

The following is the logical progression for our marketplace AI project.

### Step 1: Complete marketplace MCP tools

```text
get_all_products
get_product_by_id
search_products
update_product
create_product
delete_product
```

Implement authorization and confirmation requirements for mutations.

### Step 2: Improve RAG

```text
PDF ingestion
Chunking
Metadata
Hybrid search
Relevance filtering
Source citations
```

### Step 3: Add user-specific memory

Separate:

```text
Shared marketplace knowledge
Private user memory
Conversation history
```

Ensure private information is filtered by authenticated user identity.

### Step 4: Add FastAPI gateway

Expose the AI assistant to Spring Boot through an HTTP API.

Example:

```text
POST /api/ai/chat
```

### Step 5: Integrate Spring Boot authentication

The Spring Boot backend should authenticate the user and securely propagate the user's identity and authorization context.

### Step 6: Add multi-agent architecture

Potential agents:

```text
Root Agent
    |
    +-- Product Agent
    |
    +-- Order Agent
    |
    +-- Inventory Agent
    |
    +-- Customer Support Agent
```

Each agent can have its own instructions and tools.

### Step 7: Add evaluation and monitoring

Test:

- Correct tool selection.
- Correct product information.
- RAG retrieval accuracy.
- Tool failure handling.
- Authorization.
- Response latency.
- Model cost.

---

# PART 12 – COMMAND CHEAT SHEET

## Project setup

```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Verify uv
uv --version

# Check Python versions
uv python list

# Create project
uv init --python 3.13.7 marketplace-ai

# Enter project
cd marketplace-ai

# Install ADK
uv add google-adk

# Install ADK extensions
uv add "google-adk[extensions]"

# Install other dependencies
uv add qdrant-client
uv add sentence-transformers
uv add httpx
uv add python-dotenv
uv add "mcp>=1,<2"
```

## Environment

```bash
# Activate virtual environment
source .venv/bin/activate

# Deactivate virtual environment
deactivate

# Run Python through uv
uv run python main.py

# Install dependencies from project configuration
uv sync
```

## Package management

```bash
# Add package
uv add package-name

# Remove package
uv remove package-name

# List packages
uv pip list

# Show dependency tree
uv tree

# Update lock file
uv lock --upgrade
```

## ADK

```bash
# Run agent in terminal
uv run adk run marketplace_agent

# Start ADK web interface
uv run adk web
```

## Qdrant

```text
Dashboard:
http://localhost:6333/dashboard

HTTP:
http://localhost:6333

gRPC:
localhost:6334
```

## Spring Boot

```text
Backend:
http://localhost:8080

Get products:
GET /api/products

Update product:
PUT /api/products/{productId}
```

## MCP

```bash
# Test MCP client/server
uv run python test_mcp.py

# Run ADK with MCP integration
uv run adk web
```

---

# PART 13 – REVISION CHECKLIST

Use this checklist to confirm that you understand the complete stack.

## Python and uv

- [ ] What is uv?
- [ ] Why do we need a virtual environment?
- [ ] What happens when we activate `.venv`?
- [ ] What is `pyproject.toml`?
- [ ] What is `uv.lock`?
- [ ] Difference between `uv add` and `uv sync`?
- [ ] Why should `.venv` not be committed?

## ADK and LiteLLM

- [ ] What is an AI agent?
- [ ] What is a root agent?
- [ ] What is the difference between tools and sub-agents?
- [ ] What is LiteLLM?
- [ ] How does ADK communicate with NVIDIA NIM?
- [ ] What is temperature?
- [ ] What is top_p?
- [ ] What are completion tokens?
- [ ] What is exponential backoff?
- [ ] Why should retries be bounded?

## Qdrant and RAG

- [ ] What is RAG?
- [ ] What is a vector database?
- [ ] What is a collection?
- [ ] What is a point?
- [ ] What is an embedding?
- [ ] What are vector dimensions?
- [ ] What is cosine similarity?
- [ ] What is top-K retrieval?
- [ ] What is a payload?
- [ ] What is a payload index?
- [ ] What is metadata filtering?
- [ ] What is hybrid search?
- [ ] What is document chunking?
- [ ] Why do we need chunk overlap?

## Sentence Transformers

- [ ] What is Sentence Transformers?
- [ ] What does an embedding model do?
- [ ] What is the output of `model.encode()`?
- [ ] Why must vector dimensions match?
- [ ] Why must ingestion and query embeddings use compatible models?
- [ ] Why do E5 models use query and passage prefixes?

## MCP

- [ ] What is MCP?
- [ ] What is an MCP Host?
- [ ] What is an MCP Client?
- [ ] What is an MCP Server?
- [ ] What is FastMCP?
- [ ] What does `@mcp.tool()` do?
- [ ] What is STDIO transport?
- [ ] What is Streamable HTTP?
- [ ] What does `list_tools()` do?
- [ ] What does `call_tool()` do?
- [ ] What is `McpToolset`?
- [ ] How does ADK discover MCP tools?
- [ ] What are MCP resources?
- [ ] What are MCP prompts?
- [ ] How should MCP tools handle authorization?

---

# FINAL MENTAL MODEL

Remember these six responsibilities:

1. **uv** manages our Python project and dependencies.
2. **Google ADK** manages the AI agent and its tools.
3. **LiteLLM** connects the agent to the selected LLM provider.
4. **Sentence Transformers** converts text into embeddings.
5. **Qdrant** stores and retrieves semantically similar information.
6. **MCP** connects our agent to external capabilities such as the Spring Boot marketplace APIs.

And the overall distinction:

```text
LLM:
    Understands and generates language.

ADK:
    Orchestrates the agent.

LiteLLM:
    Connects to the model provider.

RAG:
    Retrieves relevant knowledge.

Sentence Transformers:
    Generates embeddings.

Qdrant:
    Stores and searches vectors.

MCP:
    Exposes external tools and context.

Spring Boot:
    Owns marketplace business logic and data.
```

**Most important architectural principle:**

The LLM should decide what to do, but the actual business data, authorization, validation, and state changes must remain controlled by our backend services.