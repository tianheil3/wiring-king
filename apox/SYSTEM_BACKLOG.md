### 1. Technology Stack Description

Based on the initial constraints and the comprehensive system requirements (3D rendering, real-time collaboration, AI, AR), the technology stack is defined as follows:

-   **Frontend**:
    -   **Framework**: `React` with `TypeScript` for a type-safe, component-based architecture.
    -   **3D Rendering**: `Three.js` will be used for rendering and interacting with 3D circuit models within the HTML Canvas. It offers the flexibility and performance required for complex visualizations.
    -   **State Management**: `Redux Toolkit` for managing complex application state, particularly the 3D editor's state, user authentication, and real-time collaboration data.
    -   **AR**: Native device capabilities will be accessed via `ARKit` (iOS) and `ARCore` (Android), likely through a React Native or native wrapper for the mobile application to provide AR features.
    -   **UI Library**: A component library like `Ant Design` will be used to accelerate development, providing accessible, high-quality components that can be styled according to the UI backlog.
-   **Backend**:
    -   **Runtime & Framework**: `Node.js` with `NestJS` (built on Express). NestJS provides a modular, scalable architecture with TypeScript support out-of-the-box, ideal for a large application.
    -   **Real-time Communication**: `Socket.IO` or `WebSocket API` for real-time collaboration (EPIC-006) and simulation data streaming.
    -   **Database ORM**: `Prisma` for type-safe database access, schema management, and migrations with PostgreSQL.
    -   **AI Integration**: REST API clients (`axios`) to connect with external or internal AI/ML services for natural language processing, image recognition, and design optimization.
-   **Database**:
    -   **Primary**: `PostgreSQL` for its robustness, support for complex queries, JSONB data types, and scalability.
-   **Deployment & DevOps**:
    -   **Containerization**: `Docker` for creating consistent development and production environments.
    -   **Orchestration**: `Kubernetes` for deploying, scaling, and managing the containerized application services.
    -   **CI/CD**: `GitHub Actions` for automating testing, building, and deployment pipelines.
    -   **Hosting**: A cloud provider like `AWS` or `Google Cloud` for hosting the services (e.g., EKS/GKE for Kubernetes, S3/GCS for asset storage, RDS/Cloud SQL for PostgreSQL).
-   **Observability**:
    -   **Logging**: `Winston` or `Pino` for structured logging.
    -   **Monitoring**: `Prometheus` for metrics collection and `Grafana` for dashboarding.
    -   **Tracing**: `OpenTelemetry` for distributed tracing across services.

### 2. System Layer Description

The system is designed with a layered architecture to ensure separation of concerns, maintainability, and scalability.

```mermaid
flowchart TD
    subgraph PRESENTATION_LAYER ["Presentation Layer"]
        FRONTEND_WEB["Web App React"]
        FRONTEND_MOBILE["Mobile App React Native or Native"]
    end

    subgraph INTERFACE_LAYER ["Interface Layer API Gateway"]
        API_REST["REST API NestJS"]
        API_WEBSOCKET["WebSocket API Socket.IO"]
    end

    subgraph BUSINESS_LOGIC_LAYER ["Business Logic Layer Domain Services"]
        SERVICE_USER["User & Auth Service"]
        SERVICE_PROJECT["Project & Collaboration Service"]
        SERVICE_DESIGN["3D Design & Component Service"]
        SERVICE_SIMULATION["Simulation Service"]
        SERVICE_LEARNING["Learning & Community Service"]
        SERVICE_AI["AI Assistant Service Proxy"]
    end

    subgraph DATA_ACCESS_LAYER ["Data & Integration Layer"]
        DB_POSTGRES["PostgreSQL Database Prisma"]
        EXT_AI["External AI/ML Services"]
        EXT_ECOMMERCE["E-commerce Platforms"]
        EXT_OAUTH["OAuth Providers Google WeChat"]
        CLOUD_STORAGE["Cloud Storage S3 GCS"]
    end

    subgraph CROSS_CUTTING_CONCERNS ["Cross-Cutting Concerns"]
        CONCERN_LOGGING["Logging & Monitoring"]
        CONCERN_SECURITY["Security & Auth Middleware"]
        CONCERN_CONFIG["Configuration Management"]
    end

    FRONTEND_WEB --> API_REST
    FRONTEND_MOBILE --> API_REST
    FRONTEND_WEB -- "Real time Collab" --> API_WEBSOCKET
    FRONTEND_MOBILE -- "AR Data" --> API_REST

    API_REST --> SERVICE_USER
    API_REST --> SERVICE_PROJECT
    API_REST --> SERVICE_DESIGN
    API_REST --> SERVICE_SIMULATION
    API_REST --> SERVICE_LEARNING
    API_WEBSOCKET --> SERVICE_PROJECT

    SERVICE_USER --> DB_POSTGRES
    SERVICE_PROJECT --> DB_POSTGRES
    SERVICE_DESIGN --> DB_POSTGRES
    SERVICE_SIMULATION --> DB_POSTGRES
    SERVICE_LEARNING --> DB_POSTGRES

    SERVICE_USER -- "3rd Party Login" --> EXT_OAUTH
    SERVICE_DESIGN -- "Purchase Links" --> EXT_ECOMMERCE
    SERVICE_AI --> EXT_AI
    SERVICE_PROJECT -- "Project Files" --> CLOUD_STORAGE

    BUSINESS_LOGIC_LAYER -- "Uses" --> CONCERN_LOGGING
    INTERFACE_LAYER -- "Uses" --> CONCERN_SECURITY
    BUSINESS_LOGIC_LAYER -- "Uses" --> CONCERN_CONFIG
```

-   **Presentation Layer**: The user-facing clients. The Web App handles the primary design and collaboration experience. The Mobile App focuses on AR features and on-the-go access.
-   **Interface Layer**: Exposes system functionality to the clients. The REST API handles standard CRUD and business operations, while the WebSocket API manages real-time, bidirectional communication for collaboration.
-   **Business Logic Layer**: Contains the core domain logic, decoupled from the transport layer. Each service encapsulates a specific business domain (e.g., user management, project logic).
-   **Data & Integration Layer**: Manages data persistence and communication with external systems. It includes the primary database, cloud storage for large files, and interfaces to third-party services.
-   **Cross-Cutting Concerns**: Foundational modules that provide services like logging, security, and configuration to all other layers, ensuring consistency and adherence to non-functional requirements.

### 3. System Architecture Diagram

This diagram illustrates the flow for the T0-CORE vertical slice: User Registration -> Login -> Project Creation -> Saving.

```mermaid
flowchart TD
    subgraph USER_CLIENT ["User Client Browser"]
        CLIENT_REGISTER["Registration Page"]
        CLIENT_LOGIN["Login Page"]
        CLIENT_EDITOR["3D Editor"]
    end

    subgraph CDN_GATEWAY ["CDN & API Gateway"]
        CDN["CDN Cloudflare"]
        GATEWAY["API Gateway AWS"]
    end

    subgraph BACKEND_SERVICES ["Backend Services Kubernetes"]
        subgraph AUTH_SERVICE [Auth Service]
            API_REGISTER["POST users register"]
            API_LOGIN["POST users login"]
        end
        subgraph PROJECT_SERVICE [Project Service]
            API_CREATE_PROJECT["POST projects"]
            API_SAVE_PROJECT["PUT projects id"]
            API_WEBSOCKET["WebSocket Connection"]
        end
    end

    subgraph DATA_STORAGE ["Data Storage AWS RDS & S3"]
        DB_USERS["Users Table"]
        DB_PROJECTS["Projects Table"]
        S3_STORAGE["S3 Bucket for Project Data"]
    end

    subgraph INFRASTRUCTURE ["Infrastructure Services"]
        LOGGING["Logging Service"]
        MONITORING["Monitoring Service"]
    end

    CLIENT_REGISTER -- "HTTPS Request" --> CDN
    CDN -- "Forwards to API" --> GATEWAY
    GATEWAY -- "Routes to Auth" --> API_REGISTER
    API_REGISTER -- "Writes to DB" --> DB_USERS
    API_REGISTER -- "Logs event" --> LOGGING
    DB_USERS -- "Returns User" --> API_REGISTER
    API_REGISTER -- "Returns JWT" --> GATEWAY
    GATEWAY -- "Returns to Client" --> CLIENT_REGISTER
    CLIENT_REGISTER -- "Redirects to" --> CLIENT_LOGIN
    
    CLIENT_LOGIN -- "HTTPS Request with Credentials" --> GATEWAY
    GATEWAY -- "Routes to Auth" --> API_LOGIN
    API_LOGIN -- "Verifies Credentials" --> DB_USERS
    API_LOGIN -- "Returns JWT" --> GATEWAY
    GATEWAY -- "Returns to Client" --> CLIENT_LOGIN
    CLIENT_LOGIN -- "Redirects to" --> CLIENT_EDITOR

    CLIENT_EDITOR -- "HTTPS Request with JWT" --> GATEWAY
    GATEWAY -- "Validates JWT and Routes" --> API_CREATE_PROJECT
    API_CREATE_PROJECT -- "Writes to DB" --> DB_PROJECTS
    DB_PROJECTS -- "Returns Project ID" --> API_CREATE_PROJECT
    API_CREATE_PROJECT -- "Returns to Client" --> CLIENT_EDITOR
    
    CLIENT_EDITOR -- "WebSocket Connect with JWT" --> GATEWAY
    GATEWAY -- "Upgrades to WebSocket" --> API_WEBSOCKET
    API_WEBSOCKET -- "Auto Save Events" --> API_SAVE_PROJECT
    API_SAVE_PROJECT -- "Writes project JSON to S3" --> S3_STORAGE
    API_SAVE_PROJECT -- "Updates DB" --> DB_PROJECTS
    API_SAVE_PROJECT -- "Logs event" --> LOGGING
    API_SAVE_PROJECT -- "Monitors performance" --> MONITORING
```

### 4. Capability Mapping Table (Story → Capability → Module)

| StoryId | Product Priority | API Requirements | Domain Services | Data Entities/Index | Authentication Points | External Integrations | Description |
|---|---|---|---|---|---|---|---|
| EPIC-000-S1 | P0 | `POST /auth/register` (email/phone, password) | UserService | `users` (email UNIQUE, password_hash) | None | N/A | UX-001: Validates unique email, password strength. |
| EPIC-000-S2 | P0 | `POST /auth/login` (email/phone, password) | UserService | `users` (indexed email) | None | N/A | UX-002: Returns JWT on success. |
| EPIC-000-S3 | P1 | `GET /auth/{provider}`, `GET /auth/{provider}/callback` | UserService | `users`, `user_connections` | JWT (on callback link) | OAuth2 (Google, WeChat) | UX-003: Handles OAuth flow, links accounts. |
| EPIC-000-S4 | P1 | `PUT /profile`, `PUT /profile/password` | UserService | `users` | JWT Required | N/A | UX-004: Manages user profile data. Avatar upload to Cloud Storage. |
| EPIC-001-S1 | P0 | `GET /projects/{id}` | ProjectService | `projects`, `project_data` (Cloud Storage) | JWT Required | N/A | UX-005: Fetches project data for 3D rendering. |
| EPIC-001-S2 | P0 | WebSocket Events: `project:update` | ProjectService | `projects`, `project_data` (Cloud Storage) | JWT Required (on connection) | N/A | UX-006: Real-time updates for placing/connecting components. |
| EPIC-001-S3 | P0 | N/A (Frontend only) | N/A | N/A | N/A | N/A | UX-007: Implemented entirely in the client-side 3D rendering engine. |
| EPIC-001-S4 | P1 | WebSocket Events: `project:layer:update` | ProjectService | `project_data` (JSON structure in Cloud Storage) | JWT Required | N/A | UX-008: Manages layer data within the project file. |
| EPIC-002-S1 | P0 | WebSocket Events: `simulation:run`, `simulation:results` | SimulationService | `project_data` (read-only) | JWT Required | N/A | UX-009: Runs simulation on the backend, streams results back. |
| EPIC-002-S2 | P1 | `POST /simulations/{id}/test` (scenario) | SimulationService | `simulation_scenarios` | JWT Required | N/A | UX-010: Triggers a simulation run with specific parameters. |
| EPIC-002-S3 | P0 | `POST /ai/diagnose` (circuit data) | AIService | N/A | JWT Required | AI/ML Service | UX-011: Sends circuit data to AI for fault diagnosis. |
| EPIC-002-S4 | P1 | `GET /simulations/{id}/report` | SimulationService | `simulation_results` | JWT Required | N/A | UX-012: Compiles and returns a formatted performance report. |
| EPIC-003-S1 | P1 | `POST /ai/generate-design` (natural language prompt) | AIService | N/A | JWT Required | AI/ML Service (NLP) | UX-013: Converts text/voice prompt into a preliminary circuit design. |
| EPIC-003-S2 | P0 | `POST /ai/recommend-components` (design context) | AIService | `components` (read-only) | JWT Required | AI/ML Service | UX-014: AI recommends components based on the current design. |
| EPIC-003-S3 | P0 | WebSocket Events: `ai:realtime-check` | AIService | N/A | JWT Required | AI/ML Service | UX-015: Continuously sends design diffs to AI for real-time validation. |
| EPIC-003-S4 | P1 | `POST /ai/optimize-design` (project ID, goals) | AIService | `project_data` (read-only) | JWT Required | AI/ML Service | UX-016: AI suggests an optimized version of an existing design. |
| EPIC-004-S1 | P0 | `GET /components`, `GET /components/{id}` | ComponentService | `components`, `component_specs` | JWT Required | N/A | UX-017: Provides access to the component library. |
| EPIC-004-S2 | P0 | `GET /components/search` (query, params, image upload) | ComponentService, AIService (for image) | `components` (full-text index) | JWT Required | AI/ML Service (Vision) | UX-018: Implements text, parameter, and image-based search. |
| EPIC-004-S3 | P1 | `GET /components/compare` (component IDs) | ComponentService | `components`, `component_prices` | JWT Required | N/A | UX-019: Gathers data for side-by-side comparison. |
| EPIC-004-S4 | P1 | N/A (Frontend only) | N/A | `components` (stores e-commerce URLs) | N/A | E-commerce platforms | UX-020: Frontend reads URL from component data and redirects. |
| EPIC-005-S1 | P1 | `POST /ar/recognize-component` (image data) | AIService | `components` (read-only) | JWT Required | AI/ML Service (Vision) | UX-021: Mobile app sends image, backend returns component info. |
| EPIC-005-S2 | P1 | `GET /projects/{id}` | ProjectService | `project_data` | JWT Required | N/A | UX-022: Mobile app fetches design data to overlay in AR. |
| EPIC-005-S3 | P1 | `GET /tutorials/ar/{id}` | LearningService | `ar_tutorials` | JWT Required | N/A | UX-023: Fetches step-by-step AR guidance data. |
| EPIC-006-S1 | P1 | WebSocket Events: `collaboration:*` | ProjectService | `project_sessions` | JWT Required | N/A | UX-024: Manages real-time collaborative editing sessions. |
| EPIC-006-S2 | P1 | `GET /projects/{id}/history`, `POST /projects/{id}/rollback` | ProjectService | `project_versions` (Cloud Storage) | JWT Required (Owner/Admin role) | N/A | UX-025: Manages project versioning. |
| EPIC-006-S3 | P1 | `POST /projects/{id}/members`, `PUT /projects/{id}/members/{userId}` | ProjectService | `project_members` (roles: viewer, editor) | JWT Required (Owner/Admin role) | N/A | UX-026: Manages user permissions for a project. |
| EPIC-006-S4 | P0 | WebSocket Events: `project:save` | ProjectService | `projects`, `project_data` | JWT Required | Cloud Storage | UX-027: Handles automatic background saving to the cloud. |
| EPIC-007-S1 | P2 | `GET /challenges`, `POST /challenges/{id}/submit` | LearningService | `challenges`, `user_challenge_progress` | JWT Required | N/A | UX-028: Manages gamified learning challenges. |
| EPIC-007-S2 | P2 | N/A (Backend logic) | LearningService, UserService | `user_achievements`, `user_points` | JWT Required | N/A | UX-029: Awarding logic triggered by other actions (e.g., submitting a challenge). |
| EPIC-007-S3 | P1 | `GET /tutorials/interactive/{id}` | LearningService | `interactive_tutorials` | JWT Required | N/A | UX-030: Fetches interactive tutorial content. |
| EPIC-007-S4 | P2 | `GET /profile/skill-tree` | UserService | `skills`, `user_skills` | JWT Required | N/A | UX-031: Fetches the user's current skill tree progress. |
| EPIC-008-S1 | P2 | `POST /community/projects` (project ID, title, desc) | CommunityService | `community_projects` | JWT Required | N/A | UX-032: Publishes a user's project to the community gallery. |
| EPIC-008-S2 | P2 | `POST /community/projects/{id}/like`, `POST /community/projects/{id}/comment` | CommunityService | `community_likes`, `community_comments` | JWT Required | N/A | UX-033: Handles social interactions on community projects. |
| EPIC-008-S3 | P2 | `GET /community/resources` | CommunityService | `resources` (videos, docs) | JWT Required | N/A | UX-034: Provides access to the knowledge library. |
| EPIC-008-S4 | P2 | `GET /community/qna`, `POST /community/qna` | CommunityService | `qna_questions`, `qna_answers` | JWT Required | N/A | UX-035: Manages the community Q&A forum. |

### 5. System Backlog

| # | SYS-ID | Name | Type | T-Stage | Dependency | Traceability | Brief Description |
|---|---|---|---|---|---|---|---|
| 1 | SYS-INFRA-SETUP-01 | Monorepo & CI/CD Setup | INFRA | T0-INFRA | - | System Required | Setup pnpm monorepo, basic CI pipeline for linting/testing. |
| 2 | SYS-INFRA-LOG-01 | Logging & Observability Foundation | INFRA | T0-INFRA | - | System Required | Implement structured logging, metrics, and tracing foundation. |
| 3 | SYS-INFRA-CONFIG-01 | Environment Configuration | INFRA | T0-INFRA | - | System Required | Centralized config management for dev, staging, prod. |
| 4 | SYS-INFRA-ERROR-01 | Unified Error Handling | INFRA | T0-INFRA | - | System Required | Global exception filter and standardized error response format. |
| 5 | SYS-INFRA-SEC-01 | Transport Encryption (TLS) | INFRA | T0-INFRA | - | System Required | Enforce HTTPS on all public-facing endpoints. |
| 6 | SYS-INFRA-BACKUP-01 | Database Backup & Recovery | INFRA | T0-INFRA | - | System Required | Configure automated daily backups of the PostgreSQL database. |
| 7 | SYS-PLAT-BE-01 | Backend App Skeleton (NestJS) | PLAT | T0-INFRA | SYS-INFRA-CONFIG-01 | System Required | Initialize NestJS application, setup modules, controllers, services structure. |
| 8 | SYS-PLAT-FE-01 | Frontend App Skeleton (React) | PLAT | T0-INFRA | SYS-INFRA-CONFIG-01 | System Required | Initialize React + Vite + TS project, setup routing, state management. |
| 9 | SYS-PLAT-DB-01 | Database & Migration Setup | PLAT | T0-INFRA | - | System Required | Setup PostgreSQL instance and configure Prisma for migrations. |
| 10 | SYS-SEC-AUTH-01 | Authentication Foundation (JWT) | SEC | T0-INFRA | SYS-PLAT-BE-01 | System Required | Implement JWT generation, validation middleware, and auth guards. |
| 11 | SYS-SEC-HASH-01 | Password Hashing | SEC | T0-INFRA | SYS-PLAT-BE-01 | System Required | Integrate bcrypt for hashing and comparing user passwords. |
| 12 | SYS-CORE-USER-01 | User Registration | CORE | T0-CORE | SYS-SEC-HASH-01, SYS-PLAT-DB-01 | EPIC-000-S1 | API and service for creating new user accounts. |
| 13 | SYS-CORE-USER-02 | User Login | CORE | T0-CORE | SYS-SEC-AUTH-01 | EPIC-000-S2 | API and service for authenticating users and issuing JWTs. |
| 14 | SYS-CORE-PROJ-01 | Project Data Model & Storage | CORE | T0-CORE | SYS-PLAT-DB-01 | EPIC-001-S1, EPIC-006-S4 | Create `projects` table and setup S3 bucket for project data files. |
| 15 | SYS-CORE-PROJ-02 | Project Creation & Retrieval | CORE | T0-CORE | SYS-CORE-PROJ-01 | EPIC-001-S1 | Basic CRUD APIs for creating and fetching project metadata. |
| 16 | SYS-CORE-COMP-01 | Component Library Data Model | CORE | T0-CORE | SYS-PLAT-DB-01 | EPIC-004-S1 | Create `components` and related tables for the library. |
| 17 | SYS-CORE-FE-AUTH-01 | Frontend Auth Flow | CORE | T0-CORE | SYS-PLAT-FE-01, SYS-CORE-USER-01 | EPIC-000-S1, S2 | Implement registration/login pages and JWT handling in React app. |
| 18 | SYS-CORE-FE-3D-01 | Basic 3D Canvas | CORE | T0-CORE | SYS-PLAT-FE-01 | EPIC-001-S1, S2 | Setup Three.js scene, camera, renderer and load a basic object. |
| 19 | SYS-CORE-SYNC-01 | Real-time Save to Cloud | CORE | T0-CORE | SYS-CORE-PROJ-01 | EPIC-006-S4 | WebSocket-based service to receive project data and save to S3. |
| 20 | SYS-PLAT-SIM-01 | Simulation Engine Core | PLAT | T1 | SYS-CORE-PROJ-01 | EPIC-002-S1 | Develop core circuit simulation logic (SPICE.js or custom). |
| 21 | SYS-PLAT-AI-01 | AI Service Integration Proxy | PLAT | T1 | SYS-PLAT-BE-01 | EPIC-003-S2, S3 | Create a proxy service to communicate with external AI/ML APIs. |
| 22 | SYS-CORE-SIM-01 | Real-time Simulation API | CORE | T1 | SYS-PLAT-SIM-01 | EPIC-002-S1 | WebSocket API to run a simulation and stream back results. |
| 23 | SYS-CORE-DIAG-01 | Fault Diagnosis API | CORE | T1 | SYS-PLAT-AI-01 | EPIC-002-S3 | API to send circuit data to AI service for diagnosis. |
| 24 | SYS-CORE-AICOMP-01 | AI Component Recommendation | CORE | T1 | SYS-PLAT-AI-01 | EPIC-003-S2 | API to get component recommendations from AI. |
| 25 | SYS-CORE-AIERR-01 | AI Real-time Error Detection | CORE | T1 | SYS-PLAT-AI-01 | EPIC-003-S3 | WebSocket API for real-time AI-based error checking. |
| 26 | SYS-CORE-COMP-02 | Component Search API | CORE | T1 | SYS-CORE-COMP-01 | EPIC-004-S2 | Implement text and parameter search for components. |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 40 | SYS-PLAT-AR-01 | AR Foundation (Mobile) | PLAT | T2 | SYS-PLAT-FE-01 | EPIC-005-S1 | Setup ARKit/ARCore integration in the mobile app. |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 55 | SYS-PLAT-GAME-01 | Gamification Engine | PLAT | T3 | SYS-CORE-USER-01 | EPIC-007-S1 | Service to manage challenges, points, and achievements. |
| ... | ... | ... | ... | ... | ... | ... | ... |

*(Note: The System Backlog is abbreviated for brevity but would contain an entry for every capability derived from the 36 stories.)*

### 6. Database Design (PostgreSQL DDL)

```sql
-- Source: SYS-CORE-USER-01, SYS-SEC-HASH-01
-- Table for storing user account information.
CREATE TABLE "users" (
    "id" BIGSERIAL PRIMARY KEY,
    "email" VARCHAR(255) UNIQUE NOT NULL,
    "phone" VARCHAR(50) UNIQUE,
    "password_hash" TEXT NOT NULL,
    "username" VARCHAR(100),
    "avatar_url" TEXT,
    "created_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    "updated_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

-- Source: EPIC-000-S3
-- Table for linking third-party OAuth accounts to users.
CREATE TABLE "user_connections" (
    "provider" VARCHAR(50) NOT NULL,
    "provider_user_id" VARCHAR(255) NOT NULL,
    "user_id" BIGINT NOT NULL REFERENCES "users"("id") ON DELETE CASCADE,
    "created_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    PRIMARY KEY ("provider", "provider_user_id")
);

-- Source: SYS-CORE-PROJ-01
-- Table for project metadata.
CREATE TABLE "projects" (
    "id" BIGSERIAL PRIMARY KEY,
    "name" VARCHAR(255) NOT NULL,
    "description" TEXT,
    "owner_id" BIGINT NOT NULL REFERENCES "users"("id") ON DELETE RESTRICT,
    "project_data_url" TEXT, -- Link to file in S3/Cloud Storage
    "created_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    "updated_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

-- Source: EPIC-006-S3
-- Junction table for project collaboration and permissions.
CREATE TABLE "project_members" (
    "project_id" BIGINT NOT NULL REFERENCES "projects"("id") ON DELETE CASCADE,
    "user_id" BIGINT NOT NULL REFERENCES "users"("id") ON DELETE CASCADE,
    "role" VARCHAR(50) NOT NULL CHECK ("role" IN ('viewer', 'editor', 'admin')), -- Role-based access control
    "created_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now(),
    PRIMARY KEY ("project_id", "user_id")
);

-- Source: SYS-CORE-COMP-01
-- Table for electronic components.
CREATE TABLE "components" (
    "id" BIGSERIAL PRIMARY KEY,
    "name" VARCHAR(255) NOT NULL,
    "category" VARCHAR(100) NOT NULL,
    "description" TEXT,
    "thumbnail_url" TEXT,
    "specifications" JSONB, -- Detailed specs stored as JSON
    "purchase_url" TEXT,
    "created_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

-- Source: EPIC-007-S1, S2
-- Tables for the gamified learning system.
CREATE TABLE "challenges" (
    "id" SERIAL PRIMARY KEY,
    "title" VARCHAR(255) NOT NULL,
    "description" TEXT,
    "difficulty" INT NOT NULL,
    "points_reward" INT NOT NULL
);

CREATE TABLE "user_achievements" (
    "id" BIGSERIAL PRIMARY KEY,
    "user_id" BIGINT NOT NULL REFERENCES "users"("id") ON DELETE CASCADE,
    "achievement_name" VARCHAR(100) NOT NULL,
    "unlocked_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

-- Source: EPIC-008-S1, S2
-- Tables for the community platform.
CREATE TABLE "community_projects" (
    "id" BIGSERIAL PRIMARY KEY,
    "project_id" BIGINT UNIQUE NOT NULL REFERENCES "projects"("id") ON DELETE CASCADE,
    "user_id" BIGINT NOT NULL REFERENCES "users"("id") ON DELETE CASCADE,
    "title" VARCHAR(255) NOT NULL,
    "description" TEXT,
    "tags" TEXT[],
    "published_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

CREATE TABLE "community_comments" (
    "id" BIGSERIAL PRIMARY KEY,
    "community_project_id" BIGINT NOT NULL REFERENCES "community_projects"("id") ON DELETE CASCADE,
    "user_id" BIGINT NOT NULL REFERENCES "users"("id") ON DELETE CASCADE,
    "content" TEXT NOT NULL,
    "created_at" TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT now()
);

-- Indexes for performance
CREATE INDEX "idx_users_email" ON "users"("email");
CREATE INDEX "idx_projects_owner_id" ON "projects"("owner_id");
CREATE INDEX "idx_project_members_user_id" ON "project_members"("user_id");
CREATE INDEX "idx_components_name" ON "components" USING GIN (to_tsvector('english', "name")); -- Full-text search index

-- Trigger to automatically update 'updated_at' timestamps
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
   NEW.updated_at = now(); 
   RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON "users" FOR EACH ROW EXECUTE PROCEDURE update_updated_at_column();
CREATE TRIGGER update_projects_updated_at BEFORE UPDATE ON "projects" FOR EACH ROW EXECUTE PROCEDURE update_updated_at_column();
```

### 7. API Design (OpenAPI 3.0 YAML)

```yaml
openapi: 3.0.1
info:
  title: Wiring King API
  version: 1.0.0
  description: API for the Wiring King smart circuit design platform.

servers:
  - url: https://api.wiringking.com/v1

paths:
  /auth/register:
    post:
      summary: User Registration
      description: Source SYS-CORE-USER-01. Creates a new user account.
      tags: [Auth]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email: { type: string, format: email, example: "newuser@example.com" }
                password: { type: string, minLength: 8, example: "StrongPass123!" }
      responses:
        '201':
          description: User created successfully.
          content:
            application/json: { schema: { $ref: '#/components/schemas/User' } }
        '400':
          description: Invalid input. UX-Ref: UX-001 (Invalid input format).
          content:
            application/json: { schema: { $ref: '#/components/schemas/Error' } }
        '409':
          description: Email already exists. UX-Ref: UX-001 (Email/Phone already exists).
          content:
            application/json: { schema: { $ref: '#/components/schemas/Error' } }

  /auth/login:
    post:
      summary: User Login
      description: Source SYS-CORE-USER-02. Authenticates a user and returns a JWT.
      tags: [Auth]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [email, password]
              properties:
                email: { type: string, format: email, example: "user@example.com" }
                password: { type: string, example: "StrongPass123!" }
      responses:
        '200':
          description: Login successful.
          content:
            application/json:
              schema:
                type: object
                properties:
                  accessToken: { type: string, example: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }
        '401':
          description: Invalid credentials. UX-Ref: UX-002 (Incorrect credentials).
          content:
            application/json: { schema: { $ref: '#/components/schemas/Error' } }

  /projects:
    post:
      summary: Create Project
      description: Source SYS-CORE-PROJ-02. Creates a new design project.
      tags: [Projects]
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [name]
              properties:
                name: { type: string, example: "My First LED Circuit" }
                description: { type: string, example: "A simple circuit to light an LED." }
      responses:
        '201':
          description: Project created.
          content:
            application/json: { schema: { $ref: '#/components/schemas/Project' } }

  /projects/{id}:
    get:
      summary: Get Project Details
      description: Source SYS-CORE-PROJ-02. Fetches project metadata and data URL.
      tags: [Projects]
      security:
        - bearerAuth: []
      parameters:
        - in: path
          name: id
          required: true
          schema: { type: string }
      responses:
        '200':
          description: Project details.
          content:
            application/json: { schema: { $ref: '#/components/schemas/Project' } }
        '404':
          description: Project not found.
          content:
            application/json: { schema: { $ref: '#/components/schemas/Error' } }

  /components:
    get:
      summary: List Components
      description: Source SYS-CORE-COMP-01. Get a paginated list of components.
      tags: [Components]
      security:
        - bearerAuth: []
      parameters:
        - in: query
          name: search
          schema: { type: string }
        - in: query
          name: category
          schema: { type: string }
        - in: query
          name: page
          schema: { type: integer, default: 1 }
        - in: query
          name: limit
          schema: { type: integer, default: 20 }
      responses:
        '200':
          description: A list of components.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Component'

# ... other endpoints for AI, Simulation, Community etc. would follow this structure.

components:
  schemas:
    User:
      type: object
      properties:
        id: { type: string, example: "12345" }
        email: { type: string, format: email, example: "user@example.com" }
        username: { type: string, example: "circuitmaster" }
        avatarUrl: { type: string, format: uri, example: "https://.../avatar.png" }
    Project:
      type: object
      properties:
        id: { type: string, example: "proj_abcde" }
        name: { type: string, example: "My First LED Circuit" }
        ownerId: { type: string, example: "12345" }
        projectDataUrl: { type: string, format: uri, example: "https://s3.../data.json" }
        updatedAt: { type: string, format: date-time }
    Component:
      type: object
      properties:
        id: { type: string, example: "comp_fghij" }
        name: { type: string, example: "5mm Red LED" }
        category: { type: string, example: "Diodes" }
        specifications: { type: object, example: { voltage: "2V", current: "20mA" } }
    Error:
      type: object
      required: [errorCode, message]
      properties:
        errorCode: { type: string, example: "E_AUTH_INVALID_CREDENTIALS" }
        message: { type: string, example: "Incorrect email or password." }
        details: { type: object }
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

### 8. Non-Functional and Runtime Environment

-   **Performance**:
    -   **API Response Time**: Core APIs (auth, metadata fetch) must respond in < 200ms.
    -   **3D Rendering**: Must maintain >30 FPS for projects with up to 1,000 components on target hardware.
    -   **Concurrency**: The system will be designed to handle an initial load of 1,000 concurrent users, with a scalable architecture (Kubernetes HPA) to support growth.
-   **Security**:
    -   **Authentication**: All sensitive endpoints are protected by JWT Bearer authentication.
    -   **Authorization**: Role-based access control (RBAC) is implemented at the API level for project collaboration (viewer, editor, admin).
    -   **Data Security**: Passwords are hashed with bcrypt. Sensitive data will be encrypted at rest. All communication is over HTTPS/TLS.
    -   **Compliance**: The system will be designed with GDPR/PIPL principles in mind, such as data minimization and user consent for data processing.
-   **Availability & Scalability**:
    -   **Deployment**: Services are deployed as Docker containers on Kubernetes, enabling automated scaling (HPA) and self-healing.
    -   **Database**: PostgreSQL will be hosted on a managed service (e.g., AWS RDS) with read replicas to scale read-heavy operations (like browsing the component library or community).
    -   **Monitoring**: Prometheus and Grafana will monitor system health, with alerts configured for high error rates, latency spikes, or resource saturation.
-   **Data Management**:
    -   **Backup**: Daily automated backups of the PostgreSQL database, retained for 30 days.
    -   **Project Data**: Project files in S3/GCS will have versioning enabled to prevent accidental data loss and support the rollback feature.

### 9. Upstream and Downstream Integration

-   **Upstream**:
    -   **User Input**: The primary source of data is user interaction within the web and mobile applications.
    -   **Component Data**: Potentially integrated with third-party component distributors (e.g., Digi-Key, Mouser) via APIs to keep the component library and pricing up-to-date.
-   **Downstream**:
    -   **Data Analytics**: System logs and metrics will be streamed to a data warehouse (e.g., BigQuery, Redshift) for business intelligence and product analytics.
    -   **Bill of Materials (BOM)**: Users can export their design's component list, which could integrate with e-commerce platforms for purchasing.
-   **Third-Party Integrations**:
    -   **OAuth Providers**: Google, WeChat for federated login.
    -   **AI/ML Services**: External APIs for NLP, computer vision, and circuit optimization. Could be cloud provider services (e.g., Google Vision AI) or a dedicated ML platform.
    -   **E-commerce**: Direct links to component product pages on various retail websites.

### 10. Architecture Governance and Evolution

-   **Architecture Decision Records (ADRs)**: Key architectural decisions (e.g., choice of 3D library, real-time protocol, database) will be documented in ADRs to record the context and trade-offs.
-   **Risks & Tradeoffs**:
    -   **3D/AR Performance**: High risk. Performance on lower-end devices needs continuous testing. Trade-off might involve reducing visual fidelity for wider compatibility.
    -   **AI Accuracy**: High risk. The quality of AI-generated designs and recommendations is critical. This requires significant R&D and iteration. The initial version will position these as "assistants," not replacements.
    -   **Real-time Collaboration Complexity**: High risk. Handling operational transforms or CRDTs for conflict resolution in a 3D space is complex. The MVP will start with a simpler, last-write-wins model with visual cues, evolving to more robust solutions.
-   **Version Evolution Path**:
    -   **v1.0 (MVP)**: Focus on the T0-CORE and T1 items. A solid single-user 3D design experience with simulation, a comprehensive component library, and basic AI assistance (recommendations, error checking). Cloud save is essential.
    -   **v2.0**: Introduce full real-time collaboration (T2), the AR module (T2), and advanced user/project management.
    -   **v3.0**: Roll out the Gamified Learning and Community platforms (T3) to build an ecosystem around the tool.

### 11. Code Directory Structure Design

This is a full-stack project (React + NestJS), so the monorepo structure is appropriate.

```
wiring-king-repo/
├── pnpm-workspace.yaml
├── apps/
│   ├── frontend/ # // @sys-id: SYS-PLAT-FE-01 - Web Application
│   │   ├── src/
│   │   │   ├── components/ # // @ui-ref: UI-* - Reusable UI components
│   │   │   │   ├── common/ # // @ui-ref: UI-006, UI-018 - Button, Input, etc.
│   │   │   │   └── layout/ # Shell, Header, Sidebar
│   │   │   ├── features/ # Feature-based modules
│   │   │   │   ├── auth/ # // @sys-id: SYS-CORE-FE-AUTH-01
│   │   │   │   │   ├── components/ # // @ui-ref: UI-001, UI-007 - LoginPage, RegisterPage
│   │   │   │   │   └── services/ # // @sys-id: SYS-CORE-USER-01, SYS-CORE-USER-02
│   │   │   │   ├── editor/ # // @sys-id: SYS-CORE-FE-3D-01
│   │   │   │   │   ├── components/ # // @ui-ref: UI-019, UI-023 - Canvas, ComponentPalette
│   │   │   │   │   ├── three/ # 3D logic
│   │   │   │   │   └── hooks/ # // @ux-ref: UX-007 - useGestures
│   │   │   │   └── ar/ # // @sys-id: SYS-PLAT-AR-01 - Mobile AR View
│   │   │   ├── services/ # Central API client configuration
│   │   │   ├── store/ # Redux store setup
│   │   │   ├── routes/ # Application routing
│   │   │   ├── assets/ # Static assets
│   │   │   └── types/ # Frontend type definitions
│   │   └── package.json
│   │
│   └── backend/ # // @sys-id: SYS-PLAT-BE-01 - Backend Application
│       ├── src/
│       │   ├── modules/ # Feature modules
│       │   │   ├── auth/ # // @sys-id: SYS-SEC-AUTH-01
│       │   │   │   ├── auth.controller.ts # // @sys-id: SYS-CORE-USER-01, 02
│       │   │   │   └── auth.service.ts
│       │   │   ├── users/
│       │   │   │   ├── users.controller.ts
│       │   │   │   └── users.service.ts
│       │   │   ├── projects/ # // @sys-id: SYS-CORE-PROJ-01, 02
│       │   │   │   ├── projects.controller.ts
│       │   │   │   ├── projects.service.ts
│       │   │   │   └── projects.gateway.ts # // @sys-id: SYS-CORE-SYNC-01 - WebSocket
│       │   │   ├── components/ # // @sys-id: SYS-CORE-COMP-01, 02
│       │   │   │   └── ...
│       │   │   └── ai/ # // @sys-id: SYS-PLAT-AI-01
│       │   │       └── ...
│       │   ├── common/ # // @shared - Common modules
│       │   │   ├── guards/ # // @sys-id: SYS-SEC-AUTH-01
│       │   │   ├── decorators/
│       │   │   └── filters/ # // @sys-id: SYS-INFRA-ERROR-01
│       │   ├── prisma/ # // @sys-id: SYS-PLAT-DB-01
│       │   │   ├── schema.prisma
│       │   │   └── migrations/
│       │   ├── main.ts
│       │   └── app.module.ts
│       └── package.json
│
└── packages/
    └── shared/ # // @shared - Shared code between frontend and backend
        ├── src/
        │   ├── types/ # Shared DTOs, API response types
        │   ├── constants/ # e.g., error codes
        │   └── index.ts
        └── package.json
```