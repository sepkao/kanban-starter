# Graph Report - .  (2026-06-15)

## Corpus Check
- Corpus is ~1,136 words - fits in a single context window. You may not need a graph.

## Summary
- 27 nodes · 29 edges · 5 communities
- Extraction: 62% EXTRACTED · 38% INFERRED · 0% AMBIGUOUS · INFERRED: 11 edges (avg confidence: 0.93)
- Token cost: 4,000 input · 1,500 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Project Configuration|Project Configuration]]
- [[_COMMUNITY_Card Retrieve and Delete|Card Retrieve and Delete]]
- [[_COMMUNITY_Card Move Feature|Card Move Feature]]
- [[_COMMUNITY_Card Creation|Card Creation]]

## God Nodes (most connected - your core abstractions)
1. `load()` - 5 edges
2. `cards` - 4 edges
3. `scripts` - 3 edges
4. `GET /api/cards` - 3 edges
5. `POST /api/cards` - 3 edges
6. `PATCH /api/cards/:id/move` - 3 edges
7. `Test: PATCH /api/cards/:id/move` - 3 edges
8. `addCard()` - 3 edges
9. `move()` - 3 edges
10. `Workshop Lab Deliverables` - 3 edges

## Surprising Connections (you probably didn't know these)
- `addCard()` --semantically_similar_to--> `Test: POST /api/cards`  [INFERRED] [semantically similar]
  public/index.html → test/cards.test.js
- `move()` --semantically_similar_to--> `Test: PATCH /api/cards/:id/move`  [INFERRED] [semantically similar]
  public/index.html → test/cards.test.js
- `load()` --references--> `GET /api/cards`  [INFERRED]
  public/index.html → server.js
- `addCard()` --references--> `POST /api/cards`  [INFERRED]
  public/index.html → server.js
- `del()` --references--> `DELETE /api/cards/:id`  [INFERRED]
  public/index.html → server.js

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Kanban API Endpoints** — server_get_api_cards, server_post_api_cards, server_delete_api_cards, server_patch_api_cards_move [EXTRACTED 1.00]
- **Kanban API Tests** — test_cards_test_get_api_cards, test_cards_test_post_api_cards, test_cards_test_patch_api_cards_move [EXTRACTED 1.00]
- **Kanban Frontend Actions** — public_index_load, public_index_addcard, public_index_del, public_index_move [EXTRACTED 1.00]

## Communities (5 total, 0 thin omitted)

### Community 0 - "Project Configuration"
Cohesion: 0.22
Nodes (8): dependencies, express, name, scripts, dev, test, type, version

### Community 1 - "Card Retrieve and Delete"
Cohesion: 0.25
Nodes (7): del(), load(), app, cards, DELETE /api/cards/:id, GET /api/cards, Test: GET /api/cards

### Community 2 - "Card Move Feature"
Cohesion: 0.60
Nodes (5): move(), Workshop: From Vibe Coding to Agentic Engineering, Workshop Lab Deliverables, PATCH /api/cards/:id/move, Test: PATCH /api/cards/:id/move

### Community 3 - "Card Creation"
Cohesion: 1.00
Nodes (3): addCard(), POST /api/cards, Test: POST /api/cards

## Knowledge Gaps
- **9 isolated node(s):** `name`, `version`, `type`, `dev`, `test` (+4 more)
  These have ≤1 connection - possible missing edges or undocumented components.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `load()` connect `Card Retrieve and Delete` to `Card Move Feature`, `Card Creation`?**
  _High betweenness centrality (0.225) - this node is a cross-community bridge._
- **Why does `move()` connect `Card Move Feature` to `Card Retrieve and Delete`?**
  _High betweenness centrality (0.148) - this node is a cross-community bridge._
- **Why does `cards` connect `Card Retrieve and Delete` to `Card Creation`?**
  _High betweenness centrality (0.111) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `GET /api/cards` (e.g. with `load()` and `Test: GET /api/cards`) actually correct?**
  _`GET /api/cards` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Are the 2 inferred relationships involving `POST /api/cards` (e.g. with `addCard()` and `Test: POST /api/cards`) actually correct?**
  _`POST /api/cards` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `name`, `version`, `type` to the rest of the system?**
  _9 weakly-connected nodes found - possible documentation gaps or missing edges._