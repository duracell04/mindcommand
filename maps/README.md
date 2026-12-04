# Knowledge map

[knowledge-graph.json](knowledge-graph.json) is a small, manually maintained graph. Nodes identify canonical documents, related public projects and research references. Each edge records whether it represents a documented design relation, literature-informed interpretation or proposed connection.

The document named by a node owns its narrative. The graph is an index; it does not replace the source text.

```mermaid
flowchart TD
    M["MindCommand method"] -->|"produces observations"| R["Review and learning"]
    R -->|"informs revision"| D["DIN adaptive planning"]
    D -->|"proposes next intent"| M
    E["Research evidence"] -.->|"informs design"| M
    G["GONI blueprint"] -.->|"possible integration"| D
```

The dashed relationships are conceptual. The diagram does not indicate implemented software integration or validated efficacy.

Graph fields: `schema_version`, `updated`, `relation_types`, `nodes`, `edges`. Each node has a unique `id`, `type`, `label`, `status`, and either a repository-relative `path` or public `url`. Edges identify `from`, `relation`, `to`, `status` and `rationale`.

