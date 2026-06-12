# Sales Report RAG

This project is a small RAG-style sales analytics assistant built with Node.js, Fastify, LangChain/LangGraph, and Neo4j.

It accepts a natural-language question such as "Which courses are commonly bought together?" and uses a graph workflow to:

- extract and understand the user question,
- generate Cypher queries for a Neo4j knowledge graph,
- execute and validate those queries,
- correct invalid Cypher when needed,
- return a final analytical answer in natural language.

## What the project does

The API exposes a POST endpoint at `/sales` that receives a question and returns:

- `answer`: the final analytical response,
- `followUpQuestions`: suggested follow-up questions,
- `query`: the generated Cypher query (when available),
- `error`: any error message if the flow fails.

This makes it suitable for exploring sales data, course purchasing patterns, student progress, and related reporting questions through plain English.

## Technologies used

- Node.js 24+
- TypeScript
- Fastify for the HTTP API
- LangChain and LangGraph for the reasoning and query workflow
- Neo4j for the graph database
- OpenRouter for LLM access
- Docker Compose for local Neo4j infrastructure

## Project structure

- `src/` — application source code
  - `index.ts` — starts the Fastify server and runs a sample request
  - `server.ts` — HTTP endpoint implementation for `/sales`
  - `config.ts` — runtime configuration and model settings
  - `graph/` — LangGraph workflow definition and nodes
    - `factory.ts` — builds the graph and services
    - `graph.ts` — state graph orchestration
    - `nodes/` — question extraction, planning, query generation, execution, correction, and answer generation
  - `services/` — Neo4j and OpenRouter integrations
- `data/` — seed scripts and sample course data
  - `seed.ts` — entry point for database seeding
  - `seedHelpers.ts` — populates Neo4j with synthetic sales and progress data
  - `courses.json` — initial course catalog used for the dataset
- `storage/neo4j/` — local Docker volume for Neo4j data, logs, plugins, and imports
- `docker-compose.yaml` — Neo4j container setup
- `langgraph.json` — LangGraph runtime configuration

## Prerequisites

Before running the project, make sure you have:

- Node.js 24.10.0 or newer
- npm
- Docker and Docker Compose
- An OpenRouter API key

## Environment configuration

Create a `.env` file in the project root with the required environment variable:

```bash
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

The application uses Node's built-in environment loading via the existing scripts.

## Build and run

### 1. Install dependencies

```bash
npm install
```

### 2. Start the Neo4j infrastructure

```bash
npm run docker:infra:up
```

This starts the Neo4j database defined in `docker-compose.yaml`.

### 3. Seed the database with sample data

```bash
npm run seed
```

This populates Neo4j with synthetic course, student, purchase, and progress records.

### 4. Start the application

For development mode:

```bash
npm run dev
```

For a standard start:

```bash
npm start
```

The server will run on:

```text
http://localhost:4000
```

### 5. Call the API

Example request:

```bash
curl -X POST http://localhost:4000/sales \
  -H "Content-Type: application/json" \
  -d '{"question":"Which courses are commonly bought together?"}'
```

You should receive a JSON response containing the generated answer and related metadata.

## Additional useful commands

- `npm run docker:infra:down` — stop the Neo4j container
- `npm run docker:infra:cleanup` — remove the Neo4j container and local storage data
- `npm run docker:infra:logs` — follow Neo4j logs
- `npm run langgraph:serve` — start the LangGraph development server

## Notes

- This project uses a local Neo4j instance by default, with the connection configured in `src/config.ts`.
- There is no separate TypeScript build step in the current setup; the application runs directly with Node using the existing scripts.
