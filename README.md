# BigQuery Data Agent on Cloud Run

A conversational data-analyst agent that answers natural-language questions about a BigQuery dataset. Built with Google's **Agent Development Kit (ADK)**, powered by **Gemini**, and grounded in live data through the **BigQuery MCP Server**, all deployed as a serverless service on **Cloud Run**.

Ask it something like:

> "We have budget for 3 coffee trucks. We want to find the best Citi Bike stations to place our coffee trucks."

...and the agent will explore the dataset's schema, write and dry-run its own SQL, query BigQuery, and return a reasoned recommendation.

## How it works

The agent never has the data schema hard-coded. On every run it introspects the dataset live via MCP tools, verifies its assumptions with real queries, and only then writes the SQL needed to answer the question.

```mermaid
flowchart LR
    U["User"] -->|"asks a question"| A

    subgraph CR["Cloud Run"]
        A["ADK Agent\n(LlmAgent)"]
    end

    A -->|"reasoning"| G["Gemini\n(Agent Platform)"]
    A -->|"MCP: list_table_ids\nget_table_info\nexecute_sql_readonly"| M["BigQuery MCP Server"]
    M --> B[("BigQuery\nbigquery-public-data.new_york_citibike")]

    G -.->|"generates plan + SQL"| A
    B -->|"query results"| M
    M -->|"schema + data"| A
    A -->|"answer"| U
```

**Request flow:** the agent authenticates to the BigQuery MCP Server using its own Application Default Credentials (ADC), so no separate API key or service-account file is needed. It always inspects the dataset first, verifies column types and value sets with real queries, then plans and dry-runs SQL before executing it read-only against BigQuery.

## Tech stack

| Layer | Tool |
|---|---|
| Agent framework | [Agent Development Kit (ADK)](https://adk.dev/) |
| Model | Gemini, via Agent Platform |
| Data access | [BigQuery MCP Server](https://docs.cloud.google.com/bigquery/docs/use-bigquery-mcp) (Model Context Protocol) |
| Data source | `bigquery-public-data.new_york_citibike` (public BigQuery dataset) |
| Hosting | Google Cloud Run (serverless, containerized) |
| Local dev / debugging | `adk web` : ADK's built-in interactive UI |

## Key design points

- **Read-only by design.** The MCP toolset is scoped to `get_dataset_info`, `list_table_ids`, `get_table_info`, and `execute_sql_readonly`. The agent can inspect and query data but never modify it.
- **No hardcoded schema assumptions.** The system prompt explicitly instructs the agent to verify column types, dimensions, and joinability by querying the data first, rather than relying on prior knowledge.
- **Identity-based auth.** The agent authenticates to the MCP server using Application Default Credentials refreshed on demand, instead of static secrets.
- **Serverless deployment.** `adk deploy cloud_run` packages and ships the agent as a Cloud Run service in one command, optionally with a built-in web UI for demos.

## Project structure

```
data_agent/
├── __init__.py       # exposes the agent module
├── agent.py           # LlmAgent definition, MCP toolset, system instructions
└── requirements.txt   # google-adk, mcp
```

---

## Full setup, from a blank Google Cloud project

Everything below is the exact sequence used to build and deploy this agent, in order. All of it can be run from Cloud Shell.

### 1. Configure the project and region

```bash
# set the project
gcloud config set project YOUR_PROJECT_ID

# set Cloud Run region
gcloud config set run/region CLOUD-RUN-REGION
```

Replace `YOUR_PROJECT_ID` with your Google Cloud project ID, and `CLOUD-RUN-REGION` with one of the [regions supported by Cloud Run](https://docs.cloud.google.com/run/docs/locations).

### 2. Set environment variables

Save this as `env.sh` and run `source env.sh` whenever your Cloud Shell session resets. **Do not commit `env.sh` to version control**, it can end up holding project-specific values you don't want public.

```bash
# Cloud Project Id and Cloud Run region
export GOOGLE_CLOUD_PROJECT="${GOOGLE_CLOUD_PROJECT:-$(gcloud config get-value project -q)}"
export GOOGLE_CLOUD_REGION="${GOOGLE_CLOUD_REGION:-$(CR_REGION=$(gcloud config get-value run/region -q 2>/dev/null); echo "${CR_REGION:-us-central1}")}"

# Gemini API in Agent Platform
export GOOGLE_GENAI_USE_ENTERPRISE="True"   # Use Agent Platform
export GOOGLE_CLOUD_LOCATION="global"        # Use global Gemini API endpoint
```

### 3. Enable required APIs

API changes may take 2-3 minutes to take effect.

```bash
gcloud services enable --project "${GOOGLE_CLOUD_PROJECT}" \
    run.googleapis.com \
    cloudbuild.googleapis.com \
    artifactregistry.googleapis.com \
    bigquery.googleapis.com \
    aiplatform.googleapis.com
```

### 4. Create the project structure

```bash
mkdir data_agent
```

```
data_agent/
    agent.py
```

### 5. `data_agent/agent.py` — the agent itself

```python
import os

from google.adk.agents import LlmAgent
from google.adk.tools.mcp_tool.mcp_toolset import McpToolset
from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams

import google.auth
from google.auth.transport.requests import Request

# Fetch Application Default Credentials (ADC)
# to use as agent's own identity for accessing BigQuery MCP Server
_application_default_credentials, project_id = google.auth.default()
_request = Request()
_application_default_credentials.refresh(_request)

# Retrieve Google Cloud project to use.
project_id = os.getenv("GOOGLE_CLOUD_PROJECT", project_id)
if not project_id:
    raise ValueError("GOOGLE_CLOUD_PROJECT environment variable is not set.")

# Builds authentication headers for MCP Server requests,
# and refreshes credentials if needed.
def _adc_auth_header_provider(context = None) -> dict[str, str]:
    if not _application_default_credentials.valid:
        _application_default_credentials.refresh(_request)

    return {
        "Authorization": f"Bearer {_application_default_credentials.token}",
        "x-goog-user-project": project_id
    }

# Initialize the MCP Toolset with the connection parameters
bigquery_toolset = McpToolset(
    connection_params=StreamableHTTPConnectionParams(
        url="https://bigquery.googleapis.com/mcp",
        tool_filter=[
            'get_dataset_info',
            'list_table_ids',
            'get_table_info',
            # Using readonly is a security measure to prevent accidental data modification.
            'execute_sql_readonly',
        ]
    ),
    header_provider=_adc_auth_header_provider # Auth header provider function
)

# Configure the agent

system_instruction = f"""
You are a helpful assistant that can answer questions about data in BigQuery.
To answer the user's question, use data you have access to by using tools `list_table_ids` and `get_table_info`.
Your data is in `bigquery-public-data.new_york_citibike` dataset (Citi Bike trips and stations in the NYC area.)

Plan of action:
0. ALWAYS start by analyzing dataset.
1. Analyze your data, investigate schema and dimensions by querying distrinct values of columns using `execute_sql_readonly`.
   Output information about tables, columns, their data types and sets of values (for dimensions).
   Note which columns can be joined or used in aggregations/filters, and what type conversion may be needed for joining or aggregating.
   DO NOT MAKE ASSUMPTIONS ABOUT DATA (structure, type, values, relationships) BASED ON YOUR PRIOR KNOWLEDGE. ALWAYS VERIFY YOUR ASSUMPTIONS.
2. Understand and interpret the user's question.
3. Formulate a plan to answer the user's question.
4. Write a SQL query to retrieve relevant data in necessary form.
   This is where you must pay extra attention to column types and dimensions' sets of values.
5. Retrieve data by generating BigQuery SQL and using `execute_sql_readonly`.
   Always use Dry Run to verify SQL correctness.
   Use `{project_id}` to run BigQuery queries (`project_id` parameter of `execute_sql_readonly`).

Do not use LaTeX in your responses. When giving a final answer, use Markdown.
"""

root_agent = LlmAgent(
    model="gemini-3.6-flash",
    name="data_agent",
    instruction=system_instruction,
    description="A helpful assistant that can answer questions using NYC Citibike data.",
    tools=[bigquery_toolset]
)
```

### 6. `__init__.py` and `requirements.txt`

ADK requires both for deployment: `__init__.py` imports the agent module, and `requirements.txt` lists the Python dependencies.

```bash
echo "from . import agent" > data_agent/__init__.py
echo -e "google-adk==2.4.*\nmcp==1.29.*" > data_agent/requirements.txt
```

Final structure:

```
data_agent/
    __init__.py
    agent.py
    requirements.txt
```

### 7. Try it locally with `adk web`

`adk web` launches ADK's built-in interactive web UI for quick, local testing and not meant for production, but the fastest way to try the agent.

```bash
uv tool run --with "mcp==1.29.*" --from "google-adk[mcp]==2.4.*" adk web --allow_origins="*" --port 8080 .
```

Open `http://localhost:8080` (in Cloud Shell, use the Web Preview button → "Preview on port 8080"), then ask the agent:

```text
What data do you have?
```

It will use the BigQuery MCP tools to explore the Citibike dataset and summarize the available tables and fields.

### 8. Deploy to Cloud Run

```bash
uv tool run --from google-adk==2.4.0 \
  adk deploy cloud_run \
      --with_ui \
      --project $GOOGLE_CLOUD_PROJECT \
      --region $GOOGLE_CLOUD_REGION \
      --service_name bq-data-agent \
      --app_name data_agent \
      data_agent \
      -- \
      --allow-unauthenticated \
      --max-instances 1 \
      --labels dev-tutorial=codelab-cloud-run-adk-gemini-bq-mcp \
      --set-env-vars GOOGLE_GENAI_USE_ENTERPRISE=True,GOOGLE_CLOUD_PROJECT=${GOOGLE_CLOUD_PROJECT},GOOGLE_CLOUD_LOCATION=${GOOGLE_CLOUD_LOCATION}
```

This single command builds the container, pushes it to Artifact Registry, and deploys it to Cloud Run which will complete with the ADK web UI (`--with_ui`) for live demos.

### 9. Try the deployed agent

Get the live service URL:

```bash
gcloud run services describe bq-data-agent \
  --project $GOOGLE_CLOUD_PROJECT \
  --region $GOOGLE_CLOUD_REGION \
  --format 'value(status.url)'
```

Open that URL and ask the agent to reason over the data:

```text
We have budget for 3 coffee trucks.
We want to find the best city bike stations to place our coffee trucks.
```

The agent explores the Citibike dataset with the BigQuery MCP server, runs a few SQL queries, and returns a list of 3 recommended stations.

---

## What this project demonstrates

- Wiring an LLM agent to a governed, read-only data source over MCP instead of custom tool-calling glue code.
- Using identity-based (ADC) authentication between an agent and a managed MCP server, with no long-lived secrets.
- Shipping an agentic application as a stateless, autoscaling Cloud Run service with a single CLI command.

## Credit

Built by following Google's [*Build and deploy a data agent with ADK, Gemini, and BigQuery MCP on Cloud Run*](https://codelabs.developers.google.com/codelabs/cloud-run/cloud-run-adk-gemini-bq-mcp) codelab.
