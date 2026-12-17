# Graph Report - valeecokies-main  (2026-12-16)

## Corpus Check
- Corpus is ~24,472 words - fits in a single context window. You may not need a graph.

## Summary
- 612 nodes · 1220 edges · 40 communities (19 shown, 21 thin omitted)
- Extraction: 93% EXTRACTED · 7% INFERRED · 0% AMBIGUOUS · INFERRED: 88 edges (avg confidence: 0.94)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Daily Cash Register Module
- Products & Inventory Backend
- React Frontend App & Pages
- Customer Management Backend
- Electron & Vite Tooling
- Docker Compose Orchestration
- Project Docs & Roadmap
- Sale Models & Core Service
- Sales Router & Response Schemas
- SQLAlchemy Engine & Models
- FastAPI Routers & Dependencies
- Sales Endpoints & Service
- User Model & Auth Checks
- JWT & Password Security
- Electron Builder Packaging
- POS Sale & Change Endpoints
- FastAPI App Entrypoint
- Sale Creation Validators
- User & Token Schemas
- README & Tech Stack Overview
- Backup & SQLite Test Scripts
- Default Avatar Brand Asset
- Application Settings Config
- Database Seed Initialization
- Brand Logo Visual Asset
- Frontend HTML Entrypoint
- FastAPI Dependency
- Passlib Bcrypt Dependency
- Pydantic Settings Dependency
- Python-JOSE JWT Dependency
- SQLAlchemy Psycopg Dependency
- Uvicorn Gunicorn Dependency

## God Nodes (most connected - your core abstractions)
1. `SaleService` - 33 edges
2. `CashRegisterService` - 31 edges
3. `CustomerService` - 21 edges
4. `ProductService` - 21 edges
5. `Product` - 20 edges
6. `User` - 17 edges
7. `Customer` - 15 edges
8. `Sale` - 14 edges
9. `react` - 13 edges
10. `handleAPIError()` - 13 edges

## Surprising Connections (you probably didn't know these)
- `login_for_access_token()` --uses--> `User`  [INFERRED]
  valeecokies-main/backend/app/api/auth.py → valeecokies-main/backend/app/models/user.py
- `get_current_active_user()` --uses--> `User`  [INFERRED]
  valeecokies-main/backend/app/api/deps.py → valeecokies-main/backend/app/models/user.py
- `create_pos_sale()` --uses--> `SaleWithChange`  [INFERRED]
  valeecokies-main/backend/app/api/pos_router.py → valeecokies-main/backend/app/schemas/cash_register.py
- `create_pos_sale()` --uses--> `SaleService`  [INFERRED]
  valeecokies-main/backend/app/api/pos_router.py → valeecokies-main/backend/app/services/sale_service.py
- `calculate_change()` --uses--> `SaleService`  [INFERRED]
  valeecokies-main/backend/app/api/pos_router.py → valeecokies-main/backend/app/services/sale_service.py

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Cloud Deployment Pipeline (GitHub → Render/Supabase + Vercel)** — valeecokies_main_docs_despliegue_github_repository, valeecokies_main_docs_despliegue_render_backend, valeecokies_main_docs_despliegue_supabase_database, valeecokies_main_docs_despliegue_vercel_frontend [EXTRACTED 1.00]
- **Galletas Billing Domain Data Model** — valeecokies_main_docs_guia_fase1_model_user, valeecokies_main_docs_guia_fase1_model_product, valeecokies_main_docs_guia_fase1_model_customer, valeecokies_main_docs_guia_fase1_model_sale, valeecokies_main_docs_guia_fase1_model_sale_item [EXTRACTED 1.00]
- **Four-Phase Local Modernization Roadmap** — valeecokies_main_docs_roadmap_fase_0_limpieza, valeecokies_main_docs_roadmap_fase_1_estabilizar_backend, valeecokies_main_docs_roadmap_fase_2_frontend, valeecokies_main_docs_roadmap_fase_3_despliegue [EXTRACTED 1.00]

## Communities (40 total, 21 thin omitted)

### Community 0 - "Daily Cash Register Module"
Cohesion: 0.06
Nodes (22): close_cash_register(), get_cash_register_status(), get_cash_register_summary(), get_today_cash_register(), open_cash_register(), register_shrinkage(), CashRegisterStatus, DailyCashRegister (+14 more)

### Community 1 - "Products & Inventory Backend"
Cohesion: 0.06
Nodes (14): adjust_stock(), create_product(), delete_product(), get_all_products(), get_low_stock_products(), get_product(), update_product(), Product (+6 more)

### Community 2 - "React Frontend App & Pages"
Cohesion: 0.08
Nodes (39): axios, lucide-react, react, react-dom, react-router-dom, dependencies, axios@^1.6.7, lucide-react@^0.263.1 (+31 more)

### Community 3 - "Customer Management Backend"
Cohesion: 0.06
Nodes (14): create_customer(), delete_customer(), get_all_customers(), get_customer(), get_customer_stats(), get_customers_summary(), update_customer(), Customer (+6 more)

### Community 4 - "Electron & Vite Tooling"
Cohesion: 0.06
Nodes (39): autoprefixer, concurrently, date-fns, electron, electron-builder, postcss, recharts, tailwindcss (+31 more)

### Community 5 - "Docker Compose Orchestration"
Cohesion: 0.06
Nodes (33): build, depends_on, environment, expose, networks, restart, context, dockerfile (+25 more)

### Community 6 - "Project Docs & Roadmap"
Cohesion: 0.10
Nodes (26): GitHub Repository Setup, Guía de Despliegue Web (Galletas System), Render Backend Deployment (galletas-backend), Supabase Database (DATABASE_URL), Vercel Frontend Deployment (Vite), FastAPI Web Framework, Guía Educativa Fase 1: Fundamentos del Backend, JWT Authentication (JSON Web Tokens) (+18 more)

### Community 7 - "Sale Models & Core Service"
Cohesion: 0.16
Nodes (4): PaymentMethod, Sale, SaleItem, SaleService

### Community 8 - "Sales Router & Response Schemas"
Cohesion: 0.15
Nodes (8): DailySales, SaleItemBase, SaleItemCreate, SaleItemResponse, SaleResponse, SalesStats, SaleSummary, SaleUpdate

### Community 11 - "Sales Endpoints & Service"
Cohesion: 0.14
Nodes (7): cancel_sale(), create_sale(), get_all_sales(), get_daily_sales(), get_sale(), get_sales_stats(), get_today_sales()

### Community 12 - "User Model & Auth Checks"
Cohesion: 0.13
Nodes (7): read_current_user(), get_current_admin_user(), get_current_user(), User, UserRole, check_users(), create_first_admin()

### Community 13 - "JWT & Password Security"
Cohesion: 0.13
Nodes (4): login_for_access_token(), create_access_token(), get_password_hash(), verify_password()

### Community 14 - "Electron Builder Packaging"
Cohesion: 0.13
Nodes (15): build, appId, directories, files, linux, mac, productName, win (+7 more)

### Community 16 - "FastAPI App Entrypoint"
Cohesion: 0.32
Nodes (3): debug_db(), health_check(), read_root()

### Community 18 - "User & Token Schemas"
Cohesion: 0.39
Nodes (6): Token, TokenData, UserBase, UserCreate, UserResponse, Config

### Community 19 - "README & Tech Stack Overview"
Cohesion: 0.29
Nodes (7): Optional supabase / anthropic (commented out), Claude API (Anthropic) AI integration, Development Phases 1-5, Sistema de Facturación Galletas, Tech Stack (FastAPI, Electron+React+Tailwind, PostgreSQL/Supabase, Claude API, JWT), PostgreSQL (Supabase), System user roles (Admin, Vendedor)

### Community 21 - "Default Avatar Brand Asset"
Cohesion: 0.53
Nodes (6): Brand Representative Portrait (Yellow Cap), Vale Cookies Cartoon Cookie Mascot, Default Avatar Photo (avatar-default.png), Yellow Branded Cookie Box Packaging, Air Fryer and Microwave Reheating Instructions, Vale Cookies Brand Identity

### Community 26 - "Brand Logo Visual Asset"
Cohesion: 0.50
Nodes (4): Brand Color Palette (Yellow & Brown), Cookie Mascot Character, Vale Cookies Brand Logo, VALE COOKIES Wordmark

### Community 27 - "Frontend HTML Entrypoint"
Cohesion: 0.67
Nodes (3): Google Fonts Inter + Poppins, Valeecokies POS index.html, #root mount + /src/main.jsx entry

## Knowledge Gaps
- **20 isolated node(s):** `PostgreSQL (Supabase)`, `Development Phases 1-5`, `System user roles (Admin, Vendedor)`, `fastapi==0.115.0`, `uvicorn[standard] + gunicorn` (+15 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 258 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **21 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `SaleService` connect `Sale Models & Core Service` to `Daily Cash Register Module`, `Products & Inventory Backend`, `Customer Management Backend`, `Sales Router & Response Schemas`, `FastAPI Routers & Dependencies`, `Sales Endpoints & Service`, `User Model & Auth Checks`, `POS Sale & Change Endpoints`, `Sale Creation Validators`, `Sales Query & Stats Methods`?**
  _High betweenness centrality (0.072) - this node is a cross-community bridge._
- **Are the 18 inferred relationships involving `SaleService` (e.g. with `calculate_change()` and `create_pos_sale()`) actually correct?**
  _`SaleService` has 18 INFERRED edges - model-reasoned connections that need verification._
- **What connects `PostgreSQL (Supabase)`, `Development Phases 1-5`, `System user roles (Admin, Vendedor)` to the rest of the system?**
  _20 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Daily Cash Register Module` be split into smaller, more focused modules?**
  _Cohesion score 0.06128364389233954 - nodes in this community are weakly interconnected._
- **Why does `Product` connect `Products & Inventory Backend` to `Daily Cash Register Module`, `SQLAlchemy Engine & Models`, `FastAPI Routers & Dependencies`, `Sale Models & Core Service`?**
  _High betweenness centrality (0.051) - this node is a cross-community bridge._
- **Are the 19 inferred relationships involving `CashRegisterService` (e.g. with `close_cash_register()` and `get_cash_register_status()`) actually correct?**
  _`CashRegisterService` has 19 INFERRED edges - model-reasoned connections that need verification._
- **Should `Products & Inventory Backend` be split into smaller, more focused modules?**
  _Cohesion score 0.05662862159789289 - nodes in this community are weakly interconnected._