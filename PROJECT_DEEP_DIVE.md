# Penny — Project Deep Dive & Technical Specification

> **Document Version:** 1.0.0  
> **Target Audience:** Core Engineers, Architects, Technical Product Leads  
> **Repository:** `Penny`

---

## Table of Contents

1. [Executive Summary & Core Philosophy](#1-executive-summary--core-philosophy)
2. [High-Level Architecture & End-to-End Topography](#2-high-level-architecture--end-to-end-topography)
3. [Technology Stack & System Dependencies](#3-technology-stack--system-dependencies)
4. [Repository & Directory Structure](#4-repository--directory-structure)
5. [Database Architecture & Entity Relational Model](#5-database-architecture--entity-relational-model)
6. [Backend Architecture, Core Infrastructure & API Catalogue](#6-backend-architecture-core-infrastructure--api-catalogue)
7. [Artificial Intelligence, OCR & Agentic Pipelines](#7-artificial-intelligence-ocr--agentic-pipelines)
8. [Frontend Architecture, State Management & Feature Modules](#8-frontend-architecture-state-management--feature-modules)
9. [Penny Mascot System & Interactive UX](#9-penny-mascot-system--interactive-ux)
10. [Chrome Extension: Real-Time E-Commerce Checkout Interception](#10-chrome-extension-real-time-e-commerce-checkout-interception)
11. [Gamification Engine: Economy, XP, Streaks & Cosmetics](#11-gamification-engine-economy-xp-streaks--cosmetics)
12. [DevOps, Containerization & Deployment Workflows](#12-devops-containerization--deployment-workflows)
13. [Environment Configuration & Secrets Reference](#13-environment-configuration--secrets-reference)
14. [Local Setup, Development & Testing Guide](#14-local-setup-development--testing-guide)

---

## 1. Executive Summary & Core Philosophy

### 1.1 The Core Concept: Life Energy / Time-Cost Accounting
Most traditional personal finance and budgeting tools (Mint, YNAB, Copilot, Monarch) operate strictly in retroactive dollar accounting: users inspect spreadsheets or monthly category pie charts after money has already been spent. This approach suffers from two fundamental limitations:
1. **Abstract Value Perception:** A dollar amount ($80, $250, $1,200) often feels abstract when severed from the labor required to generate it.
2. **Post-Mortem Latency:** Budget tracking occurs days or weeks after emotional or impulsive purchase decisions take place at the checkout screen.

**Penny** solves these problems by reframing financial decision-making around **Life Energy (Time-Cost)** and **Pre-Commitment Intervention**:
- **The Life-Energy Formula:** Every transaction, cart, and recurring expense is mapped to hours and minutes of work required to earn that money, based on the user's computed net hourly wage:
  $$\text{Hourly Wage} = \begin{cases} \text{Hourly Rate} & \text{if hourly worker} \\ \frac{\text{Annual Salary}}{2080} & \text{if salaried worker} \end{cases}$$
  $$\text{Time Cost (Hours)} = \frac{\text{Purchase Amount}}{\text{Hourly Wage}}$$
  *Example:* To a user earning \$25/hour, an \$80 jacket is not merely "\$80" — it represents **3.2 hours of labor**.
- **Real-Time Intervention:** Via a dedicated Manifest V3 Chrome Extension, Penny intercepts checkout button clicks on e-commerce sites (Amazon, Walmart, Target, etc.), captures a screenshot of the cart, analyzes the contents with a vision LLM, and confronts the user with their time-cost and budget impact **before** payment is authorized.
- **Behavioral Psychology & Gamification:** A companion penguin mascot named "Penny" reacts dynamically (celebrating, thinking, analyzing, concerned) based on spending discipline, rewarding users with Experience Points (XP), leveling tiers, streaks, Penny Coins, and virtual cosmetic items.

---

## 2. High-Level Architecture & End-to-End Topography

Penny is architected as a cohesive three-tier distributed application:
1. **Web Application (SPA):** Built with React 18, Vite, TypeScript, Tailwind CSS, shadcn/ui, and Framer Motion. Provides dashboards, simulators (Financial Twin, Future You), spending heatmaps (Time Calendar), and Penny's cosmetic shop.
2. **REST API & AI Service:** Built with FastAPI (Python 3.14+), SQLModel, PostgreSQL 17 with `pgvector`, and LangChain integrated with OpenRouter (Google Gemini 2.5 Flash).
3. **Browser Companion Extension:** Manifest V3 extension with DOM MutationObserver checkout interception, tab screenshot capture, PricesAPI deal comparison, and session authentication.

### 2.1 System Topography Diagram

```mermaid
graph TD
    subgraph Client Surfaces
        WebUser[User on Web Dashboard]
        Shopper[User Browsing E-Commerce]
        WebClient[React 18 SPA / Vite]
        ExtClient[Chrome Extension Manifest V3]
    end

    subgraph Browser Extension Subsystems
        ContentScript[content.js & content.css\nDOM Interceptor & Modal Injection]
        BgWorker[background.js\nService Worker & Capture API]
        PopupUI[popup.html & popup.js\nAuth & Quick Stats]
    end

    subgraph Network / Reverse Proxy
        Nginx[Nginx Web Server\nPort 80 Prod / 5173 Dev]
    end

    subgraph Backend Core (FastAPI Container)
        APIRouter[FastAPI API Router /api/v1]
        AuthEngine[FastAPI-Users JWT Auth]
        UploadService[CSV Parser & Recurring Expense Ingestion]
        ChatEngine[LangChain Agent + 17 Financial Tools]
        VisionService[Receipt & Cart Screenshot OCR Services]
        CRUDSQLModel[SQLModel / SQLAlchemy Async Engine]
    end

    subgraph Data & Vector Persistence
        Postgres[PostgreSQL 17 Container]
        PGVector[pgvector Extension]
    end

    subgraph External AI & Deals APIs
        OpenRouter[OpenRouter API\nGoogle Gemini 2.5 Flash]
        PricesAPI[PricesAPI\nAlternative Deals Engine]
    end

    WebUser --> WebClient
    Shopper --> ContentScript
    ContentScript -->|DOM Interception & Events| BgWorker
    PopupUI -->|Authenticate| APIRouter
    WebClient -->|Static Assets| Nginx
    Nginx -->|Proxy /api/| APIRouter

    BgWorker -->|Screenshots /api/v1/transactions/analyze-cart| APIRouter
    BgWorker -->|Query Cheaper Deals| PricesAPI
    WebClient -->|REST Calls /api/v1/*| APIRouter

    APIRouter --> AuthEngine
    APIRouter --> UploadService
    APIRouter --> ChatEngine
    APIRouter --> VisionService
    APIRouter --> CRUDSQLModel

    ChatEngine -->|Tool Execution & Prompts| OpenRouter
    VisionService -->|Vision Multimodal Prompts| OpenRouter

    CRUDSQLModel -->|asyncpg Async Connections| Postgres
    Postgres --> PGVector
```

---

## 3. Technology Stack & System Dependencies

### 3.1 Backend Stack
| Layer / Component | Technology | Version / Specification | Role in System |
| :--- | :--- | :--- | :--- |
| **Language Runtime** | Python | `>= 3.14` | High-performance asynchronous backend execution |
| **Package Manager** | `uv` (Astral) | Latest official binary | Ultra-fast dependency resolution and virtual environments |
| **Web Framework** | FastAPI (Standard) | `>= 0.128.3` | Asynchronous REST routing, OpenAPI documentation, validation |
| **ORM / Data Modeling**| SQLModel / SQLAlchemy | `>= 0.0.32` | Pydantic v2 + SQLAlchemy unified model definitions |
| **Database Driver** | `asyncpg` | `>= 0.31.0` | Asynchronous PostgreSQL connection pool driver |
| **Authentication** | `fastapi-users[sqlalchemy]` | `>= 15.0.4` | JWT Bearer authentication, user registration, hashing |
| **AI / LLM Orchestration** | LangChain Core & Community | `langchain>=1.2.9`, `langchain-community>=0.4.1` | Agent tool execution, prompts, and memory formatting |
| **LLM Provider Gateway**| `langchain-openai` | `>= 1.1.7` | Direct communication with OpenRouter API endpoints |
| **Structured Logging** | `loguru` | `>= 0.7.3` | High-fidelity, contextualized log formatting |
| **Multipart Parsing** | `python-multipart` | `>= 0.0.22` | Handling binary file uploads (CSV, PNG, JPEG) |

### 3.2 Frontend Stack
| Layer / Component | Technology | Version / Specification | Role in System |
| :--- | :--- | :--- | :--- |
| **UI Framework** | React | `^18.3.1` | Declarative component tree rendering |
| **Language** | TypeScript | `^5.8.3` | End-to-end type safety |
| **Build Tooling** | Vite + SWC Plugin | `vite^5.4.19`, `@vitejs/plugin-react-swc^3.11.0` | Fast HMR development and optimized production bundling |
| **Styling & CSS** | Tailwind CSS + Typography | `tailwindcss^3.4.17`, `@tailwindcss/typography^0.5.16` | Utility-first responsive design and markdown styling |
| **Design System / UI** | shadcn/ui + Radix UI Primitives | 25+ Radix components (`@radix-ui/react-*`) | Accessible dialogs, tooltips, dropdowns, sliders, tabs |
| **Animation Engine** | Framer Motion | `^12.33.0` | Penny mascot motion states, page transitions, progress |
| **Server State Sync** | TanStack React Query | `^5.83.0` | Asynchronous caching, query invalidation, optimistic updates |
| **Client Routing** | React Router DOM | `^6.30.1` | SPA client routing with protected route guards |
| **Data Visualization** | Recharts | `^2.15.4` | Financial breakdown charts, time horizon trends |
| **Forms & Validation** | React Hook Form + Zod | `react-hook-form^7.61.1`, `zod^3.25.76` | Form state management and schema enforcement |
| **Markdown Rendering** | React Markdown + remark-gfm | `react-markdown^10.1.0`, `remark-gfm^4.0.1` | Markdown formatting in Penny AI chat conversations |
| **Toast Notifications**| Sonner | `^1.7.4` | High-performance toast alerts |

### 3.3 Browser Extension Stack
- **Specification:** Google Chrome Manifest Version 3 (`manifest_version: 3`).
- **Permissions:** `storage`, `activeTab`, `tabs`.
- **Host Permissions:** Localhost (`*://127.0.0.1/*`, `*://localhost/*`), PricesAPI (`https://api.pricesapi.io/*`), Universal E-commerce (`<all_urls>`).
- **Core Files:** Vanilla ES6+ JavaScript, CSS3 (BEM / brutalist container styles), HTML5.

### 3.4 Database & Infrastructure
- **Relational & Vector DB:** PostgreSQL 17 via `pgvector/pgvector:pg17`.
- **Reverse Proxy / Static Server:** Nginx Alpine.
- **Containerization:** Docker & Docker Compose (`docker-compose.dev.yml` & `docker-compose.prod.yml`).

---

## 4. Repository & Directory Structure

```
penny/
├── .env.dev                        # Local development environment secrets
├── .env.prod                       # Production environment secrets
├── docker-compose.dev.yml          # Dev Docker Compose (bind-mounts, hot-reloading)
├── docker-compose.prod.yml         # Production Docker Compose (optimized builds)
├── Makefile                        # Automation recipes for build, run, and prune
├── README.md                       # High-level introductory documentation
├── sample_receipt.png              # Sample test receipt image for OCR testing
├── sample_statements.csv           # Sample test bank transactions for CSV uploads
│
├── backend/                        # FastAPI Backend Application
│   ├── Dockerfile                  # Multi-stage Dockerfile (base, deps, dev, prod)
│   ├── pyproject.toml              # UV / PEP 621 dependency specifications
│   ├── uv.lock                     # Deterministic dependency lockfile
│   ├── README.md                   # Backend notes
│   ├── app/
│   │   ├── __init__.py             # App instantiation, CORS, lifespan, healthcheck
│   │   ├── api/
│   │   │   ├── deps.py             # FastAPI dependency injection (get_db)
│   │   │   └── v1/
│   │   │       ├── api.py          # API v1 router mounting all endpoints
│   │   │       └── endpoints/
│   │   │           ├── accounts.py     # Bank account CRUD endpoints
│   │   │           ├── chat.py         # Penny LangChain agent & 17 financial tools
│   │   │           ├── expenses.py     # Recurring expenses CRUD endpoints
│   │   │           ├── gamification.py # Achievements, Shop, and Equip endpoints
│   │   │           ├── goals.py        # Financial savings goals CRUD endpoints
│   │   │           ├── transactions.py # Transactions CRUD, receipt & cart analysis
│   │   │           ├── uploads.py      # CSV statement ingestion & auto-categorization
│   │   │           └── users.py        # User profile & relation loader endpoints
│   │   ├── core/
│   │   │   ├── config.py           # Application settings via environment variables
│   │   │   ├── constants.py        # System constants and fallback credentials
│   │   │   ├── db.py               # Async engine, session generator, vector init
│   │   │   └── users.py            # FastAPI-Users setup, UserManager, JWT strategy
│   │   ├── crud/
│   │   │   ├── crud_account.py     # Account CRUD operations
│   │   │   ├── crud_expense.py     # Expense CRUD operations
│   │   │   ├── crud_goal.py        # Goal CRUD operations
│   │   │   ├── crud_transaction.py # Transaction & TransactionSplit operations
│   │   │   └── crud_user.py        # User CRUD operations
│   │   ├── models/
│   │   │   ├── __init__.py         # Model package exports
│   │   │   ├── account.py          # Account SQLModel entity & schemas
│   │   │   ├── expense.py          # Expense SQLModel entity & schemas
│   │   │   ├── gamification.py     # Achievement, UserAchievement, ShopItem, UserItem
│   │   │   ├── goal.py             # Goal SQLModel entity & schemas
│   │   │   ├── transaction.py      # Transaction SQLModel entity & schemas
│   │   │   ├── transaction_split.py# TransactionSplit SQLModel entity & schemas
│   │   │   └── user.py             # User SQLModel entity, Pydantic schemas, properties
│   │   └── services/
│   │       ├── cart_analysis.py    # Cart screenshot analysis (Vision LLM + time-cost)
│   │       └── receipt_analysis.py # Receipt image OCR (Vision LLM + split parser)
│   └── scripts/
│       └── reseed_shop.py          # Standalone async script to reseed shop catalog
│
├── frontend/                       # React 18 SPA Frontend Application
│   ├── Dockerfile                  # Multi-stage Dockerfile (dev server & prod Nginx)
│   ├── nginx.conf                  # Production Nginx reverse proxy configuration
│   ├── package.json                # Frontend dependencies and npm scripts
│   ├── tsconfig.json               # TypeScript configuration root
│   ├── vite.config.ts              # Vite bundler configuration & path aliases (@/)
│   ├── tailwind.config.ts          # Tailwind typography, theme tokens, brutalist rules
│   ├── src/
│   │   ├── main.tsx                # React DOM mount point
│   │   ├── App.tsx                 # Root router, query client, toaster setup
│   │   ├── index.css               # Global CSS styles & brutalist utility classes
│   │   ├── components/
│   │   │   ├── AppSidebar.tsx      # Collapsible dashboard navigation & status
│   │   │   ├── IntroVideo.tsx      # Onboarding interactive video modal
│   │   │   ├── NavLink.tsx         # Navigation link component
│   │   │   ├── PennyFAB.tsx        # Floating Action Button for Penny AI Chat Drawer
│   │   │   ├── PennyMascot.tsx     # Animated Penny mascot (Framer Motion moods)
│   │   │   ├── SpeechBubble.tsx    # Dialog bubble for conversational prompts
│   │   │   ├── goals/              # Goal cards, circular progress, badges
│   │   │   ├── landing/            # Landing page hero cards & animations
│   │   │   └── ui/                 # 30+ reusable shadcn/ui components
│   │   ├── contexts/
│   │   │   └── FinanceContext.tsx  # Centralized React Context + React Query bridge
│   │   ├── layouts/
│   │   │   └── DashboardLayout.tsx # Main authenticated dashboard shell with sidebar
│   │   ├── lib/
│   │   │   ├── api.ts              # Centralized Axios/Fetch client for REST endpoints
│   │   │   ├── icons.ts            # Dynamic Lucide icon lookup helper
│   │   │   └── utils.ts            # Styling class merger (clsx + tailwind-merge)
│   │   └── pages/
│   │       ├── Accounts.tsx         # Account balances & management
│   │       ├── AddTransaction.tsx  # Manual transaction and receipt upload form
│   │       ├── Budgets.tsx          # Monthly budget limits & category breakdowns
│   │       ├── Dashboard.tsx        # Central command center & financial overview
│   │       ├── FinanceBreakdown.tsx # Spending charts, income allocation breakdown
│   │       ├── FinancialTwin.tsx    # Demographic peer comparison benchmarking
│   │       ├── FutureYou.tsx        # Compound savings & 7% return growth calculator
│   │       ├── Goals.tsx            # Savings goals, milestone tracking & rewards
│   │       ├── Index.tsx            # Root redirect logic
│   │       ├── Landing.tsx          # Public product landing page
│   │       ├── LoadingAnalysis.tsx  # Onboarding simulation loading screen
│   │       ├── Login.tsx            # User login page
│   │       ├── NotFound.tsx         # 404 error page
│   │       ├── Onboarding.tsx       # Multi-step financial onboarding wizard
│   │       ├── Register.tsx         # User registration page
│   │       ├── Settings.tsx         # User profile, wage, and preference settings
│   │       ├── Shop.tsx             # Gamified cosmetic store for Penny mascot
│   │       ├── Subscriptions.tsx    # Recurring subscription tracker & auditor
│   │       ├── TimeCalendar.tsx     # Calendar heatmap of daily spending in hours
│   │       └── Transactions.tsx     # Full transaction history & filtering
│
└── extension/                      # Chrome Extension (Manifest V3)
    ├── manifest.json               # Extension manifest, permissions, resources
    ├── background.js               # Service worker: screenshots, backend calls, deals
    ├── content.js                  # Content script: DOM checkout sniffing, modals
    ├── content.css                 # Injected styles for checkout warnings & modals
    ├── popup.html                  # Extension action popup markup
    ├── popup.js                    # Extension popup authentication & live status
    ├── popup.css                   # Popup styling
    └── assets/                     # Mascot mood sprites (thinking, concerned, etc.)
```

---

## 5. Database Architecture & Entity Relational Model

The database is built on PostgreSQL 17, with tables declared using SQLModel (which merges Pydantic schema validation with SQLAlchemy declarative mapping).

### 5.1 Entity Relationship Diagram

```mermaid
erDiagram
    User ||--o{ Account : "owns"
    User ||--o{ Expense : "commits"
    User ||--o{ Goal : "pursues"
    User ||--o{ Transaction : "executes"
    User ||--o{ UserAchievement : "earns"
    User ||--o{ UserItem : "owns/equips"

    Transaction ||--o{ TransactionSplit : "splits into"
    Achievement ||--o{ UserAchievement : "linked to"
    ShopItem ||--o{ UserItem : "catalogued in"

    User {
        uuid id PK
        string email UK
        string hashed_password
        string full_name
        string income_type
        float annual_salary
        string pay_frequency
        float hourly_rate
        float hours_per_week
        int age
        string city
        int household_size
        string housing_status
        int xp
        int level
        int streak
        int coins
    }

    Account {
        uuid id PK
        uuid user_id FK
        string name
        string type
        float balance
        string color
        string initial
    }

    Expense {
        uuid id PK
        uuid user_id FK
        string category
        string name
        float amount
        boolean is_fixed
        string icon
    }

    Goal {
        uuid id PK
        uuid user_id FK
        string name
        string description
        float target_amount
        float saved_amount
        string icon
    }

    Transaction {
        uuid id PK
        uuid user_id FK
        string merchant
        string category
        float amount
        datetime date
        string icon
    }

    TransactionSplit {
        uuid id PK
        uuid transaction_id FK
        string category
        float amount
        string note
    }

    Achievement {
        uuid id PK
        string name
        string description
        string icon
        int xp_reward
    }

    UserAchievement {
        uuid user_id PK,FK
        uuid achievement_id PK,FK
        datetime unlocked_at
    }

    ShopItem {
        uuid id PK
        string name
        string category
        string description
        int price
        string rarity
        string preview
    }

    UserItem {
        uuid user_id PK,FK
        uuid item_id PK,FK
        boolean is_equipped
    }
```

### 5.2 Detailed Schema Breakdown

#### `User` (Table: `user`)
- **Primary Identifier:** `id: uuid.UUID` (generated via `uuid.uuid4`).
- **Authentication Fields:** `email: str` (unique, indexed), `hashed_password: str`, `is_active: bool = True`, `is_superuser: bool = False`, `is_verified: bool = False`.
- **Income & Wage Profile:**
  - `income_type: str = "salary"` (can be `"salary"` or `"hourly"`).
  - `annual_salary: Optional[float] = None` (used for wage calculations).
  - `pay_frequency: Optional[str] = "monthly"` (`weekly`, `biweekly`, `monthly`).
  - `hourly_rate: Optional[float] = None` (explicit hourly wage if hourly worker).
  - `hours_per_week: Optional[float] = 40.0` (standard work week).
- **Computed Property (`monthly_income`):**
  - If `income_type == "salary"`: $\text{annual\_salary} / 12$.
  - If `income_type == "hourly"`: $\text{hourly\_rate} \times \text{hours\_per\_week} \times 4.33$.
- **Demographics (for Financial Twin calculations):**
  - `age: Optional[int]`, `city: Optional[str]`, `household_size: Optional[int] = 1`, `housing_status: Optional[str] = "rent"` (`"rent"`, `"own"`, `"family"`).
- **Gamification State:**
  - `xp: int = 0`, `level: int = 1`, `streak: int = 0`, `coins: int = 100` (initial welcome balance).

#### `Account` (Table: `account`)
- `id: uuid.UUID` (PK).
- `user_id: uuid.UUID` (FK -> `user.id`).
- `name: str` (e.g., "Chase Sapphire Checking", "Vanguard Brokerage").
- `type: str` (`"checking"`, `"savings"`, `"credit"`, `"investment"`).
- `balance: float` (current account balance).
- `color: str` (Tailwind class string, e.g. `"bg-blue-500"`).
- `initial: str` (single-character glyph representation, e.g. `"C"`).

#### `Expense` (Table: `expense`)
Represents recurring monthly baseline obligations:
- `id: uuid.UUID` (PK).
- `user_id: uuid.UUID` (FK -> `user.id`).
- `category: str` (`"Housing"`, `"Utilities"`, `"Food"`, `"Transportation"`, `"Subscriptions"`).
- `name: str` (e.g., "Apartment Rent", "Electric Bill", "Netflix").
- `amount: float` (monthly cost).
- `is_fixed: bool = True` (flag designating non-negotiable fixed vs variable costs).
- `icon: str` (Lucide icon identifier, e.g. `"Home"`, `"Zap"`, `"Car"`).

#### `Goal` (Table: `goal`)
- `id: uuid.UUID` (PK).
- `user_id: uuid.UUID` (FK -> `user.id`).
- `name: str` (e.g., "Emergency Fund", "Down Payment").
- `description: str` (e.g., "6 months of living expenses").
- `target_amount: float` (financial objective target).
- `saved_amount: float = 0.0` (accumulated balance).
- `icon: str` (e.g., `"Shield"`, `"Sparkles"`, `"Plane"`).

#### `Transaction` & `TransactionSplit` (Tables: `transaction`, `transactionsplit`)
- **`Transaction`:**
  - `id: uuid.UUID` (PK).
  - `user_id: uuid.UUID` (FK -> `user.id`).
  - `merchant: str` (store name, e.g. "Trader Joe's", "Amazon").
  - `category: str` (e.g. "Groceries", "Shopping", "Food & Drink", "Income").
  - `amount: float` (**Convention:** Expenses are negative numbers, income is positive).
  - `date: datetime` (stored as naive UTC; validated via Pydantic validator to strip tzinfo).
  - `icon: str` (emoji or Lucide icon string).
- **`TransactionSplit`:**
  - `id: uuid.UUID` (PK).
  - `transaction_id: uuid.UUID` (FK -> `transaction.id` with `ondelete="CASCADE"`).
  - `category: str` (split category).
  - `amount: float` (proportional split amount).
  - `note: Optional[str] = None`.

#### Gamification Entities (`Achievement`, `UserAchievement`, `ShopItem`, `UserItem`)
- **`Achievement`:** Catalog of badges (`id`, `name`, `description`, `icon`, `xp_reward`).
- **`UserAchievement`:** Join table tracking unlocked achievements (`user_id`, `achievement_id`, `unlocked_at`).
- **`ShopItem`:** Virtual catalog of customization items (`id`, `name`, `category` [`outfit`, `theme`, `expression`, `widget`, `streak`], `description`, `price` in coins, `rarity` [`common`, `rare`, `legendary`], `preview`).
- **`UserItem`:** Join table tracking user purchases and equipped items (`user_id`, `item_id`, `is_equipped: bool`).

---

## 6. Backend Architecture, Core Infrastructure & API Catalogue

### 6.1 Core Runtime & Initialization
The backend entry point resides in `backend/app/__init__.py`.

```python
# Startup Lifecycle in backend/app/__init__.py
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Initializes pgvector extension and executes SQLModel.metadata.create_all
    await init_db()
    yield
    # Shutdown logic
```

- **Database Engine (`app/core/db.py`):**
  Instantiates `create_async_engine(Config.POSTGRES_URL)`. On startup, `init_db()` executes:
  ```sql
  CREATE EXTENSION IF NOT EXISTS vector;
  ```
  This prepares the PostgreSQL instance for pgvector semantic search operations. It then calls `SQLModel.metadata.create_all` using an asynchronous runner to guarantee table parity.
- **Session Injection (`app/core/db.py` & `app/api/deps.py`):**
  Uses `get_session()` as an async generator yielding `AsyncSession(engine, expire_on_commit=False)` with automatic rollback on unhandled exceptions.

### 6.2 Authentication & User Lifecycle
Authentication is powered by `fastapi-users` (`app/core/users.py`):
- **Transport:** `BearerTransport(tokenUrl="auth/jwt/login")`.
- **Strategy:** `JWTStrategy(secret=..., lifetime_seconds=3600)`.
- **Automatic Expense Seeding on Registration:**
  When a user registers via the `/auth/register` hook, `UserManager.on_after_register` intercepts the event and seeds five default monthly expenses directly to ensure the dashboard immediately visualizes realistic spending baselines:
  1. *Housing:* \$1,400.00 (`Home`, fixed)
  2. *Utilities:* \$150.00 (`Zap`, fixed)
  3. *Food:* \$500.00 (`Utensils`, variable)
  4. *Transportation:* \$350.00 (`Car`, fixed)
  5. *Subscriptions:* \$50.00 (`Tv`, fixed)

### 6.3 REST API Endpoints Catalogue

All API endpoints are prefixed with `/api/v1` and mounted via `backend/app/api/v1/api.py`.

#### Authentication Router (`/api/v1/auth`)
| Method | Endpoint | Description | Request Payload | Response Schema |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/auth/jwt/login` | OAuth2 password flow login | `username` (email), `password` | `{"access_token": str, "token_type": "bearer"}` |
| `POST` | `/auth/jwt/logout` | Revoke current user session | Empty (Bearer token in header) | `200 OK` |
| `POST` | `/auth/register` | Register new user account | `UserCreate` (email, password, etc.) | `UserRead` |

#### Users Router (`/api/v1/users`)
| Method | Endpoint | Description | Auth | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/users/me` | Fetch active user profile with relations | Bearer | `UserReadWithRelations` (eagerly loads `achievements`, `items`) |
| `PATCH`| `/users/me` | Update wage, income, demographics, or coins | Bearer | `UserReadWithRelations` |

#### Accounts Router (`/api/v1/accounts`)
| Method | Endpoint | Description | Auth | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/accounts/` | List all accounts owned by user | Bearer | `List[Account]` |
| `POST` | `/accounts/` | Create a new bank/investment account | Bearer | `Account` |
| `PUT` | `/accounts/{id}` | Update account balance, name, or styling | Bearer | `Account` |
| `DELETE`| `/accounts/{id}` | Remove account | Bearer | `Account` |

#### Expenses Router (`/api/v1/expenses`)
| Method | Endpoint | Description | Auth | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/expenses/` | List all recurring expenses | Bearer | `List[Expense]` |
| `POST` | `/expenses/` | Add recurring monthly obligation | Bearer | `Expense` |
| `PUT` | `/expenses/{id}` | Update expense amount, category, or fixed flag| Bearer | `Expense` |
| `DELETE`| `/expenses/{id}` | Remove recurring expense | Bearer | `Expense` |

#### Goals Router (`/api/v1/goals`)
| Method | Endpoint | Description | Auth | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/goals/` | List user savings goals & progress | Bearer | `List[Goal]` |
| `POST` | `/goals/` | Create a new financial goal | Bearer | `Goal` |
| `PUT` | `/goals/{id}` | Update goal target or saved amount | Bearer | `Goal` |
| `DELETE`| `/goals/{id}` | Delete savings goal | Bearer | `Goal` |

#### Transactions Router (`/api/v1/transactions`)
| Method | Endpoint | Description | Auth | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/transactions/` | List transactions with pagination | Bearer | `List[Transaction]` |
| `POST` | `/transactions/` | Record new manual transaction | Bearer | `Transaction` |
| `PUT` | `/transactions/{id}` | Update transaction details | Bearer | `Transaction` |
| `DELETE`| `/transactions/{id}` | Delete transaction | Bearer | `Transaction` |
| `POST` | `/transactions/analyze` | Upload physical receipt image for AI extraction | Bearer | `ReceiptAnalysisResponse` |
| `POST` | `/transactions/analyze-cart`| Upload shopping cart screenshot for time-cost analysis | Bearer | `CartAnalysisResponse` |
| `POST` | `/transactions/confirm-cart`| Confirm cart purchase and track items as transactions | Bearer | `List[Transaction]` |

#### Gamification Router (`/api/v1/gamification`)
| Method | Endpoint | Description | Auth | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/gamification/achievements` | List all available achievements | None | `List[Achievement]` |
| `POST` | `/gamification/achievements/seed` | Seed default achievement database | None | `List[Achievement]` |
| `POST` | `/gamification/achievements/{id}/unlock` | Unlock badge, award XP, compute level | Bearer | `{"message": "Unlocked", "xp_gained": int, "new_level": int}` |
| `GET` | `/gamification/shop` | List all cosmetic shop items | None | `List[ShopItem]` |
| `POST` | `/gamification/shop/seed` | Seed standard shop item catalog | None | `List[ShopItem]` |
| `POST` | `/gamification/shop/reseed` | Purge and rebuild shop catalog | None | `List[ShopItem]` |
| `POST` | `/gamification/shop/{id}/purchase` | Buy item with coins; check sufficient balance | Bearer | `{"message": "Purchased", "remaining_coins": int}` |
| `POST` | `/gamification/shop/{id}/equip` | Equip item; unequips previous item in category | Bearer | `{"message": "Equipped"}` |

#### Uploads Router (`/api/v1/uploads`)
| Method | Endpoint | Description | Auth | Response |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/uploads/csv` | Ingest CSV bank statement, wipe slate, auto-seed expenses | Bearer | `{"message": "Successfully processed N transactions"}` |

#### AI Chat Router (`/api/v1/chat`)
| Method | Endpoint | Description | Auth | Response |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/chat/` | Conversational query to Penny with tool calling | Bearer | `{"response": str}` |

---

## 7. Artificial Intelligence, OCR & Agentic Pipelines

Penny utilizes modern vision models and tool-calling agents provided by **Google Gemini 2.5 Flash** routed through OpenRouter (`https://openrouter.ai/api/v1`).

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Browser Ext
    participant API as FastAPI Backend
    participant AI as OpenRouter (Gemini 2.5 Flash)
    participant DB as PostgreSQL Database

    alt Receipt Scanning Flow
        User->>API: POST /api/v1/transactions/analyze (Image bytes)
        API->>AI: Vision Multimodal Prompt + Base64 Image
        AI-->>API: Structured ReceiptAnalysisResult (Pydantic)
        API-->>User: ReceiptAnalysisResponse (merchant, date, splits, items)
    else Cart Checkout Interception Flow
        User->>API: POST /api/v1/transactions/analyze-cart (Screenshot bytes)
        Note over API: Computes user hourly rate from profile
        API->>AI: Vision Multimodal Prompt + Cart Screenshot
        AI-->>API: Structured CartAnalysisResult
        Note over API: Computes time_cost_hours = total / hourly_rate
        API-->>User: CartAnalysisResponse (merchant, total, time_cost_hours, splits)
    else Conversational Financial Assistant Flow
        User->>API: POST /api/v1/chat/ (Message + History)
        API->>AI: System Prompt + 17 Tool Declarations + User Query
        loop Tool Execution Loop
            AI->>API: Request Tool Call (e.g. get_spending_summary(days=30))
            API->>DB: Execute SQL query for user_id
            DB-->>API: Return spending records
            API->>AI: Tool Output ("Food: $420, Shopping: $180...")
        end
        AI-->>API: Natural language response as Penny
        API-->>User: ChatResponse (response text)
    end
```

### 7.1 Receipt Analysis Pipeline (`receipt_analysis.py`)
- **Input:** Raw receipt image bytes (JPEG, PNG).
- **Processing:** Encodes image to base64, constructs a `HumanMessage` with an image block (`image_url`), and passes it to `ChatOpenAI(model="google/gemini-2.5-flash")`.
- **Structured Output Enforcement:** Uses `.with_structured_output(ReceiptAnalysisResult)`.
- **Schema:**
  ```python
  class ReceiptItem(BaseModel):
      merchant: str
      category: str  # Food & Drink, Shopping, Transport, Entertainment, Groceries, Health, Utilities, Income
      amount: float
      date: str      # YYYY-MM-DD
      item_name: str

  class ReceiptAnalysisResult(BaseModel):
      items: List[ReceiptItem]
  ```
- **Aggregation Logic:** Groups extracted line items by category, computes aggregate totals, and provides grouped category splits (`splits: List[ReceiptSplit]`) for immediate ledger insertion.

### 7.2 Cart Interception Pipeline (`cart_analysis.py`)
- **Input:** Full-page browser screenshot taken by `chrome.tabs.captureVisibleTab` when the user clicks a checkout button.
- **Hourly Rate Computation:**
  ```python
  if current_user.hourly_rate:
      hourly_rate = current_user.hourly_rate
  elif current_user.annual_salary:
      hourly_rate = current_user.annual_salary / 2080  # 40 hrs * 52 wks
  ```
- **Extraction:** Extracts store name, itemized products, quantities, and cart total.
- **Time-Cost Calculation:** Computes `time_cost_hours = round(total_amount / hourly_rate, 1)` if `hourly_rate` is available.
- **Robustness:** Implements an exponential backoff loop with 3 retries to gracefully handle transient OpenRouter rate limits or timeouts.

### 7.3 Conversational AI Agent (`chat.py`)
The conversational interface uses LangChain's `create_openai_tools_agent` and `AgentExecutor` to act as **Penny**, an empathetic, financially astute penguin mascot.

#### Registered Financial Tools (17 Distinct Capabilities):
1. **Utility:**
   - `get_current_time()`: Retrieves server date and time for relative filtering ("this week", "last month").
2. **Transaction Management:**
   - `get_transactions(limit, category, merchant)`: Lists user transactions with IDs.
   - `add_transaction(merchant, amount, category, date, icon)`: Records new spending or income.
   - `update_transaction(transaction_id, merchant, amount, category)`: Modifies existing record.
   - `delete_transaction(transaction_id)`: Removes transaction.
   - `get_spending_summary(days)`: Aggregates category spending over the last $N$ days via SQL `func.sum`.
3. **Account Management:**
   - `get_accounts()`: Lists bank balances, account types, and IDs.
   - `add_account(name, type, balance, initial, color)`: Creates new account.
   - `update_account(account_id, name, balance)`: Adjusts balance or rename.
   - `delete_account(account_id)`: Deletes account.
4. **Recurring Expense Management:**
   - `get_expenses()`: Lists monthly recurring commitments.
   - `add_recurring_expense(name, amount, category, is_fixed, icon)`: Registers recurring expense.
   - `delete_recurring_expense(expense_id)`: Deletes recurring obligation.
5. **Goal Tracking:**
   - `get_goals()`: Checks goal progress, saved balance, and target.
   - `create_financial_goal(name, description, target_amount, icon)`: Sets a new milestone.
   - `update_goal(goal_id, saved_amount, target_amount)`: Modifies goal metrics.
   - `delete_goal(goal_id)`: Removes goal.
6. **Gamification & Wisdom:**
   - `get_achievements()`: Reads user unlocked achievements.
   - `get_xp_level()`: Returns user XP and computed level tier.
   - `get_financial_advice_categories()`: Lists topics Penny can coach on.

#### System Prompt Invariant:
```text
You are Penny, a helpful and friendly financial assistant mascot.
You help users manage their finances by providing insights into their transactions, accounts, expenses, and goals.
Be encouraging and use a friendly tone.
Use the provided tools to fetch, create, update, or delete real data about the user's finances when asked.
IMPORTANT: When updating or deleting items, you often need the ID. If you don't have the ID, use the 'get_' tools to list items and find the ID first.
IMPORTANT: Do not impersonate the user or predict their next message. Only provide your own response as Penny.
```

### 7.4 Statement CSV Parsing & Expense Clustering (`uploads.py`)
When a user uploads a bank statement CSV (`sample_statements.csv` format):
1. **Reset Slate:** Wipes existing transactions, accounts, and expenses for the user to prevent duplications.
2. **Account Detection:** Automatically identifies source accounts from rows, dynamically creating checking, savings, or credit accounts.
3. **Transaction Normalization:** Parses date formats, assigns categories, and converts expenses into negative amounts.
4. **Recurring Expense Detection & Clustering:**
   Executes a SQL aggregation query on imported transactions:
   ```python
   statement = (
       select(Transaction.merchant, Transaction.category, func.avg(func.abs(Transaction.amount)).label("avg_amount"))
       .where(Transaction.user_id == user_id, Transaction.amount < 0)
       .group_by(Transaction.merchant, Transaction.category)
       .having(func.count(Transaction.id) >= 1)
   )
   ```
   Automatically converts recurring merchants into user monthly expenses, tagging Housing, Utilities, and Subscriptions as `is_fixed = True` and Food/Dining as `is_fixed = False`.

---

## 8. Frontend Architecture, State Management & Feature Modules

### 8.1 State Management & Data Synchronization (`FinanceContext.tsx`)
The frontend uses a hybrid architecture combining **React Context** (`FinanceContext`) and **TanStack Query** (`@tanstack/react-query`).
- **Query Caching:** Distinct query keys (`['user']`, `['expenses']`, `['goals']`, `['accounts']`, `['transactions']`, `['achievements']`, `['shop']`) maintain cache freshness.
- **Auto-Seeding:** If achievements or shop items are empty on login, `FinanceContext` automatically calls `api.seedAchievements()` and `api.seedShopItems()`.
- **Derived Core Computations:**
  - `calculateHourlyRate()`: Computes effective hourly wage.
  - `getTotalExpenses()`: Aggregates recurring fixed and variable monthly expenses.
  - `getRemainingIncome()`: $\text{monthlyIncome} - \text{totalExpenses}$.
  - `getTimeEquivalent(amount)`: Converts dollar amounts into hours of work ($\text{amount} / \text{hourlyRate}$).

### 8.2 Client API Client (`lib/api.ts`)
Encapsulates all REST calls using native `fetch`:
- **Auth Header Injection:** Automatically retrieves `localStorage.getItem("token")` and attaches `Authorization: Bearer <token>`.
- **Error Handling:** Standardized error throwing with response text extraction.

### 8.3 Feature Module Deep Dive

#### 1. Dashboard (`pages/Dashboard.tsx`)
- **Net Worth Card:** Summarizes total cash across all checking, savings, and investment accounts minus liabilities.
- **Hourly Wage Conversion Widget:** Prominently displays the user's hourly wage and demonstrates live time-cost conversions.
- **Recent Transactions:** Itemized list displaying dollar amount alongside computed hours of work.
- **Upcoming Recurring Bills:** Displays next scheduled fixed expenses and due dates.

#### 2. Financial Twin (`pages/FinancialTwin.tsx`)
- **Demographic Benchmarking Algorithm:** Compares user spending against simulated demographic peers ("Financial Twins") based on age range ($\pm 2$ years), metropolitan area, and household size.
- **Category Percentiles:** Calculates difference and percentile rank across Housing, Food & Dining, Transportation, Entertainment, Shopping, and Subscriptions.
- **Insights & Leaderboard:** Surfaces actionable spending advantages (e.g. "Food Champion: You spend 13% less on food than your twins") and ranks top savers.

#### 3. Future You (`pages/FutureYou.tsx`)
- **Interactive Projections:** Dual interactive sliders for **Savings Rate** (5% to 50%) and **Time Horizon** (1 to 30 years).
- **Compound Growth Simulation:**
  $$\text{Monthly Savings} = \text{Monthly Income} \times \frac{\text{Savings Rate}}{100}$$
  $$\text{Projected Savings} = \text{Current Savings} + (\text{Monthly Savings} \times 12 \times \text{Years})$$
  $$\text{Investment Return (7\% APR)} = \text{Projected Savings} \times 0.07 \times \text{Years}$$
  $$\text{Total Projected Wealth} = \text{Projected Savings} + \text{Investment Return}$$
- **Milestone Checkpoints:** Dynamically unlocks financial milestones:
  - Emergency Fund (\$10,000)
  - House Down Payment (\$25,000)
  - Investment Portfolio (\$50,000)
  - Financial Freedom (\$100,000)

#### 4. Time Calendar (`pages/TimeCalendar.tsx`)
- **Time-Cost Heatmap:** Month-by-month calendar view where days are color-coded not by dollar spend, but by **hours of labor spent**:
  - `Zero Spend`: 0 hours (neutral border)
  - `Low Cost`: $< 1.5$ hours (green)
  - `Medium Cost`: $1.5 - 3.0$ hours (yellow)
  - `High Cost`: $> 3.0$ hours (red / destructive)
- **Day Inspector:** Clicking any date expands an itemized drawer showing exact merchants, transactions, and hours worked on that calendar date.

#### 5. Goals & Gamified Achievements (`pages/Goals.tsx`)
- Circular progress indicators visualising saved vs target amounts.
- XP cards, streak multipliers, and badge unlocks.

#### 6. Onboarding Flow (`pages/Onboarding.tsx` & `pages/LoadingAnalysis.tsx`)
- Step 1: Income details (salary vs hourly, frequency, hours per week).
- Step 2: Demographics (age, city, household size, rent/own).
- Step 3: Financial goals selection.
- `LoadingAnalysis.tsx`: Simulated analysis sequence displaying Penny calculating the user's financial personality before redirecting to `/breakdown`.

---

## 9. Penny Mascot System & Interactive UX

The mascot system personifies financial discipline through animated emotions and floating interactions.

```mermaid
graph LR
    subgraph Emotional States
        Default[Default: Gentle Float y: -6px]
        Waving[Waving: Arm Rotation 0 to 8 deg]
        Celebrating[Celebrating: Joy Jump y: -12px, scale: 1.05]
        Thinking[Thinking: Pondering Sway x: 3px]
        Concerned[Concerned: Subtle Droop y: 2px]
        Analyzing[Analyzing: Pulsing Focus scale: 1.02]
    end

    PennyMascot[PennyMascot Component] --> Default
    PennyMascot --> Waving
    PennyMascot --> Celebrating
    PennyMascot --> Thinking
    PennyMascot --> Concerned
    PennyMascot --> Analyzing

    FAB[PennyFAB Chat Drawer] -->|User opens drawer| PennyMascot
    FAB -->|Streams Responses| Markdown[ReactMarkdown + GFM]
```

### 9.1 Mascot Mood Engine (`components/PennyMascot.tsx`)
Driven by Framer Motion spring physics with six distinct emotional states:
1. `default`: Continuous breathing hover animation (`y: [0, -6, 0]`, 2.5s duration).
2. `waving`: Welcome wave greeting (`rotate: [0, 8, -5, 6, 0]`, 0.8s ease-in-out).
3. `celebrating`: Triggered when savings goals are met or purchases are skipped (`y: [0, -12, 0]`, `scale: [1, 1.05, 1]`).
4. `thinking`: Activated during budget calculation (`x: [0, 3, -3, 0]`).
5. `concerned`: Activated when a cart exceeds safe budget thresholds (`y: [0, 2, 0]`).
6. `analyzing`: Triggered while OCR or screenshot analysis is executing (`scale: [1, 1.02, 1]`).

### 9.2 Floating Action Button & Conversational Drawer (`components/PennyFAB.tsx`)
- Fixed floating action trigger at the bottom-right corner of all authenticated pages.
- Houses a live scrolling insight ticker (e.g. "You've spent 20% less on dining this week!").
- Opens a conversational drawer connected directly to `/api/v1/chat/`, with Markdown rendering for formatted financial advice.

---

## 10. Chrome Extension: Real-Time E-Commerce Checkout Interception

The Chrome Companion Extension is one of Penny's core innovations: it intervenes **at the exact point of sale**.

```mermaid
sequenceDiagram
    autonumber
    actor Shopper as Shopper
    participant DOM as Webpage DOM (Amazon, Target, etc.)
    participant CS as content.js
    participant BG as background.js
    participant API as FastAPI Backend (/api/v1)

    Shopper->>DOM: Navigates to Shopping Cart / Checkout
    CS->>CS: isLikelyShoppingPage() evaluates TRUE
    CS->>CS: MutationObserver detects Checkout Button
    Shopper->>DOM: Clicks "Proceed to Checkout"
    DOM->>CS: Click Event Captured (preventDefault, stopPropagation)
    CS->>CS: Injects Frosted Glass Overlay & Analyzing Modal
    CS->>BG: chrome.runtime.sendMessage("CAPTURE_SCREENSHOT")
    BG->>BG: chrome.tabs.captureVisibleTab(PNG)
    BG-->>CS: Returns screenshot dataUrl
    CS->>BG: chrome.runtime.sendMessage("ANALYZE_CART", dataUrl)
    BG->>API: POST /api/v1/transactions/analyze-cart (with Bearer Token)
    API-->>BG: CartAnalysisResponse (total, time_cost_hours, splits)
    BG-->>CS: Returns analysis JSON
    CS->>CS: Renders showResultsModal (Time-Cost Warning)
    
    alt User Decides to Skip ("I'll pass")
        Shopper->>CS: Clicks "I'll pass"
        CS->>CS: Closes overlay; User saves money and time!
    else User Confirms Purchase ("Yes, I'm sure")
        Shopper->>CS: Clicks "Yes, I'm sure"
        CS->>CS: Renders "Track this purchase?" modal
        Shopper->>CS: Clicks "Track & Continue"
        CS->>BG: chrome.runtime.sendMessage("CONFIRM_CART", items)
        BG->>API: POST /api/v1/transactions/confirm-cart
        API-->>BG: Transactions Created in Database
        CS->>DOM: Re-triggers original checkout button click
    end
```

### 10.1 E-Commerce Detection & Button Sniffing (`extension/content.js`)
- **URL Pattern Matching:** Matches against `/checkout/i`, `/cart/i`, `/basket/i`, `/payment/i`, `/order/i`.
- **Domain Matching:** Auto-triggers on `amazon`, `walmart`, `target`, `bestbuy`, `ebay`, `etsy`, `shopify`, etc.
- **Button Selectors:**
  - *Amazon-Specific:* `input[name="proceedToRetailCheckout"]`, `#proceed-to-checkout-desktop`, `form[action*="checkout"] input[type="submit"]`, `.sc-buy-box-group input[type="submit"]`.
  - *Universal Heuristic:* Scans buttons and anchors whose text or `aria-label` includes keywords: `'proceed to checkout'`, `'place order'`, `'buy now'`, `'pay now'`, `'complete purchase'`, `'submit order'`.
- **DOM MutationObserver:** Dynamically binds event interceptors even if checkout buttons are rendered asynchronously via React or Vue.

### 10.2 Deals Engine (`extension/background.js`)
If enabled, the background worker handles `FETCH_DEALS` using PricesAPI:
1. Cleans product titles by stripping noise (`US Version`, `Unlocked`, `Renewed`, parenthesis).
2. Searches `https://api.pricesapi.io/api/v1/products/search`.
3. Fetches live competitor offers and notifies the shopper if an identical product is available at a lower price elsewhere.

---

## 11. Gamification Engine: Economy, XP, Streaks & Cosmetics

Penny gamifies good financial behavior by turning budgeting into an RPG-like progression loop.

### 11.1 XP & Level Progression Formula
- **Base Rule:** Every 100 XP unlocks a new level tier:
  $$\text{Level} = \left\lfloor \frac{\text{XP}}{100} \right\rfloor + 1$$
- **XP Earning Mechanics:** Unlocking achievements awards between 50 and 500 XP.

### 11.2 The Penny Coins Economy
Users are rewarded with Penny Coins when they hit savings targets or skip impulse purchases in the browser extension. Coins are used in the Shop (`/shop`) to buy cosmetics.

### 11.3 Shop Catalog & Cosmetics Matrix (`scripts/reseed_shop.py`)

| Item Name | Category | Price (Coins) | Rarity | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Baseball Cap** | outfit | 50 | common | A classic casual look |
| **Cool Glasses** | outfit | 75 | common | Stay cool |
| **Cozy Scarf** | outfit | 80 | common | Winter ready |
| **Top Hat** | outfit | 100 | common | Fancy penguin vibes |
| **Gold Bowtie** | outfit | 150 | rare | Shiny and elegant |
| **Royal Crown** | outfit | 500 | legendary | For budget royalty |
| **Ocean Blue** | theme | 200 | common | Calm and serene dashboard |
| **Sunset Coral** | theme | 200 | common | Warm and inviting theme |
| **Midnight Dark** | theme | 200 | common | Easy on the eyes |
| **Forest Green** | theme | 200 | common | Nature-inspired theme |
| **Gold Premium** | theme | 1000 | legendary | Luxurious gold dashboard accents |
| **Sleeping Penny**| expression | 250 | rare | Passive income mode |
| **Dancing Penny** | expression | 300 | rare | Celebrate savings! |
| **Ninja Penny** | expression | 350 | rare | Stealthy savings mascot |
| **Superhero Penny**| expression | 400 | rare | Budget hero suit |
| **Net Worth Timeline**| widget | 400 | rare | See wealth growth over time |
| **Advanced Analytics**| widget | 500 | rare | Deep dive charts |
| **Investment Tracker**| widget | 600 | rare | Portfolio tracking card |
| **Streak Freeze x1** | streak | 50 | common | Protect one missed daily login |
| **Streak Freeze x3** | streak | 120 | common | Pack of three streak freezes |

---

## 12. DevOps, Containerization & Deployment Workflows

The application is fully containerized with Docker, featuring distinct environments for development (hot-reloading via bind-mounts) and production (optimized, multi-worker builds).

### 12.1 Backend Dockerfile (`backend/Dockerfile`)
Uses `python:3.14-slim` with Astral's `uv` binary:
- **Stage 1 (`base`):** Copies `/uv` and `/uvx` directly from `ghcr.io/astral-sh/uv:latest`.
- **Stage 2 (`python-deps`):** Executes `uv sync --frozen --no-cache` for deterministic lockfile resolution.
- **Stage 3 (`sources`):** Copies application source code.
- **Stage 4 (`dev`):** Runs `uvicorn app:app --host 0.0.0.0 --port 8000 --reload`.
- **Stage 5 (`prod`):** Runs `uvicorn app:app --host 0.0.0.0 --port 8000 --workers 4`.

### 12.2 Frontend Dockerfile (`frontend/Dockerfile`)
- **Stage 1 (`base`):** `node:alpine`, runs `npm install`.
- **Stage 3 (`dev`):** Runs `npm run dev` exposing port `5173`.
- **Stage 4 (`build`):** Runs `npm run build` compiling the SPA into `/frontend/dist`.
- **Stage 5 (`prod`):** Copies build output and custom `nginx.conf` into an `nginx:alpine` image.

### 12.3 Production Nginx Configuration (`frontend/nginx.conf`)
- Serves static files from `/usr/share/nginx/html` with fallback routing (`try_files $uri $uri/ /index.html;`) for React Router SPA navigation.
- Proxies `/api/` traffic directly to the backend container:
  ```nginx
  location /api/ {
      proxy_pass http://backend:8000/api/;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
  }
  ```

### 12.4 Docker Compose Environments Comparison

| Configuration Parameter | Development (`docker-compose.dev.yml`) | Production (`docker-compose.prod.yml`) |
| :--- | :--- | :--- |
| **Database Container** | `db_dev` (pgvector:pg17) | `db_prod` (pgvector:pg17) |
| **Database Volume** | `postgres_dev_data` | `postgres_prod_data` |
| **Backend Target** | `target: dev` | `target: prod` |
| **Backend Volumes** | `./backend:/backend` (bind mount for hot-reloading) | None (fully baked image) |
| **Backend Workers** | 1 (with `--reload`) | 4 uvicorn workers |
| **Frontend Target** | `target: dev` | `target: prod` |
| **Frontend Port** | `5173:5173` | `80:80` (Nginx) |
| **Environment File**| `.env.dev` | `.env.prod` |

---

## 13. Environment Configuration & Secrets Reference

The project requires specific environment variables across `.env.dev` and `.env.prod`.

| Variable Name | Required | Default / Example | Purpose |
| :--- | :--- | :--- | :--- |
| `DEBUG` | No | `"true"` | Controls debug logging and reload flags |
| `POSTGRES_HOST` | Yes | `"db"` (in Docker) / `"localhost"` | Hostname of the PostgreSQL container |
| `POSTGRES_PORT` | Yes | `5432` | Port for database connections |
| `POSTGRES_USER` | Yes | `"user"` | PostgreSQL username |
| `POSTGRES_PASSWORD` | Yes | `"password"` | PostgreSQL password |
| `POSTGRES_DB` | Yes | `"penny_db"` | Database name |
| `OPENROUTER_API_KEY`| Yes (for AI)| `"sk-or-v1-..."` | API key for Gemini 2.5 Flash vision & chat |

---

## 14. Local Setup, Development & Testing Guide

### 14.1 Prerequisites
- **Docker & Docker Compose:** Docker Desktop 4.x+ with Compose v2.
- **Node.js:** Node.js v20+ and npm (for standalone frontend development).
- **Python:** Python 3.14+ with `uv` installed (for standalone backend development).
- **Google Chrome:** For installing and testing the extension.

### 14.2 Running via Docker Compose (Recommended)

1. **Clone the Repository:**
   ```bash
   git clone <REPO_URL>
   cd Penny
   ```

2. **Configure Environment Secrets:**
   Create `.env.dev` in the project root:
   ```env
   DEBUG=true
   POSTGRES_HOST=db
   POSTGRES_PORT=5432
   POSTGRES_USER=user
   POSTGRES_PASSWORD=password
   POSTGRES_DB=db
   OPENROUTER_API_KEY=your_openrouter_api_key_here
   ```

3. **Start Development Cluster:**
   ```bash
   docker compose -f docker-compose.dev.yml up --build
   # Or using the Makefile:
   make dev
   ```

4. **Verify Running Services:**
   - **Frontend Web Dashboard:** [http://localhost:5173](http://localhost:5173)
   - **FastAPI Interactive Docs (Swagger):** [http://localhost:8000/docs](http://localhost:8000/docs)
   - **FastAPI Alternative Docs (ReDoc):** [http://localhost:8000/redoc](http://localhost:8000/redoc)
   - **PostgreSQL Database:** `localhost:5432`

### 14.3 Loading the Chrome Companion Extension

1. Open Google Chrome and navigate to `chrome://extensions/`.
2. Toggle on **Developer mode** in the upper right-hand corner.
3. Click the **Load unpacked** button.
4. Select the `extension/` directory from this repository.
5. Click the Penny puzzle-piece icon in your toolbar, log in using your credentials, and visit any supported shopping site (e.g. Amazon) to test checkout interception.

### 14.4 Running Frontend Unit Tests
```bash
cd frontend
npm install
npm run test
```

### 14.5 Reseeding the Cosmetic Shop Catalog
To reset or refresh the items in the gamification shop:
```bash
# If running backend locally:
uv run python backend/scripts/reseed_shop.py

# Or trigger via authenticated API call:
curl -X POST http://localhost:8000/api/v1/gamification/shop/reseed
```

---

*Penny: Stop spending your life away. See the true cost of your purchases.*
