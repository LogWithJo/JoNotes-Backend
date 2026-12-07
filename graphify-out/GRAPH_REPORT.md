# Graph Report - JoNotes-Back  (2026-12-02)

## Corpus Check
- 38 files · ~13,561 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 7 file(s) not represented in the graph (top: (none) 2, .map 2, .example 1)

## Summary
- 292 nodes · 458 edges · 23 communities (17 shown, 6 thin omitted)
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 42 edges (avg confidence: 0.89)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `d861d01a`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- devDependencies
- Authentication & Token Management
- TypeScript Compiler Configuration
- OAuth Services & Callbacks
- Feature Specification to Evaluate
- notes.controller.ts
- server.ts
- Biome Linter & Formatter Config
- graphify
- NPM Scripts & Build Pipeline
- Vercel Deployment Configuration
- Health Check Endpoint
- Note Deletion API
- Note Update API
- readme.template.md
- JoNotes
- auth.controller.test.ts
- 1. Entities and fields
- dependencies
- package.json
- dotenv

## God Nodes (most connected - your core abstractions)
1. `compilerOptions` - 23 edges
2. `JoNotes` - 16 edges
3. `refresh()` - 11 edges
4. `express` - 9 edges
5. `issueTokens()` - 9 edges
6. `scripts` - 8 edges
7. `continueAuth()` - 8 edges
8. `dotenv` - 7 edges
9. `handleGoogleCallback()` - 7 edges
10. `handleGitHubCallback()` - 7 edges

## Surprising Connections (you probably didn't know these)
- `3. Auth and permissions` --references--> `requireAuth()`  [INFERRED]
  APP_DATA_SPEC.md → src/middleware/requireAuth.ts
- `Architecture & Conventions` --references--> `requireAuth()`  [INFERRED]
  README.md → src/middleware/requireAuth.ts
- `Auth Continue Endpoint` --implements--> `continueAuth()`  [INFERRED]
  API_ENDPOINTS.md → src/controller/auth.controller.ts
- `Auth Refresh Token Endpoint` --implements--> `refresh()`  [INFERRED]
  API_ENDPOINTS.md → src/controller/auth.controller.ts
- `Refresh Token Rotation` --conceptually_related_to--> `refresh()`  [INFERRED]
  API_ENDPOINTS.md → src/controller/auth.controller.ts

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Authentication and Token Lifecycle Flow** — api_endpoints_auth_continue, api_endpoints_auth_refresh, api_endpoints_auth_logout, api_endpoints_jwt_auth_mechanism [INFERRED 0.85]
- **Notes Management CRUD Lifecycle** — api_endpoints_notes_create, api_endpoints_notes_list, api_endpoints_notes_update, api_endpoints_notes_delete [INFERRED 0.85]

## Communities (23 total, 6 thin omitted)

### Community 0 - "devDependencies"
Cohesion: 0.12
Nodes (17): devDependencies, ts-node-dev@^2.0.0, tsx@^4.23.13, @types/bcrypt@^6.0.0, @types/cors@^2.8.19, @types/express@^5.0.6, @types/jsonwebtoken@^9.0.10, @types/node@^26.4.1 (+9 more)

### Community 1 - "Authentication & Token Management"
Cohesion: 0.12
Nodes (29): Auth Continue Endpoint, Auth Login Endpoint, Auth Logout Endpoint, Auth Refresh Token Endpoint, Auth Register Endpoint, Auth Revoke Token Endpoint, Refresh Token Rotation, clearAuthCookie() (+21 more)

### Community 2 - "TypeScript Compiler Configuration"
Cohesion: 0.08
Nodes (25): compilerOptions, allowSyntheticDefaultImports, declaration, declarationMap, esModuleInterop, exactOptionalPropertyTypes, forceConsistentCasingInFileNames, isolatedModules (+17 more)

### Community 3 - "OAuth Services & Callbacks"
Cohesion: 0.14
Nodes (21): Auth Profile (Me) Endpoint, axios@^1.20.0, axios, getPrimaryFrontendUrl(), getMe(), handleGitHubCallback(), handleGoogleCallback(), redirectToGitHub() (+13 more)

### Community 4 - "Feature Specification to Evaluate"
Cohesion: 0.29
Nodes (6): Critical Guardrails & Constraints (MUST FOLLOW), Endpoint 1: Offset pagination, Endpoint 2: Cursor pagination, Feature Specification to Evaluate, Requirements, Resource

### Community 5 - "notes.controller.ts"
Cohesion: 0.16
Nodes (23): Notes Create Endpoint, Notes Get By ID Endpoint, Notes List Endpoint, createNote(), getNoteById(), getNotes(), getNotesFeed(), prisma (+15 more)

### Community 6 - "server.ts"
Cohesion: 0.11
Nodes (19): JWT Bearer Authentication, Notes Query Delete Endpoint, Notes Toggle Pin Endpoint, Notes Query Update Endpoint, Pinned Note Limit Rule, express, buildRuntimeConfig(), localDevelopmentOrigins (+11 more)

### Community 7 - "Biome Linter & Formatter Config"
Cohesion: 0.18
Nodes (10): files, includes, formatter, enabled, indentStyle, linter, enabled, rules (+2 more)

### Community 9 - "NPM Scripts & Build Pipeline"
Cohesion: 0.25
Nodes (8): scripts, build, dev, postinstall, prestart, seed:pagination-notes, start, test

### Community 10 - "Vercel Deployment Configuration"
Cohesion: 0.50
Nodes (3): builds, rewrites, version

### Community 14 - "readme.template.md"
Cohesion: 0.09
Nodes (22): Architecture & Conventions, Available Scripts, Browser Support, Build & Deployment, Code Quality, Contributing, Demo & Screenshots, Environment Variables (+14 more)

### Community 15 - "JoNotes"
Cohesion: 0.12
Nodes (16): API Routing, Architecture & Conventions, Available Scripts, Build & Deployment, Code Quality, Environment Variables, Getting Started, JoNotes (+8 more)

### Community 18 - "auth.controller.test.ts"
Cohesion: 0.19
Nodes (7): prisma, userId, prisma, prisma, app, OAuthProfile, prisma

### Community 19 - "1. Entities and fields"
Cohesion: 0.14
Nodes (13): 1. Entities and fields, 2. User actions, CRUD, and mutations, 3. Auth and permissions, 4. Edge states and API responses, Account, Application Data Specification, Authentication and account actions, Common errors (+5 more)

### Community 20 - "dependencies"
Cohesion: 0.14
Nodes (14): dependencies, @biomejs/biome@^2.5.12, cookie-parser@^1.4.7, cors@^2.8.6, express@^5.2.1, jsonwebtoken@^9.0.3, @prisma/client@^6.19.3, @types/cookie-parser@^1.4.10 (+6 more)

### Community 21 - "package.json"
Cohesion: 0.18
Nodes (10): author, bcrypt@^6.0.0, description, keywords, license, main, name, type (+2 more)

### Community 22 - "dotenv"
Cohesion: 0.29
Nodes (4): dotenv@^17.4.2, prisma@^6.19.3, dotenv, prisma

## Knowledge Gaps
- **19 isolated node(s):** `Refresh Token Rotation`, `Auth Continue Endpoint`, `Auth Login Endpoint`, `Auth Logout Endpoint`, `Auth Profile (Me) Endpoint` (+14 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 149 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **6 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `requireAuth()` connect `server.ts` to `OAuth Services & Callbacks`, `1. Entities and fields`, `JoNotes`?**
  _High betweenness centrality (0.144) - this node is a cross-community bridge._
- **Are the 4 inferred relationships involving `refresh()` (e.g. with `Auth Refresh Token Endpoint` and `Refresh Token Rotation`) actually correct?**
  _`refresh()` has 4 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Refresh Token Rotation`, `Auth Continue Endpoint`, `Auth Login Endpoint` to the rest of the system?**
  _19 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `devDependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.11764705882352941 - nodes in this community are weakly interconnected._
- **Why does `express` connect `server.ts` to `Authentication & Token Management`, `OAuth Services & Callbacks`, `notes.controller.ts`, `dependencies`, `package.json`?**
  _High betweenness centrality (0.113) - this node is a cross-community bridge._
- **Should `Authentication & Token Management` be split into smaller, more focused modules?**
  _Cohesion score 0.12473118279569892 - nodes in this community are weakly interconnected._
- **Why does `Architecture & Conventions` connect `JoNotes` to `server.ts`?**
  _High betweenness centrality (0.075) - this node is a cross-community bridge._