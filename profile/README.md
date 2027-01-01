# Oparel

**An open-source, file-first operational graph for data engineers.**

Oparel maps heterogeneous data estates (databases, warehouses, lakehouses, BI models, and ETL pipelines) into a local, versionable graph with automated discovery, human-reviewed semantics, SQL and data lineage, and evidence-based retrieval for coding agents and engineers.

## Repositories

| Repository | Description |
| --- | --- |
| [oparel/oparel](https://github.com/oparel/oparel) | Core CLI, Python SDK, MCP server, and local graph browser |
| [oparel/oparel-hub](https://github.com/oparel/oparel-hub) | Optional connectors, static lineage analyzers, and local retrieval plugins |

## Principles

- **Local-first & file-first:** Minimal infrastructure — plain `.oparel` project state that works offline and in Git.
- **Metadata over existing objects:** Source systems own the data and calculation logic; Oparel records structure, lineage, evidence, and human-validated meaning.
- **Vendor independent:** Interoperable across SQL databases, lakehouses, semantic layers, and coding agents.

Website: [oparel.dev](https://oparel.dev)
