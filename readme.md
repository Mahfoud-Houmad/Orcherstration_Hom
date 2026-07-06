# Orchestration Homework
## Overview
This repository contains the homework for **Module 3: AI Orchestration with Kestra** from the LLM Zoomcamp.
It demonstrates:
- Context engineering
- RAG vs non-RAG workflows
- AI agents with Kestra
- Token usage tracking
- Multi-agent workflows
- Deterministic vs agent-based orchestration

---
# Project Structure
``` text
.
├── flows/
│   ├── 1_chat_without_rag.yaml
│   ├── 2_chat_with_rag.yaml
│   ├── 3_rag_with_websearch.yaml
│   ├── 4_simple_agent.yaml
│   ├── 5_web_research_agent.yaml
│   └── 6_multi_agent_research.yaml
│
├── docker-compose.yml
├── .gitignore
└── README.md
```
---

#  Requirements

Before running this project, make sure you have:

- Docker + Docker Compose installed
- API keys:
  - Google Gemini API key
  - OpenAI API key (optional for some flows)
  - Tavily API key (for web search flows)

---

#  How to Run Kestra

## 1. Start Kestra

```bash
docker compose up -d
```
Then open:
```text
http://localhost:8080
```
## 1. Set  API KEYS
```bash
export GEMINI_API_KEY="your-key"
export SECRET_GEMINI_API_KEY=$(echo -n $GEMINI_API_KEY | base64)

export SECRET_OPENAI_API_KEY=$(echo -n "your-openai-key" | base64)
export SECRET_TAVILY_API_KEY=$(echo -n "your-tavily-key" | base64)
```
Then restart:

```bash
docker compose up -d
```

## 3. Import Flows into Kestra

``` bash
# Adjust username and password to match your Kestra setup

curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/1_chat_without_rag.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/2_chat_with_rag.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/3_rag_with_websearch.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/4_simple_agent.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/5_web_research_agent.yaml
curl -X POST -u 'admin@kestra.io:Admin1234!' http://localhost:8080/api/v1/flows/import -F fileUpload=@flows/6_multi_agent_research.yaml
```

# Running Flows
After importing:

1. Open Kestra UI:
```bash 
http://localhost:8080
```
2. Go to namespace: zoomcamp
3. Select a flow
4. Click Execute
5. Review:
   - Execution Logs
   - Outputs
   - Token Usage
   - Generated Files



#  Technologies Used

| Technology | Purpose |
|------------|---------|
| Kestra | Workflow orchestration |
| Docker & Docker Compose | Local deployment |
| PostgreSQL | Kestra metadata storage |
| Google Gemini | LLM provider |
| Tavily | Web Search (RAG) |


