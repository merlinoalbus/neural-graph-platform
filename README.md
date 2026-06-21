# Neural Graph Platform - Base Template

Base repository for MCP-accessible Neo4j knowledge graphs. It is designed to be cloned and specialized for projects such as novels, trilogies, Jira/Confluence knowledge bases, or other graph-backed memories.

The base contains only the generic runtime:

- MCP HTTP/SSE server.
- Neo4j-backed graph store.
- Generic `kg_*` tools for nodes, edges, assets, recall, audit, repair, and document ingestion.
- Docker Compose stack for Portainer on NAS.
- GitHub Actions build and publish to GHCR.

Project-specific extraction rules, domain ontology, and additional tools belong in downstream clones.

## Layout

```text
mcp-server/              TypeScript MCP server
mcp-server/src/graph/    Neo4j store and relation ontology
mcp-server/src/tools/    MCP tool registrations
Dockerfile.mcp           MCP production image
docker-compose.yml       Portainer stack template
docs/SPECIALIZE.md       How to create project-specific clones
```

## Local Development

```bash
cd mcp-server
npm ci
npm run typecheck
npm test
npm run dev
```

The MCP endpoint is available at:

```text
http://localhost:3002/mcp
```

For a full local stack:

```bash
cp .env.example .env
# edit NEO4J_PASSWORD and NAS_PROJECT_PATH
docker compose up -d
```

## Deployment Model

Pushes to `main` build and publish:

```text
ghcr.io/merlinoalbus/neural-graph-platform-mcp:latest
ghcr.io/merlinoalbus/neural-graph-platform-mcp:<commit-sha>
```

Portainer runs:

- `neural_mcp`
- `neural_neo4j`
- `watchtower`

Neo4j Bolt is not exposed to the public host. The MCP container reaches Neo4j on the internal Docker network at `bolt://neural_neo4j:7687`.

## Core MCP Tools

Diagnostics:

- `ping`
- `get_server_status`
- `list_mcp_capabilities`

Knowledge graph:

- `kg_add_node`, `kg_upsert_node`, `kg_upsert_nodes`, `kg_update_node`, `kg_delete_node`
- `kg_link`, `kg_link_bulk`, `kg_unlink`
- `kg_attach_asset`
- `kg_get_node`, `kg_search`, `kg_neighbors`, `kg_recall`, `kg_stats`
- `kg_audit_global`, `kg_repair`
- `kg_ingest_document`, `kg_get_document_chunks`, `kg_list_documents`

## Smoke Test

With the stack running:

```bash
cd mcp-server
MCP_URL=http://localhost:3002 npm run smoke
```

The smoke test initializes MCP, lists tools, calls diagnostics, writes two test nodes, links them, ingests a small document, recalls it, and reads stats.
