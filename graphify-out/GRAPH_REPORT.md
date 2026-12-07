# Graph Report - Nová složka  (2026-12-07)

## Corpus Check
- Corpus is ~205 words - fits in a single context window. You may not need a graph.

## Summary
- 14 nodes · 15 edges · 4 communities (3 shown, 1 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 1 edges (avg confidence: 0.95)
- Token cost: 66,207 input · 0 output

## Community Hubs (Navigation)
- MCP Server Config
- Unreal Revision Control
- Project Fork Setup
- SKVT Course Context

## God Nodes (most connected - your core abstractions)
1. `skvt_projekt` - 6 edges
2. `Game design pro začátečníky (online course, skvt.cz)` - 3 edges
3. `Unreal Engine Revision Control (git provider)` - 3 edges
4. `Lekce 2: Úvod do Unreal Engine a jiných nástrojů` - 2 edges
5. `Unreal Engine 5.2+` - 2 edges
6. `git` - 2 edges
7. `GitHub Desktop` - 2 edges
8. `Fork and clone setup workflow` - 2 edges
9. `unreal-mcp` - 1 edges
10. `caveman-docs` - 1 edges

## Surprising Connections (you probably didn't know these)
- `skvt_projekt` --references--> `Game design pro začátečníky (online course, skvt.cz)`  [EXTRACTED]
  README.md → README.md  _Bridges community 2 → community 3_
- `skvt_projekt` --references--> `git`  [EXTRACTED]
  README.md → README.md  _Bridges community 2 → community 1_

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Project setup toolchain** — readme_unreal_engine_5_2, readme_git, readme_github_desktop, readme_revision_control [EXTRACTED 1.00]

## Communities (4 total, 1 thin omitted)

### Community 0 - "MCP Server Config"
Cohesion: 0.50
Nodes (3): caveman-docs, graphify, unreal-mcp

### Community 1 - "Unreal Revision Control"
Cohesion: 0.50
Nodes (3): git, Unreal diff tool, Unreal Engine 5.2+

### Community 3 - "SKVT Course Context"
Cohesion: 0.67
Nodes (3): Game design pro začátečníky (online course, skvt.cz), Lekce 2: Úvod do Unreal Engine a jiných nástrojů, skvt.cz

## Knowledge Gaps
- **2 isolated node(s):** `skvt.cz`, `Unreal diff tool`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 5 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `skvt_projekt` connect `Project Fork Setup` to `Unreal Revision Control`, `SKVT Course Context`?**
  _High betweenness centrality (0.340) - this node is a cross-community bridge._
- **What connects `skvt.cz`, `Unreal diff tool` to the rest of the system?**
  _2 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Game design pro začátečníky (online course, skvt.cz)` connect `SKVT Course Context` to `Project Fork Setup`?**
  _High betweenness centrality (0.103) - this node is a cross-community bridge._