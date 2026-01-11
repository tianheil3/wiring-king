# Implementation Backlog

<!-- impl-batch:TASK-SYS-INFRA-SETUP-01-01::SYS-INFRA-SETUP-01::[N/A]::TASK-SYS-INFRA-SETUP-01-02::SYS-INFRA-SETUP-01::[N/A]::TASK-SYS-INFRA-SETUP-01-03::SYS-INFRA-SETUP-01::[N/A] -->

## **TASK-SYS-INFRA-SETUP-01-01**: TASK-SYS-INFRA-SETUP-01-01

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-SETUP-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Initialize pnpm monorepo with project structure

**Task Type**: Infra

**Priority/Phase**: T0-INFRA

**Dependency**: -

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: Directory creation failures
- API/Protocol: CLI commands (pnpm, mkdir)
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: N/A
- Observability: Log monorepo initialization steps and success/failure.
- Performance Considerations: Initial setup time, negligible for runtime.
- Non-Functional: N/A

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
- Not applicable for infrastructure tasks.

**Style Carryover Strategy**
- Not applicable for infrastructure tasks.

**UI Parity Checklist (Acceptance Gate)**
- Not applicable for infrastructure tasks.

### 🔹 **Implementation Key Points**

* **Input → Output Data Structure (including type examples)**
    * Input: Directory name (`wiring-king-repo`)
    * Output: File system structure as defined in `Code Directory Structure Design`.
* **Decision point application**: N/A
* **Main Function/Class Design**
    * A shell script or set of manual CLI commands to create the initial directory structure and `pnpm-workspace.yaml`.
* Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    * Root of the repository.
* **Call Chain** (prefix → current task → downstream)
    * `CLI Commands` → `File System Operations`
* **Performance/Security/Logging Considerations**
    * Performance: Initial setup is a one-time operation.
    * Security: Ensure directory permissions are standard.
    * Logging: Use `echo` for script progress, standard output for command results.

### 🔹 **Implementation Logic Decomposition**

**Front-End Process (if applicable)**

Not applicable for this infrastructure task.

**Back-End Process (if applicable)**

Not applicable for this infrastructure task.

**Infrastructure Process**

1. Create the root directory `wiring-king-repo/`.
2. Initialize `pnpm-workspace.yaml` at the root, defining `apps/*` and `packages/*`.
3. Create `apps/frontend/` and `apps/backend/` directories.
4. Create `packages/shared/` directory.
5. Create minimal `package.json` files within `apps/frontend`, `apps/backend`, and `packages/shared`.
6. Install dependencies at the root using `pnpm install`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | File System | Create `wiring-king-repo/` root directory and subdirectories. |
| Write | `pnpm-workspace.yaml` | Define workspace configuration. |
| Write | `package.json` | Initialize empty `package.json` files in app/package roots. |
| Audit | Log Event | Log `MonorepoInitSuccess` with root directory path. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant USER as "Developer"
participant CLI as "Terminal CLI"
participant FS as "File System"
USER->>CLI: Run init commands
activate CLI
CLI->>FS: Create wiring-king-repo/
activate FS
FS-->>CLI: Dir created
CLI->>FS: Create pnpm-workspace.yaml
FS-->>CLI: File created
CLI->>FS: Create apps/frontend/
FS-->>CLI: Dir created
CLI->>FS: Create apps/backend/
FS-->>CLI: Dir created
CLI->>FS: Create packages/shared/
FS-->>CLI: Dir created
CLI->>FS: Init package.json files
FS-->>CLI: Files created
CLI->>FS: Run pnpm install
FS-->>CLI: Dependencies installed
deactivate FS
CLI-->>USER: Monorepo ready
deactivate CLI
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Directory Exists | FILE_SYSTEM_ERROR | N/A | Target directory already exists. |
| Permission Denied | FILE_SYSTEM_ERROR | N/A | Insufficient permissions to create directories/files. |
| Command Failure | CLI_ERROR | N/A | pnpm command failed during execution. |

### 🔹 **Security and Observability Hooks**

* Transport Security: N/A
* Authentication: N/A
* Log Event Naming and Field Standards: `INFRA_MONOREPO_INIT_STARTED`, `INFRA_MONOREPO_INIT_SUCCESS`, `INFRA_MONOREPO_INIT_FAILED`. Fields: `timestamp`, `details`.
* Metric Naming: N/A

### 🔹 **Acceptance Criteria (GWT)**

* ✅ Given a clean development environment
* ✅ When the monorepo initialization commands are executed
* ✅ Then `wiring-king-repo` directory is created with `apps/frontend`, `apps/backend`, `packages/shared`, and a `pnpm-workspace.yaml` at the root.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on initial monorepo structure setup. |
| Independence | ✅ | Does not depend on other application logic. |
| Testability | ✅ | Can be tested by verifying directory structure existence. |
| Small Subset Testing | ✅ | Initial setup is a self-contained operation. |

### 🔹 **Code Location**

```
wiring-king-repo/pnpm-workspace.yaml
wiring-king-repo/apps/frontend/package.json
wiring-king-repo/apps/backend/package.json
wiring-king-repo/packages/shared/package.json
```

## **TASK-SYS-INFRA-SETUP-01-02**: TASK-SYS-INFRA-SETUP-01-02

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-SETUP-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Configure shared TypeScript settings and ESLint/Prettier rules

**Task Type**: Infra

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-SETUP-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: Configuration file parsing errors
- API/Protocol: Configuration file definition
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: N/A
- Observability: Log configuration setup success/failure.
- Performance Considerations: Compile time, linting/formatting speed.
- Non-Functional: Consistency across codebase.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
- Not applicable for infrastructure tasks.

**Style Carryover Strategy**
- Not applicable for infrastructure tasks.

**UI Parity Checklist (Acceptance Gate)**
- Not applicable for infrastructure tasks.

### 🔹 **Implementation Key Points**

* **Input → Output Data Structure (including type examples)**
    * Input: Configuration settings for TypeScript, ESLint, Prettier.
    * Output: `tsconfig.json`, `.eslintrc.js`, `.prettierrc.js` files at the monorepo root.
* **Decision point application**: N/A
* **Main Function/Class Design**
    * Configuration files themselves, managed manually or via scripts.
* Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    * Root of the repository.
* **Call Chain** (prefix → current task → downstream)
    * `Developer` → `Configuration File Creation/Modification` → `TypeScript Compiler`, `ESLint`, `Prettier`
* **Performance/Security/Logging Considerations**
    * Performance: Properly configured `tsconfig.json` can optimize build times. ESLint/Prettier runs during development/CI.
    * Security: N/A for these configurations directly.
    * Logging: Capture successful application of configuration.

### 🔹 **Implementation Logic Decomposition**

**Front-End Process (if applicable)**

Not applicable for this infrastructure task.

**Back-End Process (if applicable)**

Not applicable for this infrastructure task.

**Infrastructure Process**

1. Create `tsconfig.json` at the monorepo root:
    * Define base TypeScript compiler options (e.g., `target`, `module`, `strict`, `baseUrl`, `paths`).
    * Configure `references` for `apps/*` and `packages/*` to enable project references.
    * Include shared configuration applicable to both frontend and backend.
2. Create `.eslintrc.js` at the monorepo root:
    * Extend recommended ESLint configurations (e.g., `eslint:recommended`, `@typescript-eslint/recommended`, `plugin:react/recommended`).
    * Define parser options for TypeScript.
    * Specify rules applicable across the monorepo.
3. Create `.prettierrc.js` at the monorepo root:
    * Define formatting rules (e.g., `singleQuote`, `trailingComma`, `printWidth`, `tabWidth`).
4. Ensure `package.json` in `apps/frontend`, `apps/backend`, and `packages/shared` inherit or extend these root configurations. For example, `apps/frontend/tsconfig.json` should extend `../../tsconfig.json`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | `tsconfig.json` | Root TypeScript configuration, defining compiler options and project references. |
| Write | `.eslintrc.js` | Root ESLint configuration, defining linting rules. |
| Write | `.prettierrc.js` | Root Prettier configuration, defining code formatting rules. |
| Write | `apps/*/tsconfig.json` | Extend root tsconfig for specific app/package needs. |
| Audit | Log Event | Log `ConfigSetupSuccess` for TS, ESLint, Prettier. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant DEV as "Developer"
participant ROOT_TS as "tsconfig.json (Root)"
participant ROOT_ESLINT as ".eslintrc.js (Root)"
participant ROOT_PRETTIER as ".prettierrc.js (Root)"
participant APP_FRONTEND_TS as "apps/frontend/tsconfig.json"
participant APP_BACKEND_TS as "apps/backend/tsconfig.json"
DEV->>ROOT_TS: Create/Configure
activate ROOT_TS
ROOT_TS->>APP_FRONTEND_TS: Defines base config
ROOT_TS->>APP_BACKEND_TS: Defines base config
deactivate ROOT_TS
DEV->>ROOT_ESLINT: Create/Configure
activate ROOT_ESLINT
DEV->>ROOT_PRETTIER: Create/Configure
activate ROOT_PRETTIER
DEV-->>DEV: Configurations done
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Invalid TS Config | CONFIG_ERROR | N/A | TypeScript compiler error due to invalid configuration. |
| Invalid ESLint Config | CONFIG_ERROR | N/A | ESLint reports invalid configuration syntax. |
| Invalid Prettier Config | CONFIG_ERROR | N/A | Prettier fails to format due to invalid configuration. |

### 🔹 **Security and Observability Hooks**

* Transport Security: N/A
* Authentication: N/A
* Log Event Naming and Field Standards: `INFRA_CONFIG_TS_SETUP`, `INFRA_CONFIG_ESLINT_SETUP`, `INFRA_CONFIG_PRETTIER_SETUP`. Fields: `timestamp`, `status`.
* Metric Naming: N/A

### 🔹 **Acceptance Criteria (GWT)**

* ✅ Given the monorepo structure is initialized
* ✅ When shared TypeScript, ESLint, and Prettier configurations are applied
* ✅ Then `tsconfig.json`, `.eslintrc.js`, and `.prettierrc.js` exist at the root, and applications/packages successfully inherit/extend these configurations, allowing linting and building without configuration errors.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses on defining and configuring common coding standards and tool settings. |
| Independence | ✅ | Configurations are self-contained files. |
| Testability | ✅ | Can be tested by running `tsc --noEmit`, `eslint`, `prettier --check` commands. |
| Small Subset Testing | ✅ | Configuration files are a small, focused set of assets. |

### 🔹 **Code Location**

```
wiring-king-repo/tsconfig.json
wiring-king-repo/.eslintrc.js
wiring-king-repo/.prettierrc.js
wiring-king-repo/apps/frontend/tsconfig.json
wiring-king-repo/apps/backend/tsconfig.json
wiring-king-repo/packages/shared/tsconfig.json
```

## **TASK-SYS-INFRA-SETUP-01-03**: TASK-SYS-INFRA-SETUP-01-03

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-SETUP-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Create packages/shared for shared types and constants

**Task Type**: Infra

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-SETUP-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: Module import/export errors
- API/Protocol: TypeScript module definition
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: N/A
- Observability: Log creation of shared package and example types.
- Performance Considerations: Compile time for shared types.
- Non-Functional: Maintainability, code reuse.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
- Not applicable for infrastructure tasks.

**Style Carryover Strategy**
- Not applicable for infrastructure tasks.

**UI Parity Checklist (Acceptance Gate)**
- Not applicable for infrastructure tasks.

### 🔹 **Implementation Key Points**

* **Input → Output Data Structure (including type examples)**
    * Input: N/A
    * Output: `packages/shared/src/types/index.ts` (e.g., `User` interface), `packages/shared/src/constants/index.ts` (e.g., `API_BASE_URL`), `packages/shared/src/index.ts` (exports).
* **Decision point application**: N/A
* **Main Function/Class Design**
    * `index.ts` files within `types` and `constants` subdirectories, and a root `index.ts` for the `shared` package to re-export.
* Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    * `packages/shared/`
* **Call Chain** (prefix → current task → downstream)
    * `Developer` → `packages/shared` `Module Definition` → `apps/frontend`, `apps/backend` `Import`
* **Performance/Security/Logging Considerations**
    * Performance: Minimal impact. Tree-shaking can optimize unused exports.
    * Security: Shared types/constants should not contain sensitive information.
    * Logging: Log creation of the `shared` package structure.

### 🔹 **Implementation Logic Decomposition**

**Front-End Process (if applicable)**

Not applicable for this infrastructure task.

**Back-End Process (if applicable)**

Not applicable for this infrastructure task.

**Infrastructure Process**

1. Navigate to `packages/shared/src`.
2. Create a `types/` directory:
    * Inside `types/`, create `index.ts` to define and export common interfaces/types (e.g., `User`, `ProjectMetadata`, `ApiResponse`).
    * Example:
        ```typescript
        // packages/shared/src/types/index.ts
        export interface User {
          id: string;
          email: string;
          username?: string;
          avatarUrl?: string;
        }

        export interface ApiResponse<T> {
          data: T;
          message?: string;
          errorCode?: string;
        }
        ```
3. Create a `constants/` directory:
    * Inside `constants/`, create `index.ts` to define and export application-wide constants (e.g., API endpoints, error codes).
    * Example:
        ```typescript
        // packages/shared/src/constants/index.ts
        export const API_BASE_URL = process.env.NEXT_PUBLIC_API_BASE_URL || 'http://localhost:3000/v1';
        export const AUTH_ERROR_CODES = {
          INVALID_CREDENTIALS: 'E_AUTH_INVALID_CREDENTIALS',
          EMAIL_EXISTS: 'E_AUTH_EMAIL_EXISTS',
        };
        ```
4. Create `index.ts` directly under `packages/shared/src` to re-export from `types` and `constants`:
    * Example:
        ```typescript
        // packages/shared/src/index.ts
        export * from './types';
        export * from './constants';
        ```
5. Configure `package.json` for `packages/shared` with `name` and `main`/`types` entries.
    * Example:
        ```json
        // packages/shared/package.json
        {
          "name": "@wiring-king/shared",
          "version": "1.0.0",
          "private": true,
          "main": "src/index.ts",
          "types": "src/index.ts"
        }
        ```

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | `packages/shared/src/types/index.ts` | Define shared TypeScript interfaces. |
| Write | `packages/shared/src/constants/index.ts` | Define shared constant values. |
| Write | `packages/shared/src/index.ts` | Export all shared components for easy import. |
| Write | `packages/shared/package.json` | Configure package name and entry points. |
| Audit | Log Event | Log `SharedPackageCreationSuccess` with module names. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant DEV as "Developer"
participant FS as "File System"
participant SHARED_PKG as "packages/shared"
participant SHARED_TYPES as "shared/src/types/index.ts"
participant SHARED_CONST as "shared/src/constants/index.ts"
participant SHARED_ROOT as "shared/src/index.ts"
DEV->>SHARED_PKG: Create src/types/ dir
activate SHARED_PKG
SHARED_PKG->>FS: mkdir src/types
FS-->>SHARED_PKG: Dir created
SHARED_PKG->>SHARED_TYPES: Create User/Project interfaces
SHARED_TYPES-->>SHARED_PKG: Interfaces defined
SHARED_PKG->>SHARED_CONST: Create API_BASE_URL constant
SHARED_CONST-->>SHARED_PKG: Constants defined
SHARED_PKG->>SHARED_ROOT: Create main exports
SHARED_ROOT-->>SHARED_PKG: Exports configured
deactivate SHARED_PKG
DEV-->>DEV: Shared package structure ready
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| File Creation Error | FILE_SYSTEM_ERROR | N/A | Failed to create shared package files. |
| TS Compilation Error | COMPILATION_ERROR | N/A | TypeScript errors in shared type definitions. |

### 🔹 **Security and Observability Hooks**

* Transport Security: N/A
* Authentication: N/A
* Log Event Naming and Field Standards: `INFRA_SHARED_PACKAGE_CREATED`, `INFRA_SHARED_TYPES_DEFINED`, `INFRA_SHARED_CONSTANTS_DEFINED`. Fields: `timestamp`, `file`.
* Metric Naming: N/A

### 🔹 **Acceptance Criteria (GWT)**

* ✅ Given the monorepo structure is initialized
* ✅ When `packages/shared` is created with `src/types` and `src/constants` directories, and a root `src/index.ts`
* ✅ Then `apps/frontend` and `apps/backend` can successfully import types and constants from `@wiring-king/shared`.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Provides a central place for shared code definitions. |
| Independence | ✅ | The shared package is a self-contained module. |
| Testability | ✅ | Can be tested by attempting imports in dependent packages and ensuring successful compilation. |
| Small Subset Testing | ✅ | Focuses on creating directory structure and defining initial types/constants. |

### 🔹 **Code Location**

```
wiring-king-repo/packages/shared/src/types/index.ts
wiring-king-repo/packages/shared/src/constants/index.ts
wiring-king-repo/packages/shared/src/index.ts
wiring-king-repo/packages/shared/package.json
```

---

【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-INFRA-SETUP-01-01 | 1 | ✅ exactly one |
| TASK-SYS-INFRA-SETUP-01-02 | 1 | ✅ exactly one |
| TASK-SYS-INFRA-SETUP-01-03 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-INFRA-SETUP-01-04::SYS-INFRA-SETUP-01::[N/A]::TASK-SYS-INFRA-LOG-01-01::SYS-INFRA-LOG-01::[N/A]::TASK-SYS-INFRA-LOG-01-02::SYS-INFRA-LOG-01::[N/A] -->

## Task List Index Table

| Seq | Task-ID | Task Name |
| --- | ------- | --------- |
| 1 | TASK-SYS-INFRA-SETUP-01-04 | Setup basic GitHub Actions CI pipeline for linting and testing |
| 2 | TASK-SYS-INFRA-LOG-01-01 | Implement Winston/Pino based structured logging service module |
| 3 | TASK-SYS-INFRA-LOG-01-02 | Create a NestJS middleware for logging all incoming HTTP requests |

## **TASK-SYS-INFRA-SETUP-01-04**: Setup basic GitHub Actions CI pipeline for linting and testing

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-SETUP-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Setup basic GitHub Actions CI pipeline for linting and testing

**Task Type**: Infra

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-SETUP-01-02 (Assumed monorepo setup, not in current list, but implied by 'basic')

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: N/A
- API/Protocol: N/A
- Database Changes: N/A
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: N/A
- Observability: GitHub Actions run logs
- Performance Considerations: CI run time should be optimized for quick feedback.
- Non-Functional: Automate code quality checks, ensure consistent environment.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples):**
    *   Input: `push` or `pull_request` event to main/develop branches.
    *   Output: GitHub Actions workflow run status (Success/Failure)
*   **Decision point application**: N/A
*   **Main Function/Class Design** (including responsibilities):
    *   A `.github/workflows/ci.yml` file to define the CI workflow.
    *   Jobs for `lint` and `test` across `apps/frontend` and `apps/backend`.
*   **Code Location** (by Monorepo directory: apps/api/core/infra, etc.):
    `wiring-king-repo/.github/workflows/ci.yml`
*   **Call Chain** (prefix → current task → downstream):
    `GitHub Push/PR` → `GitHub Actions Runner` → `ci.yml Workflow` → `lint job` & `test job`
*   **Performance/Security/Logging Considerations**:
    *   Performance: Use caching for `pnpm` dependencies to speed up subsequent runs.
    *   Security: Ensure GitHub Actions permissions are scoped appropriately. Avoid exposing sensitive secrets directly in logs.
    *   Logging: GitHub Actions provides built-in logging for each step.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process (if applicable)**

1.  Request Handling (Controller or Route): N/A (Triggered by Git events)
2.  Business Logic (Service Methods + Dependent Capability Calls):
    *   **Workflow Definition**: Create `ci.yml` in `.github/workflows`.
    *   **Trigger Events**: Configure `on: [push, pull_request]` for `main` and `develop` branches.
    *   **Jobs**:
        *   `lint`:
            *   Checks out code.
            *   Sets up Node.js.
            *   Installs `pnpm` dependencies (with caching).
            *   Runs `pnpm lint` in `apps/frontend` and `apps/backend`.
        *   `test`:
            *   Checks out code.
            *   Sets up Node.js.
            *   Installs `pnpm` dependencies (with caching).
            *   Runs `pnpm test` in `apps/frontend` and `apps/backend`.
3.  Data Access (Prisma Models and Query Methods): N/A
4.  Error and Exception Handling: GitHub Actions will report job failures if linting or testing commands exit with a non-zero status code.
5.  Logging and Metrics: Standard GitHub Actions workflow logs.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| ---- | ----------------- | ----------- |
| Read | Git Repository    | Workflow reads `.github/workflows/ci.yml` and project source code. |
| Audit | GitHub Actions Logs | Records start/end, steps, and success/failure of CI jobs. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant GITHUB as "GitHub Repo"
participant GHACTIONS as "GitHub Actions"
participant MONOREPO as "Monorepo Files"
participant FRONTEND_APP as "apps/frontend"
participant BACKEND_APP as "apps/backend"

GITHUB->>GHACTIONS: Push/PR event
activate GHACTIONS
GHACTIONS->>MONOREPO: Checkout code
MONOREPO-->>GHACTIONS: Code retrieved
GHACTIONS->>GHACTIONS: Setup Node.js & pnpm
GHACTIONS->>FRONTEND_APP: Run lint command
activate FRONTEND_APP
FRONTEND_APP-->>GHACTIONS: Lint results
deactivate FRONTEND_APP
GHACTIONS->>BACKEND_APP: Run lint command
activate BACKEND_APP
BACKEND_APP-->>GHACTIONS: Lint results
deactivate BACKEND_APP
GHACTIONS->>FRONTEND_APP: Run test command
activate FRONTEND_APP
FRONTEND_APP-->>GHACTIONS: Test results
deactivate FRONTEND_APP
GHACTIONS->>BACKEND_APP: Run test command
activate BACKEND_APP
BACKEND_APP-->>GHACTIONS: Test results
deactivate BACKEND_APP
GHACTIONS->>GITHUB: Update PR/Commit status
deactivate GHACTIONS
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Linting Failure | CI_LINT_ERROR | N/A         | Linting failed, check logs for details. |
| Test Failure | CI_TEST_ERROR | N/A         | Tests failed, check logs for details. |
| Workflow Error | CI_WORKFLOW_ERROR | N/A         | GitHub Actions workflow failed. |

### 🔹 **Security and Observability Hooks**

*   Transport Security: GitHub Actions runs within GitHub's secure infrastructure.
*   Authentication: N/A (triggered by Git events).
*   Log Event Naming and Field Standards: GitHub Actions provides detailed step-by-step logs automatically.
*   Metric Naming: GitHub provides metrics on workflow run times and success rates.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a new pull request or push to `main`/`develop` branches
*   ✅ When the CI workflow is triggered
*   ✅ Then `pnpm lint` and `pnpm test` commands should run successfully for both frontend and backend apps.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅          | The CI pipeline is solely responsible for linting and testing. |
| Independence | ✅          | Jobs run independently, though lint usually precedes test. |
| Testability | ✅          | The workflow itself is not unit-tested, but its success relies on lint and test commands. |
| Small Subset Testing | ✅          | Individual jobs can be debugged; local lint/test commands verify logic. |

### 🔹 **Code Location**

```
.github/workflows/ci.yml
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **TASK-SYS-INFRA-LOG-01-01**: Implement Winston/Pino based structured logging service module

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-LOG-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Implement Winston/Pino based structured logging service module

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-BE-01 (Backend App Skeleton (NestJS))

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   Input Validation: N/A
-   Exceptions: Logger should gracefully handle its own internal errors.
-   API/Protocol: N/A
-   Database Changes: N/A
-   UI/Components: N/A
-   Interaction Logic: N/A
-   Business Boundary Condition: N/A
-   Observability: Structured logs, log levels (info, warn, error, debug, verbose), timestamping.
-   Performance Considerations: Asynchronous logging to minimize impact on request/response times.
-   Non-Functional: Internationalization (log messages are typically English for system, but user-facing errors might need i18n later).

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples):**
    *   Input: Log level (e.g., `info`), message (string), context (string, e.g., `UserService`), optional metadata (object, e.g., `{ userId: '123' }`).
    *   Output: JSON formatted log entries to `stdout` (for Docker/Kubernetes to collect) and potentially to a file.
        *   Example: `{"level":"info","timestamp":"2023-10-27T10:00:00.000Z","context":"UserService","message":"User registered successfully","userId":"123"}`
*   **Decision point application**: N/A
*   **Main Function/Class Design** (including responsibilities):
    *   `LoggerService` (NestJS custom logger, implements `LoggerService` interface from `@nestjs/common`).
    *   Utilizes `Winston` (or `Pino`) for actual logging implementation.
    *   Configures transports (console for development, file/HTTP for production).
    *   Handles log levels based on environment configuration.
*   **Code Location** (by Monorepo directory: apps/api/core/infra, etc.):
    `apps/backend/src/common/logger/logger.module.ts`
    `apps/backend/src/common/logger/logger.service.ts`
    `apps/backend/src/common/logger/logger.config.ts`
*   **Call Chain** (prefix → current task → downstream):
    `NestJS App Bootstrap` → `LoggerModule registration` → `LoggerService injection` → `Other Services/Controllers calling LoggerService.log()`
*   **Performance/Security/Logging Considerations**:
    *   Performance: Winston/Pino are high-performance loggers. Asynchronous logging to `stdout` is efficient.
    *   Security: Ensure no sensitive data (e.g., raw passwords, API keys) is logged. Mask or redact sensitive fields.
    *   Logging: Structured JSON format for easy parsing by log aggregation systems (e.g., ELK stack, Grafana Loki).

### 🔹 **Implementation Logic Decomposition**

**Back-End Process (if applicable)**

1.  Request Handling (Controller or Route): N/A
2.  Business Logic (Service Methods + Dependent Capability Calls):
    *   **Logger Configuration (`logger.config.ts`)**:
        *   Define `Winston.LoggerOptions` based on `NODE_ENV`.
        *   Use `format.combine`, `format.timestamp`, `format.json`.
        *   For development, include `format.prettyPrint` or `format.colorize`.
        *   Configure transports: `ConsoleTransport` (always, to `stdout`), potentially `FileTransport` (for local debug).
        *   Set log level from environment variable (e.g., `LOG_LEVEL=info`).
    *   **Logger Service (`logger.service.ts`)**:
        *   Implement `NestJS LoggerService` interface methods (`log`, `error`, `warn`, `debug`, `verbose`).
        *   Inject configured `Winston` instance.
        *   Pass context and metadata to Winston.
        *   Ensure error logging includes stack traces.
    *   **Logger Module (`logger.module.ts`)**:
        *   Export `LoggerService`.
        *   Provide `LoggerService` as a custom provider.
        *   Register `LoggerModule` globally in `app.module.ts` or import it where needed.
3.  Data Access (Prisma Models and Query Methods): N/A
4.  Error and Exception Handling: The logger itself should not throw errors that crash the application. Winston/Pino handle transport-level errors internally.
5.  Logging and Metrics: Each log call results in a structured log entry. No specific metrics in this task, but logs feed into monitoring systems.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| ---- | ----------------- | ----------- |
| Write | Standard Output   | Writes structured JSON log messages. |
| Read | Environment Variables | Reads `LOG_LEVEL` for configuration. |
| Audit | Log Event         | Captures application events, errors, and debugging information. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant MAIN as "main.ts"
participant APP_MODULE as "app.module.ts"
participant LOG_MODULE as "logger.module.ts"
participant LOG_SERVICE as "logger.service.ts"
participant LOG_CONFIG as "logger.config.ts"
participant WINSTON as "Winston Logger"
participant CONSOLE as "stdout"

MAIN->>APP_MODULE: Imports
APP_MODULE->>LOG_MODULE: Global registration
activate LOG_MODULE
LOG_MODULE->>LOG_CONFIG: Load configuration
activate LOG_CONFIG
LOG_CONFIG-->>LOG_MODULE: Returns options
deactivate LOG_CONFIG
LOG_MODULE->>WINSTON: Initialize with options
activate WINSTON
WINSTON-->>LOG_MODULE: Ready
LOG_MODULE-->>APP_MODULE: Provides LoggerService
deactivate LOG_MODULE
APP_MODULE-->>MAIN: Application starts

loop Application Lifecycle
    participant ANY_SERVICE as "AnyService"
    ANY_SERVICE->>LOG_SERVICE: info("User created", { userId })
    activate LOG_SERVICE
    LOG_SERVICE->>WINSTON: log(level, message, metadata)
    activate WINSTON
    WINSTON->>CONSOLE: Write JSON log
    deactivate WINSTON
    LOG_SERVICE-->>ANY_SERVICE: Returns
    deactivate LOG_SERVICE
end
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Logger Init Fail | LOG_INIT_FAILED | 500         | Internal server error during logger initialization. |
| Log Message Error | LOG_MESSAGE_ERROR | N/A         | Failed to process log message (e.g., malformed metadata). |

### 🔹 **Security and Observability Hooks**

*   Transport Security: Logs are typically sent to secure aggregators, but direct transport is usually internal to the infrastructure.
*   Authentication: N/A
*   Log Event Naming and Field Standards: Use consistent field names (e.g., `timestamp`, `level`, `context`, `message`, `correlationId`). Ensure log levels are respected.
*   Metric Naming: N/A (this task is about logging, not direct metrics).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the backend application starts
*   ✅ When a service calls `loggerService.log('info', 'Test message', { data: 'value' })`
*   ✅ Then a structured JSON log entry containing `level`, `timestamp`, `context`, `message`, and `data` should be output to `stdout`.
*   ✅ Given `LOG_LEVEL=error` is set
*   ✅ When `loggerService.debug()` is called
*   ✅ Then no log entry should be emitted for debug level.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅          | The module is solely responsible for logging functionality. |
| Independence | ✅          | Can be easily swapped with another logging implementation (e.g., Pino) due to NestJS `LoggerService` interface. |
| Testability | ✅          | The `LoggerService` can be mocked for testing components that depend on it. |
| Small Subset Testing | ✅          | Can unit test log formatting, level filtering, and transport configuration. |

### 🔹 **Code Location**

```
apps/backend/src/common/logger/logger.module.ts
apps/backend/src/common/logger/logger.service.ts
apps/backend/src/common/logger/logger.config.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **TASK-SYS-INFRA-LOG-01-02**: Create a NestJS middleware for logging all incoming HTTP requests

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-LOG-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Create a NestJS middleware for logging all incoming HTTP requests

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-LOG-01-01 (Winston/Pino based structured logging service module)

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   Input Validation: N/A
-   Exceptions: Middleware should not crash on request/response processing errors; log them gracefully.
-   API/Protocol: HTTP requests.
-   Database Changes: N/A
-   UI/Components: N/A
-   Interaction Logic: N/A
-   Business Boundary Condition: N/A
-   Observability: Log request method, URL, status code, response time, IP address, user agent, potentially request body (for debug, not prod), and correlation ID.
-   Performance Considerations: Minimal overhead, asynchronous logging.
-   Non-Functional: Ensure log data respects privacy (e.g., anonymize IPs if necessary for compliance).

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples):**
    *   Input: `IncomingMessage` (request), `ServerResponse` (response) from Express/Fastify.
    *   Output: Structured JSON log entries for each request/response cycle.
        *   Example: `{"level":"info","timestamp":"2023-10-27T10:01:00.000Z","context":"RequestLogger","method":"GET","url":"/api/v1/projects/123","statusCode":200,"responseTimeMs":55,"ip":"192.168.1.1","userAgent":"Mozilla/5.0 (...)"}`
*   **Decision point application**: N/A
*   **Main Function/Class Design** (including responsibilities):
    *   `RequestLoggerMiddleware` (implements `NestMiddleware`).
    *   Injects the `LoggerService` from `TASK-SYS-INFRA-LOG-01-01`.
    *   Logs request details before passing to the next handler.
    *   Logs response details (status code, duration) after the response is sent.
    *   Generates a unique `correlationId` for each request.
*   **Code Location** (by Monorepo directory: apps/api/core/infra, etc.):
    `apps/backend/src/common/middleware/request-logger.middleware.ts`
    `apps/backend/src/app.module.ts` (for applying middleware)
*   **Call Chain** (prefix → current task → downstream):
    `HTTP Request` → `NestJS Application` → `RequestLoggerMiddleware` → `Controller/Route Handler` → `RequestLoggerMiddleware` (post-response) → `HTTP Response`
*   **Performance/Security/Logging Considerations**:
    *   Performance: Use `process.hrtime.bigint()` for accurate response time measurement. Asynchronous logging prevents blocking.
    *   Security: Be cautious about logging sensitive request bodies (passwords, PII). Redact or omit in production. Mask client IP addresses if GDPR/PIPL applies.
    *   Logging: The middleware ensures that every request/response lifecycle is captured, including timing and status, which is crucial for monitoring and debugging. Use the `correlationId` to trace a request end-to-end.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process (if applicable)**

1.  Request Handling (Controller or Route):
    *   **Middleware Definition (`request-logger.middleware.ts`)**:
        *   `@Injectable()` class implementing `NestMiddleware`.
        *   Constructor injects `LoggerService`.
        *   `use(req: Request, res: Response, next: NextFunction)` method.
        *   Generate a `correlationId` (e.g., UUID) and attach it to `req.headers` or `res.locals` to propagate to downstream logs.
        *   Record `startTime` using `process.hrtime.bigint()`.
        *   Log initial request details (method, URL, IP, user-agent, correlationId).
        *   Attach an event listener to `res.on('finish', ...)` to capture `statusCode` and calculate `responseTimeMs` when the response finishes.
        *   Call `next()` to pass control to the next middleware/handler.
2.  Business Logic (Service Methods + Dependent Capability Calls): N/A (this is infrastructure/cross-cutting concern).
3.  Data Access (Prisma Models and Query Methods): N/A
4.  Error and Exception Handling: Wrap `res.on('finish')` logic in a `try-catch` to prevent middleware errors from affecting the application. Use `LoggerService.error` for internal middleware errors.
5.  Logging and Metrics: Each HTTP request triggers two log entries (pre-request and post-response) containing relevant metadata. The response log includes `statusCode` and `responseTimeMs`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| ---- | ----------------- | ----------- |
| Read | HTTP Request/Response | Reads request headers, URL, method; reads response status code. |
| Write | Standard Output   | Writes structured JSON log messages for requests. |
| Audit | Log Event         | Records detailed information about each HTTP transaction. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLIENT as "Client Browser"
participant GATEWAY as "API Gateway"
participant NESTJS_APP as "NestJS App"
participant REQ_LOGGER as "RequestLoggerMiddleware"
participant CONTROLLER as "Controller"
participant LOG_SERVICE as "LoggerService"
participant CONSOLE as "stdout"

CLIENT->>GATEWAY: HTTP Request
GATEWAY->>NESTJS_APP: Forward Request
activate NESTJS_APP
NESTJS_APP->>REQ_LOGGER: Apply Middleware (req, res)
activate REQ_LOGGER
REQ_LOGGER->>LOG_SERVICE: info("Incoming Request", metadata)
activate LOG_SERVICE
LOG_SERVICE->>CONSOLE: Write pre-request log
deactivate LOG_SERVICE
REQ_LOGGER->>CONTROLLER: next()
activate CONTROLLER
CONTROLLER-->>REQ_LOGGER: Response stream starts
deactivate CONTROLLER
REQ_LOGGER->>REQ_LOGGER: Attach 'finish' listener
REQ_LOGGER-->>NESTJS_APP: next()
deactivate REQ_LOGGER
NESTJS_APP->>GATEWAY: Send Response
GATEWAY->>CLIENT: Send Response

NESTJS_APP->>REQ_LOGGER: 'finish' event triggered
activate REQ_LOGGER
REQ_LOGGER->>LOG_SERVICE: info("Request Completed", metadata)
activate LOG_SERVICE
LOG_SERVICE->>CONSOLE: Write post-response log
deactivate LOG_SERVICE
deactivate REQ_LOGGER
deactivate NESTJS_APP
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Middleware Crash | LOG_MIDDLEWARE_ERROR | 500         | Internal server error during request logging. |
| Sensitive Data Logged | LOG_SECURITY_ALERT | N/A         | (Internal Alert) Sensitive data logged inappropriately. |

### 🔹 **Security and Observability Hooks**

*   Transport Security: Standard HTTPS/TLS for the HTTP request itself.
*   Authentication: This middleware runs before authentication; sensitive user data in headers (e.g., JWT) should not be logged in plaintext.
*   Log Event Naming and Field Standards: Use consistent fields like `method`, `url`, `statusCode`, `responseTimeMs`, `ip`, `userAgent`, `correlationId`. Ensure `correlationId` is generated and used consistently across logs for a single request.
*   Metric Naming: `http_request_total` (with labels for method, path, status), `http_request_duration_seconds` (histogram).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the backend application is running
*   ✅ When an HTTP request is received (e.g., `GET /auth/login`)
*   ✅ Then a structured log entry should appear in `stdout` at the start of the request, containing method, URL, and a `correlationId`.
*   ✅ When the HTTP response for that request is sent
*   ✅ Then another structured log entry should appear in `stdout` at the end of the request, containing the same `correlationId`, `statusCode`, and `responseTimeMs`.
*   ✅ Given a `POST /auth/register` request with a body containing a password
*   ✅ When the `RequestLoggerMiddleware` processes it
*   ✅ Then the password field should be redacted or omitted from the logged request body (if request body logging is enabled for debug).

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅          | Focuses solely on logging HTTP request/response metadata. |
| Independence | ✅          | Can be enabled/disabled or replaced independently of core business logic. |
| Testability | ✅          | Can be unit-tested by mocking `Request`, `Response`, `NextFunction`, and `LoggerService`. |
| Small Subset Testing | ✅          | Middleware logic can be tested in isolation to verify log content and timing. |

### 🔹 **Code Location**

```
apps/backend/src/common/middleware/request-logger.middleware.ts
apps/backend/src/app.module.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-INFRA-SETUP-01-04 | 1 | ✅ exactly one |
| TASK-SYS-INFRA-LOG-01-01 | 1 | ✅ exactly one |
| TASK-SYS-INFRA-LOG-01-02 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-INFRA-LOG-01-03::SYS-INFRA-LOG-01::[N/A]::TASK-SYS-INFRA-LOG-01-04::SYS-INFRA-LOG-01::[N/A]::TASK-SYS-INFRA-CONFIG-01-01::SYS-INFRA-CONFIG-01::[N/A] -->

## **Task-ID**: TASK-SYS-INFRA-LOG-01-03

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-LOG-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Setup Prometheus client and basic metrics (e.g., HTTP request duration)

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-BE-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: N/A
- API/Protocol: Expose `/metrics` endpoint for Prometheus scraping.
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: NestJS application automatically collects and exposes metrics.
- Business Boundary Condition: N/A
- Observability: Collect HTTP request duration, CPU usage, memory usage, and other Node.js process metrics.
- Performance Considerations: Metrics collection should have minimal overhead.
- Non-Functional: Standardized metric names and labels.

### 🔹 **Implementation Key Points**

* **Input → Output Data Structure (including type examples)**
  - Input: HTTP request
  - Output: Prometheus metrics format (text-based, scraped by Prometheus)
  - Example metric output:
    ```
    # HELP http_request_duration_seconds Duration of HTTP requests in seconds.
    # TYPE http_request_duration_seconds histogram
    http_request_duration_seconds_bucket{le="0.005",method="GET",path="/auth/login",status="200"} 1
    http_request_duration_seconds_bucket{le="0.01",method="GET",path="/auth/login",status="200"} 1
    ...
    http_request_duration_seconds_sum{method="GET",path="/auth/login",status="200"} 0.007
    http_request_duration_seconds_count{method="GET",path="/auth/login",status="200"} 1
    ```
* **Decision point application**: N/A
* **Main Function/Class Design**
  - `MetricsModule`: NestJS module to encapsulate Prometheus client setup and providers.
  - `MetricsService`: A service responsible for initializing `prom-client` registers and providing access to custom metrics.
  - `HttpMetricsInterceptor`: A NestJS interceptor to measure HTTP request duration and update metrics.
  - `MetricsController`: Exposes the `/metrics` endpoint.
* **Code Location**
  - `apps/backend/src/modules/metrics/metrics.module.ts`
  - `apps/backend/src/modules/metrics/metrics.service.ts`
  - `apps/backend/src/modules/metrics/http-metrics.interceptor.ts`
  - `apps/backend/src/modules/metrics/metrics.controller.ts`
  - `apps/backend/src/main.ts` (for global interceptor registration and module import)
* **Call Chain**
  - `main.ts` (registers `MetricsModule`, global `HttpMetricsInterceptor`) → `HttpMetricsInterceptor` (collects duration) → `MetricsService` (updates metrics) → `prom-client` (stores metrics).
  - Prometheus scraper → `MetricsController` (handles `/metrics`) → `MetricsService` (exports metrics) → `prom-client` (provides metrics).
* **Performance/Security/Logging Considerations**
  - Performance: `prom-client` is optimized for performance; interceptor operations are minimal.
  - Security: The `/metrics` endpoint should ideally be restricted to internal network or specific IPs in production environments.
  - Logging: Log metrics initialization and any errors during collection/exposure.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1. Request Handling (Controller or Route)
   - `MetricsController` will handle GET requests to `/metrics`.
   - It will use `MetricsService` to retrieve the current metrics in Prometheus text format.
2. Business Logic (Service Methods + Dependent Capability Calls)
   - `MetricsService.onModuleInit()`: Initializes `prom-client` default metrics (CPU, memory, GC, etc.).
   - `MetricsService.getMetrics()`: Returns metrics collected by `prom-client`.
   - `HttpMetricsInterceptor.intercept()`:
     - On request start, records `startTime`.
     - On request completion (success/failure), calculates `duration`.
     - Increments `httpRequestDurationHistogram` with appropriate labels (method, path, status code).
3. Data Access (Prisma Models and Query Methods): N/A (metrics are in-memory).
4. Error and Exception Handling
   - Any errors during `prom-client` initialization or metric collection should be logged.
   - `/metrics` endpoint should return 500 if metrics cannot be collected.
5. Logging and Metrics
   - Use structured logging (e.g., Winston) for events like "MetricsModule initialized", "Metrics endpoint accessed".
   - Metrics will be self-collected by `prom-client`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | In-memory `prom-client` registry | HTTP request durations and other system metrics are recorded. |
| Read | In-memory `prom-client` registry | `MetricsController` reads metrics when `/metrics` is accessed. |
| Audit | Log Event | Log when metrics module starts and when `/metrics` is scraped. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant APP as "main.ts"
participant METRICSM as "MetricsModule"
participant METRICSC as "MetricsService"
participant HTTPINT as "HttpMetricsInterceptor"
participant PROMC as "prom-client"
participant EXPAPP as "Express App"
participant METCONT as "MetricsController"
participant PROMSCR as "Prometheus Scraper"

APP->>METRICSM: imports
activate METRICSM
METRICSM->>METRICSC: provides instance
activate METRICSC
METRICSC->>PROMC: registers defaults
PROMC-->>METRICSC: confirms registration
deactivate METRICSC
APP->>HTTPINT: registers global
APP->>METCONT: exposes /metrics
deactivate METRICSM

EXPAPP->>HTTPINT: HTTP request
activate HTTPINT
HTTPINT->>PROMC: start timer
PROMC-->>HTTPINT: timer reference
HTTPINT->>EXPAPP: forward request
activate EXPAPP
EXPAPP->>EXPAPP: process request
EXPAPP-->>HTTPINT: return response
deactivate EXPAPP
HTTPINT->>PROMC: record duration
PROMC-->>HTTPINT: duration recorded
deactivate HTTPINT

PROMSCR->>METCONT: GET /metrics
activate METCONT
METCONT->>METRICSC: getMetrics()
activate METRICSC
METRICSC->>PROMC: collect metrics
PROMC-->>METRICSC: return metrics
deactivate METRICSC
METCONT-->>PROMSCR: return metrics text
deactivate METCONT
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Metrics collection error | METRICS_COLLECTION_ERROR | 500 | Failed to collect metrics. |
| Unauthorized access to /metrics | UNAUTHORIZED | 401/403 | Access to metrics endpoint denied. |

### 🔹 **Security and Observability Hooks**

* Transport Security: All endpoints, including `/metrics`, will be exposed over HTTPS/TLS.
* Authentication: Consider implementing an IP whitelist or API key for `/metrics` endpoint in production.
* Log Event Naming and Field Standards:
    - `metrics.init.success`: { message: "Metrics module initialized" }
    - `metrics.scrape.request`: { ip: "...", userAgent: "..." }
    - `metrics.scrape.error`: { error: "...", message: "Failed to gather metrics" }
* Metric Naming:
    - `http_request_duration_seconds_bucket`: HTTP request duration histogram.
    - `http_request_duration_seconds_sum`: Total HTTP request duration.
    - `http_request_duration_seconds_count`: Total HTTP requests.
    - Standard Node.js process metrics (e.g., `nodejs_eventloop_lag_seconds`, `process_cpu_seconds_total`).

### 🔹 **Acceptance Criteria (GWT)**

* ✅ Given the NestJS application is running
* ✅ When I access `GET /metrics`
* ✅ Then I receive a text response in Prometheus exposition format containing HTTP request duration and Node.js process metrics.
* ✅ Given the NestJS application is running
* ✅ When an HTTP request is made to any endpoint
* ✅ Then the `http_request_duration_seconds` metric is updated with the request's method, path, status, and duration.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | `MetricsService` manages metrics, `HttpMetricsInterceptor` measures HTTP requests, `MetricsController` exposes the endpoint. |
| Independence | ✅ | The metrics module is loosely coupled and can be plugged into any NestJS app. |
| Testability | ✅ | `MetricsService` can be easily mocked, and `HttpMetricsInterceptor` can be tested with mock execution contexts. |
| Small Subset Testing | ✅ | Unit tests for `MetricsService` and `HttpMetricsInterceptor` logic. |

### 🔹 **Code Location**

```
apps/backend/src/modules/metrics/metrics.module.ts
apps/backend/src/modules/metrics/metrics.service.ts
apps/backend/src/modules/metrics/http-metrics.interceptor.ts
apps/backend/src/modules/metrics/metrics.controller.ts
apps/backend/src/main.ts
```

---

## **Task-ID**: TASK-SYS-INFRA-LOG-01-04

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-LOG-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Configure OpenTelemetry for basic distributed tracing setup

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-BE-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: N/A
- API/Protocol: Incoming HTTP requests will be instrumented; outgoing requests (e.g., database calls, external APIs) will create child spans.
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: Traces will be automatically generated and exported to a configured exporter (e.g., console, OTLP).
- Business Boundary Condition: N/A
- Observability: Distributed tracing for request flows across services and internal calls.
- Performance Considerations: Tracing overhead should be minimal, sampling can be configured.
- Non-Functional: Standardized span names, attribute conventions, and context propagation.

### 🔹 **Implementation Key Points**

* **Input → Output Data Structure (including type examples)**
  - Input: HTTP requests, internal method calls.
  - Output: OpenTelemetry traces (spans with attributes, parent-child relationships).
  - Example Span:
    ```json
    {
      "traceId": "...",
      "spanId": "...",
      "parentSpanId": "...",
      "name": "GET /auth/login",
      "kind": "SERVER",
      "timestamp": ...,
      "duration": ...,
      "attributes": {
        "http.method": "GET",
        "http.target": "/auth/login",
        "http.status_code": 200,
        "service.name": "backend-service"
      },
      "resource": { ... }
    }
    ```
* **Decision point application**: N/A
* **Main Function/Class Design**
  - `tracing.ts`: A standalone file to initialize the OpenTelemetry `NodeSDK`.
  - `HttpInstrumentation`: Auto-instrumentation for incoming and outgoing HTTP requests.
  - `ExpressInstrumentation`: Auto-instrumentation for the Express framework (NestJS's underlying framework).
  - `PrismaInstrumentation` (optional, for T1 if detailed DB tracing is needed, but for T0-INFRA basic is enough).
  - `ConsoleSpanExporter`: For initial development and debugging, exporting traces to the console. Later replaced by `OTLPTraceExporter`.
* **Code Location**
  - `apps/backend/src/common/tracing/tracing.ts`
  - `apps/backend/src/main.ts` (imports and calls the `tracing.ts` initialization function)
* **Call Chain**
  - `main.ts` (initializes OpenTelemetry SDK) → OpenTelemetry SDK (registers `HttpInstrumentation`, `ExpressInstrumentation`) → Incoming HTTP Request → `HttpInstrumentation` (starts root span) → NestJS (calls controller/service) → `ExpressInstrumentation` (creates child spans for route handling) → Console/OTLP Exporter (exports completed spans).
* **Performance/Security/Logging Considerations**
  - Performance: OpenTelemetry SDK is designed for minimal overhead. Sampling can be configured (e.g., `ParentBasedSampler`) to reduce trace volume.
  - Security: Ensure no sensitive data is captured in span attributes (e.g., passwords, API keys).
  - Logging: Configure OpenTelemetry logger to capture SDK-related issues. Correlate logs with trace IDs for improved debugging.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1. Request Handling (Controller or Route):
   - The `HttpInstrumentation` will automatically wrap incoming HTTP requests, creating a root span.
   - The `ExpressInstrumentation` will create child spans for routing and middleware execution within NestJS.
2. Business Logic (Service Methods + Dependent Capability Calls):
   - The automatic instrumentation covers HTTP. For granular tracing within services, manual instrumentation can be added using `api.trace.getTracer()` if specific methods need individual spans.
3. Data Access (Prisma Models and Query Methods):
   - Basic setup might not include specific Prisma instrumentation. For deeper DB tracing, `PrismaInstrumentation` would be added. (This is a future consideration, not for T0-INFRA basic setup).
4. Error and Exception Handling:
   - Instrumentation automatically records exceptions as span events.
   - Custom error handlers can add relevant error attributes to the current span.
5. Logging and Metrics:
   - Configure a bridge or correlation to link application logs (e.g., Winston) with the current trace and span IDs. This is typically done by adding `traceId` and `spanId` to log contexts.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | In-memory trace buffer | Spans are created and updated during request processing. |
| Read | In-memory trace buffer | `SpanExporter` reads completed spans for export. |
| Audit | Log Event | Log when OpenTelemetry SDK starts, and any tracing errors. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant APP as "main.ts"
participant OTELSDK as "NodeSDK"
participant TRACER as "TracerProvider"
participant HTTPINS as "HttpInstrumentation"
participant EXPINS as "ExpressInstrumentation"
participant CONEX as "ConsoleSpanExporter"
participant HTTPREQ as "Incoming HTTP Request"
participant CONTROLLER as "NestJS Controller"
participant SERVICE as "NestJS Service"

APP->>OTELSDK: initialize SDK
activate OTELSDK
OTELSDK->>TRACER: setup TracerProvider
activate TRACER
TRACER->>HTTPINS: register instrumentation
TRACER->>EXPINS: register instrumentation
TRACER->>CONEX: register exporter
deactivate TRACER
APP->>OTELSDK: start SDK
deactivate OTELSDK

HTTPREQ->>HTTPINS: receive request
activate HTTPINS
HTTPINS->>TRACER: start root span
TRACER-->>HTTPINS: root span created
HTTPINS->>CONTROLLER: forward with context
activate CONTROLLER
EXPINS->>TRACER: start route span
TRACER-->>EXPINS: route span created
CONTROLLER->>SERVICE: call method
activate SERVICE
SERVICE->>TRACER: create custom span (if any)
TRACER-->>SERVICE: custom span created
SERVICE-->>CONTROLLER: return result
deactivate SERVICE
CONTROLLER-->>HTTPINS: return response
deactivate CONTROLLER
EXPINS->>TRACER: end route span
TRACER-->>EXPINS: route span ended
HTTPINS->>TRACER: end root span
TRACER-->>HTTPINS: root span ended
deactivate HTTPINS

TRACER->>CONEX: export spans
activate CONEX
CONEX->>CONEX: print to console
deactivate CONEX
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Tracing SDK initialization failure | TRACING_INIT_FAILED | 500 | Internal server configuration error. |
| Span processing error | TRACING_SPAN_ERROR | 500 | Internal tracing issue, please check logs. |

### 🔹 **Security and Observability Hooks**

* Transport Security: N/A, concerns internal tracing data.
* Authentication: N/A.
* Log Event Naming and Field Standards:
    - Add `traceId` and `spanId` to all structured log messages for correlation.
    - Example: `logger.info({ message: "User registered", userId, traceId, spanId })`
* Metric Naming:
    - OpenTelemetry does not directly generate Prometheus metrics, but span durations can be used to derive latency metrics in a tracing backend (e.g., Jaeger, Tempo).

### 🔹 **Acceptance Criteria (GWT)**

* ✅ Given the OpenTelemetry SDK is initialized in `main.ts`
* ✅ When an HTTP request is made to any backend endpoint
* ✅ Then a new trace with a root span corresponding to the HTTP request is created.
* ✅ Given a trace is initiated for an HTTP request
* ✅ When the request proceeds through NestJS controllers and services
* ✅ Then child spans are generated, showing the execution flow and hierarchy.
* ✅ Given the `ConsoleSpanExporter` is configured
* ✅ When a request completes
* ✅ Then the generated spans are printed to the console.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | The `tracing.ts` module is solely responsible for initializing the OpenTelemetry SDK and its instrumentations. |
| Independence | ✅ | OpenTelemetry setup is decoupled from core business logic. |
| Testability | ✅ | The SDK initialization is a setup concern, but individual components (like custom propagators or exporters) could be unit tested if implemented. |
| Small Subset Testing | ✅ | Verification primarily through integration testing by sending requests and inspecting console output/tracing backend. |

### 🔹 **Code Location**

```
apps/backend/src/common/tracing/tracing.ts
apps/backend/src/main.ts
```

---

## **Task-ID**: TASK-SYS-INFRA-CONFIG-01-01

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-CONFIG-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Implement NestJS ConfigModule for environment variable management

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-BE-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: Environment variables will be validated against a schema to ensure required variables are present and correctly formatted.
- Exceptions: Application startup will fail if critical environment variables are missing or invalid.
- API/Protocol: Internal `ConfigService` provides configuration values.
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: Configuration values are loaded once at application bootstrap and made available throughout the application.
- Business Boundary Condition: N/A
- Observability: Log configuration loading and validation status.
- Performance Considerations: Configuration loading is a one-time startup cost.
- Non-Functional: Support for `.env` files and Docker environment variables, clear separation of configuration values.

### 🔹 **Implementation Key Points**

* **Input → Output Data Structure (including type examples)**
  - Input: `.env` file, system environment variables.
  - Output: Typed configuration object or values accessible via `ConfigService`.
  - Example `.env` file:
    ```
    NODE_ENV=development
    PORT=3000
    DATABASE_URL="postgresql://user:password@host:port/database"
    JWT_SECRET=supersecretjwtkey
    S3_BUCKET_NAME=wiringking-project-data
    ```
  - Example `ConfigService` usage: `this.configService.get('PORT')` returns `3000` (as a number or string depending on validation).
* **Decision point application**: N/A
* **Main Function/Class Design**
  - `ConfigModule`: NestJS module from `@nestjs/config`. Configured in `app.module.ts`.
  - `ConfigService`: Injected into other services and controllers to access configuration values.
  - `validationSchema`: Using `Joi` for schema validation of environment variables.
  - `configuration.ts` (or similar): Defines an interface for the configuration and a function to validate it.
* **Code Location**
  - `apps/backend/src/config/app-config.schema.ts` (Joi schema for validation)
  - `apps/backend/src/config/config.service.ts` (A wrapper for `ConfigService` to provide strong typing, if needed)
  - `apps/backend/src/app.module.ts` (imports and configures `ConfigModule`)
  - `apps/backend/src/main.ts` (no direct config handling, `app.module.ts` handles it)
* **Call Chain**
  - `main.ts` (bootstraps `AppModule`) → `AppModule` (configures `ConfigModule`) → `ConfigModule` (reads `.env`, validates using schema) → Any Service/Controller (injects `ConfigService`) → `ConfigService` (returns config value).
* **Performance/Security/Logging Considerations**
  - Performance: Configuration is loaded once at startup. Accessing values from `ConfigService` is a quick in-memory lookup.
  - Security: Sensitive values (e.g., `JWT_SECRET`, `DATABASE_URL`) should be stored securely (e.g., Kubernetes Secrets, AWS Secrets Manager) and injected as environment variables, not hardcoded. Avoid logging sensitive values.
  - Logging: Log validation errors clearly to facilitate debugging startup issues.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1. Request Handling (Controller or Route): N/A (configuration is for backend services, not direct request handling).
2. Business Logic (Service Methods + Dependent Capability Calls):
   - `app.module.ts` imports `ConfigModule.forRoot()`:
     - `isGlobal: true` to make `ConfigService` available everywhere.
     - `envFilePath: ['.env']` to specify the default `.env` file location.
     - `validationSchema`: A Joi schema defined in `app-config.schema.ts` to enforce types, presence, and format of environment variables.
     - `load: [configuration]` (optional, for custom configuration files that return an object, not just env vars).
   - Any service requiring config (e.g., `AuthService` needing `JWT_SECRET`, `ProjectService` needing `S3_BUCKET_NAME`) will inject `ConfigService` via its constructor.
   - `private readonly jwtSecret: string = this.configService.get('JWT_SECRET');`
3. Data Access (Prisma Models and Query Methods):
   - `PrismaService` will use `ConfigService` to get `DATABASE_URL`.
4. Error and Exception Handling:
   - If `validationSchema` fails, `ConfigModule` will throw an error, preventing the application from starting with invalid configuration. These errors should be caught and logged by the application's bootstrap process (in `main.ts`).
5. Logging and Metrics:
   - Log `ConfigModule` initialization, `env` file loading, and any validation errors.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | File System (`.env` file) | `ConfigModule` reads environment variables from `.env` and system. |
| Write | In-memory configuration object | Validated environment variables are stored in an accessible in-memory object. |
| Audit | Log Event | Log configuration loading success/failure and warnings about missing optional variables. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant APPBOOT as "Main App (main.ts)"
participant APPMOD as "AppModule"
participant CONFIGM as "ConfigModule"
participant FS as "File System (.env)"
participant CONFIGS as "ConfigService"
participant SERVICE as "NestJS Service"

APPBOOT->>APPMOD: import
activate APPMOD
APPMOD->>CONFIGM: configure .forRoot()
activate CONFIGM
CONFIGM->>FS: read .env file
FS-->>CONFIGM: return variables
CONFIGM->>CONFIGM: validate schema
alt Validation successful
CONFIGM-->>APPMOD: provide ConfigService
else Validation failed
CONFIGM->>APPMOD: throw error
APPMOD->>APPBOOT: propagate error (app exit)
end
deactivate CONFIGM
deactivate APPMOD

SERVICE->>CONFIGS: inject in constructor
activate CONFIGS
SERVICE->>CONFIGS: get('VARIABLE_NAME')
CONFIGS-->>SERVICE: return variable value
deactivate CONFIGS
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Missing required env var | CONFIG_VALIDATION_ERROR | N/A (App startup fail) | Environment variable `[VAR_NAME]` is missing. |
| Invalid env var format | CONFIG_VALIDATION_ERROR | N/A (App startup fail) | Environment variable `[VAR_NAME]` has invalid format. |

### 🔹 **Security and Observability Hooks**

* Transport Security: N/A.
* Authentication: N/A.
* Log Event Naming and Field Standards:
    - `config.load.success`: { message: "Configuration loaded successfully", env: "development" }
    - `config.validation.error`: { message: "Config validation failed", details: "Joi errors" }
* Metric Naming: N/A.

### 🔹 **Acceptance Criteria (GWT)**

* ✅ Given a `.env` file exists with all required environment variables
* ✅ When the application starts
* ✅ Then `ConfigModule` loads the variables without error, and `ConfigService` can retrieve them.
* ✅ Given a `.env` file is missing a required environment variable (e.g., `PORT`)
* ✅ When the application starts
* ✅ Then `ConfigModule` throws a validation error, and the application fails to bootstrap.
* ✅ Given a service injects `ConfigService`
* ✅ When the service attempts to retrieve an environment variable
* ✅ Then it successfully receives the configured value.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | `ConfigModule` is solely responsible for configuration loading and validation. |
| Independence | ✅ | The configuration module is independent of business logic and provides a generic way to manage settings. |
| Testability | ✅ | Services injecting `ConfigService` can be tested by mocking `ConfigService` to provide specific test configurations. |
| Small Subset Testing | ✅ | Joi schema validation can be unit tested in isolation. |

### 🔹 **Code Location**

```
apps/backend/src/config/app-config.schema.ts
apps/backend/src/app.module.ts
```

---

## 【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
|---|---|---|
| TASK-SYS-INFRA-LOG-01-03 | 1 | ✅ exactly one |
| TASK-SYS-INFRA-LOG-01-04 | 1 | ✅ exactly one |
| TASK-SYS-INFRA-CONFIG-01-01 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-INFRA-CONFIG-01-02::SYS-INFRA-CONFIG-01::[N/A]::TASK-SYS-INFRA-CONFIG-01-03::SYS-INFRA-CONFIG-01::[N/A]::TASK-SYS-INFRA-ERROR-01-01::SYS-INFRA-ERROR-01::[N/A] -->

## **TASK-SYS-INFRA-CONFIG-01-02**: Define and validate environment variables for dev, staging, prod

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-CONFIG-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Define and validate environment variables for dev, staging, prod

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-CONFIG-01-01

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):**: N/A

### **Coverage**:

- Input Validation: Ensure all critical environment variables are present and correctly typed.
- Exceptions: Application startup failure if essential variables are missing or invalid.
- API/Protocol: Internal configuration module.
- Database Changes: Not Covered
- UI/Components: Not Covered
- Interaction Logic: NestJS `ConfigModule` loads `.env` files and validates them at application bootstrap.
- Business Boundary Condition: Different variable sets for development, staging, and production.
- Observability: Log configuration loading status and any validation errors.
- Performance Considerations: Validation should be fast, occurring only once at startup.
- Non-Functional: Environment-specific configurations for databases, external services, security keys.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `.env` file content (e.g., `DATABASE_URL="postgresql://user:pass@host:port/db"`, `JWT_SECRET="supersecretkey"`, `AWS_S3_BUCKET_NAME="wiringking-projects"`).
    *   Output: Typed configuration object accessible throughout the NestJS application.
        ```typescript
        // config.service.ts or similar
        export interface AppConfig {
          port: number;
          databaseUrl: string;
          jwtSecret: string;
          aws: {
            s3BucketName: string;
            region: string;
          };
          // ... other configs
        }
        ```
*   **Decision point application**: N/A
*   **Main Function/Class Design**
    *   `ConfigService`: A singleton service responsible for providing validated configuration values.
    *   `ConfigModule`: NestJS module that integrates `@nestjs/config` and handles validation.
*   Code Location
    *   `apps/backend/src/common/config/config.module.ts`
    *   `apps/backend/src/common/config/config.service.ts`
    *   `apps/backend/src/common/config/validation.schema.ts`
*   **Call Chain**
    `main.ts` (App bootstrap) → `ConfigModule.forRoot` → `Joi.validate` → `ConfigService` (Provides values).
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Environment variable loading and validation occur once at startup. Subsequent access is direct from memory.
    *   **Security**: Sensitive variables (e.g., JWT secret, database credentials) are never exposed to the client. Use strong secrets. Avoid logging sensitive values.
    *   **Logging**: Log `ConfigModule` initialization, successful loading, and any validation errors.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling (Controller or Route)**: N/A (system startup process)
2.  **Business Logic (Service Methods + Dependent Capability Calls)**
    *   **`ConfigModule` Setup**: In `app.module.ts` (or `main.ts`), import and configure `ConfigModule.forRoot()`.
        *   Specify `isGlobal: true` to make `ConfigService` available everywhere.
        *   Provide `envFilePath` to load different `.env` files based on `NODE_ENV`.
        *   Integrate a validation schema (`validationSchema`) using `Joi` or `class-validator`.
    *   **`Validation Schema` Definition**: Create a Joi schema (`validation.schema.ts`) to define expected environment variables, their types, and validation rules (e.g., `required`, `string`, `number`, `uri`, `min`).
        *   Example: `Joi.object({ NODE_ENV: Joi.string().valid('development', 'production', 'staging').default('development'), PORT: Joi.number().default(3000), DATABASE_URL: Joi.string().required(), JWT_SECRET: Joi.string().required().min(32), AWS_S3_BUCKET_NAME: Joi.string().required(), AWS_REGION: Joi.string().required() })`
    *   **`ConfigService`**: A wrapper around NestJS's `ConfigService` to provide strongly typed access to variables.
        *   Inject the default `ConfigService` into the custom service.
        *   Create methods like `getDatabaseUrl()`, `getJwtSecret()`, etc., which retrieve values and cast them to appropriate types.
3.  **Data Access (Prisma Models and Query Methods)**: N/A
4.  **Error and Exception Handling**
    *   If `Joi` validation fails, NestJS's `ConfigModule` will throw an error and prevent the application from starting, which is the desired behavior for critical configuration.
    *   Custom error messages can be configured within the Joi schema.
5.  **Logging and Metrics**
    *   Log `info` messages when configuration is successfully loaded.
    *   Log `error` messages with details if validation fails, indicating which variables are problematic.
    *   No specific metrics needed for configuration loading itself.

### 🔹 **Data Flow and State Change**

| Type  | Read/Write Target      | Description                                                    |
| ----- | ---------------------- | -------------------------------------------------------------- |
| Read  | `process.env`          | Node.js reads environment variables from the host or `.env` files. |
| Write | In-memory Config Object | NestJS `ConfigService` stores validated variables.           |
| Audit | Log Event              | Log configuration loading status and validation results.       |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant APP as "main.ts (NestJS App)"
participant CONFIGMOD as "ConfigModule"
participant JOI as "validation.schema.ts (Joi)"
participant ENV as "File System (.env)"

APP->>CONFIGMOD: Initialize with schema
activate CONFIGMOD
CONFIGMOD->>ENV: Read .env variables
activate ENV
ENV-->>CONFIGMOD: Return raw variables
deactivate ENV
CONFIGMOD->>JOI: Validate variables
activate JOI
JOI-->>CONFIGMOD: Validation result
deactivate JOI
alt Validation Success
CONFIGMOD-->>APP: Return ConfigService
else Validation Failure
CONFIGMOD->>APP: Throw startup error
end
deactivate CONFIGMOD
```

### 🔹 **Error and Exception Mapping**

| Scenario                        | Error Code          | HTTP Status | User Prompt                             |
| :------------------------------ | :------------------ | :---------- | :-------------------------------------- |
| Missing Required Env Variable   | CONFIG_VALIDATION_ERROR | 500         | Application startup failed: Missing configuration |
| Invalid Env Variable Type/Format | CONFIG_VALIDATION_ERROR | 500         | Application startup failed: Invalid configuration |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: N/A (Internal configuration process).
*   **Authentication**: N/A (Internal configuration process).
*   **Log Event Naming and Field Standards**:
    *   `config.load.success`: `message: "Configuration loaded successfully."`, `environment: "development"`
    *   `config.load.error`: `message: "Configuration validation failed."`, `errors: [...]`
*   **Metric Naming**: Not directly applicable.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a valid `.env` file matching the schema
*   ✅ When the backend application starts
*   ✅ Then all configuration variables are loaded, validated, and accessible via `ConfigService` without error.
*   ✅ Given an `.env` file with a missing required variable
*   ✅ When the backend application starts
*   ✅ Then the application fails to start with a clear error message indicating the missing variable.
*   ✅ Given different `.env.<env_name>` files for `development`, `staging`, `production`
*   ✅ When `NODE_ENV` is set to `staging`
*   ✅ Then the `ConfigModule` loads `'.env.staging'` and applies its values.

### 🔹 **Atomization Checklist**

| Dimension          | Pass or Fail | Description                                                        |
| :----------------- | :----------- | :----------------------------------------------------------------- |
| Single Responsibility | ✅            | The config module is solely responsible for configuration management. |
| Independence       | ✅            | Independent of other business logic modules.                       |
| Testability        | ✅            | The `validation.schema.ts` can be unit tested in isolation.        |
| Small Subset Testing | ✅            | Can be tested by simply booting the app with various `.env` files.   |

### 🔹 **Code Location**

```
apps/backend/src/main.ts
apps/backend/src/common/config/config.module.ts
apps/backend/src/common/config/config.service.ts
apps/backend/src/common/config/validation.schema.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **TASK-SYS-INFRA-CONFIG-01-03**: Setup environment variables for frontend application

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-CONFIG-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Setup environment variables for frontend application

**Task Type**: Frontend

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-FE-01

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):**: N/A

### **Coverage**:

- Input Validation: N/A (Frontend build process handles exposure, runtime usage assumes validity).
- Exceptions: Build process failure if required variables are not provided, or runtime errors if accessed variables are `undefined`.
- API/Protocol: Frontend application uses `import.meta.env` (Vite).
- Database Changes: Not Covered
- UI/Components: Not Covered (affects application behavior, not specific UI elements).
- Interaction Logic: Frontend application reads environment variables during runtime for API endpoints, feature flags, etc.
- Business Boundary Condition: Different variable sets for development, staging, and production environments for API URLs, feature toggles.
- Observability: Log frontend build process for any variable-related issues.
- Performance Considerations: Environment variables are bundled at build time; access is direct.
- Non-Functional: Securely expose only necessary variables to the client.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `.env` files (e.g., `.env.development`, `.env.production`) in the `apps/frontend` directory.
        *   Example: `VITE_API_BASE_URL="https://api.wiringking.dev/v1"`, `VITE_FEATURE_ANALYTICS_ENABLED="true"`
    *   Output: Accessible via `import.meta.env` in React components/services.
        ```typescript
        // env.d.ts
        interface ImportMetaEnv {
          readonly VITE_API_BASE_URL: string;
          readonly VITE_FEATURE_ANALYTICS_ENABLED: string; // or boolean if parsed
          // ...
        }
        interface ImportMeta {
          readonly env: ImportMetaEnv;
        }
        ```
*   **Decision point application**: N/A
*   **Main Function/Class Design**
    *   Frontend build tool (Vite) automatically injects variables.
    *   TypeScript declaration file (`env.d.ts`) provides type safety for `import.meta.env`.
*   Code Location
    *   `apps/frontend/.env` (and `.env.development`, `.env.production`)
    *   `apps/frontend/env.d.ts`
    *   `apps/frontend/src/services/apiClient.ts` (where `VITE_API_BASE_URL` would be used)
*   **Call Chain**
    `vite build` / `vite dev` → Reads `.env` files → Injects variables into JS bundle → Frontend components/services access `import.meta.env`.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Variables are inlined into the JavaScript bundle, so runtime access is extremely fast.
    *   **Security**: Only variables prefixed with `VITE_` (for Vite) are exposed to the client-side code. Never store sensitive keys (e.g., backend JWT secrets, database passwords) in frontend environment variables.
    *   **Logging**: Frontend build logs should show which `.env` file is being used. If variables are missing, runtime errors may occur (e.g., `TypeError: Cannot read properties of undefined`).

### 🔹 **Implementation Logic Decomposition**

**Front-End Process**

1.  **Page or Component Location**: N/A (affects entire app)
2.  **Triggering Logic**:
    *   Create `.env` files in the root of `apps/frontend/` (e.g., `.env`, `.env.development`, `.env.production`).
    *   Prefix all environment variables intended for the client with `VITE_`.
    *   The build/dev server (Vite) automatically loads the correct `.env` file based on the `mode` (e.g., `development` or `production`).
3.  **Interaction with the Backend**: Frontend services (e.g., an `axios` instance) will use `import.meta.env.VITE_API_BASE_URL` to configure the base URL for API calls.
4.  **UI Success/Failure Feedback**: N/A (configuration, not user interaction)

### 🔹 **Data Flow and State Change**

| Type  | Read/Write Target | Description                                                    |
| ----- | ----------------- | -------------------------------------------------------------- |
| Read  | `.env` files      | Vite reads these files during `dev` or `build` commands.     |
| Write | JS bundle         | Variables are inlined into the compiled JavaScript for client access. |
| Cache | N/A               |                                                                |
| Audit | Build logs        | Log the detection and loading of `.env` files during build.    |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLI as "CLI (vite build/dev)"
participant FS as "File System (.env)"
participant VITE as "Vite Build Tool"
participant JSBUNDLE as "JS Bundle (Frontend)"
participant FEAPP as "Frontend App"

CLI->>VITE: Start build/dev command
activate VITE
VITE->>FS: Read .env files based on mode
activate FS
FS-->>VITE: Return .env content
deactivate FS
VITE->>JSBUNDLE: Inject VITE_ prefixed vars
activate JSBUNDLE
VITE-->>CLI: Build complete
deactivate VITE
deactivate JSBUNDLE
FEAPP->>JSBUNDLE: Access import.meta.env
activate FEAPP
JSBUNDLE-->>FEAPP: Provide variable values
deactivate FEAPP
```

### 🔹 **Error and Exception Mapping**

| Scenario                        | Error Code            | HTTP Status | User Prompt                             |
| :------------------------------ | :-------------------- | :---------- | :-------------------------------------- |
| Missing Env Var at Runtime      | FRONTEND_CONFIG_ERROR | N/A         | (Browser console) Cannot read property '...' of undefined |
| Incorrectly Formatted Env Var   | FRONTEND_CONFIG_ERROR | N/A         | (Runtime bug) Unexpected behavior due to malformed config |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: Frontend code itself doesn't directly handle transport security for config, but it uses the configured `VITE_API_BASE_URL` which should be HTTPS.
*   **Authentication**: N/A.
*   **Log Event Naming and Field Standards**:
    *   `frontend.build.config.loaded`: `message: "Environment config loaded for build."`, `env_file: ".env.production"`
    *   `frontend.runtime.config.missing`: `message: "Required API base URL missing at runtime."` (if manual checks are added)
*   **Metric Naming**: Not directly applicable.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given an `.env.development` file with `VITE_API_BASE_URL` set
*   ✅ When running `npm run dev` in the frontend directory
*   ✅ Then `import.meta.env.VITE_API_BASE_URL` is correctly accessible within the running React app.
*   ✅ Given an `.env.production` file with `VITE_API_BASE_URL` set
*   ✅ When running `npm run build` and serving the production build
*   ✅ Then `import.meta.env.VITE_API_BASE_URL` is correctly accessible within the built React app.
*   ✅ Given a variable `SECRET_KEY` in `.env` (without `VITE_` prefix)
*   ✅ When building the frontend application
*   ✅ Then `SECRET_KEY` is not exposed in the client-side JavaScript bundle.

### 🔹 **Atomization Checklist**

| Dimension          | Pass or Fail | Description                                                      |
| :----------------- | :----------- | :--------------------------------------------------------------- |
| Single Responsibility | ✅            | The task focuses solely on frontend environment variable setup.  |
| Independence       | ✅            | This setup is independent of specific UI components or business logic. |
| Testability        | ✅            | Can be verified by inspecting the build output and runtime behavior. |
| Small Subset Testing | ✅            | Can be tested by simply checking `import.meta.env` in a test component. |

### 🔹 **Code Location**

```
apps/frontend/.env
apps/frontend/.env.development
apps/frontend/.env.production
apps/frontend/env.d.ts
apps/frontend/src/services/apiClient.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **TASK-SYS-INFRA-ERROR-01-01**: Implement a global exception filter in NestJS for unified error handling

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-ERROR-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Implement a global exception filter in NestJS for unified error handling

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-BE-01

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):**: N/A

### **Coverage**:

- Input Validation: N/A (handles errors *after* input validation)
- Exceptions: Catches all unhandled exceptions (HttpException, generic Errors) in NestJS.
- API/Protocol: Intercepts responses and formats error payloads before sending to client.
- Database Changes: Not Covered
- UI/Components: Not Covered (affects error response structure).
- Interaction Logic: Any API call resulting in an error will be processed by this filter.
- Business Boundary Condition: Ensures consistent error messaging across all API endpoints.
- Observability: Logs detailed error information for all caught exceptions.
- Performance Considerations: Minimal overhead, simple mapping logic.
- Non-Functional: Standardized JSON error response format (errorCode, message, details), internationalization support for error messages.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: Any thrown exception (e.g., `NotFoundException`, `InternalServerErrorException`, `Error`).
    *   Output: Standardized JSON error response:
        ```json
        {
          "statusCode": 404,
          "timestamp": "2023-10-27T10:00:00.000Z",
          "path": "/projects/nonexistent",
          "errorCode": "PROJECT_NOT_FOUND",
          "message": "Project with ID 'nonexistent' not found.",
          "details": {
            "entityId": "nonexistent"
          }
        }
        ```
*   **Decision point application**: N/A
*   **Main Function/Class Design**
    *   `AllExceptionsFilter`: A global exception filter implementing NestJS's `ExceptionFilter<T>`.
    *   It will differentiate between `HttpException` (NestJS's built-in exceptions) and generic `Error` objects.
    *   It will also integrate with the logging service for consistent error logging.
*   Code Location
    *   `apps/backend/src/common/filters/all-exceptions.filter.ts`
*   **Call Chain**
    `Controller` or `Service` throws `Exception` → `AllExceptionsFilter` intercepts → Formats error response → `HTTP Response`.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: The filter adds a small, constant overhead to error handling paths. Not a bottleneck for normal operation.
    *   **Security**: Avoid exposing sensitive internal error details (e.g., stack traces in production) to the client. The filter should sanitize error messages.
    *   **Logging**: Log the full error, including stack trace, request details, and user ID (if authenticated) on the backend for debugging purposes, but only expose a sanitized version to the client.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling (Controller or Route)**:
    *   The filter is registered globally in `main.ts` using `app.useGlobalFilters(new AllExceptionsFilter(httpAdapterHost, loggerService))`.
2.  **Business Logic (Service Methods + Dependent Capability Calls)**:
    *   **`AllExceptionsFilter` Class**:
        *   Inject `HttpAdapterHost` to access the underlying platform's HTTP adapter (e.g., Express).
        *   Inject the `LoggerService` for structured logging.
        *   Implement the `catch(exception: unknown, host: ArgumentsHost)` method.
        *   Inside `catch`, determine the type of exception:
            *   If `exception instanceof HttpException`: Extract `statusCode`, `message`, `error` object directly.
            *   If `exception instanceof Error` (generic error): Default to `500 Internal Server Error`, create a generic message, and optionally include a `details` object for internal logging.
            *   For production, ensure stack traces are suppressed from the client response.
        *   Construct a standardized error response object, including `statusCode`, `timestamp`, `path`, `errorCode`, `message`, and `details`.
        *   Use `response.status(statusCode).json(errorResponse)` to send the formatted error.
3.  **Data Access (Prisma Models and Query Methods)**: N/A
4.  **Error and Exception Handling**:
    *   The filter itself is the core error handler. It ensures every error gets a proper HTTP status and a predictable JSON body.
    *   Custom business exceptions can extend `HttpException` to provide specific `errorCode` and `message` properties.
5.  **Logging and Metrics**:
    *   For every caught exception, log an `error` event using the injected `LoggerService`.
    *   Log fields should include: `exception.name`, `exception.message`, `exception.stack` (for internal use), `request.method`, `request.url`, `response.statusCode`, `response.errorCode`.
    *   Potentially increment a Prometheus metric `http_error_total` with labels for `status_code` and `error_code`.

### 🔹 **Data Flow and State Change**

| Type  | Read/Write Target | Description                                                 |
| ----- | ----------------- | ----------------------------------------------------------- |
| Read  | Request Context   | Reads request URL and method for error context.             |
| Write | HTTP Response     | Formats and writes the error JSON body to the response stream. |
| Audit | Log Event         | Records detailed error event, request context, and user (if available). |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLIENT as "Client"
participant APP as "NestJS Application"
participant CONTROLLER as "Controller"
participant SERVICE as "Service"
participant EXCEPTION as "AllExceptionsFilter"
participant LOGGER as "LoggerService"

CLIENT->>APP: API Request
activate APP
APP->>CONTROLLER: Handle request
activate CONTROLLER
CONTROLLER->>SERVICE: Call business logic
activate SERVICE
SERVICE->>SERVICE: Process logic (fails)
SERVICE--xCONTROLLER: Throw Exception
deactivate SERVICE
CONTROLLER--xAPP: Exception propagates
deactivate CONTROLLER
APP->>EXCEPTION: Catch Exception
activate EXCEPTION
EXCEPTION->>LOGGER: Log detailed error
activate LOGGER
LOGGER-->>EXCEPTION: Log acknowledge
deactivate LOGGER
EXCEPTION->>CLIENT: Send standardized error response
deactivate EXCEPTION
APP-->>CLIENT: (via filter)
deactivate APP
```

### 🔹 **Error and Exception Mapping**

| Scenario                 | Error Code           | HTTP Status | User Prompt                             |
| :----------------------- | :------------------- | :---------- | :-------------------------------------- |
| Validation Error         | VALIDATION_FAILED    | 400         | Invalid input provided                  |
| Resource Not Found       | RESOURCE_NOT_FOUND   | 404         | The requested resource could not be found |
| Unauthorized Access      | UNAUTHORIZED_ACCESS  | 401         | You are not authorized to perform this action |
| Forbidden Access         | FORBIDDEN_RESOURCE   | 403         | You do not have permission to access this resource |
| Internal Server Error    | INTERNAL_SERVER_ERROR | 500         | An unexpected error occurred. Please try again later. |
| Email Already Exists     | USER_EMAIL_EXISTS    | 409         | The email address is already registered |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: The filter operates after TLS termination, but ensures error responses are sent back over the secure channel.
*   **Authentication**: The filter should not expose authentication details in error messages. If an authenticated user's request causes an error, their `userId` can be added to the backend log for traceability.
*   **Log Event Naming and Field Standards**:
    *   `http.request.error`: `level: "error"`, `message: "API Request failed"`, `statusCode: 500`, `errorCode: "INTERNAL_SERVER_ERROR"`, `path: "/some/api"`, `method: "POST"`, `userId: "123"`, `exception: { name: "TypeError", message: "..." }`
*   **Metric Naming**:
    *   `http_request_errors_total{status_code="4xx", error_code="...", method="...", path="..."}`
    *   `http_request_errors_total{status_code="5xx", error_code="...", method="...", path="..."}`

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a controller throws a `NotFoundException` (e.g., trying to get a non-existent project)
*   ✅ When the API endpoint is hit
*   ✅ Then the client receives a JSON response with `statusCode: 404`, a descriptive `message`, and a specific `errorCode`.
*   ✅ Given a service throws a generic `Error` (e.g., a programming bug)
*   ✅ When the API endpoint is hit
*   ✅ Then the client receives a JSON response with `statusCode: 500`, a generic error `message`, and `errorCode: "INTERNAL_SERVER_ERROR"`, without exposing stack trace in production.
*   ✅ Given an API call that fails due to an `UnauthorizedException`
*   ✅ When the API endpoint is hit
*   ✅ Then the client receives a JSON response with `statusCode: 401`, a relevant `message`, and `errorCode: "UNAUTHORIZED_ACCESS"`.
*   ✅ Given an error occurs
*   ✅ When the exception filter processes it
*   ✅ Then a detailed error log entry is created on the backend, including request details and exception stack trace.

### 🔹 **Atomization Checklist**

| Dimension          | Pass or Fail | Description                                                        |
| :----------------- | :----------- | :----------------------------------------------------------------- |
| Single Responsibility | ✅            | The filter solely formats error responses and logs exceptions.     |
| Independence       | ✅            | Operates independently of business logic, acts as a cross-cutting concern. |
| Testability        | ✅            | Can be unit tested by mocking exceptions and checking output.      |
| Small Subset Testing | ✅            | Can be tested by intentionally throwing different exception types. |

### 🔹 **Code Location**

```
apps/backend/src/main.ts
apps/backend/src/common/filters/all-exceptions.filter.ts
apps/backend/src/common/logger/logger.service.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## 【Task Coverage Index (for AI Self-Check)】

| Task-ID                      | Output Count | Status          |
| :--------------------------- | :----------- | :-------------- |
| TASK-SYS-INFRA-CONFIG-01-02  | 1            | ✅ exactly one  |
| TASK-SYS-INFRA-CONFIG-01-03  | 1            | ✅ exactly one  |
| TASK-SYS-INFRA-ERROR-01-01   | 1            | ✅ exactly one  |

<!-- impl-batch:TASK-SYS-INFRA-ERROR-01-02::SYS-INFRA-ERROR-01::[N/A]::TASK-SYS-INFRA-ERROR-01-03::SYS-INFRA-ERROR-01::[N/A]::TASK-SYS-INFRA-SEC-01-01::SYS-INFRA-SEC-01::[N/A] -->

## **Task-ID**: TASK-SYS-INFRA-ERROR-01-02

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-ERROR-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Define standardized error response schema in packages/shared

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-SETUP-01-03 (Monorepo setup)

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: Define types for common error responses (e.g., validation, not found, internal server error).
- API/Protocol: The defined schema will be used by all REST API endpoints for error responses.
- Database Changes: Not Covered
- UI/Components: N/A (Frontend will consume this schema for displaying errors)
- Interaction Logic: N/A
- Business Boundary Condition: N/A
- Observability: N/A
- Performance Considerations: Low impact, static type definition.
- Non-Functional: Standardized error format for consistency and internationalization readiness.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    The error response will conform to the `Error` schema defined in the OpenAPI spec:
    ```typescript
    // packages/shared/src/types/error.ts
    export interface ApiError {
      errorCode: string; // e.g., "E_AUTH_INVALID_CREDENTIALS", "E_VALIDATION_FAILED", "E_NOT_FOUND"
      message: string;   // Human-readable error message, e.g., "Incorrect email or password."
      details?: Record<string, any>; // Optional, for specific validation errors (e.g., field-level messages)
    }

    // Example:
    // {
    //   "errorCode": "E_VALIDATION_FAILED",
    //   "message": "Validation failed for one or more fields.",
    //   "details": {
    //     "email": "Email must be a valid address.",
    //     "password": "Password must be at least 8 characters long."
    //   }
    // }
    ```
*   **Main Function/Class Design** (including responsibilities)
    The primary responsibility is to define the `ApiError` interface and any related utility types. This interface will serve as the contract for all error responses from the backend.
*   Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    `packages/shared/src/types/error.ts`
    `packages/shared/src/index.ts` (for re-export)
*   **Call Chain** (prefix → current task → downstream)
    NestJS Backend Exception Filters → (uses `ApiError` schema) → HTTP Response
    Frontend API Client → (receives `ApiError` schema) → UI Error Handling
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Negligible impact.
    *   **Security**: Ensure `details` do not expose sensitive backend information. Only expose information relevant to the client (e.g., validation errors for specific fields).
    *   **Logging**: The backend's exception filter will log the full internal error details, but the `ApiError` sent to the client will be sanitized.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **File Creation**: Create `packages/shared/src/types/error.ts`.
2.  **Interface Definition**: Define the `ApiError` TypeScript interface within this file, adhering to the OpenAPI `Error` schema.
3.  **Re-export**: Re-export `ApiError` from `packages/shared/src/index.ts` to make it easily consumable by other packages in the monorepo (e.g., `apps/backend`, `apps/frontend`).

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| ---- | ----------------- | ----------- |
| Write | `packages/shared/src/types/error.ts` | Definition of `ApiError` interface. |
| Write | `packages/shared/src/index.ts` | Export statement for `ApiError`. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
    participant DEVELOPER as "Developer"
    participant SHARED_TYPES as "packages/shared/src/types/error.ts"
    participant SHARED_INDEX as "packages/shared/src/index.ts"
    participant BACKEND_FILTER as "backend/common/filters"
    participant FRONTEND_CLIENT as "frontend/services/api.ts"

    DEVELOPER->>SHARED_TYPES: Define ApiError interface
    activate SHARED_TYPES
    SHARED_TYPES-->>DEVELOPER: Interface ready
    deactivate SHARED_TYPES
    DEVELOPER->>SHARED_INDEX: Export ApiError
    activate SHARED_INDEX
    SHARED_INDEX-->>DEVELOPER: Export ready
    deactivate SHARED_INDEX
    BACKEND_FILTER->>SHARED_INDEX: Import ApiError
    activate SHARED_INDEX
    SHARED_INDEX-->>BACKEND_FILTER: Provides ApiError type
    deactivate SHARED_INDEX
    FRONTEND_CLIENT->>SHARED_INDEX: Import ApiError
    activate SHARED_INDEX
    SHARED_INDEX-->>FRONTEND_CLIENT: Provides ApiError type
    deactivate SHARED_INDEX
```

### 🔹 **Error and Exception Mapping**

This task defines the schema, not the mapping itself. The mapping will be done in TASK-SYS-INFRA-ERROR-01-03.

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: N/A (type definition only).
*   **Authentication**: N/A (type definition only).
*   **Log Event Naming and Field Standards**: The `ApiError` structure will inform the error object logged by backend exception filters, e.g., `error_response_sent: { errorCode: "...", message: "...", details: "..." }`.
*   **Metric Naming**: N/A.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the `packages/shared` module is set up,
*   ✅ When `error.ts` is created under `src/types`,
*   ✅ Then it contains an exported TypeScript interface `ApiError` with `errorCode: string`, `message: string`, and optional `details: Record<string, any>`.
*   ✅ Given `ApiError` is defined,
*   ✅ When `index.ts` in `packages/shared/src` is updated,
*   ✅ Then `ApiError` is re-exported, making it accessible to other monorepo packages.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅ | Defines a single, standardized error response interface. |
| Independence | ✅ | Independent of business logic; only defines a data structure. |
| Testability | ✅ | The interface itself is a type definition, compile-time checked. |
| Small Subset Testing | ✅ | Easily verified through compilation and type checks in dependent modules. |

### 🔹 **Code Location**

```
packages/shared/src/types/error.ts
packages/shared/src/index.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **Task-ID**: TASK-SYS-INFRA-ERROR-01-03

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-ERROR-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Create custom exception classes for different error types (e.g., NotFound, Unauthorized)

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-ERROR-01-02 (Standardized error response schema)

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A (these classes are for exceptions, not validation itself)
- Exceptions: Implement custom exception classes inheriting from NestJS `HttpException`, mapping specific error scenarios (e.g., resource not found, authentication failure, invalid input) to standardized `ApiError` responses.
- API/Protocol: These exceptions will be thrown in services/controllers and caught by a global exception filter (to be implemented later), which will format the response according to `ApiError`.
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: N/A
- Observability: Exception logging will be enhanced by these custom classes providing specific error contexts.
- Performance Considerations: Low overhead, just object instantiation.
- Non-Functional: Improves code readability, maintainability, and consistency in error handling.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    The custom exceptions will internally construct or provide data that can be transformed into the `ApiError` structure.
    ```typescript
    // packages/shared/src/types/error.ts (from previous task)
    export interface ApiError {
      errorCode: string;
      message: string;
      details?: Record<string, any>;
    }

    // apps/backend/src/common/exceptions/base.exception.ts
    import { HttpException, HttpStatus } from '@nestjs/common';
    import { ApiError } from '@wiring-king/shared/types/error';

    export class BaseException extends HttpException {
      constructor(
        message: string | ApiError,
        statusCode: HttpStatus,
        errorCode?: string,
        details?: Record<string, any>,
      ) {
        if (typeof message === 'string') {
          super({ errorCode: errorCode || 'E_UNKNOWN', message, details }, statusCode);
        } else {
          super(message, statusCode);
        }
      }
    }

    // apps/backend/src/common/exceptions/not-found.exception.ts
    import { HttpStatus } from '@nestjs/common';
    import { BaseException } from './base.exception';

    export class NotFoundException extends BaseException {
      constructor(resourceName: string = 'Resource') {
        super(`${resourceName} not found.`, HttpStatus.NOT_FOUND, 'E_NOT_FOUND');
      }
    }

    // apps/backend/src/common/exceptions/unauthorized.exception.ts
    import { HttpStatus } from '@nestjs/common';
    import { BaseException } from './base.exception';

    export class UnauthorizedException extends BaseException {
      constructor(message: string = 'Unauthorized access.') {
        super(message, HttpStatus.UNAUTHORIZED, 'E_UNAUTHORIZED');
      }
    }

    // apps/backend/src/common/exceptions/bad-request.exception.ts
    import { HttpStatus } from '@nestjs/common';
    import { BaseException } from './base.exception';

    export class BadRequestException extends BaseException {
      constructor(message: string = 'Bad request.', details?: Record<string, any>) {
        super(message, HttpStatus.BAD_REQUEST, 'E_BAD_REQUEST', details);
      }
    }
    ```
*   **Main Function/Class Design** (including responsibilities)
    *   `BaseException`: Extends `HttpException` and standardizes the constructor to accept a message or an `ApiError` object, along with HTTP status code, `errorCode`, and optional `details`. This ensures all custom exceptions conform to the `ApiError` format.
    *   Specific exceptions (`NotFoundException`, `UnauthorizedException`, `BadRequestException`): Extend `BaseException` and provide default messages, HTTP status codes, and specific error codes for common scenarios.
*   Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    `apps/backend/src/common/exceptions/base.exception.ts`
    `apps/backend/src/common/exceptions/not-found.exception.ts`
    `apps/backend/src/common/exceptions/unauthorized.exception.ts`
    `apps/backend/src/common/exceptions/bad-request.exception.ts`
*   **Call Chain** (prefix → current task → downstream)
    Service Layer/Controller → (throws `CustomException`) → Global Exception Filter (to be implemented) → HTTP Response
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Object instantiation is negligible.
    *   **Security**: Ensure no sensitive data is passed into exception messages or details that might be exposed to the client. The base exception can enforce this.
    *   **Logging**: The global exception filter will catch these exceptions and can log them with rich context from the exception object (e.g., `errorCode`, `message`, stack trace).

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Create `apps/backend/src/common/exceptions` directory.**
2.  **Define `BaseException`**: Create `base.exception.ts` which extends `@nestjs/common.HttpException`. This base class will ensure all custom exceptions carry the necessary `ApiError` structure.
3.  **Implement `NotFoundException`**: Create `not-found.exception.ts` inheriting from `BaseException`, setting `HttpStatus.NOT_FOUND` and `errorCode: 'E_NOT_FOUND'`.
4.  **Implement `UnauthorizedException`**: Create `unauthorized.exception.ts` inheriting from `BaseException`, setting `HttpStatus.UNAUTHORIZED` and `errorCode: 'E_UNAUTHORIZED'`.
5.  **Implement `BadRequestException`**: Create `bad-request.exception.ts` inheriting from `BaseException`, setting `HttpStatus.BAD_REQUEST` and `errorCode: 'E_BAD_REQUEST'`, and allowing `details` for validation errors.
6.  **Export Exceptions**: Export all custom exceptions from `apps/backend/src/common/exceptions/index.ts` for easier import.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| ---- | ----------------- | ----------- |
| Read | `ApiError` interface | Custom exceptions conform to this schema for error payload. |
| Write | `apps/backend/src/common/exceptions/*.ts` | Creation of custom exception classes. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
    participant DEVELOPER as "Developer"
    participant SHARED_API_ERROR as "shared/types/error.ts"
    participant BASE_EXC as "backend/common/exceptions/base.exception.ts"
    participant NOT_FOUND_EXC as "backend/common/exceptions/not-found.exception.ts"
    participant UNAUTH_EXC as "backend/common/exceptions/unauthorized.exception.ts"
    participant BAD_REQ_EXC as "backend/common/exceptions/bad-request.exception.ts"
    participant SVC_LAYER as "backend/modules/users/users.service.ts"
    participant API_CONTROLLER as "backend/modules/users/users.controller.ts"

    DEVELOPER->>SHARED_API_ERROR: Uses ApiError schema
    activate SHARED_API_ERROR
    SHARED_API_ERROR-->>DEVELOPER: Provides type
    deactivate SHARED_API_ERROR

    DEVELOPER->>BASE_EXC: Defines BaseException (extends HttpException)
    activate BASE_EXC
    BASE_EXC->>SHARED_API_ERROR: Imports ApiError
    SHARED_API_ERROR-->>BASE_EXC: ApiError type
    BASE_EXC-->>DEVELOPER: BaseException ready
    deactivate BASE_EXC

    DEVELOPER->>NOT_FOUND_EXC: Defines NotFoundException (extends BaseException)
    activate NOT_FOUND_EXC
    NOT_FOUND_EXC-->>DEVELOPER: Exception ready
    deactivate NOT_FOUND_EXC

    DEVELOPER->>UNAUTH_EXC: Defines UnauthorizedException (extends BaseException)
    activate UNAUTH_EXC
    UNAUTH_EXC-->>DEVELOPER: Exception ready
    deactivate UNAUTH_EXC

    DEVELOPER->>BAD_REQ_EXC: Defines BadRequestException (extends BaseException)
    activate BAD_REQ_EXC
    BAD_REQ_EXC-->>DEVELOPER: Exception ready
    deactivate BAD_REQ_EXC

    SVC_LAYER->>NOT_FOUND_EXC: throws NotFoundException
    activate NOT_FOUND_EXC
    NOT_FOUND_EXC-->>API_CONTROLLER: Exception propagates
    deactivate NOT_FOUND_EXC
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt (via Global Filter) |
| -------- | ---------- | ----------- | ------------------------------- |
| Resource Not Found | E_NOT_FOUND | 404         | "Resource not found."           |
| Unauthorized Access | E_UNAUTHORIZED | 401         | "Unauthorized access."          |
| Invalid Request | E_BAD_REQUEST | 400         | "Bad request." (or specific validation details) |
| General Unknown Error | E_UNKNOWN | 500         | "An unexpected error occurred." |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: N/A (internal exception classes).
*   **Authentication**: `UnauthorizedException` directly supports authentication failures.
*   **Log Event Naming and Field Standards**: When caught by a global exception filter, these exceptions provide `errorCode`, `message`, and `details` for structured logging.
*   **Metric Naming**: The global exception filter can use the `errorCode` or HTTP status to increment specific error metrics (e.g., `http_requests_total{status="404", error_code="E_NOT_FOUND"}`).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the `ApiError` interface is defined in `packages/shared`,
*   ✅ When `BaseException` is created,
*   ✅ Then it extends `HttpException` and accepts an `ApiError` object or string message, status code, `errorCode`, and `details` in its constructor, transforming them into a standardized NestJS exception payload.
*   ✅ Given `BaseException` is defined,
*   ✅ When `NotFoundException`, `UnauthorizedException`, and `BadRequestException` are created,
*   ✅ Then they extend `BaseException` and correctly set their default HTTP status codes and specific `errorCode` values (`E_NOT_FOUND`, `E_UNAUTHORIZED`, `E_BAD_REQUEST`).
*   ✅ Given a service throws one of these custom exceptions,
*   ✅ When a global exception filter (to be implemented later) processes it,
*   ✅ Then the response payload will match the `ApiError` schema with the correct HTTP status.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅ | Each class defines a specific type of application error. |
| Independence | ✅ | Exceptions are self-contained; `BaseException` provides a consistent contract. |
| Testability | ✅ | Easily testable by asserting error types and payload structure when thrown. |
| Small Subset Testing | ✅ | Instantiation and error message/code verification can be done in isolation. |

### 🔹 **Code Location**

```
apps/backend/src/common/exceptions/base.exception.ts
apps/backend/src/common/exceptions/not-found.exception.ts
apps/backend/src/common/exceptions/unauthorized.exception.ts
apps/backend/src/common/exceptions/bad-request.exception.ts
apps/backend/src/common/exceptions/index.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **Task-ID**: TASK-SYS-INFRA-SEC-01-01

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-SEC-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Configure local development server with self-signed TLS certificate

**Task Type**: Infra

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-BE-01 (Backend App Skeleton), SYS-PLAT-FE-01 (Frontend App Skeleton)

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: N/A
- API/Protocol: Enable HTTPS for local backend (NestJS) and frontend (Vite) development servers.
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: N/A
- Observability: N/A
- Performance Considerations: Minimal overhead for local TLS handshake.
- Non-Functional: Ensures local development environment mirrors production's HTTPS requirement, preventing mixed-content issues and allowing secure cookie testing.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: Configuration for `mkcert` or OpenSSL commands (e.g., domain names `localhost`, `127.0.0.1`).
    *   Output: `localhost.pem` (certificate), `localhost-key.pem` (private key) files in a designated local directory.
*   **Main Function/Class Design** (including responsibilities)
    This task involves command-line tools and configuration files, not a traditional "function/class".
    *   `mkcert`: Tool to generate locally trusted development certificates.
    *   `NestJS Configuration`: Update `main.ts` or a configuration module to use the generated certificates for HTTPS.
    *   `Vite Configuration`: Update `vite.config.ts` in the frontend to use the certificates for HTTPS.
*   Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    *   Certificate files: `certs/localhost.pem`, `certs/localhost-key.pem` (or similar, `.gitignore`'d).
    *   Backend config: `apps/backend/src/main.ts` (or `apps/backend/src/config/app.config.ts`).
    *   Frontend config: `apps/frontend/vite.config.ts`.
*   **Call Chain** (prefix → current task → downstream)
    Developer command → `mkcert` → File System (generates certs) → NestJS server startup / Vite dev server startup
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Local TLS handshake adds minimal overhead, acceptable for development.
    *   **Security**: Use `mkcert` to generate *trusted* self-signed certificates for local development. Certificates are for `localhost` only. Private keys (`.pem` files) must be `gitignore`'d and never committed to version control.
    *   **Logging**: Confirm HTTPS listeners are active on startup logs.

### 🔹 **Implementation Logic Decomposition**

**Infra Process**

1.  **Install `mkcert`**: Ensure `mkcert` is installed on the developer's machine (e.g., `brew install mkcert` on macOS, `choco install mkcert` on Windows, or build from source).
2.  **Install local CA**: Run `mkcert -install` to install the local CA in the system's trust store. This makes subsequently generated certificates for `localhost` trusted by the browser.
3.  **Generate Certificates**: Create a `certs` directory in the monorepo root (or `apps/backend`). Run `mkcert localhost 127.0.0.1` inside this directory to generate `localhost.pem` and `localhost-key.pem`.
4.  **Configure `.gitignore`**: Add `certs/` to the monorepo's `.gitignore` to prevent committing sensitive keys.
5.  **Backend (NestJS) Configuration**:
    *   Read certificate files in `main.ts` or a configuration service.
    *   Pass `httpsOptions` to `NestFactory.create()`:
        ```typescript
        // apps/backend/src/main.ts
        import { NestFactory } from '@nestjs/core';
        import { AppModule } from './app.module';
        import { readFileSync } from 'fs';
        import { join } from 'path';

        async function bootstrap() {
          const httpsOptions = {
            key: readFileSync(join(__dirname, '..', '..', '..', 'certs', 'localhost-key.pem')),
            cert: readFileSync(join(__dirname, '..', '..', '..', 'certs', 'localhost.pem')),
          };
          const app = await NestFactory.create(AppModule, { httpsOptions });
          // ... configure CORS, etc.
          await app.listen(3000); // or 3001 for HTTPS
        }
        bootstrap();
        ```
6.  **Frontend (Vite) Configuration**:
    *   Read certificate files in `vite.config.ts`.
    *   Configure the `server` object to use HTTPS:
        ```typescript
        // apps/frontend/vite.config.ts
        import { defineConfig } from 'vite';
        import react from '@vitejs/plugin-react-swc';
        import { readFileSync } from 'fs';
        import { resolve } from 'path';

        // Paths are relative to frontend/ directory
        const certPath = resolve(__dirname, '../../certs/localhost.pem');
        const keyPath = resolve(__dirname, '../../certs/localhost-key.pem');

        export default defineConfig({
          plugins: [react()],
          server: {
            https: {
              key: readFileSync(keyPath),
              cert: readFileSync(certPath),
            },
            port: 5173, // or desired port
          },
        });
        ```
7.  **Update `package.json` scripts**: Potentially update start scripts to indicate HTTPS (`https://localhost:3000` etc.)

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| ---- | ----------------- | ----------- |
| Write | `certs/localhost.pem` | Certificate file generated by `mkcert`. |
| Write | `certs/localhost-key.pem` | Private key file generated by `mkcert`. |
| Read | `main.ts` (backend) | Reads generated certificate and key for HTTPS server setup. |
| Read | `vite.config.ts` (frontend) | Reads generated certificate and key for HTTPS dev server setup. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
    participant DEVELOPER as "Developer"
    participant MKCERT as "mkcert CLI"
    participant FILE_SYSTEM as "File System (certs/)"
    participant NESTJS_APP as "backend/main.ts"
    participant VITE_APP as "frontend/vite.config.ts"
    participant BROWSER as "Browser"

    DEVELOPER->>MKCERT: mkcert -install
    activate MKCERT
    MKCERT-->>DEVELOPER: Local CA installed
    deactivate MKCERT

    DEVELOPER->>MKCERT: mkcert localhost 127.0.0.1
    activate MKCERT
    MKCERT->>FILE_SYSTEM: Writes localhost.pem, localhost-key.pem
    activate FILE_SYSTEM
    FILE_SYSTEM-->>MKCERT: Files saved
    deactivate FILE_SYSTEM
    MKCERT-->>DEVELOPER: Certificates generated
    deactivate MKCERT

    DEVELOPER->>NESTJS_APP: Configures HTTPS options
    activate NESTJS_APP
    NESTJS_APP->>FILE_SYSTEM: Reads cert, key
    activate FILE_SYSTEM
    FILE_SYSTEM-->>NESTJS_APP: Returns cert data
    deactivate FILE_SYSTEM
    NESTJS_APP-->>DEVELOPER: Backend starts HTTPS server
    deactivate NESTJS_APP

    DEVELOPER->>VITE_APP: Configures HTTPS options
    activate VITE_APP
    VITE_APP->>FILE_SYSTEM: Reads cert, key
    activate FILE_SYSTEM
    FILE_SYSTEM-->>VITE_APP: Returns cert data
    deactivate FILE_SYSTEM
    VITE_APP-->>DEVELOPER: Frontend starts HTTPS dev server
    deactivate VITE_APP

    BROWSER->>NESTJS_APP: HTTPS Request (dev)
    activate NESTJS_APP
    NESTJS_APP-->>BROWSER: HTTPS Response
    deactivate NESTJS_APP

    BROWSER->>VITE_APP: HTTPS Request (dev)
    activate VITE_APP
    VITE_APP-->>BROWSER: HTTPS Response
    deactivate VITE_APP
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Certificate not found | E_CERT_NOT_FOUND | N/A         | "Error: Certificate file not found at path..." (Application fails to start) |
| Invalid certificate | E_CERT_INVALID | N/A         | "Error: Invalid certificate/key combination." (Application fails to start) |
| mkcert not installed | E_MKCERT_NOT_INSTALLED | N/A | "mkcert command not found." (Developer error) |
| CA not trusted | E_CA_NOT_TRUSTED | N/A         | "Your connection is not private" (Browser error, mkcert -install missing) |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: This task directly implements local transport encryption (HTTPS/TLS) for development.
*   **Authentication**: N/A.
*   **Log Event Naming and Field Standards**: Backend startup logs should explicitly state if the server is listening on HTTP or HTTPS and the respective ports.
*   **Metric Naming**: N/A for this infrastructure setup task.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given `mkcert` is installed and the local CA is trusted,
*   ✅ When `mkcert localhost 127.0.0.1` is executed in the `certs/` directory,
*   ✅ Then `localhost.pem` and `localhost-key.pem` files are created in that directory.
*   ✅ Given the certificate files exist and are `.gitignore`'d,
*   ✅ When the NestJS backend application is started,
*   ✅ Then it listens for connections over HTTPS on its configured port (e.g., `https://localhost:3000`).
*   ✅ Given the certificate files exist and are `.gitignore`'d,
*   ✅ When the React frontend development server is started,
*   ✅ Then it serves content over HTTPS on its configured port (e.g., `https://localhost:5173`).
*   ✅ Given both backend and frontend dev servers are running with HTTPS,
*   ✅ When a browser navigates to `https://localhost:5173`,
*   ✅ Then the frontend loads without browser security warnings about untrusted certificates, and it can successfully communicate with `https://localhost:3000`.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅ | Configures HTTPS for local development environments. |
| Independence | ✅ | Relies on external tools (`mkcert`) and internal configuration, but is a standalone setup. |
| Testability | ✅ | Easily verifiable by checking file existence and browser HTTPS connection. |
| Small Subset Testing | ✅ | Can be tested by simply starting the dev servers and observing behavior. |

### 🔹 **Code Location**

```
certs/localhost.pem
certs/localhost-key.pem
apps/backend/src/main.ts
apps/frontend/vite.config.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| -------------------------- | ------------ | ------------- |
| TASK-SYS-INFRA-ERROR-01-02 | 1            | ✅ exactly one |
| TASK-SYS-INFRA-ERROR-01-03 | 1            | ✅ exactly one |
| TASK-SYS-INFRA-SEC-01-01   | 1            | ✅ exactly one |

<!-- impl-batch:TASK-SYS-INFRA-SEC-01-02::SYS-INFRA-SEC-01::[N/A]::TASK-SYS-INFRA-BACKUP-01-01::SYS-INFRA-BACKUP-01::[N/A]::TASK-SYS-INFRA-BACKUP-01-02::SYS-INFRA-BACKUP-01::[N/A] -->

## Task List Index Table

| Seq | Task-ID | Task Name |
|---|---|---|
| 1 | TASK-SYS-INFRA-SEC-01-02 | Configure production ingress/load balancer to enforce HTTPS |
| 2 | TASK-SYS-INFRA-BACKUP-01-01 | Create a script to perform a pg_dump of the production database |
| 3 | TASK-SYS-INFRA-BACKUP-01-02 | Configure a Kubernetes CronJob or similar scheduler to run the backup script daily |

## **TASK-SYS-INFRA-SEC-01-02**: Configure production ingress/load balancer to enforce HTTPS

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-SEC-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Configure production ingress/load balancer to enforce HTTPS

**Task Type**: Infra

**Priority/Phase**: T0-INFRA

**Dependency**: -

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A (Infrastructure configuration)
- Exceptions: Certificate provisioning failure, HTTP to HTTPS redirection loop
- API/Protocol: HTTP(80) to HTTPS(443) redirection, TLS termination at ingress/load balancer
- Database Changes: Not Covered
- UI/Components: Not Covered
- Interaction Logic: User requests HTTP, Load Balancer/Ingress redirects to HTTPS, TLS handshake, secure communication.
- Business Boundary Condition: All public-facing traffic must use HTTPS.
- Observability: Log HTTP to HTTPS redirects, TLS handshake errors, certificate expiry warnings.
- Performance Considerations: TLS offloading at the load balancer.
- Non-Functional: Enforce TLS 1.2+ protocol, HSTS (HTTP Strict Transport Security).

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `kubectl apply -f ingress.yaml`
    *   Output: Kubernetes Ingress resource and associated TLS secrets, cloud load balancer provisioned.
*   **Main Function/Class Design**
    *   This task involves defining Kubernetes resources (Ingress, Issuer/Certificate for Cert-Manager).
*   Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    *   `infra/kubernetes/ingress.yaml`
    *   `infra/kubernetes/cert-manager-clusterissuer.yaml` (or similar)
*   **Call Chain**
    *   Client (HTTP) → Cloud Load Balancer → Kubernetes Ingress Controller (Nginx/Traefik) → Cert-Manager → Let's Encrypt (or other CA) → Ingress Controller (HTTPS) → Backend Service.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: TLS termination at the edge (Load Balancer/Ingress) reduces load on application pods.
    *   **Security**: Implement `strict-transport-security` header. Use A-rated TLS configurations (e.g., strong ciphers, no old protocols). Automatically renew certificates using Cert-Manager.
    *   **Logging**: Ensure load balancer and Ingress controller logs capture HTTP requests, redirection actions, and TLS-related errors.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Ingress Resource Definition**: Define a Kubernetes `Ingress` resource in `ingress.yaml`.
    *   Specify `nginx.ingress.kubernetes.io/force-ssl-redirect: "true"` annotation for HTTP to HTTPS redirection.
    *   Define `tls` section to reference a Kubernetes `Secret` that holds the TLS certificate and key.
    *   Point to the backend services.
2.  **Cert-Manager Configuration**:
    *   Deploy Cert-Manager to the cluster if not already present.
    *   Create a `ClusterIssuer` (e.g., `letsencrypt-prod`) to automatically provision certificates from Let's Encrypt.
    *   Update the `Ingress` resource with `cert-manager.io/cluster-issuer: "letsencrypt-prod"` annotation. Cert-Manager will then create the `Secret` referenced in the `tls` section.
3.  **Cloud Load Balancer Integration**:
    *   The Kubernetes Ingress controller (e.g., Nginx Ingress Controller) typically provisions an external cloud load balancer (e.g., AWS ALB, GCP Load Balancer) automatically when an Ingress resource is created, exposing ports 80 and 443.
    *   Verify that the cloud load balancer is configured to listen on both HTTP and HTTPS, and that HTTP traffic is correctly forwarded/redirected to the Ingress controller.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | N/A | N/A |
| Write | Kubernetes API | Creation/Update of Ingress, Certificate, Secret resources |
| Cache | N/A | N/A |
| Audit | Load Balancer Logs | Record all incoming HTTP/HTTPS requests and redirections |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLIENT as "User Client"
participant LB as "Load Balancer"
participant INGRESS as "K8s Ingress Controller"
participant CERTMAN as "Cert-Manager"
participant LETSENCRYPT as "Let's Encrypt CA"
participant BACKEND as "Backend Service"

CLIENT->>LB: HTTP Request (api.example.com)
activate LB
LB->>INGRESS: Forward HTTP
activate INGRESS
INGRESS->>LB: Redirect to HTTPS 301
deactivate INGRESS
LB->>CLIENT: HTTP 301 Redirect

CLIENT->>LB: HTTPS Request (api.example.com)
LB->>INGRESS: Forward HTTPS
activate INGRESS
INGRESS->>CERTMAN: Check cert status
activate CERTMAN
alt Certificate not valid/missing
CERTMAN->>LETSENCRYPT: Request new certificate
activate LETSENCRYPT
LETSENCRYPT-->>CERTMAN: Provide certificate
deactivate LETSENCRYPT
CERTMAN-->>INGRESS: Store certificate secret
end
CERTMAN-->>INGRESS: Certificate valid
deactivate CERTMAN
INGRESS->>BACKEND: Secure call to service
activate BACKEND
BACKEND-->>INGRESS: Return response
deactivate BACKEND
INGRESS-->>LB: Return response
deactivate INGRESS
LB-->>CLIENT: Secure response
deactivate LB
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Certificate Provisioning Failed | CERT_PROV_FAILED | N/A | (Internal) Cert-Manager error, certificate not issued |
| Invalid TLS Configuration | TLS_CONFIG_ERROR | 500 | (Internal) Ingress configuration error |
| HTTP to HTTPS Redirection Loop | REDIRECT_LOOP | 3xx/5xx | Browser error: Too many redirects |
| Backend Unreachable | BACKEND_UNREACHABLE | 503 | Service unavailable |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: Load balancer configured for HTTPS termination. Ingress uses TLS certificates from Cert-Manager. HSTS enabled via Ingress annotations.
*   **Authentication**: N/A (this task is about transport security, not user auth).
*   **Log Event Naming and Field Standards**: Ingress controller logs (`nginx-access.log`, `nginx-error.log`), Cert-Manager logs for certificate events.
*   **Metric Naming**: `ingress_http_requests_total`, `ingress_https_requests_total`, `cert_manager_certificate_expirations_total`.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a publicly accessible domain `api.wiringking.com`
*   ✅ When a user attempts to access `http://api.wiringking.com`
*   ✅ Then the request is automatically redirected to `https://api.wiringking.com`, and the connection is secure (TLS).
*   ✅ Given an existing TLS certificate for `api.wiringking.com`
*   ✅ When the certificate is nearing expiry
*   ✅ Then Cert-Manager automatically renews and provisions a new certificate without downtime.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on HTTPS enforcement and certificate management for ingress. |
| Independence | ✅ | Independent of application logic, solely infra configuration. |
| Testability | ✅ | Can be tested by deploying to a test cluster and checking endpoints. |
| Small Subset Testing | ✅ | Can be applied to a single service endpoint first. |

### 🔹 **Code Location**

```
infra/kubernetes/ingress.yaml
infra/kubernetes/cert-manager-clusterissuer.yaml
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **TASK-SYS-INFRA-BACKUP-01-01**: Create a script to perform a pg_dump of the production database

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-BACKUP-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Create a script to perform a pg_dump of the production database

**Task Type**: Infra

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-DB-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A (Script parameters)
- Exceptions: Database connection failure, `pg_dump` execution failure, S3 upload failure, insufficient permissions.
- API/Protocol: `pg_dump` command line utility, AWS S3 API (via `aws cli`).
- Database Changes: Not Covered (read-only operation on database).
- UI/Components: Not Covered
- Interaction Logic: Script executes `pg_dump`, compresses output, uploads to S3.
- Business Boundary Condition: Backup must complete successfully, backup file must be stored in S3, backup file must be restorable.
- Observability: Log script start/end, success/failure status, size of backup file, upload duration.
- Performance Considerations: `pg_dump` compression, efficient S3 upload.
- Non-Functional: Encrypt backup at rest in S3.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: Environment variables (DB_HOST, DB_PORT, DB_USER, DB_NAME, DB_PASSWORD, S3_BUCKET_NAME, AWS_REGION, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY).
    *   Output: `backup_YYYYMMDD_HHMMSS.dump` file in specified S3 bucket.
*   **Main Function/Class Design**
    *   A shell script (e.g., `backup-db.sh`) that orchestrates the `pg_dump` and S3 upload.
*   Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    *   `scripts/db-backup.sh`
*   **Call Chain**
    *   Kubernetes CronJob → `db-backup.sh` → PostgreSQL (read) → `db-backup.sh` → AWS S3 (write).
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Use `pg_dump`'s custom format (`-Fc`) which is compressed by default and can be piped directly to `aws s3 cp` to avoid local disk writes for large dumps.
    *   **Security**: Database credentials (DB_PASSWORD) should be passed via environment variables from Kubernetes Secrets, not hardcoded. AWS credentials for S3 should also come from Secrets or an IAM Role attached to the Kubernetes service account. S3 bucket policies should restrict access. Enable S3 bucket encryption.
    *   **Logging**: Use `echo` for script progress and error messages. Integrate with a structured logging solution if running in a more complex environment (e.g., send logs to Fluentd sidecar).

### 🔹 **Implementation Logic Decomposition**

**Back-End Process (Script Logic)**

1.  **Environment Variable Setup**: The script will expect database connection details (host, port, user, password, database name) and S3 credentials (bucket, region, access key, secret key) to be provided as environment variables.
    *   Set `PGPASSWORD` for `pg_dump` authentication.
2.  **Backup File Naming**: Generate a unique filename using the current timestamp (e.g., `wiringking_db_backup_$(date +%Y%m%d_%H%M%S).dump`).
3.  **Execute `pg_dump`**:
    *   Use `pg_dump -Fc -h $DB_HOST -p $DB_PORT -U $DB_USER -d $DB_NAME > /tmp/$BACKUP_FILE_NAME` for a custom format compressed dump.
    *   Alternatively, for larger databases, pipe directly to S3: `pg_dump -Fc -h $DB_HOST -p $DB_PORT -U $DB_USER -d $DB_NAME | aws s3 cp - s3://$S3_BUCKET_NAME/$BACKUP_FILE_NAME`. This avoids intermediate disk storage.
4.  **Upload to S3**: If not using piping, after `pg_dump` completes, use `aws s3 cp /tmp/$BACKUP_FILE_NAME s3://$S3_BUCKET_NAME/$BACKUP_FILE_NAME`.
5.  **Cleanup**: Delete the local backup file (`/tmp/$BACKUP_FILE_NAME`) if it was created.
6.  **Error Handling**: Include `set -e` at the start of the script to exit immediately on error. Add `trap` commands to ensure cleanup even on script failure. Log appropriate messages for success or failure.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | PostgreSQL Database | Reads all data from the database for backup. |
| Write | Local Disk (`/tmp`) | (Optional) Temporarily stores the compressed dump file. |
| Write | AWS S3 Bucket | Stores the final compressed database backup file. |
| Cache | N/A | N/A |
| Audit | Console Output/Logs | Records script execution status, errors, and metadata. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CRONJOB as "K8s CronJob"
participant SCRIPT as "db-backup.sh"
participant PGDB as "PostgreSQL DB"
participant S3BUCKET as "S3 Bucket"

CRONJOB->>SCRIPT: Execute script
activate SCRIPT
SCRIPT->>PGDB: Connect and pg_dump data
activate PGDB
PGDB-->>SCRIPT: Stream database dump
deactivate PGDB
SCRIPT->>S3BUCKET: Upload dump file
activate S3BUCKET
S3BUCKET-->>SCRIPT: Upload confirmation
deactivate S3BUCKET
SCRIPT-->>CRONJOB: Script complete (success/failure)
deactivate SCRIPT
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| DB Connection Failed | DB_CONNECT_ERROR | N/A | Script error: Cannot connect to database |
| pg_dump Failed | PG_DUMP_ERROR | N/A | Script error: pg_dump command failed |
| S3 Upload Failed | S3_UPLOAD_ERROR | N/A | Script error: Failed to upload backup to S3 |
| Insufficient Permissions | PERMISSION_ERROR | N/A | Script error: Missing DB or S3 permissions |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: PostgreSQL connection might use TLS/SSL depending on configuration. S3 uploads are over HTTPS.
*   **Authentication**: `PGPASSWORD` environment variable for `pg_dump`. `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` or IAM Role for `aws cli` access. Credentials secured via Kubernetes Secrets.
*   **Log Event Naming and Field Standards**: `db_backup_start`, `db_backup_success`, `db_backup_failure` events with fields like `filename`, `size_bytes`, `duration_ms`, `error_message`.
*   **Metric Naming**: `db_backup_total` (counter), `db_backup_duration_seconds` (histogram), `db_backup_size_bytes` (gauge).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a running PostgreSQL database and configured AWS S3 bucket.
*   ✅ When `db-backup.sh` is executed with correct environment variables.
*   ✅ Then a compressed backup file is created in the specified S3 bucket.
*   ✅ Given the script encounters a database connection error.
*   ✅ When `db-backup.sh` is executed.
*   ✅ Then the script exits with an error code and logs the connection failure.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | The script focuses solely on performing the database dump and uploading it. |
| Independence | ✅ | The script is self-contained and only relies on `pg_dump` and `aws cli`. |
| Testability | ✅ | Can be run manually or in a test environment to verify functionality. |
| Small Subset Testing | ✅ | Can test `pg_dump` and S3 upload steps individually. |

### 🔹 **Code Location**

```
scripts/db-backup.sh
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **TASK-SYS-INFRA-BACKUP-01-02**: Configure a Kubernetes CronJob or similar scheduler to run the backup script daily

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-INFRA-BACKUP-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Configure a Kubernetes CronJob or similar scheduler to run the backup script daily

**Task Type**: Infra

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-BACKUP-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A (Kubernetes YAML validation)
- Exceptions: CronJob scheduling failure, Pod startup failure, container execution error.
- API/Protocol: Kubernetes API for CronJob and Secret resources.
- Database Changes: Not Covered
- UI/Components: Not Covered
- Interaction Logic: Kubernetes scheduler triggers CronJob, CronJob creates Pod, Pod runs backup script.
- Business Boundary Condition: Backup must run daily at a specified time. Old CronJob runs should be managed (history limits).
- Observability: Log CronJob execution, Pod status, container logs.
- Performance Considerations: Ensure backup job doesn't contend with peak application load.
- Non-Functional: Secure credential injection, idempotency of the backup process.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `kubectl apply -f cronjob-db-backup.yaml`
    *   Output: A Kubernetes `CronJob` resource scheduled to run daily, and associated `Secret` for credentials.
*   **Main Function/Class Design**
    *   Kubernetes `CronJob` YAML definition.
*   Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    *   `infra/kubernetes/cronjob-db-backup.yaml`
*   **Call Chain**
    *   Kubernetes Scheduler → CronJob `wiringking-db-backup` → Pod (running `db-backup.sh`) → PostgreSQL & S3.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Schedule during off-peak hours (e.g., "0 2 * * *" for 2 AM UTC). Use `restartPolicy: OnFailure` to retry failed backups. Limit concurrency to prevent multiple backups running simultaneously.
    *   **Security**: Inject sensitive credentials (DB passwords, AWS keys) into the CronJob Pod as environment variables from Kubernetes Secrets. Use a dedicated ServiceAccount for the CronJob with minimal necessary RBAC permissions.
    *   **Logging**: `kubectl logs` for the CronJob Pods. Configure `successfulJobsHistoryLimit` and `failedJobsHistoryLimit` to manage log history.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process (Kubernetes Configuration)**

1.  **Create Kubernetes Secret**:
    *   Define a Kubernetes `Secret` to store sensitive environment variables required by the `db-backup.sh` script (e.g., `DB_PASSWORD`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`).
    *   This secret should be in the same namespace as the CronJob.
    *   `apiVersion: v1`, `kind: Secret`, `type: Opaque`.
2.  **Define CronJob Resource**:
    *   Create a `cronjob-db-backup.yaml` file.
    *   `apiVersion: batch/v1`, `kind: CronJob`.
    *   **Metadata**: `name: wiringking-db-backup`, `namespace: default` (or appropriate).
    *   **Spec**:
        *   `schedule`: Set to `0 2 * * *` (daily at 2 AM UTC) or another suitable off-peak time.
        *   `concurrencyPolicy`: `Forbid` to prevent concurrent job runs.
        *   `jobTemplate.spec.template.spec`:
            *   `containers`:
                *   `name: db-backup-container`
                *   `image`: A custom Docker image containing `postgresql-client` (for `pg_dump`), `aws-cli`, and the `db-backup.sh` script.
                *   `command`: `["/bin/bash", "-c", "/path/to/db-backup.sh"]`.
                *   `envFrom`: Reference the `Secret` created in step 1 using `secretRef`.
                *   `env`: Also define non-sensitive environment variables like `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_NAME`, `S3_BUCKET_NAME`, `AWS_REGION`.
            *   `restartPolicy`: `OnFailure`.
            *   `serviceAccountName`: (Optional, but recommended) A dedicated service account.
    *   **History Limits**: `successfulJobsHistoryLimit: 3`, `failedJobsHistoryLimit: 5` to keep a record of recent job runs.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | Kubernetes API Server | Kubernetes scheduler reads CronJob definitions. |
| Write | Kubernetes API Server | CronJob creates a new `Job` and `Pod` resource on schedule. |
| Cache | N/A | N/A |
| Audit | Kubernetes Event Logs | Records CronJob schedule triggers, job/pod creations, and terminations. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant KSCHED as "K8s Scheduler"
participant CRONJOB as "K8s CronJob"
participant KAPI as "K8s API Server"
participant KCONTROLLER as "K8s Controller"
participant POD as "Backup Pod"
participant SCRIPT as "db-backup.sh"

KSCHED->>CRONJOB: Check schedule
activate CRONJOB
CRONJOB->>KAPI: Create Job
activate KAPI
KAPI-->>CRONJOB: Job created
deactivate KAPI
CRONJOB-->>KSCHED: Job scheduled
deactivate CRONJOB

KCONTROLLER->>KAPI: Monitor Job creation
activate KCONTROLLER
KAPI-->>KCONTROLLER: Notify Job event
KCONTROLLER->>KAPI: Create Pod
KAPI-->>KCONTROLLER: Pod created
deactivate KAPI
KCONTROLLER-->>POD: Start Pod and container
activate POD
POD->>SCRIPT: Execute script
activate SCRIPT
SCRIPT-->>POD: Script exits
deactivate SCRIPT
POD-->>KAPI: Pod status update
deactivate POD
KAPI-->>KCONTROLLER: Pod completed
deactivate KCONTROLLER
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| CronJob Schedule Invalid | CRON_SCHEDULE_INVALID | N/A | Kubernetes validation error on YAML apply |
| Pod Startup Failed | POD_STARTUP_ERROR | N/A | (Internal) Image pull failed, resource limits exceeded |
| Container Execution Failed | CONTAINER_EXEC_ERROR | N/A | (Internal) Backup script exited with non-zero code |
| Secret Missing | SECRET_MISSING | N/A | Pod fails to start due to missing environment variable from secret |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: N/A (Kubernetes internal communication).
*   **Authentication**: Kubernetes ServiceAccount for CronJob, referencing a Secret for actual DB/S3 credentials. RBAC policies limit what the ServiceAccount can do.
*   **Log Event Naming and Field Standards**: Kubernetes events for CronJob, Job, Pod lifecycle. Container logs for `db-backup.sh` output.
*   **Metric Naming**: `kube_cronjob_status_active`, `kube_job_status_failed`, `kube_pod_container_status_restarts_total`.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a Kubernetes cluster with the `db-backup.sh` script embedded in a Docker image and a Secret containing credentials.
*   ✅ When `cronjob-db-backup.yaml` is applied to the cluster.
*   ✅ Then a `CronJob` named `wiringking-db-backup` is created and becomes active.
*   ✅ Given the schedule `0 2 * * *`.
*   ✅ When 2 AM UTC arrives daily.
*   ✅ Then a new Kubernetes `Job` is created, which in turn creates a `Pod` that executes the `db-backup.sh` script.
*   ✅ Given the backup script fails (e.g., due to DB connection issues).
*   ✅ When the CronJob runs.
*   ✅ Then the Job's status reflects failure, and the Pod logs indicate the reason for failure.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Orchestrates the scheduled execution of the backup script. |
| Independence | ✅ | Is a standalone Kubernetes resource definition. |
| Testability | ✅ | Can be tested by applying to a dev cluster and observing job runs. |
| Small Subset Testing | ✅ | Can be initially configured to run more frequently for quick testing. |

### 🔹 **Code Location**

```
infra/kubernetes/cronjob-db-backup.yaml
infra/kubernetes/secrets/db-backup-credentials.yaml (example for secret)
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---
【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
|---|---|---|
| TASK-SYS-INFRA-SEC-01-02 | 1 | ✅ exactly one |
| TASK-SYS-INFRA-BACKUP-01-01 | 1 | ✅ exactly one |
| TASK-SYS-INFRA-BACKUP-01-02 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-PLAT-BE-01-01::SYS-PLAT-BE-01::[N/A]::TASK-SYS-PLAT-BE-01-02::SYS-PLAT-BE-01::[N/A]::TASK-SYS-PLAT-BE-01-03::SYS-PLAT-BE-01::[N/A] -->

## **Task-ID**: TASK-SYS-PLAT-BE-01-01

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-BE-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Initialize NestJS application inside apps/backend

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-SETUP-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: N/A
- API/Protocol: N/A (Initial project setup)
- Database Changes: Not Covered
- UI/Components: Not Covered
- Interaction Logic: NestJS CLI command execution.
- Business Boundary Condition: N/A
- Observability: Initial project creation logged.
- Performance Considerations: Minimal setup time.
- Non-Functional: Basic NestJS project structure.

### 🔹 UI_SPEC_CONSUMPTION

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
- This task is purely backend infrastructure setup and does not involve UI specifications.

**Style Carryover Strategy**
- N/A

**UI Parity Checklist (Acceptance Gate)**
- N/A

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure**:
    *   Input: NestJS CLI command with project name and package manager.
    *   Output: New directory `apps/backend` with a basic NestJS project structure (source files, configuration, package.json).
*   **Decision point application**: N/A
*   **Main Function/Class Design**: N/A (This task creates the initial project structure, not specific functions/classes.)
*   **Code Location**: `wiring-king-repo/apps/backend/`
*   **Call Chain**: `Monorepo setup (TASK-SYS-INFRA-SETUP-01-01) -> NestJS CLI -> File System`
*   **Performance/Security/Logging Considerations**:
    *   **Performance**: The `nest new` command should execute efficiently.
    *   **Security**: Initial setup does not directly implement security features, but creates the foundation for them.
    *   **Logging**: The execution of the `nest new` command will be logged in CI/CD pipeline.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling**: N/A (CLI command execution, not an API request)
2.  **Business Logic**:
    *   Execute `nest new backend --package-manager pnpm` command from the `apps/` directory within the monorepo root.
    *   This will create the base `backend` directory with `src`, `test`, `nest-cli.json`, `package.json`, etc.
3.  **Data Access**: N/A
4.  **Error and Exception Handling**: Monitor CLI output for errors during project creation. If errors occur, log them and halt the setup process.
5.  **Logging and Metrics**: Record a log entry indicating successful or failed NestJS project initialization in CI/CD.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | File System | Creates `apps/backend` directory and its initial contents. |
| Audit | Build Logs | Records NestJS CLI command execution and output. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
Participant MONOREPO as "Monorepo Root"
Participant CLI as "NestJS CLI"
Participant FS as "File System"

MONOREPO->>CLI: Execute "nest new backend --package-manager pnpm"
activate CLI
CLI->>FS: Create apps/backend directory structure
activate FS
FS-->>CLI: Directory created
deactivate FS
CLI-->>MONOREPO: Project initialized
deactivate CLI
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Directory Exists | PROJECT_ALREADY_EXISTS | N/A | "The backend directory already exists." |
| Insufficient Permissions | FILE_SYSTEM_PERM_ERROR | N/A | "Insufficient permissions to create project files." |
| CLI Failure | NEST_CLI_ERROR | N/A | "NestJS CLI failed during initialization." |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): N/A (setup phase)
*   Authentication (JWT Verification Process): N/A
*   Log Event Naming and Field Standards: `backend_project_init_success`, `backend_project_init_failure` with fields like `timestamp`, `cli_command`, `error_message`.
*   Metric Naming: N/A

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the monorepo is set up and `apps/backend` does not exist
*   ✅ When `nest new backend --package-manager pnpm` is executed in the `apps/` directory
*   ✅ Then a new NestJS project is successfully created in `apps/backend` with `pnpm` as the package manager.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on initializing the NestJS project structure. |
| Independence | ✅ | Independent of other application logic, creates a standalone project. |
| Testability | ❌ | CLI command execution is harder to unit test directly; relies on integration/system test of CLI. |
| Small Subset Testing | ✅ | Verification is a single check of directory existence and basic structure. |

### 🔹 **Code Location**

```
apps/backend/
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **Task-ID**: TASK-SYS-PLAT-BE-01-02

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-BE-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Setup core module structure (app.module, common modules folder)

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-PLAT-BE-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: N/A
- API/Protocol: N/A (Internal structural setup)
- Database Changes: Not Covered
- UI/Components: Not Covered
- Interaction Logic: Organizing files within the NestJS project.
- Business Boundary Condition: N/A
- Observability: Structural changes recorded in version control.
- Performance Considerations: Minimal impact on runtime performance.
- Non-Functional: Adherence to modular design principles.

### 🔹 UI_SPEC_CONSUMPTION

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
- This task is purely backend structural setup and does not involve UI specifications.

**Style Carryover Strategy**
- N/A

**UI Parity Checklist (Acceptance Gate)**
- N/A

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure**:
    *   Input: Default `src` structure from `nest new`.
    *   Output: Organized `src` directory with `app.module.ts` configured for initial setup and a `common` folder.
*   **Decision point application**: N/A
*   **Main Function/Class Design**:
    *   `AppModule`: Central module, responsible for importing other feature modules and global configuration.
    *   `CommonModule`: A shared module to re-export common providers, guards, pipes, etc.
*   **Code Location**: `apps/backend/src/`
*   **Call Chain**: `NestJS project init -> Structural organization of modules`
*   **Performance/Security/Logging Considerations**:
    *   **Performance**: Proper module loading order to avoid circular dependencies and ensure efficient bootstrap.
    *   **Security**: The `common` folder will house global security components like authentication guards and exception filters later.
    *   **Logging**: Initial structural changes documented in version control.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling**: N/A
2.  **Business Logic**:
    *   **Modify `app.module.ts`**: Ensure it's the root module for the application. It will initially import only necessary core modules.
    *   **Create `src/common` directory**: This directory will house shared guards, decorators, filters, pipes, interceptors, and potentially a `common.module.ts` to export these.
    *   **Create `src/modules` directory**: This will be the main container for feature-specific modules (e.g., `auth`, `users`, `projects`).
    *   **Initial `common` structure**:
        *   `src/common/guards/`: Empty for now, future home for `JwtAuthGuard`.
        *   `src/common/filters/`: Empty for now, future home for `HttpExceptionFilter`.
        *   `src/common/interceptors/`: Empty for now.
        *   `src/common/decorators/`: Empty for now.
3.  **Data Access**: N/A
4.  **Error and Exception Handling**: Ensure the application still bootstraps correctly after structural changes.
5.  **Logging and Metrics**: N/A

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | File System | Creates `src/common` and `src/modules` directories, modifies `app.module.ts`. |
| Audit | Git Commit | Records the structural changes made. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
Participant DEVELOPER as "Developer"
Participant FS as "File System"
Participant NESTJSAPP as "NestJS Application"

DEVELOPER->>FS: Create src/common directory
activate FS
DEVELOPER->>FS: Create src/modules directory
DEVELOPER->>FS: Modify apps/backend/src/app.module.ts
FS-->>DEVELOPER: Files updated
deactivate FS
DEVELOPER->>NESTJSAPP: Restart/Build application
activate NESTJSAPP
NESTJSAPP->>NESTJSAPP: Load app.module and core structure
NESTJSAPP-->>DEVELOPER: Application bootstrapped successfully
deactivate NESTJSAPP
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Module Not Found | MODULE_LOADING_ERROR | N/A | "Cannot resolve module dependencies." |
| File Write Error | FILE_SYSTEM_ERROR | N/A | "Failed to create or modify file." |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): N/A
*   Authentication (JWT Verification Process): N/A
*   Log Event Naming and Field Standards: N/A
*   Metric Naming: N/A

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a newly initialized NestJS project in `apps/backend`
*   ✅ When the `src/common` and `src/modules` directories are created, and `app.module.ts` is updated for these structures
*   ✅ Then the NestJS application successfully starts without module resolution errors.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses on establishing the foundational module structure. |
| Independence | ✅ | Doesn't implement specific business logic, only architectural structure. |
| Testability | ✅ | Can be verified by attempting to build and run the application. |
| Small Subset Testing | ✅ | Verification involves checking directory presence and app bootstrap. |

### 🔹 **Code Location**

```
apps/backend/src/app.module.ts
apps/backend/src/common/
apps/backend/src/modules/
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **Task-ID**: TASK-SYS-PLAT-BE-01-03

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-BE-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Configure Jest for unit and integration testing in the backend

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-PLAT-BE-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: N/A
- API/Protocol: N/A (Testing framework setup)
- Database Changes: Not Covered
- UI/Components: Not Covered
- Interaction Logic: Jest configuration files.
- Business Boundary Condition: N/A
- Observability: Test execution logs and coverage reports.
- Performance Considerations: Fast test execution, optimized for a large codebase.
- Non-Functional: Standardized testing environment.

### 🔹 UI_SPEC_CONSUMPTION

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
- This task is purely backend testing setup and does not involve UI specifications.

**Style Carryover Strategy**
- N/A

**UI Parity Checklist (Acceptance Gate)**
- N/A

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure**:
    *   Input: Default `jest.config.js` and `jest-e2e.json` generated by NestJS CLI.
    *   Output: Enhanced Jest configuration supporting unit and E2E tests, TypeScript, and coverage reporting.
*   **Decision point application**: N/A
*   **Main Function/Class Design**: N/A (Configuration of a testing framework.)
*   **Code Location**: `apps/backend/`
*   **Call Chain**: `NestJS project init -> Jest config setup -> Test execution (manual or CI)`
*   **Performance/Security/Logging Considerations**:
    *   **Performance**: Configure `testRegex` to efficiently target test files; `cacheDirectory` for faster subsequent runs.
    *   **Security**: Ensure no sensitive data is exposed in test reports.
    *   **Logging**: Jest will output test results and coverage, which will be captured by CI/CD pipelines.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling**: N/A
2.  **Business Logic**:
    *   **Review `jest.config.js`**:
        *   Ensure `moduleFileExtensions`, `rootDir`, `testEnvironment`, `transform` are correctly set for TypeScript.
        *   Configure `testRegex` to target `\.spec\.ts$` for unit tests and `\.e2e-spec\.ts$` for E2E tests, potentially by using different config files or extending.
        *   Add `collectCoverageFrom` to include relevant source files for coverage analysis (e.g., `src/**/*.ts`).
        *   Set `coverageDirectory` to `./coverage`.
    *   **Review `jest-e2e.json`**:
        *   Ensure it extends `jest.config.js` and overrides `testRegex` to specifically target E2E tests (`\.e2e-spec\.ts$`).
        *   Adjust `testEnvironment` if E2E tests require a different environment (e.g., `node` or `jsdom` depending on setup).
    *   **Update `tsconfig.json` / `tsconfig.spec.json`**:
        *   Ensure `types` includes `jest` and `node` to provide correct global types for test files.
3.  **Data Access**: N/A
4.  **Error and Exception Handling**: Jest will report test failures; configure CI/CD to fail on non-zero exit codes from Jest.
5.  **Logging and Metrics**: Jest's verbose output can be used for logging detailed test results. Coverage reports are metrics.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | Source Code | Jest reads `.ts` files to execute tests. |
| Write | File System | Jest writes test results and coverage reports to `coverage/` directory. |
| Audit | CI/CD Report | Test run status and coverage percentage. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
Participant DEVELOPER as "Developer"
Participant FS as "File System"
Participant JESTCONFIG as "Jest Configuration Files"
Participant JEST as "Jest Runner"
Participant SRC as "Source Code (.ts)"

DEVELOPER->>FS: Update apps/backend/jest.config.js
activate FS
DEVELOPER->>FS: Update apps/backend/jest-e2e.json
DEVELOPER->>FS: Update apps/backend/tsconfig.json
FS-->>DEVELOPER: Config files updated
deactivate FS
DEVELOPER->>JEST: Run Jest tests
activate JEST
JEST->>JESTCONFIG: Load configuration
activate JESTCONFIG
JESTCONFIG-->>JEST: Return config
deactivate JESTCONFIG
JEST->>SRC: Discover and execute tests
activate SRC
SRC-->>JEST: Return test results
deactivate SRC
JEST->>FS: Write coverage reports
activate FS
FS-->>JEST: Reports written
deactivate FS
JEST-->>DEVELOPER: Display test results and coverage
deactivate JEST
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Config Syntax Error | JEST_CONFIG_ERROR | N/A | "Invalid Jest configuration." |
| Test Failure | TEST_FAILED | N/A | "One or more tests failed." |
| Coverage Threshold Not Met | COVERAGE_BELOW_THRESHOLD | N/A | "Code coverage below required threshold." |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): N/A
*   Authentication (JWT Verification Process): N/A
*   Log Event Naming and Field Standards: `backend_test_run_start`, `backend_test_run_success`, `backend_test_run_failure` with fields like `timestamp`, `duration_ms`, `total_tests`, `failed_tests`, `coverage_percentage`.
*   Metric Naming: `backend_tests_total`, `backend_tests_failed_total`, `backend_code_coverage_percentage`.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the NestJS project is initialized
*   ✅ When Jest configuration files (`jest.config.js`, `jest-e2e.json`) are correctly set up for TypeScript and coverage
*   ✅ Then running `pnpm test` executes unit tests, and `pnpm test:e2e` executes E2E tests, both generating coverage reports.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Dedicated to configuring the testing framework. |
| Independence | ✅ | Doesn't depend on specific business logic, only the project structure. |
| Testability | ✅ | Can be tested by running the test commands and verifying output/reports. |
| Small Subset Testing | ✅ | Verification involves running default tests and checking configuration. |

### 🔹 **Code Location**

```
apps/backend/jest.config.js
apps/backend/jest-e2e.json
apps/backend/tsconfig.json
apps/backend/tsconfig.spec.json
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-PLAT-BE-01-01 | 1 | ✅ exactly one |
| TASK-SYS-PLAT-BE-01-02 | 1 | ✅ exactly one |
| TASK-SYS-PLAT-BE-01-03 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-PLAT-FE-01-01::SYS-PLAT-FE-01::[N/A]::TASK-SYS-PLAT-FE-01-02::SYS-PLAT-FE-01::[N/A]::TASK-SYS-PLAT-FE-01-03::SYS-PLAT-FE-01::[N/A] -->

## **Task-ID**: TASK-SYS-PLAT-FE-01-01

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-FE-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Initialize React + Next.js + TypeScript application inside apps/frontend

**Task Type**: Frontend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-INFRA-SETUP-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** [N/A]

### **Coverage**:

-   Project Initialization: Create a new Next.js application with TypeScript in `apps/frontend`.
-   Monorepo Integration: Configure `apps/frontend` to be part of the `pnpm` monorepo workspace.
-   Basic Structure: Ensure standard Next.js directory layout, `package.json`, `tsconfig.json`.
-   Dependency Management: Utilize `pnpm` for installing and managing dependencies.
-   Configuration: Base Next.js and TypeScript configurations.
-   UI/Components: Default Next.js starter page.
-   Interaction Logic: N/A (initialization only).
-   Business Boundary Condition: N/A.
-   Observability: N/A.
-   Performance Considerations: N/A (initial setup has minimal performance impact).
-   Non-Functional: N/A.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

**Static Spec Source of Truth**
- UI-SPEC-REF: [N/A]

**Spec → Implementation Mapping**
- As this task focuses on initial project setup and does not involve specific UI components or layouts, there is no direct mapping from a static UI specification. The output will be the default Next.js starter page.

| Spec Section (from UI-SPEC-REF) | Implementation Unit (file/module) | Responsibility | Notes |
| --- | --- | --- | --- |
| N/A | apps/frontend/src/app/page.tsx | Default Next.js welcome page | For initial verification |

**Style Carryover Strategy**
- N/A. This task does not involve specific UI styles beyond the default Next.js starter theme. Future tasks will implement styling using TailwindCSS as per TASK-SYS-PLAT-FE-01-02.

**UI Parity Checklist (Acceptance Gate)**
- Layout structure matches static spec (major sections, hierarchy): N/A (no static spec).
- Copy/content matches static spec: N/A (no static spec).
- Key visual tokens match (spacing, typography, color): N/A (no static spec).
- States match (default/focus/error/loading/disabled where applicable): N/A (no static spec).

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `pnpm create next-app` command with TypeScript flag.
    *   Output: A fully scaffolded Next.js project directory with `package.json`, `tsconfig.json`, `next.config.js`, and default `src/app` structure.
*   **Decision point application**: N/A.
*   **Main Function/Class Design**
    *   The primary "function" is the `create-next-app` CLI tool, which generates the initial project files and configures them for TypeScript.
    *   The resulting `apps/frontend/package.json` will be updated to define dependencies and scripts.
*   **Code Location (by Monorepo directory: apps/api/core/infra, etc.)**
    *   `wiring-king-repo/apps/frontend/`
*   **Call Chain**
    *   `pnpm` CLI → `create-next-app` → `apps/frontend` directory scaffolding.
*   **Performance/Security/Logging Considerations**
    *   Performance: Initial setup has no runtime performance implications.
    *   Security: Default Next.js setup provides basic security features (e.g., sensible `next.config.js`). No specific security hooks are added in this initial step.
    *   Logging: `create-next-app` CLI output will indicate success/failure.

### 🔹 **Implementation Logic Decomposition**

**Front-End Process**

1.  **Page or Component Location**: The new application will be created at `wiring-king-repo/apps/frontend`.
2.  **Triggering Logic**:
    *   Navigate to the monorepo root: `cd wiring-king-repo/`.
    *   Execute `pnpm create next-app apps/frontend --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"`. (Note: The prompt specified React + Next.js. While Tailwind is a separate task, `create-next-app` can include it from the start for convenience, then configured in TASK-SYS-PLAT-FE-01-02. If not included here, it would be added manually in the next task.)
3.  **Interaction with the Backend**: N/A. This task is purely frontend project scaffolding.
4.  **UI Success/Failure Feedback and State Recovery**:
    *   Success: CLI output `Success! Created apps/frontend at wiring-king-repo/apps/frontend`.
    *   Failure: CLI error messages indicating issues with creation (e.g., directory already exists, permission issues). Developer intervenes manually.

**Back-End Process**
- N/A. This is a frontend-specific task.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | File System | Creates `apps/frontend` directory and its contents. |
| Read | `package.json` | `pnpm` reads the `pnpm-workspace.yaml` and updates the `apps/frontend/package.json`. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLI as "CLI Terminal"
participant PNPM as "pnpm"
participant CREATE_NEXT_APP as "create-next-app"
participant FS as "File System"

CLI->>PNPM: pnpm create next-app
activate PNPM
PNPM->>CREATE_NEXT_APP: Execute scaffolding tool
activate CREATE_NEXT_APP
CREATE_NEXT_APP->>FS: Create apps/frontend dir/files
activate FS
FS-->>CREATE_NEXT_APP: Files created status
deactivate FS
CREATE_NEXT_APP-->>PNPM: Scaffolding complete
deactivate CREATE_NEXT_APP
PNPM-->>CLI: Success message
deactivate PNPM
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Directory Exists | CLI_ERROR | N/A | "The directory 'apps/frontend' already exists." |
| Permission Denied | CLI_ERROR | N/A | "Permission denied to create directory." |
| Missing Dependencies | CLI_ERROR | N/A | "Required tool not found." |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): N/A.
*   Authentication (JWT Verification Process): N/A.
*   Log Event Naming and Field Standards: `create-next-app` output is logged to the console; no structured application logs configured yet.
*   Metric Naming: N/A.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the `wiring-king-repo` monorepo root exists
*   ✅ When `pnpm create next-app apps/frontend --typescript --app --src-dir` is executed
*   ✅ Then a new Next.js application structure is created under `apps/frontend` with TypeScript configured.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on initializing the Next.js project structure. |
| Independence | ✅ | This task can be executed independently after the monorepo setup. |
| Testability | ✅ | Verification is based on file system checks and CLI output. |
| Small Subset Testing | ✅ | Easily verifiable by inspecting the generated project. |

### 🔹 **Code Location**

```
wiring-king-repo/apps/frontend/
wiring-king-repo/apps/frontend/package.json
wiring-king-repo/apps/frontend/tsconfig.json
wiring-king-repo/apps/frontend/next.config.js
```

## **Task-ID**: TASK-SYS-PLAT-FE-01-02

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-FE-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Configure TailwindCSS based on UI.StyleTokens

**Task Type**: Frontend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-PLAT-FE-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** [N/A]

### **Coverage**:

-   TailwindCSS Installation: Install necessary npm packages (`tailwindcss`, `postcss`, `autoprefixer`).
-   Configuration Files: Generate `tailwind.config.js` and `postcss.config.js`.
-   Content Paths: Configure `tailwind.config.js` to scan relevant files for Tailwind classes.
-   CSS Directives: Add Tailwind directives to the main CSS file (`globals.css`).
-   Customization Hook: Prepare `tailwind.config.js` for `UI.StyleTokens` (e.g., custom colors, fonts, spacing).
-   UI/Components: Apply a basic Tailwind class (e.g., `text-blue-500`) to the default Next.js page for verification.
-   Interaction Logic: N/A.
-   Business Boundary Condition: N/A.
-   Observability: N/A.
-   Performance Considerations: Tailwind JIT compilation minimizes CSS output size.
-   Non-Functional: N/A.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

**Static Spec Source of Truth**
- UI-SPEC-REF: [N/A]

**Spec → Implementation Mapping**
- This task involves setting up the styling framework, not applying specific styles from a static UI specification yet. The `tailwind.config.js` file will be prepared to accept `UI.StyleTokens` in future tasks, where specific colors, typography, spacing, and other design system values will be defined and mapped.

| Spec Section (from UI-SPEC-REF) | Implementation Unit (file/module) | Responsibility | Notes |
| --- | --- | --- | --- |
| N/A | apps/frontend/tailwind.config.js | Customization point for design tokens | Placeholder for future UI.StyleTokens |
| N/A | apps/frontend/src/app/page.tsx | Verification of Tailwind setup | Applying a simple Tailwind class for confirmation |

**Style Carryover Strategy**
- The strategy for style carryover from `UI.StyleTokens` (which would be defined externally or in `shared/`) will be through direct mapping into `tailwind.config.js`'s `theme` and `extend` sections.
    -   **Colors**: Custom color palette from `UI.StyleTokens` (e.g., `primary`, `secondary`, `accent`) will be added to `theme.extend.colors`.
    -   **Typography**: Font families, sizes, and line heights from `UI.StyleTokens` will be configured in `theme.extend.fontFamily` and `theme.fontSize`.
    -   **Spacing**: Custom spacing units will be mapped to `theme.spacing` if needed, otherwise Tailwind's default scale will be used with `UI.StyleTokens` values.
-   The goal is to ensure that `UI.StyleTokens` are the single source of truth for design decisions, and TailwindCSS is merely the implementation vehicle.

**UI Parity Checklist (Acceptance Gate)**
- Layout structure matches static spec (major sections, hierarchy): N/A.
- Copy/content matches static spec: N/A.
- Key visual tokens match (spacing, typography, color): N/A (this task is setup, not application of specific tokens).
- States match (default/focus/error/loading/disabled where applicable): N/A.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: CLI commands for npm package installation and Tailwind initialization.
    *   Output: `tailwind.config.js`, `postcss.config.js` in `apps/frontend/`, and modifications to `apps/frontend/src/app/globals.css`.
*   **Decision point application**: N/A.
*   **Main Function/Class Design**
    *   TailwindCSS CLI `npx tailwindcss init -p` generates configuration files.
    *   The core configuration happens within `tailwind.config.js` (for paths, themes) and `postcss.config.js` (for PostCSS plugins).
*   **Code Location (by Monorepo directory: apps/api/core/infra, etc.)**
    *   `apps/frontend/tailwind.config.js`
    *   `apps/frontend/postcss.config.js`
    *   `apps/frontend/src/app/globals.css`
*   **Call Chain**
    *   `pnpm install` → `npx tailwindcss init` → manual file edits.
*   **Performance/Security/Logging Considerations**
    *   Performance: Tailwind's JIT mode ensures only used CSS is generated, optimizing bundle size. Purge paths are critical for this.
    *   Security: N/A.
    *   Logging: CLI output for package installation and config file generation.

### 🔹 **Implementation Logic Decomposition**

**Front-End Process**

1.  **Page or Component Location**: Configuration files at `apps/frontend/`, global CSS at `apps/frontend/src/app/globals.css`.
2.  **Triggering Logic**:
    *   Install TailwindCSS and its peer dependencies:
        ```bash
        cd apps/frontend
        pnpm add -D tailwindcss postcss autoprefixer
        ```
    *   Generate `tailwind.config.js` and `postcss.config.js`:
        ```bash
        npx tailwindcss init -p
        ```
    *   Update `tailwind.config.js` content paths to include all relevant files:
        ```typescript
        // apps/frontend/tailwind.config.js
        /** @type {import('tailwindcss').Config} */
        module.exports = {
          content: [
            './app/**/*.{js,ts,jsx,tsx,mdx}', // For App Router
            './pages/**/*.{js,ts,jsx,tsx,mdx}', // For Pages Router (if used)
            './components/**/*.{js,ts,jsx,tsx,mdx}',
            './src/**/*.{js,ts,jsx,tsx,mdx}', // Catch-all for src dir
          ],
          theme: {
            extend: {
              // Future UI.StyleTokens (colors, fonts, etc.) will go here
            },
          },
          plugins: [],
        }
        ```
    *   Add Tailwind directives to `apps/frontend/src/app/globals.css`:
        ```css
        /* apps/frontend/src/app/globals.css */
        @tailwind base;
        @tailwind components;
        @tailwind utilities;

        /* Any global custom styles */
        ```
    *   Verify installation by applying a simple Tailwind class to `apps/frontend/src/app/page.tsx`:
        ```tsx
        // apps/frontend/src/app/page.tsx
        export default function Home() {
          return (
            <main className="flex min-h-screen flex-col items-center justify-between p-24">
              <h1 className="text-4xl font-bold text-blue-600">Wiring King Frontend</h1>
              {/* ... rest of the content */}
            </main>
          );
        }
        ```
3.  **Interaction with the Backend**: N/A.
4.  **UI Success/Failure Feedback and State Recovery**:
    *   Success: `pnpm dev` or `pnpm build` runs without CSS errors, and applied Tailwind classes render correctly in the browser.
    *   Failure: Build errors related to PostCSS or Tailwind, or classes not applying. Debug config files and CSS imports.

**Back-End Process**
- N/A. This is a frontend-specific task.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | File System | Creates `tailwind.config.js`, `postcss.config.js` and modifies `src/app/globals.css`. |
| Read | `package.json` | `pnpm` updates `devDependencies` with new packages. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLI as "CLI Terminal"
participant PNPM as "pnpm"
participant TAILWIND_CLI as "tailwindcss CLI"
participant FS as "File System"
participant GLOBALS_CSS as "src/app/globals.css"
participant TAILWIND_CONFIG as "tailwind.config.js"
participant POSTCSS_CONFIG as "postcss.config.js"

CLI->>PNPM: pnpm add -D tailwindcss...
activate PNPM
PNPM->>FS: Install packages
activate FS
FS-->>PNPM: Packages installed
deactivate FS
deactivate PNPM

CLI->>TAILWIND_CLI: npx tailwindcss init -p
activate TAILWIND_CLI
TAILWIND_CLI->>FS: Generate config files
activate FS
FS-->>TAILWIND_CONFIG: Create tailwind.config.js
FS-->>POSTCSS_CONFIG: Create postcss.config.js
FS-->>TAILWIND_CLI: Files created status
deactivate FS
TAILWIND_CLI-->>CLI: Config files generated
deactivate TAILWIND_CLI

CLI->>GLOBALS_CSS: Manually add directives
activate GLOBALS_CSS
GLOBALS_CSS-->>CLI: Directives added
deactivate GLOBALS_CSS

CLI->>TAILWIND_CONFIG: Manually update content paths
activate TAILWIND_CONFIG
TAILWIND_CONFIG-->>CLI: Paths updated
deactivate TAILWIND_CONFIG
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Package Install Fail | NPM_INSTALL_ERROR | N/A | "Failed to install dependencies." |
| Config File Not Found | BUILD_ERROR | N/A | "Tailwind config file missing." |
| Directives Missing | BUILD_ERROR | N/A | "Tailwind directives not found in CSS." |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): N/A.
*   Authentication (JWT Verification Process): N/A.
*   Log Event Naming and Field Standards: Build logs will show TailwindCSS processing. No specific application-level logging for this setup task.
*   Metric Naming: N/A.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the Next.js application is initialized at `apps/frontend`
*   ✅ When TailwindCSS, PostCSS, and Autoprefixer are installed and configured
*   ✅ Then a simple Tailwind class (e.g., `text-blue-600`) applied to `src/app/page.tsx` renders correctly in the browser.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses purely on integrating TailwindCSS into the frontend. |
| Independence | ✅ | Can be executed after project initialization. |
| Testability | ✅ | Easily testable by applying a simple class and observing rendering. |
| Small Subset Testing | ✅ | Verification is quick and isolated. |

### 🔹 **Code Location**

```
apps/frontend/tailwind.config.js
apps/frontend/postcss.config.js
apps/frontend/src/app/globals.css
apps/frontend/src/app/page.tsx
```

## **Task-ID**: TASK-SYS-PLAT-FE-01-03

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-FE-01

**Related UX-ID**: [N/A]

**Related UI-ID**: [N/A]

**Task Name**: Setup Redux Toolkit for state management

**Task Type**: Frontend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-PLAT-FE-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** [N/A]

### **Coverage**:

-   Redux Toolkit Installation: Install `@reduxjs/toolkit` and `react-redux`.
-   Store Configuration: Create the Redux store using `configureStore`.
-   Root Reducer: Define a root reducer to combine slices.
-   Example Slice: Implement a basic authentication slice (`authSlice`) as an example for future use.
-   Provider Setup: Wrap the Next.js application with `react-redux`'s `Provider`.
-   Type Inference: Configure TypeScript for automatic type inference for the store and dispatch.
-   UI/Components: N/A (this is foundational state management, no direct UI component changes beyond wrapping the app).
-   Interaction Logic: N/A.
-   Business Boundary Condition: N/A.
-   Observability: N/A.
-   Performance Considerations: Redux Toolkit provides built-in performance optimizations like Immer for immutable updates.
-   Non-Functional: N/A.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

**Static Spec Source of Truth**
- UI-SPEC-REF: [N/A]

**Spec → Implementation Mapping**
- This task establishes the core state management infrastructure. It does not directly consume static UI specifications. Future UI components will dispatch actions and select state from this Redux store.

| Spec Section (from UI-SPEC-REF) | Implementation Unit (file/module) | Responsibility | Notes |
| --- | --- | --- | --- |
| N/A | apps/frontend/src/store/index.ts | Central Redux store configuration | Provides global state access |
| N/A | apps/frontend/src/app/layout.tsx | Redux Provider wrapper | Makes store available to all components |

**Style Carryover Strategy**
- N/A. This task is about state management, not styling.

**UI Parity Checklist (Acceptance Gate)**
- Layout structure matches static spec (major sections, hierarchy): N/A.
- Copy/content matches static spec: N/A.
- Key visual tokens match (spacing, typography, color): N/A.
- States match (default/focus/error/loading/disabled where applicable): N/A.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: CLI commands for package installation, manual code for store, slices, and provider.
    *   Output: `src/store/index.ts`, `src/store/slices/authSlice.ts`, and modifications to `src/app/layout.tsx` (for Next.js App Router).
*   **Decision point application**: N/A.
*   **Main Function/Class Design**
    *   `configureStore` is the central function to create the Redux store.
    *   `createSlice` simplifies reducer and action creation.
    *   `<Provider store={store}>` makes the Redux store available to all components.
*   **Code Location (by Monorepo directory: apps/api/core/infra, etc.)**
    *   `apps/frontend/src/store/index.ts`
    *   `apps/frontend/src/store/slices/authSlice.ts`
    *   `apps/frontend/src/app/layout.tsx` (or `_app.tsx` for Pages Router)
*   **Call Chain**
    *   React components → `useDispatch` → Redux actions → Redux reducers → state update.
*   **Performance/Security/Logging Considerations**
    *   Performance: Redux Toolkit's use of Immer ensures efficient state updates by avoiding direct mutation. Proper selector usage (`reselect`) will be encouraged in later tasks.
    *   Security: Redux itself doesn't add security; sensitive data should not be stored unencrypted in the store, especially if it could be exposed via developer tools. Authentication tokens (JWTs) should be handled securely (e.g., HTTP-only cookies).
    *   Logging: Redux DevTools Extension can be integrated for state inspection and debugging during development.

### 🔹 **Implementation Logic Decomposition**

**Front-End Process**

1.  **Page or Component Location**:
    *   Install Redux Toolkit and React-Redux:
        ```bash
        cd apps/frontend
        pnpm add @reduxjs/toolkit react-redux
        pnpm add -D @types/react-redux
        ```
2.  **Triggering Logic**:
    *   Create the Redux store in `apps/frontend/src/store/index.ts`:
        ```typescript
        // apps/frontend/src/store/index.ts
        import { configureStore } from '@reduxjs/toolkit';
        import authReducer from './slices/authSlice'; // Example slice

        export const store = configureStore({
          reducer: {
            auth: authReducer,
            // Add other reducers here
          },
        });

        // Infer the `RootState` and `AppDispatch` types from the store itself
        export type RootState = ReturnType<typeof store.getState>;
        // Inferred type: {auth: AuthState, project: ProjectState}
        export type AppDispatch = typeof store.dispatch;
        ```
    *   Create an example `authSlice` in `apps/frontend/src/store/slices/authSlice.ts`:
        ```typescript
        // apps/frontend/src/store/slices/authSlice.ts
        import { createSlice, PayloadAction } from '@reduxjs/toolkit';

        interface AuthState {
          isAuthenticated: boolean;
          user: { id: string; email: string; username: string } | null;
          loading: 'idle' | 'pending' | 'succeeded' | 'failed';
          error: string | null;
        }

        const initialState: AuthState = {
          isAuthenticated: false,
          user: null,
          loading: 'idle',
          error: null,
        };

        const authSlice = createSlice({
          name: 'auth',
          initialState,
          reducers: {
            loginStart(state) {
              state.loading = 'pending';
              state.error = null;
            },
            loginSuccess(state, action: PayloadAction<{ id: string; email: string; username: string }>) {
              state.isAuthenticated = true;
              state.user = action.payload;
              state.loading = 'succeeded';
            },
            loginFailure(state, action: PayloadAction<string>) {
              state.isAuthenticated = false;
              state.user = null;
              state.loading = 'failed';
              state.error = action.payload;
            },
            logout(state) {
              state.isAuthenticated = false;
              state.user = null;
              state.loading = 'idle';
              state.error = null;
            },
          },
        });

        export const { loginStart, loginSuccess, loginFailure, logout } = authSlice.actions;
        export default authSlice.reducer;
        ```
    *   Wrap the application with the `Provider` in `apps/frontend/src/app/layout.tsx` (for Next.js 13+ App Router):
        ```tsx
        // apps/frontend/src/app/layout.tsx
        import './globals.css';
        import { Inter } from 'next/font/google';
        import { Providers } from './providers'; // Create this component

        const inter = Inter({ subsets: ['latin'] });

        export const metadata = {
          title: 'Wiring King',
          description: 'Smart circuit design platform',
        };

        export default function RootLayout({
          children,
        }: {
          children: React.ReactNode;
        }) {
          return (
            <html lang="en">
              <body className={inter.className}>
                <Providers>{children}</Providers>
              </body>
            </html>
          );
        }
        ```
    *   Create `apps/frontend/src/app/providers.tsx` to encapsulate the Redux Provider:
        ```tsx
        // apps/frontend/src/app/providers.tsx
        'use client'; // This component must be a Client Component

        import { Provider } from 'react-redux';
        import { store } from '../store';

        export function Providers({ children }: { children: React.ReactNode }) {
          return <Provider store={store}>{children}</Provider>;
        }
        ```
3.  **Interaction with the Backend**: N/A. Redux manages frontend state; backend interactions will be handled by services that then update the Redux store.
4.  **UI Success/Failure Feedback and State Recovery**:
    *   Success: The application runs, Redux DevTools (if installed) shows the store and initial state. Components can `useSelector` and `useDispatch`.
    *   Failure: Build errors related to Redux imports or configuration. Runtime errors if the store is not correctly provided or slices are misconfigured. Debug using console logs and Redux DevTools.

**Back-End Process**
- N/A. This is a frontend-specific task.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | `package.json` | `pnpm` updates `dependencies` and `devDependencies`. |
| Write | In-memory Redux store | Manages application state based on dispatched actions. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLI as "CLI Terminal"
participant PNPM as "pnpm"
participant FS as "File System"
participant STORE_FILE as "src/store/index.ts"
participant SLICE_FILE as "src/store/slices/authSlice.ts"
participant LAYOUT_FILE as "src/app/layout.tsx"
participant PROVIDERS_FILE as "src/app/providers.tsx"
participant APP_ENTRY as "React App (root)"

CLI->>PNPM: pnpm add @reduxjs/toolkit...
activate PNPM
PNPM->>FS: Install packages
activate FS
FS-->>PNPM: Packages installed
deactivate FS
deactivate PNPM

CLI->>FS: Manually create store file
activate FS
FS-->>STORE_FILE: Create index.ts
FS-->>FS: Manually create slice file
FS-->>SLICE_FILE: Create authSlice.ts
FS-->>CLI: Files created
deactivate FS

CLI->>PROVIDERS_FILE: Manually add Provider wrapper
activate PROVIDERS_FILE
PROVIDERS_FILE->>STORE_FILE: Imports store config
STORE_FILE-->>PROVIDERS_FILE: Exports store
PROVIDERS_FILE-->>CLI: Provider config added
deactivate PROVIDERS_FILE

CLI->>LAYOUT_FILE: Manually integrate Providers
activate LAYOUT_FILE
LAYOUT_FILE->>PROVIDERS_FILE: Imports Providers component
PROVIDERS_FILE-->>LAYOUT_FILE: Exports Providers
LAYOUT_FILE-->>APP_ENTRY: Wraps app with Providers
deactivate LAYOUT_FILE
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Package Install Fail | NPM_INSTALL_ERROR | N/A | "Failed to install Redux dependencies." |
| Store Not Found | REDUX_CONFIG_ERROR | N/A | "Redux store configuration missing or invalid." |
| Provider Missing | REACT_ERROR | N/A | "Could not find Redux context value." |
| Invalid Slice Config | REDUX_CONFIG_ERROR | N/A | "Redux slice configured incorrectly." |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): N/A.
*   Authentication (JWT Verification Process): Future authentication token handling must avoid storing JWTs directly in the Redux store if using client-side storage, preferring HTTP-only cookies.
*   Log Event Naming and Field Standards: Redux DevTools can be configured to log state changes.
*   Metric Naming: N/A.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the Next.js application is initialized
*   ✅ When `@reduxjs/toolkit` and `react-redux` are installed and configured
*   ✅ Then a Redux store is created with an `authSlice`, and the entire application is wrapped by the `Provider`, allowing for state access and dispatching actions.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses on setting up Redux Toolkit for state management. |
| Independence | ✅ | Relies only on the basic React application setup. |
| Testability | ✅ | The store can be easily tested in isolation. |
| Small Subset Testing | ✅ | Verifiable by inspecting the Redux DevTools or simple component integration. |

### 🔹 **Code Location**

```
apps/frontend/src/store/index.ts
apps/frontend/src/store/slices/authSlice.ts
apps/frontend/src/app/layout.tsx
apps/frontend/src/app/providers.tsx
```

---

【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-PLAT-FE-01-01 | 1 | ✅ exactly one |
| TASK-SYS-PLAT-FE-01-02 | 1 | ✅ exactly one |
| TASK-SYS-PLAT-FE-01-03 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-PLAT-FE-01-04::SYS-PLAT-FE-01::[N/A]::TASK-SYS-PLAT-DB-01-01::SYS-PLAT-DB-01::[N/A]::TASK-SYS-PLAT-DB-01-02::SYS-PLAT-DB-01::[N/A] -->

## Task List Index Table

| Seq | Task-ID | Task Name |
| --- | ------- | --------- |
| 1 | TASK-SYS-PLAT-FE-01-04 | Configure Jest and React Testing Library for frontend testing |
| 2 | TASK-SYS-PLAT-DB-01-01 | Setup PostgreSQL instance using Docker Compose for local development |
| 3 | TASK-SYS-PLAT-DB-01-02 | Initialize Prisma client and schema in apps/backend/prisma |

---

## **TASK-SYS-PLAT-FE-01-04**: TASK-SYS-PLAT-FE-01-04

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-FE-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Configure Jest and React Testing Library for frontend testing

**Task Type**: Frontend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-PLAT-FE-01-01 (Assumed prior setup of frontend skeleton)

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   **Test Framework Setup**: Installation and configuration of Jest as the test runner.
-   **DOM Testing Library**: Integration of React Testing Library for component rendering and interaction testing.
-   **TypeScript Support**: Configuration to allow Jest to process TypeScript files.
-   **Environment Setup**: Jest environment setup for browser-like DOM testing (`jsdom`).
-   **Module Resolution**: Configure Jest to handle module aliases consistent with Vite/TypeScript paths.
-   **`jest-dom` Matchers**: Extend Jest's assertion capabilities with `@testing-library/jest-dom` custom matchers.
-   **`package.json` Scripts**: Addition of `test` script for running frontend tests.
-   **Example Test**: Creation of a basic example test to validate the setup.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
- This task does not directly consume UI static specifications as it focuses on setting up the testing infrastructure for the frontend application, not on rendering specific UI elements. Future UI tasks will leverage this testing setup.

| Spec Section (from UI-SPEC-REF) | Implementation Unit (file/module) | Responsibility | Notes |
| --- | --- | --- | --- |
| N/A | apps/frontend/src/App.test.tsx | Example test file for demonstration | Verifies Jest and RTL setup |

**Style Carryover Strategy**
- N/A, as this task is about testing infrastructure setup. The testing environment itself does not directly carry over styles but ensures components are testable regardless of their styling approach (e.g., utility classes, CSS modules, design system).

**UI Parity Checklist (Acceptance Gate)**
- N/A, as this task is about testing infrastructure setup.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure**: This task primarily involves configuration files and package dependencies; no direct input/output data structures in the application sense.
*   **Main Function/Class Design**: The core output will be `jest.config.ts` (or `.js`) and `src/setupTests.ts` files, responsible for defining the testing environment and global setup.
*   **Code Location**: All configuration files will reside in the `apps/frontend` directory (e.g., `jest.config.ts`, `src/setupTests.ts`). Dependencies are added to `apps/frontend/package.json`.
*   **Call Chain**: The developer will trigger Jest via `pnpm test` (or `npm test` / `yarn test`) from the `apps/frontend` directory. Jest will then use its configuration to locate and execute test files.
*   **Performance/Security/Logging Considerations**:
    *   **Performance**: Jest's `cache` and `transform` settings will be configured for optimal performance with TypeScript.
    *   **Security**: N/A for this task.
    *   **Logging**: Jest's default test runner output will provide sufficient logging for test results.

### 🔹 **Implementation Logic Decomposition**

**Front-End Process**

1.  **Dependency Installation**:
    *   Install Jest: `pnpm add -w -D jest jest-environment-jsdom @types/jest ts-jest`
    *   Install React Testing Library: `pnpm add -w -D @testing-library/react @testing-library/jest-dom`
    *   Install React Test Renderer: `pnpm add -w -D react-test-renderer @types/react-test-renderer` (often useful for snapshot testing)
2.  **Jest Configuration (`apps/frontend/jest.config.ts`)**:
    *   Set `preset: 'ts-jest'`.
    *   Set `testEnvironment: 'jsdom'`.
    *   Define `setupFilesAfterEnv: ['<rootDir>/src/setupTests.ts']` for `jest-dom` extensions.
    *   Configure `moduleNameMapper` for alias resolution (if `tsconfig.json` uses paths like `@/`).
    *   Specify `testMatch: ['<rootDir>/src/**/*.{spec,test}.{js,jsx,ts,tsx}']`.
    *   Include `collectCoverageFrom` and `coverageDirectory` settings.
3.  **`jest-dom` Setup (`apps/frontend/src/setupTests.ts`)**:
    *   Import `@testing-library/jest-dom`.
    *   This file runs once before all tests, extending Jest's `expect` with DOM-specific matchers.
4.  **TypeScript Configuration (`apps/frontend/tsconfig.json`)**:
    *   Ensure `compilerOptions.jsx` is set to `"react-jsx"` or `"react"`.
    *   Ensure `compilerOptions.types` includes `jest` for global type definitions in test files.
5.  **`package.json` Scripts Update (`apps/frontend/package.json`)**:
    *   Add `"test": "jest"` script.
6.  **Example Test File (`apps/frontend/src/App.test.tsx`)**:
    *   Create a simple test for the main `App` component to verify that Jest and React Testing Library are correctly integrated and can render/assert against a component.

**Back-End Process**
*   N/A, this is a frontend-specific task.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | `package.json` | Reads project dependencies to install. |
| Write | `node_modules/` | Installs test packages. |
| Write | `jest.config.ts` | Creates Jest configuration. |
| Write | `src/setupTests.ts` | Configures global test setup. |
| Write | `package.json` | Adds/updates test script. |
| Audit | CLI output | Records test execution logs and results. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant DEV as "Developer"
participant PKG_JSON as "package.json"
participant NPM as "npm/pnpm"
participant JEST_CONF as "jest.config.ts"
participant TS_CONF as "tsconfig.json"
participant SETUP_TESTS as "setupTests.ts"
participant JEST as "Jest Runner"
participant SRC_TEST as "App.test.tsx"

DEV->>NPM: pnpm add -D jest @testing-library/react ...
activate NPM
NPM->>PKG_JSON: update dependencies
NPM->>NPM: install packages
deactivate NPM
DEV->>JEST_CONF: create/edit jest.config.ts
DEV->>TS_CONF: configure tsconfig.json
DEV->>SETUP_TESTS: create setupTests.ts
DEV->>PKG_JSON: add "test" script
DEV->>JEST_CONF: config TypeScript transform
JEST_CONF->>TS_CONF: import TypeScript settings
JEST_CONF->>SETUP_TESTS: import global setup

DEV->>NPM: pnpm test
activate JEST
NPM->>JEST: execute "jest" command
JEST->>JEST_CONF: read configuration
JEST->>SETUP_TESTS: run global setup
activate SETUP_TESTS
JEST->>JEST: extend matchers (jest-dom)
deactivate SETUP_TESTS
JEST->>SRC_TEST: discover and run tests
activate SRC_TEST
SRC_TEST->>JEST: assert test results
deactivate SRC_TEST
JEST-->>NPM: return test report
deactivate JEST
NPM-->>DEV: display test results
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Missing Dependency | N/A | N/A | Error: Cannot find module '...' |
| Jest Config Error | N/A | N/A | Jest: Configuration error |
| TypeScript Compile Error | N/A | N/A | TS: [TSxxxx] Cannot compile ... |
| Test Failure | N/A | N/A | Jest: Test failed |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: N/A (local development/CI environment).
*   **Authentication**: N/A.
*   **Log Event Naming and Field Standards**: Jest's standard output will be used for test results, which can be parsed by CI/CD pipelines. No specific application-level logging is required for this setup.
*   **Metric Naming**: N/A for this foundational task.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a fresh frontend repository setup.
*   ✅ When `pnpm install` and `pnpm test` are executed from `apps/frontend`.
*   ✅ Then Jest runs successfully, and the example `App.test.tsx` passes.
*   ✅ Given a simple React component is created.
*   ✅ When a test file is added using React Testing Library to render and interact with it.
*   ✅ Then the test can run without configuration errors and provide meaningful assertions.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on setting up the frontend testing environment. |
| Independence | ✅ | The testing setup is independent of specific feature implementations. |
| Testability | ✅ | The outcome is a directly testable and runnable testing environment. |
| Small Subset Testing | ✅ | The setup supports testing individual components in isolation. |

### 🔹 **Code Location**

```
apps/frontend/package.json
apps/frontend/jest.config.ts
apps/frontend/src/setupTests.ts
apps/frontend/src/App.test.tsx
apps/frontend/tsconfig.json
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **TASK-SYS-PLAT-DB-01-01**: TASK-SYS-PLAT-DB-01-01

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-DB-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Setup PostgreSQL instance using Docker Compose for local development

**Task Type**: Infra

**Priority/Phase**: T0-INFRA

**Dependency**: -

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   **Docker Compose Configuration**: Creation of `docker-compose.yml` to define a PostgreSQL service.
-   **PostgreSQL Image**: Use of a stable PostgreSQL Docker image (e.g., `postgres:14-alpine`).
-   **Environment Variables**: Configuration of essential database environment variables (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`).
-   **Port Mapping**: Exposing the PostgreSQL port (5432) for local access.
-   **Data Persistence**: Setup of a Docker volume to ensure database data persists across container restarts.
-   **Health Check**: Basic health check to confirm the database service is running and ready.
-   **Local Development Instructions**: Clear commands for starting and stopping the database.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
- This is an infrastructure task and does not consume UI specifications.

| Spec Section (from UI-SPEC-REF) | Implementation Unit (file/module) | Responsibility | Notes |
| --- | --- | --- | --- |
| N/A | N/A | N/A | N/A |

**Style Carryover Strategy**
- N/A, this is an infrastructure task.

**UI Parity Checklist (Acceptance Gate)**
- N/A, this is an infrastructure task.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure**: The input is developer commands, and the output is a running PostgreSQL container with persistent data.
*   **Main Function/Class Design**: The core artifact is the `docker-compose.yml` file, which orchestrates the PostgreSQL service.
*   **Code Location**: The `docker-compose.yml` file will be located at the root of the `wiring-king-repo/` or within a `devops/` subdirectory.
*   **Call Chain**: The developer executes `docker compose up -d db` (or similar) from the command line, which Docker Compose interprets to start the database service.
*   **Performance/Security/Logging Considerations**:
    *   **Performance**: The `alpine` image is chosen for its small size and faster startup.
    *   **Security**: Sensitive credentials (`POSTGRES_PASSWORD`) are passed via environment variables to the container, which is standard for Docker. For local development, these are typically hardcoded in `.env` files, but should be managed by secrets for production.
    *   **Logging**: PostgreSQL logs will be accessible via `docker compose logs db`, aiding in troubleshooting.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process** (or Infrastructure Process)

1.  **Create `docker-compose.yml`**:
    *   Define `version: '3.8'` for compatibility.
    *   Define a `services` section with a `db` service.
        *   `image: postgres:14-alpine`
        *   `container_name: wiringking_db`
        *   `restart: unless-stopped`
        *   `environment`:
            *   `POSTGRES_DB: wiringking_db`
            *   `POSTGRES_USER: wiringking_user`
            *   `POSTGRES_PASSWORD: wiringking_password` (use a strong password for actual local development)
        *   `ports`:
            *   `"5432:5432"` (host:container)
        *   `volumes`:
            *   `db_data:/var/lib/postgresql/data` (named volume for persistence)
        *   `healthcheck`:
            *   `test: ["CMD-SHELL", "pg_isready -U wiringking_user -d wiringking_db"]`
            *   `interval: 10s`
            *   `timeout: 5s`
            *   `retries: 5`
    *   Define a `volumes` section for `db_data`.
2.  **Developer Instructions**:
    *   To start: `docker compose up -d db`
    *   To stop: `docker compose down db`
    *   To connect (example with `psql`): `psql -h localhost -p 5432 -U wiringking_user -d wiringking_db`

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | `docker-compose.yml` | Configuration for PostgreSQL service. |
| Write | `db_data` (Docker volume) | Stores PostgreSQL database files, ensuring data persistence. |
| Audit | Docker logs | Logs output from the PostgreSQL container. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant DEV as "Developer"
participant CLI as "CLI (docker compose)"
participant DOCKERD as "Docker Daemon"
participant DOCKER_IMAGE as "PostgreSQL Image"
participant DB_CONTAINER as "DB Container"
participant DB_VOLUME as "DB Data Volume"

DEV->>CLI: docker compose up -d db
activate CLI
CLI->>DOCKERD: parse docker-compose.yml
DOCKERD->>DOCKERD: check for wiringking_db container
alt container not exists
DOCKERD->>DOCKER_IMAGE: pull postgres:14-alpine
DOCKER_IMAGE-->>DOCKERD: image ready
end
DOCKERD->>DB_CONTAINER: create/start container (wiringking_db)
activate DB_CONTAINER
DB_CONTAINER->>DB_CONTAINER: set env variables (DB, User, Pass)
DB_CONTAINER->>DB_VOLUME: mount /var/lib/postgresql/data
DB_CONTAINER->>DB_CONTAINER: start PostgreSQL process
DB_CONTAINER->>DB_CONTAINER: perform healthcheck
DB_CONTAINER-->>DOCKERD: service healthy
deactivate DB_CONTAINER
DOCKERD-->>CLI: container started
deactivate CLI
CLI-->>DEV: PostgreSQL database running
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Port Conflict | N/A | N/A | Error: Port 5432 is already allocated |
| Invalid YAML | N/A | N/A | Error: docker-compose.yml syntax error |
| Disk Space Low | N/A | N/A | Docker: No space left on device |
| Image Pull Failure | N/A | N/A | Docker: Failed to pull image |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: Local connections (default: `localhost:5432`) are not encrypted by default. For production, TLS is required.
*   **Authentication**: PostgreSQL built-in username/password authentication. Credentials configured via environment variables.
*   **Log Event Naming and Field Standards**: Standard PostgreSQL logs are emitted to Docker logs.
*   **Metric Naming**: Docker provides basic container metrics (CPU, Memory), but detailed DB metrics are not covered by this setup task.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given Docker is installed and running on the development machine.
*   ✅ When the developer runs `docker compose up -d db` in the project root.
*   ✅ Then a PostgreSQL container named `wiringking_db` starts successfully, exposed on `localhost:5432`.
*   ✅ And the `pg_isready` health check reports success within 30 seconds.
*   ✅ And a PostgreSQL client (e.g., `psql`) can connect to `localhost:5432` using `wiringking_user` and `wiringking_password`.
*   ✅ When `docker compose down db` is run, the container stops, but the data persists in the `db_data` volume.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Provides a self-contained, reproducible local PostgreSQL instance. |
| Independence | ✅ | The database instance runs independently and can be started/stopped without affecting other services. |
| Testability | ✅ | Its operational status and connectivity can be easily tested. |
| Small Subset Testing | ✅ | Allows local development teams to work on database-dependent features without external dependencies. |

### 🔹 **Code Location**

```
wiring-king-repo/docker-compose.yml
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **TASK-SYS-PLAT-DB-01-02**: TASK-SYS-PLAT-DB-01-02

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-DB-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Initialize Prisma client and schema in apps/backend/prisma

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-PLAT-BE-01-01 (Backend App Skeleton), TASK-SYS-PLAT-DB-01-01 (PostgreSQL Docker Compose setup)

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   **Prisma Installation**: Installation of Prisma CLI and `@prisma/client` within the backend application.
-   **Prisma Initialization**: Running `npx prisma init` to create the `prisma` directory and `schema.prisma` file.
-   **Database Connection**: Configuration of `DATABASE_URL` in `.env` to connect to the locally running PostgreSQL instance.
-   **`schema.prisma` Definition**: Translating the provided PostgreSQL DDL for `users`, `projects`, `components`, `project_members`, `user_connections`, `challenges`, `user_achievements`, `community_projects`, `community_comments` into Prisma schema models.
-   **Prisma Client Generation**: Generating the type-safe Prisma Client based on `schema.prisma`.
-   **NestJS Prisma Service**: Creation of a `PrismaService` for NestJS, extending `PrismaClient` and handling connection lifecycle.
-   **NestJS Prisma Module**: Packaging `PrismaService` into a global `PrismaModule` for easy dependency injection across the backend.
-   **Initial Migration**: Creation and application of the first database migration to set up tables.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
- This is a backend infrastructure task and does not consume UI specifications.

| Spec Section (from UI-SPEC-REF) | Implementation Unit (file/module) | Responsibility | Notes |
| --- | --- | --- | --- |
| N/A | N/A | N/A | N/A |

**Style Carryover Strategy**
- N/A, this is a backend infrastructure task.

**UI Parity Checklist (Acceptance Gate)**
- N/A, this is a backend infrastructure task.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure**: The input is the DDL and configuration; output is `schema.prisma`, generated Prisma Client, and connected database tables.
*   **Main Function/Class Design**:
    *   `apps/backend/prisma/schema.prisma`: The declarative schema defining database models and relationships.
    *   `apps/backend/src/prisma/prisma.service.ts`: An injectable NestJS service that wraps and manages the `PrismaClient` instance. It handles connecting to the DB on module init and gracefully shutting down.
    *   `apps/backend/src/prisma/prisma.module.ts`: A global NestJS module to provide `PrismaService` throughout the application.
*   **Code Location**:
    *   Prisma schema and migrations: `apps/backend/prisma/`
    *   Prisma service and module: `apps/backend/src/prisma/`
    *   Environment variables: `apps/backend/.env`
*   **Call Chain**: NestJS application starts -> `PrismaModule` initializes -> `PrismaService` connects to DB. Later, other services inject `PrismaService` to perform data operations.
*   **Performance/Security/Logging Considerations**:
    *   **Performance**: Prisma Client is highly optimized for database queries. Logging can impact performance, so it will be configurable (e.g., enable query logging only in development).
    *   **Security**: `DATABASE_URL` uses environment variables. Prisma prevents SQL injection through parameterized queries by default.
    *   **Logging**: `PrismaService` will be configured to log database queries, connection events, and errors, integrating with the application's overall logging (e.g., Winston).

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Install Prisma Dependencies (`apps/backend/package.json`)**:
    *   `pnpm add -w prisma @prisma/client`
2.  **Initialize Prisma Project (`apps/backend/`)**:
    *   `npx prisma init` (This creates `prisma/` directory and `prisma/schema.prisma`, and an `.env` file.)
3.  **Configure `.env` (`apps/backend/.env`)**:
    *   Set `DATABASE_URL` to connect to the local Docker Compose PostgreSQL instance:
        `DATABASE_URL="postgresql://wiringking_user:wiringking_password@localhost:5432/wiringking_db?schema=public"`
4.  **Define `schema.prisma` (`apps/backend/prisma/schema.prisma`)**:
    *   **Datasource**:
        ```prisma
        datasource db {
          provider = "postgresql"
          url      = env("DATABASE_URL")
        }
        ```
    *   **Generator**:
        ```prisma
        generator client {
          provider = "prisma-client-js"
        }
        ```
    *   **Models (translating DDL)**:
        *   `User` Model:
            ```prisma
            model User {
              id            BigInt    @id @default(autoincrement())
              email         String    @unique
              phone         String?   @unique
              passwordHash  String    @map("password_hash")
              username      String?
              avatarUrl     String?   @map("avatar_url")
              createdAt     DateTime  @default(now()) @map("created_at")
              updatedAt     DateTime  @updatedAt @map("updated_at")

              connections   UserConnection[]
              projects      Project[]
              projectMembers ProjectMember[]
              communityProjects CommunityProject[]
              communityComments CommunityComment[]
              userAchievements UserAchievement[]

              @@map("users")
            }
            ```
        *   `UserConnection` Model: (for OAuth)
            ```prisma
            model UserConnection {
              provider       String
              providerUserId String @map("provider_user_id")
              userId         BigInt @map("user_id")
              createdAt      DateTime @default(now()) @map("created_at")
              user           User   @relation(fields: [userId], references: [id], onDelete: Cascade)

              @@id([provider, providerUserId])
              @@map("user_connections")
            }
            ```
        *   `Project` Model:
            ```prisma
            model Project {
              id              BigInt    @id @default(autoincrement())
              name            String
              description     String?
              ownerId         BigInt    @map("owner_id")
              projectDataUrl  String?   @map("project_data_url")
              createdAt       DateTime  @default(now()) @map("created_at")
              updatedAt       DateTime  @updatedAt @map("updated_at")

              owner           User      @relation(fields: [ownerId], references: [id], onDelete: Restrict)
              members         ProjectMember[]
              communityProject CommunityProject?

              @@map("projects")
            }
            ```
        *   `ProjectMember` Model:
            ```prisma
            model ProjectMember {
              projectId BigInt @map("project_id")
              userId    BigInt @map("user_id")
              role      String // "viewer", "editor", "admin"
              createdAt DateTime @default(now()) @map("created_at")

              project Project @relation(fields: [projectId], references: [id], onDelete: Cascade)
              user    User    @relation(fields: [userId], references: [id], onDelete: Cascade)

              @@id([projectId, userId])
              @@map("project_members")
            }
            ```
        *   `Component` Model:
            ```prisma
            model Component {
              id             BigInt    @id @default(autoincrement())
              name           String
              category       String
              description    String?
              thumbnailUrl   String?   @map("thumbnail_url")
              specifications Json?
              purchaseUrl    String?   @map("purchase_url")
              createdAt      DateTime  @default(now()) @map("created_at")

              @@map("components")
            }
            ```
        *   `Challenge`, `UserAchievement`, `CommunityProject`, `CommunityComment` models will also be added following the DDL structure.
5.  **Generate Prisma Client (`apps/backend/`)**:
    *   `npx prisma generate` (This creates `node_modules/@prisma/client` with type definitions).
6.  **Create NestJS `PrismaService` (`apps/backend/src/prisma/prisma.service.ts`)**:
    ```typescript
    import { INestApplication, Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
    import { PrismaClient } from '@prisma/client';

    @Injectable()
    export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
      constructor() {
        super({
          log: [
            { emit: 'event', level: 'query' },
            { emit: 'event', level: 'info' },
            { emit: 'event', level: 'warn' },
            { emit: 'event', level: 'error' },
          ],
        });
      }

      async onModuleInit() {
        await this.$connect();
        // Optionally, attach logger for events here
        // this.$on('query', (e) => { console.log('Query: ' + e.query); });
      }

      async onModuleDestroy() {
        await this.$disconnect();
      }

      async enableShutdownHooks(app: INestApplication) {
        this.$on('beforeExit', async () => {
          await app.close();
        });
      }
    }
    ```
7.  **Create NestJS `PrismaModule` (`apps/backend/src/prisma/prisma.module.ts`)**:
    ```typescript
    import { Module, Global } from '@nestjs/common';
    import { PrismaService } from './prisma.service';

    @Global() // Makes PrismaService available throughout the application
    @Module({
      providers: [PrismaService],
      exports: [PrismaService], // Export so other modules can use PrismaService
    })
    export class PrismaModule {}
    ```
8.  **Import `PrismaModule` into `AppModule` (`apps/backend/src/app.module.ts`)**:
    ```typescript
    import { Module } from '@nestjs/common';
    import { AppController } from './app.controller';
    import { AppService } from './app.service';
    import { PrismaModule } from './prisma/prisma.module'; // Import PrismaModule

    @Module({
      imports: [PrismaModule], // Add PrismaModule to imports
      controllers: [AppController],
      providers: [AppService],
    })
    export class AppModule {}
    ```
9.  **Create Initial Migration (`apps/backend/`)**:
    *   `npx prisma migrate dev --name init_schema` (This command creates a migration file based on the `schema.prisma` and applies it to the database).

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | `apps/backend/.env` | Reads `DATABASE_URL` for Prisma client connection. |
| Write | `apps/backend/prisma/schema.prisma` | Defines the database schema declaratively. |
| Write | `apps/backend/node_modules/@prisma/client` | Generated type-safe Prisma Client code. |
| Write | PostgreSQL DB | Creates tables, indexes, and constraints as defined in `schema.prisma` via migrations. |
| Write | `apps/backend/prisma/migrations/` | Stores SQL migration files. |
| Audit | NestJS logs | Records Prisma connection events, query logs (if enabled), and errors. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant DEV as "Developer"
participant CLI as "CLI (npx prisma)"
participant BACKEND as "NestJS Backend"
participant PRISMA_SCHEMA as "schema.prisma"
participant DOTENV as ".env"
participant PRISMA_SVC as "PrismaService"
participant PRISMA_MOD as "PrismaModule"
participant DB_POSTGRES as "PostgreSQL DB"
participant PRISMA_CLIENT as "Prisma Client (generated)"

DEV->>CLI: pnpm add prisma @prisma/client
DEV->>CLI: npx prisma init
activate CLI
CLI->>PRISMA_SCHEMA: create default schema.prisma
CLI->>DOTENV: create default .env
deactivate CLI
DEV->>DOTENV: configure DATABASE_URL
DEV->>PRISMA_SCHEMA: define models from DDL
DEV->>CLI: npx prisma generate
activate CLI
CLI->>PRISMA_SCHEMA: read schema definition
CLI->>PRISMA_CLIENT: generate type-safe client
deactivate CLI
DEV->>BACKEND: create PrismaService/PrismaModule
activate BACKEND
BACKEND->>PRISMA_MOD: import PrismaService
PRISMA_MOD->>PRISMA_SVC: instantiate PrismaService
PRISMA_SVC->>PRISMA_CLIENT: instantiate PrismaClient
PRISMA_SVC->>DOTENV: read DATABASE_URL
PRISMA_SVC->>DB_POSTGRES: connect to DB
DB_POSTGRES-->>PRISMA_SVC: connection successful
deactivate BACKEND

DEV->>CLI: npx prisma migrate dev --name init_schema
activate CLI
CLI->>PRISMA_SCHEMA: read schema definition
CLI->>DB_POSTGRES: compare schema, generate migration
DB_POSTGRES-->>CLI: return schema diff
CLI->>CLI: create migration file
CLI->>DB_POSTGRES: apply migration SQL
DB_POSTGRES-->>CLI: migration successful
deactivate CLI
CLI-->>DEV: migration complete
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| DB Connection Failure | P1001 (Prisma) | 500 | Database connection failed. |
| Schema Syntax Error | P1012 (Prisma) | 500 (dev) | Prisma schema syntax error. |
| Migration Conflict | P3006 (Prisma) | 500 (dev) | Migration history conflict. |
| Database Unavailable | N/A | 500 | Service temporarily unavailable. |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: Prisma Client connects to PostgreSQL via standard TCP/IP. For production, ensure `DATABASE_URL` specifies `sslmode=require` and a trusted certificate.
*   **Authentication**: Database credentials managed by `.env` (local) and secrets management (production). Prisma handles secure parameterization of queries.
*   **Log Event Naming and Field Standards**: `PrismaService` emits `query`, `info`, `warn`, `error` events. These will be captured by the NestJS application logger (e.g., Winston) and formatted with relevant fields like `timestamp`, `level`, `message`, `prisma_event`, `duration` (for queries).
*   **Metric Naming**: Connection pool metrics (e.g., `db_connection_count_total`, `db_query_duration_seconds`) can be exposed via custom metrics collectors if needed.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given `TASK-SYS-PLAT-DB-01-01` is completed, and a local PostgreSQL instance is running.
*   ✅ When `npx prisma init` is executed and `schema.prisma` is populated with the DDL-derived models.
*   ✅ When `npx prisma generate` is executed.
*   ✅ Then `node_modules/@prisma/client` contains the generated type definitions for the models.
*   ✅ When `PrismaModule` is imported into `AppModule`, and the NestJS application starts.
*   ✅ Then `PrismaService` successfully connects to the PostgreSQL database.
*   ✅ When `npx prisma migrate dev --name init_schema` is executed.
*   ✅ Then a new migration file is created under `prisma/migrations/`, and all tables defined in `schema.prisma` are created in the `wiringking_db` database.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Configures and initializes the Prisma ORM for the backend. |
| Independence | ✅ | The Prisma setup is modular and can be integrated into any NestJS application. |
| Testability | ✅ | The connection and schema generation can be verified. Database interactions can be mocked or tested against a real DB. |
| Small Subset Testing | ✅ | Provides a foundational layer for database access, allowing individual services to build on it. |

### 🔹 **Code Location**

```
apps/backend/package.json
apps/backend/.env
apps/backend/prisma/schema.prisma
apps/backend/src/prisma/prisma.service.ts
apps/backend/src/prisma/prisma.module.ts
apps/backend/src/app.module.ts
apps/backend/prisma/migrations/
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## 【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-PLAT-FE-01-04 | 1 | ✅ exactly one |
| TASK-SYS-PLAT-DB-01-01 | 1 | ✅ exactly one |
| TASK-SYS-PLAT-DB-01-02 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-PLAT-DB-01-03::SYS-PLAT-DB-01::[N/A]::TASK-SYS-SEC-AUTH-01-01::SYS-SEC-AUTH-01::[N/A]::TASK-SYS-SEC-AUTH-01-02::SYS-SEC-AUTH-01::[N/A] -->

## 【Task Pre-parse】

| Seq | Task-ID | Task Name |
| --- | ------- | --------- |
| 1 | TASK-SYS-PLAT-DB-01-03 | Create initial migration for users table based on DDL |
| 2 | TASK-SYS-SEC-AUTH-01-01 | Implement NestJS Passport JWT strategy for token validation |
| 3 | TASK-SYS-SEC-AUTH-01-02 | Create a global AuthGuard to protect authenticated routes |

## **Task-ID**: TASK-SYS-PLAT-DB-01-03

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-PLAT-DB-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Create initial migration for users table based on DDL

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-PLAT-DB-01-02 (Assumed Prisma CLI and database connection setup)

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A
- Exceptions: Prisma migration errors (e.g., connection failure, DDL syntax issues).
- API/Protocol: N/A (CLI operation)
- Database Changes: Creation of `users` table and `_migrations` table.
- UI/Components: N/A
- Interaction Logic: Running Prisma CLI command for migration generation and application.
- Business Boundary Condition: N/A
- Observability: Logs from Prisma CLI output about migration status.
- Performance Considerations: Migration script execution time.
- Non-Functional: Database schema versioning.

### 🔹 **Implementation Key Points**

* **Input → Output Data Structure (including type examples)**
    - Input: `prisma/schema.prisma` file with `User` model definition.
    - Output: New migration file `prisma/migrations/<timestamp>_initial_users_table/migration.sql` containing the DDL for the `users` table.
```typescript
// Example of Prisma User model structure for schema.prisma
model User {
  id        BigInt   @id @default(autoincrement())
  email     String   @unique
  phone     String?  @unique
  passwordHash String
  username  String?
  avatarUrl String?
  createdAt DateTime @default(now()) @map("created_at") @db.Timestamptz()
  updatedAt DateTime @updatedAt @map("updated_at") @db.Timestamptz()

  connections UserConnection[]
  projects    Project[]
  projectMembers ProjectMember[]
  achievements UserAchievement[]
  communityProjects CommunityProject[]
  comments    CommunityComment[]

  @@map("users")
}
```
* **Decision point application**: N/A
* **Main Function/Class Design** (including responsibilities)
    - The core responsibility lies with the Prisma CLI to translate the `schema.prisma` model definition into SQL DDL and manage the migration history.
* Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    - `apps/backend/prisma/schema.prisma`
    - `apps/backend/prisma/migrations/` (new directory and files created by Prisma CLI)
* **Call Chain** (prefix → current task → downstream)
    - Developer executes `npx prisma migrate dev` (or `pnpm prisma migrate dev`) → Prisma CLI reads `schema.prisma` → Generates SQL → Applies SQL to PostgreSQL.
* **Performance/Security/Logging Considerations**
    - **Performance**: Migration generation and application should be fast; for initial setup, this is not critical.
    - **Security**: The migration process itself requires database credentials, which should be securely managed (e.g., environment variables).
    - **Logging**: Prisma CLI provides verbose logging for migration steps and any errors.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1. Request Handling: N/A (CLI command)
2. Business Logic: N/A
3. Data Access (Prisma Models and Query Methods)
    - **Prisma Schema Definition**:
        - Update `apps/backend/prisma/schema.prisma` to define the `User` model, `UserConnection`, `Project`, `ProjectMember`, `Component`, `Challenge`, `UserAchievement`, `CommunityProject`, and `CommunityComment` models exactly as per the provided DDL.
        - Ensure `id` fields use `BigInt` for `users`, `projects`, `components`, `user_achievements`, `community_projects`, `community_comments` as per DDL `BIGSERIAL PRIMARY KEY`.
        - Ensure `password_hash` is mapped to `passwordHash`.
        - Add `@map("...")` for fields that deviate from Prisma's default snake_case mapping (e.g., `password_hash` -> `passwordHash`, `owner_id` -> `ownerId`).
        - Add `@db.Timestamptz()` for `created_at` and `updated_at` to correctly map to `TIMESTAMP WITH TIME ZONE`.
    - **Generate Migration**:
        - Run `pnpm -F backend prisma migrate dev --name initial_setup` from the monorepo root (or `npx prisma migrate dev --name initial_setup` in `apps/backend` directory).
        - This command will:
            - Create a new migration directory and SQL file based on the changes in `schema.prisma`.
            - Apply the migration to the connected PostgreSQL database.
            - Update the `_migrations` table in the database.
4. Error and Exception Handling:
    - If database connection fails, Prisma CLI will throw an error and exit.
    - If there are syntax errors in `schema.prisma` or conflicts, Prisma will report them.
5. Logging and Metrics:
    - Prisma CLI output logs details of the migration process (e.g., "Generated new migration", "Applying migration...", "Migration applied").

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | `schema.prisma` | Prisma CLI reads the model definitions. |
| Write | PostgreSQL DB | `users` table, `user_connections` table, `projects` table, `project_members` table, `components` table, `challenges` table, `user_achievements` table, `community_projects` table, `community_comments` table are created or modified. `_migrations` table is updated. |
| Audit | CLI output | Details of migration generation and application. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant DEV as "Developer CLI"
participant PRISMA_CLI as "Prisma CLI"
participant SCHEMA as "schema.prisma"
participant DB_POSTGRES as "PostgreSQL DB"

DEV->>PRISMA_CLI: Run 'prisma migrate dev'
activate PRISMA_CLI
PRISMA_CLI->>SCHEMA: Read model definitions
SCHEMA-->>PRISMA_CLI: Return model data
PRISMA_CLI->>DB_POSTGRES: Connect & Check DB state
activate DB_POSTGRES
DB_POSTGRES-->>PRISMA_CLI: Return DB schema info
PRISMA_CLI->>PRISMA_CLI: Generate SQL migration script
PRISMA_CLI->>DB_POSTGRES: Apply migration (DDL)
DB_POSTGRES-->>PRISMA_CLI: Confirm DDL execution
PRISMA_CLI->>DB_POSTGRES: Update _migrations table
DB_POSTGRES-->>PRISMA_CLI: Confirm table update
deactivate DB_POSTGRES
PRISMA_CLI-->>DEV: Report migration success/failure
deactivate PRISMA_CLI
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| DB Connect Fail | DB_CONNECTION_FAILED | N/A | "Failed to connect to database" |
| Schema Conflict | SCHEMA_CONFLICT | N/A | "Migration engine failed to produce a migration" |
| DDL Error | DDL_EXECUTION_FAILED | N/A | "Error applying migration to the database" |

### 🔹 **Security and Observability Hooks**

* Transport Security: Database connection (if remote) should use TLS. Prisma supports `sslmode=require` in connection string.
* Authentication: Database user credentials (username/password) are required for Prisma to connect and apply migrations. These should be managed via environment variables (e.g., `.env` file).
* Log Event Naming and Field Standards: Prisma CLI logs will show `[prisma:query]` for executed SQL, `[prisma:migrate]` for migration steps. These can be captured by CI/CD logs.
* Metric Naming: N/A directly, but migration success/failure could be a CI/CD pipeline metric.

### 🔹 **Acceptance Criteria (GWT)**

* ✅ Given a `schema.prisma` file containing the `User` and other initial models.
* ✅ When `prisma migrate dev` is executed.
* ✅ Then a new migration file is generated, and the PostgreSQL database contains the `users`, `projects`, `components`, etc. tables with the specified columns and indexes.
* ✅ And the `_migrations` table is updated to reflect the applied migration.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on database schema migration. |
| Independence | ✅ | Executed as a standalone CLI operation, only depends on `schema.prisma` and DB connection. |
| Testability | ✅ | Can be tested by running the command against a test database and verifying schema. |
| Small Subset Testing | ✅ | The generated SQL can be inspected and run manually. |

### 🔹 **Code Location**

```
apps/backend/prisma/schema.prisma
apps/backend/prisma/migrations/
```

### 🔹 **Additional Tags**

* **New Requirement**: Added
* **Requirement to be Clarified**: N/A

---

## **Task-ID**: TASK-SYS-SEC-AUTH-01-01

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-SEC-AUTH-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Implement NestJS Passport JWT strategy for token validation

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-BE-01 (Backend App Skeleton)

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: JWT token format, signature, expiration.
- Exceptions: `UnauthorizedException` for invalid or missing tokens.
- API/Protocol: Internal validation of HTTP requests bearing `Authorization: Bearer <token>` header.
- Database Changes: N/A (Strategy itself does not write; `validate` method *might* fetch user, but not strictly required for basic validation).
- UI/Components: N/A
- Interaction Logic: PassportJS `JwtStrategy` intercepts requests, extracts token, validates.
- Business Boundary Condition: Token must be signed with the correct secret; token must not be expired.
- Observability: Logging JWT validation success/failure events.
- Performance Considerations: JWT validation should be very fast (<1ms).
- Non-Functional: Security (ensuring only valid users access protected resources). Internationalization (error messages).

### 🔹 **Implementation Key Points**

* **Input → Output Data Structure (including type examples)**
    - Input: `string` JWT from `Authorization` header. Example: `"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."`
    - Output (`validate` method payload): `object` containing user data extracted from the JWT. Example: `{ userId: "123", email: "user@example.com" }`
```typescript
// types/jwt-payload.interface.ts (or shared package)
export interface JwtPayload {
  userId: string; // Ensure this matches the 'id' type in your User model
  email: string;
  // Add other necessary fields from JWT payload
}

// In the strategy, the validate method returns a user object
// This user object is then attached to the request (req.user)
// For simplicity here, we'll return the payload directly.
// In a real app, you might fetch the user from DB to ensure it still exists.
```
* **Decision point application**: N/A
* **Main Function/Class Design** (including responsibilities)
    - **`JwtStrategy` class**: Extends `PassportStrategy(Strategy, 'jwt')`. Responsible for:
        1. Configuring JWT extraction (from Bearer token in header).
        2. Configuring JWT secret (from environment variables).
        3. Implementing the `validate` method, which receives the decoded JWT payload. This method should return a user object if validation is successful, or throw an `UnauthorizedException`.
* Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    - `apps/backend/src/modules/auth/jwt.strategy.ts`
    - `apps/backend/src/modules/auth/auth.module.ts`
    - `apps/backend/src/config/configuration.ts` (for JWT secret)
* **Call Chain** (prefix → current task → downstream)
    - `Http Request` -> `JwtAuthGuard` (from next task) -> `JwtStrategy` (this task) -> `Controller`
* **Performance/Security/Logging Considerations**
    - **Performance**: JWT validation is a CPU-bound operation. It should be highly optimized, leveraging native crypto if possible. Given NestJS/Passport, this is typically handled efficiently by libraries.
    - **Security**:
        - JWT Secret must be strong, stored securely (environment variable, not hardcoded), and rotated periodically.
        - Ensure proper token expiration handling.
        - Validate common JWT claims (e.g., `iat`, `exp`, `aud`, `iss`).
    - **Logging**: Log when a token is successfully validated (`info` level) and when validation fails (e.g., invalid signature, expired, malformed - `warn` or `error` level).

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1. Request Handling: Handled by NestJS/Passport middleware implicitly.
2. Business Logic (Service Methods + Dependent Capability Calls)
    - **Install Dependencies**:
        ```bash
        pnpm -F backend add @nestjs/passport passport passport-jwt @types/passport-jwt
        ```
    - **Configuration (`apps/backend/src/config/configuration.ts`)**:
        ```typescript
        // In configuration.ts
        export default registerAs('app', () => ({
          jwtSecret: process.env.JWT_SECRET || 'superSecretDevelopmentKey', // IMPORTANT: Use a strong, env-based secret in production
          jwtExpiresIn: process.env.JWT_EXPIRES_IN || '1h',
        }));
        ```
    - **Auth Module (`apps/backend/src/modules/auth/auth.module.ts`)**:
        - Import `PassportModule` and `JwtModule`.
        - Configure `JwtModule` with secret and expiration from config.
        - Provide `JwtStrategy`.
        ```typescript
        // In auth.module.ts
        import { Module } from '@nestjs/common';
        import { PassportModule } from '@nestjs/passport';
        import { JwtModule } from '@nestjs/jwt';
        import { ConfigModule, ConfigService } from '@nestjs/config';
        import { JwtStrategy } from './jwt.strategy';
        import { AuthService } from './auth.service'; // Assuming an AuthService for login/registration

        @Module({
          imports: [
            PassportModule.register({ defaultStrategy: 'jwt' }),
            JwtModule.registerAsync({
              imports: [ConfigModule],
              inject: [ConfigService],
              useFactory: async (configService: ConfigService) => ({
                secret: configService.get<string>('app.jwtSecret'),
                signOptions: { expiresIn: configService.get<string>('app.jwtExpiresIn') },
              }),
            }),
            ConfigModule, // Ensure ConfigModule is imported
          ],
          providers: [JwtStrategy, AuthService], // Provide the strategy and any related services
          exports: [JwtModule, PassportModule, AuthService],
        })
        export class AuthModule {}
        ```
    - **JWT Strategy (`apps/backend/src/modules/auth/jwt.strategy.ts`)**:
        ```typescript
        // In jwt.strategy.ts
        import { Injectable, UnauthorizedException, Logger } from '@nestjs/common';
        import { PassportStrategy } from '@nestjs/passport';
        import { Strategy, ExtractJwt } from 'passport-jwt';
        import { ConfigService } from '@nestjs/config';
        import { JwtPayload } from '@shared/types'; // Assuming shared types for consistency

        @Injectable()
        export class JwtStrategy extends PassportStrategy(Strategy, 'jwt') {
          private readonly logger = new Logger(JwtStrategy.name);

          constructor(private configService: ConfigService) {
            super({
              jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
              ignoreExpiration: false, // Ensure token expiration is checked
              secretOrKey: configService.get<string>('app.jwtSecret'),
            });
          }

          async validate(payload: JwtPayload): Promise<JwtPayload> {
            // In a more complex scenario, you might fetch the user from the database
            // to ensure they still exist and are active.
            // const user = await this.usersService.findById(payload.userId);
            // if (!user) {
            //   this.logger.warn(`JWT Validation failed: User ID ${payload.userId} not found.`);
            //   throw new UnauthorizedException('Invalid credentials');
            // }

            // For this task, we assume the payload itself contains enough info after validation
            // and the token's validity (signature, expiration) is handled by passport-jwt.
            if (!payload || !payload.userId) {
              this.logger.warn('JWT Validation failed: Missing or invalid payload.');
              throw new UnauthorizedException('Invalid token payload');
            }

            this.logger.debug(`JWT Validation successful for user: ${payload.userId}`);
            return { userId: payload.userId, email: payload.email }; // Return the validated payload
          }
        }
        ```
3. Data Access: N/A directly within this task's scope.
4. Error and Exception Handling: `UnauthorizedException` thrown by the `validate` method. This will be caught by NestJS's exception filters (SYS-INFRA-ERROR-01) and returned as a 401 HTTP response.
5. Logging and Metrics: Use NestJS `Logger` for debugging and warning messages related to JWT validation.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | HTTP Request Header | JWT token extracted from `Authorization: Bearer <token>`. |
| Read | Environment Variables | `JWT_SECRET` for signature verification, `JWT_EXPIRES_IN` for expiration. |
| Write | `Request` object | Decoded user payload (from JWT) is attached to `req.user`. |
| Audit | Log Event | Record `JWT_VALIDATION_SUCCESS` or `JWT_VALIDATION_FAILURE` with `userId` or error reason. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLIENT as "Client App"
participant GATEWAY as "API Gateway"
participant NESTJS_APP as "NestJS App"
participant AUTH_MODULE as "AuthModule"
participant JWT_STRATEGY as "JwtStrategy"
participant CONFIG_SERVICE as "ConfigService"

CLIENT->>GATEWAY: HTTP Request (Auth Bearer Token)
activate GATEWAY
GATEWAY->>NESTJS_APP: Forward Request
deactivate GATEWAY
activate NESTJS_APP
NESTJS_APP->>AUTH_MODULE: Process request via Passport
activate AUTH_MODULE
AUTH_MODULE->>JWT_STRATEGY: Invoke validate() method
activate JWT_STRATEGY
JWT_STRATEGY->>CONFIG_SERVICE: Get JWT Secret
activate CONFIG_SERVICE
CONFIG_SERVICE-->>JWT_STRATEGY: Return secret
deactivate CONFIG_SERVICE
JWT_STRATEGY->>JWT_STRATEGY: Validate token signature & expiration
alt Token valid
JWT_STRATEGY-->>AUTH_MODULE: Return user payload
else Token invalid or expired
JWT_STRATEGY--xAUTH_MODULE: Throw UnauthorizedException
end
deactivate JWT_STRATEGY
AUTH_MODULE-->>NESTJS_APP: Authentication Result
deactivate AUTH_MODULE
alt Authentication successful
NESTJS_APP->>NESTJS_APP: Attach user to request (req.user)
NESTJS_APP->>NESTJS_APP: Route to controller
else Authentication failed
NESTJS_APP--xCLIENT: HTTP 401 Unauthorized
end
deactivate NESTJS_APP
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Missing Token | MISSING_AUTH_TOKEN | 401 | "Authentication token is missing." |
| Invalid Token | INVALID_AUTH_TOKEN | 401 | "Invalid authentication token." |
| Expired Token | EXPIRED_AUTH_TOKEN | 401 | "Authentication token has expired." |
| Malformed Token | MALFORMED_AUTH_TOKEN | 401 | "Malformed authentication token." |

### 🔹 **Security and Observability Hooks**

* Transport Security: All API calls should be over HTTPS/TLS as per SYS-INFRA-SEC-01.
* Authentication: This task directly implements the JWT authentication process for validation. The `JwtStrategy` ensures that only properly signed and unexpired tokens are accepted.
* Log Event Naming and Field Standards:
    - `auth.jwt_validation_success`: `level: info`, `userId`, `email`, `duration_ms`
    - `auth.jwt_validation_failure`: `level: warn`, `reason`, `token_type` (e.g., expired, invalid_signature)
* Metric Naming: `auth_jwt_validation_total`, `auth_jwt_validation_success_total`, `auth_jwt_validation_failure_total`.

### 🔹 **Acceptance Criteria (GWT)**

* ✅ Given a valid JWT token signed with the correct secret and not expired.
* ✅ When an API request includes this token in the `Authorization: Bearer` header.
* ✅ Then `JwtStrategy` successfully validates the token and returns the payload.
* ✅ Given an invalid (e.g., wrong signature), expired, or missing JWT token.
* ✅ When an API request includes such a token (or lacks one) in the `Authorization: Bearer` header.
* ✅ Then `JwtStrategy` throws an `UnauthorizedException`.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on JWT token validation based on configuration. |
| Independence | ✅ | Relies only on PassportJS/JWT libraries and configuration; can be tested in isolation. |
| Testability | ✅ | The `validate` method can be unit tested with mock payloads and secrets. |
| Small Subset Testing | ✅ | Easily testable by creating mock JWTs. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/jwt.strategy.ts
apps/backend/src/modules/auth/auth.module.ts
apps/backend/src/config/configuration.ts
packages/shared/src/types/jwt-payload.interface.ts
```

### 🔹 **Additional Tags**

* **New Requirement**: Added
* **Requirement to be Clarified**: N/A

---

## **Task-ID**: TASK-SYS-SEC-AUTH-01-02

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-SEC-AUTH-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Create a global AuthGuard to protect authenticated routes

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-SEC-AUTH-01-01 (Implement NestJS Passport JWT strategy)

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A (this guard leverages the strategy's validation).
- Exceptions: Handles `UnauthorizedException` from the underlying Passport strategy, returning a 401.
- API/Protocol: Intercepts requests to routes marked with `@UseGuards(JwtAuthGuard)`.
- Database Changes: N/A
- UI/Components: N/A
- Interaction Logic: Before a request reaches the controller, the `AuthGuard` checks for valid authentication.
- Business Boundary Condition: Only authenticated users (with valid JWT) can access protected routes.
- Observability: Logs access attempts (authorized/unauthorized) to protected routes.
- Performance Considerations: Minimal overhead, mainly forwarding to the Passport strategy.
- Non-Functional: Security (core access control), maintainability (centralized authorization logic).

### 🔹 **Implementation Key Points**

* **Input → Output Data Structure (including type examples)**
    - Input: `ExecutionContext` object provided by NestJS.
    - Output: `boolean` indicating if the request is authorized (`true`) or not (`false`, throwing `UnauthorizedException`).
* **Decision point application**: N/A
* **Main Function/Class Design** (including responsibilities)
    - **`JwtAuthGuard` class**: Extends `AuthGuard('jwt')`. Responsible for:
        1. Invoking the Passport 'jwt' strategy (created in TASK-SYS-SEC-AUTH-01-01).
        2. Handling the outcome of the authentication attempt.
        3. Optionally, implementing `canActivate` or `handleRequest` for custom logic (e.g., role-based checks, but not for this specific task).
* Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    - `apps/backend/src/common/guards/jwt-auth.guard.ts`
    - Potentially `apps/backend/src/app.module.ts` for global registration, or various controller files for specific route protection.
* **Call Chain** (prefix → current task → downstream)
    - `Http Request` -> `JwtAuthGuard` (this task) -> `JwtStrategy` (TASK-SYS-SEC-AUTH-01-01) -> `Controller Method`
* **Performance/Security/Logging Considerations**
    - **Performance**: Guards are lightweight; the main performance impact comes from the underlying strategy.
    - **Security**: Essential for protecting sensitive API endpoints, ensuring all requests are authenticated before reaching business logic.
    - **Logging**: Log when `JwtAuthGuard` is activated and the outcome (e.g., `info` for authorized access, `warn` for unauthorized attempts).

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1. Request Handling (Controller or Route)
    - **Guard Definition (`apps/backend/src/common/guards/jwt-auth.guard.ts`)**:
        ```typescript
        // In jwt-auth.guard.ts
        import { Injectable, ExecutionContext, UnauthorizedException, Logger } from '@nestjs/common';
        import { AuthGuard } from '@nestjs/passport';
        import { Request } from 'express'; // For stricter typing if needed

        @Injectable()
        export class JwtAuthGuard extends AuthGuard('jwt') {
          private readonly logger = new Logger(JwtAuthGuard.name);

          // This canActivate method is optional. If you don't override it,
          // AuthGuard('jwt')'s default behavior will automatically call
          // the 'jwt' strategy and handle exceptions.
          async canActivate(context: ExecutionContext): Promise<boolean> {
            try {
              // Call the base AuthGuard logic, which invokes the JwtStrategy
              // This will throw if authentication fails (e.g., token invalid/expired)
              const result = (await super.canActivate(context)) as boolean;
              const request = context.switchToHttp().getRequest<Request>();
              this.logger.debug(`User ${request.user?.['userId']} authorized for route: ${request.url}`);
              return result;
            } catch (error) {
              this.logger.warn(`Unauthorized access attempt: ${error.message}`);
              // Re-throw UnauthorizedException to be caught by global exception filter
              throw new UnauthorizedException('Authentication failed');
            }
          }

          // Optional: handleRequest allows custom handling of authentication results
          // (e.g., if you don't want to throw an exception immediately).
          // handleRequest(err, user, info) {
          //   if (err || !user) {
          //     this.logger.warn(`Auth failed: ${err?.message || info?.message}`);
          //     throw err || new UnauthorizedException('Invalid token');
          //   }
          //   return user;
          // }
        }
        ```
2. Business Logic: N/A for this guard's core functionality.
3. Data Access: N/A
4. Error and Exception Handling: The `canActivate` method catches potential `UnauthorizedException` from the strategy and re-throws a standardized one. NestJS's global `ExceptionFilter` (SYS-INFRA-ERROR-01) should catch this and format the response.
5. Logging and Metrics: Use NestJS `Logger` to log successful authorizations and unauthorized attempts.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | HTTP Request | Headers for JWT, context for route. |
| Write | N/A | No direct data writes. |
| Audit | Log Event | Record `AUTH_GUARD_ACTIVATED`, `ACCESS_AUTHORIZED`, `ACCESS_UNAUTHORIZED`. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLIENT as "Client App"
participant GATEWAY as "API Gateway"
participant NESTJS_APP as "NestJS App"
participant JWT_AUTH_GUARD as "JwtAuthGuard"
participant JWT_STRATEGY as "JwtStrategy"
participant CONTROLLER as "Controller"
participant EXCEPTION_FILTER as "ExceptionFilter"

CLIENT->>GATEWAY: HTTP Request (Auth Bearer Token)
activate GATEWAY
GATEWAY->>NESTJS_APP: Forward Request to Protected Route
deactivate GATEWAY
activate NESTJS_APP
NESTJS_APP->>JWT_AUTH_GUARD: Invoke canActivate()
activate JWT_AUTH_GUARD
JWT_AUTH_GUARD->>JWT_STRATEGY: Call super.canActivate()
activate JWT_STRATEGY
JWT_STRATEGY->>JWT_STRATEGY: Validate Token (from prev. task)
alt Token Valid
JWT_STRATEGY-->>JWT_AUTH_GUARD: Authentication Success
deactivate JWT_STRATEGY
JWT_AUTH_GUARD-->>NESTJS_APP: Return true (Authorized)
deactivate JWT_AUTH_GUARD
NESTJS_APP->>CONTROLLER: Execute Controller Logic
activate CONTROLLER
CONTROLLER-->>NESTJS_APP: Return Response
deactivate CONTROLLER
NESTJS_APP-->>CLIENT: HTTP 200 OK
else Token Invalid/Expired
JWT_STRATEGY--xJWT_AUTH_GUARD: Throw UnauthorizedException
deactivate JWT_STRATEGY
JWT_AUTH_GUARD->>JWT_AUTH_GUARD: Log Unauthorized Attempt
JWT_AUTH_GUARD--xEXCEPTION_FILTER: Re-throw UnauthorizedException
deactivate JWT_AUTH_GUARD
activate EXCEPTION_FILTER
EXCEPTION_FILTER-->>NESTJS_APP: Format Error Response
deactivate EXCEPTION_FILTER
NESTJS_APP--xCLIENT: HTTP 401 Unauthorized
end
deactivate NESTJS_APP
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Authentication Fail | AUTH_FAILED | 401 | "Authentication required" or "Invalid credentials" |

### 🔹 **Security and Observability Hooks**

* Transport Security: As with all communication, HTTPS/TLS is enforced (SYS-INFRA-SEC-01).
* Authentication: The `JwtAuthGuard` is the primary mechanism to enforce authentication on routes. It acts as the gatekeeper.
* Log Event Naming and Field Standards:
    - `access.route_authorized`: `level: info`, `userId`, `route_path`, `method`
    - `access.route_unauthorized`: `level: warn`, `route_path`, `method`, `reason` (e.g., token_missing, token_invalid)
* Metric Naming: `http_requests_total`, `http_requests_authorized_total`, `http_requests_unauthorized_total`.

### 🔹 **Acceptance Criteria (GWT)**

* ✅ Given a controller method is decorated with `@UseGuards(JwtAuthGuard)`.
* ✅ When a client makes a request to this method with a valid JWT.
* ✅ Then the `JwtAuthGuard` allows the request to proceed to the controller.
* ✅ Given a controller method is decorated with `@UseGuards(JwtAuthGuard)`.
* ✅ When a client makes a request to this method without any JWT or with an invalid/expired JWT.
* ✅ Then the `JwtAuthGuard` blocks the request and NestJS returns an HTTP 401 Unauthorized response.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Responsible only for enforcing JWT authentication on routes. |
| Independence | ✅ | Relies on the Passport strategy; can be applied independently to different routes or globally. |
| Testability | ✅ | Can be unit tested by mocking `ExecutionContext` and the underlying `AuthGuard`. |
| Small Subset Testing | ✅ | Easily testable by simply decorating a test endpoint and sending requests. |

### 🔹 **Code Location**

```
apps/backend/src/common/guards/jwt-auth.guard.ts
apps/backend/src/app.module.ts (for global registration)
apps/backend/src/modules/auth/auth.controller.ts (for per-route application)
```

### 🔹 **Additional Tags**

* **New Requirement**: Added
* **Requirement to be Clarified**: N/A

---

【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-PLAT-DB-01-03 | 1 | ✅ exactly one |
| TASK-SYS-SEC-AUTH-01-01 | 1 | ✅ exactly one |
| TASK-SYS-SEC-AUTH-01-02 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-SEC-AUTH-01-03::SYS-SEC-AUTH-01::[N/A]::TASK-SYS-SEC-AUTH-01-04::SYS-SEC-AUTH-01::[N/A]::TASK-SYS-SEC-HASH-01-01::SYS-SEC-HASH-01::[N/A] -->

## **TASK-SYS-SEC-AUTH-01-03**: Create an AuthService method for generating JWTs upon successful login

**Related Epic**: [System-wide]

**Related Story**: EPIC-000-S2 User Login

**Source SYS-ID**: SYS-SEC-AUTH-01

**Related UX-ID:** UX-002: Returns JWT on success.

**Related UI-ID:** N/A

**Task Name**: Create an AuthService method for generating JWTs upon successful login

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-BE-01

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: User ID and email from validated user object.
- Exceptions: Internal server error if JWT signing fails (e.g., bad secret).
- API/Protocol: Internal service method, consumed by `/auth/login` endpoint.
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: Generates a signed JWT with user-identifying payload upon successful authentication.
- Business Boundary Condition: JWT should encapsulate minimal necessary user information for authorization (e.g., `userId`, `email`).
- Observability: Log JWT generation event, success/failure.
- Performance Considerations: JWT generation should be negligible (<1ms) compared to hashing.
- Non-Functional: Configurable JWT secret and expiry.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `user: { id: number; email: string; role?: string; }` (e.g., `{ id: 1, email: "test@example.com", role: "editor" }`)
    *   Output: `accessToken: string` (e.g., `"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."`)
*   **Decision point application**: N/A
*   **Main Function/Class Design**
    *   Class: `AuthService` (NestJS injectable service).
    *   Method: `generateJwt(user: { id: number; email: string; role?: string; }): string`
    *   Responsibilities: Encapsulate the logic for creating and signing a JSON Web Token using NestJS's `JwtService`. The JWT payload will contain essential user information for subsequent authorization checks.
*   Code Location: `apps/backend/src/modules/auth/auth.service.ts`
*   **Call Chain**
    *   `auth.controller.ts` (`/auth/login` endpoint) → `auth.service.ts:validateUser` (or similar authentication method) → `auth.service.ts:generateJwt` → returns JWT to controller.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: JWT generation itself is computationally lightweight. The primary performance impact comes from the authentication step (e.g., password hashing).
    *   **Security**:
        *   The JWT secret key must be stored securely (environment variables, Vault) and not hardcoded. NestJS `ConfigService` will be used.
        *   Payload should be minimal to avoid exposing unnecessary sensitive data.
        *   JWT expiration time should be configured and enforced to limit token lifetime.
    *   **Logging**: Log successful JWT generation (`logger.log('JWT generated for user {userId}')`).

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling**: The `AuthService.login` method (or similar) will be invoked by `AuthController` after successful user credential validation.
2.  **Core Business Logic (`AuthService`)**:
    *   The `generateJwt` method will receive a user object (containing `id`, `email`, and potentially `role`).
    *   It will construct a payload object, typically `{ sub: user.id, email: user.email, role: user.role }`. `sub` is standard for subject (user ID).
    *   It will then use the injected `JwtService` from `@nestjs/jwt` to sign this payload, generating the `accessToken`.
    *   The `JwtService` will be configured in the `AuthModule` with the secret key and sign options (e.g., `expiresIn`).
3.  **Data Access**: N/A (this task focuses purely on token generation; user data comes from upstream authentication).
4.  **Error and Exception Handling**: If `JwtService.sign` encounters an issue (e.g., misconfiguration), a `InternalServerErrorException` should be thrown, propagating an `E_SERVER_ERROR` code.
5.  **Logging and Metrics**:
    *   Log `AuthService.generateJwt` entry and exit.
    *   `logger.debug('Generating JWT for user ID: %s', user.id);`
    *   Consider Prometheus metric: `auth_jwt_generated_total`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | User Object | User ID, email, roles for JWT payload |
| Write | N/A | JWT token is a return value, not persisted by this task |
| Cache | N/A | N/A |
| Audit | Log Event | Log `AUTH_JWT_GENERATED` with `userId`, `email`, `issuedAt` |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
    participant AUTH_CTRL as "auth.controller.ts"
    participant AUTH_SVC as "auth.service.ts"
    participant JWT_SVC as "JwtService (@nestjs/jwt)"
    participant CONFIG_SVC as "ConfigService"

    AUTH_CTRL->>AUTH_SVC: login(credentials)
    activate AUTH_SVC
    AUTH_SVC->>AUTH_SVC: validateUser(email, password)
    AUTH_SVC->>AUTH_SVC: userValidated = true
    AUTH_SVC->>AUTH_SVC: generateJwt(user)
    activate AUTH_SVC
    AUTH_SVC->>JWT_SVC: sign(payload, options)
    activate JWT_SVC
    JWT_SVC->>CONFIG_SVC: get('JWT_SECRET')
    activate CONFIG_SVC
    CONFIG_SVC-->>JWT_SVC: JWT_SECRET
    deactivate CONFIG_SVC
    JWT_SVC-->>AUTH_SVC: accessToken
    deactivate JWT_SVC
    AUTH_SVC-->>AUTH_SVC: accessToken
    deactivate AUTH_SVC
    AUTH_SVC-->>AUTH_CTRL: accessToken
    deactivate AUTH_SVC
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| JWT Signing Failure | E_SERVER_ERROR | 500 | System error occurred during authentication. |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): Ensured by API Gateway/Infrastructure.
*   Authentication (JWT Verification Process): The generated token will be verified by `AuthGuard` on subsequent requests.
*   Log Event Naming and Field Standards: `auth.jwt.generated`, `userId`, `email`, `event: 'AUTH_JWT_GENERATED'`, `duration: 0.5ms`.
*   Metric Naming: `auth_jwt_generated_total` (counter), `auth_jwt_generation_duration_seconds` (histogram).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a valid `User` object
*   ✅ When `AuthService.generateJwt` is called with the user
*   ✅ Then a valid JWT string is returned, containing the user's `id`, `email`, and configured expiration.

*   ✅ Given a configured `JwtModule` with a secret and expiry
*   ✅ When `AuthService.generateJwt` is called
*   ✅ Then the generated JWT is signed correctly and has the expected expiration claim.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | This method is solely responsible for generating a JWT. |
| Independence | ✅ | Relies on `JwtService` but encapsulates the application-specific JWT creation. |
| Testability | ✅ | Easily testable by mocking `JwtService`. |
| Small Subset Testing | ✅ | Can be tested in isolation with unit tests. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/auth.service.ts
apps/backend/src/modules/auth/auth.module.ts (for JwtModule configuration)
apps/backend/src/config/configuration.ts (for JWT secret environment variable)
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **TASK-SYS-SEC-AUTH-01-04**: Create a custom decorator @CurrentUser to extract user from request

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-SEC-AUTH-01

**Related UX-ID:** N/A

**Related UI-ID:** N/A

**Task Name**: Create a custom decorator @CurrentUser to extract user from request

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-SEC-AUTH-01-01 (Assumption: AuthGuard that attaches user to request already exists)

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: N/A (decorator assumes user is already attached by AuthGuard).
- Exceptions: If no user is found on the request object (implies AuthGuard failed or wasn't used), it will return `undefined` or throw an error based on implementation.
- API/Protocol: Custom NestJS parameter decorator.
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: Simplifies access to authenticated user data in controller methods.
- Business Boundary Condition: Decorator is only meaningful after `AuthGuard` has successfully run.
- Observability: N/A (decorator itself doesn't log; upstream AuthGuard does).
- Performance Considerations: Minimal overhead, just object property access.
- Non-Functional: Enhances code readability and maintainability.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `ExecutionContext` (NestJS context containing the `Request` object). Optional `data` parameter for decorator to specify a property.
    *   Output: `User` object (e.g., `{ id: 1, email: "test@example.com", role: "editor" }`) or a specific property (e.g., `1` for `id`).
*   **Decision point application**: N/A
*   **Main Function/Class Design**
    *   Function: `CurrentUser()` (a custom parameter decorator factory).
    *   Responsibilities: Intercepts the request context to retrieve the `user` object (which is typically added to `req.user` by an `AuthGuard` after successful JWT validation) and injects it into the decorated controller method parameter.
*   Code Location: `apps/backend/src/common/decorators/current-user.decorator.ts`
*   **Call Chain**
    *   `Incoming Request` → `AuthGuard` (validates JWT, attaches `user` to `request`) → `Controller Method` (`@CurrentUser() user: User`)
*   **Performance/Security/Logging Considerations**
    *   **Performance**: The decorator is highly performant as it primarily performs direct object property access on the `Request` object.
    *   **Security**: This decorator *relies* on the security provided by the `AuthGuard` which must run *before* the controller method. It's crucial that the `AuthGuard` properly validates the JWT and populates `request.user`. Without a preceding guard, `request.user` might be `undefined`, leading to `undefined` being injected or an error.
    *   **Logging**: The decorator itself does not perform logging. Logging related to user authentication and authorization should be handled by the `AuthGuard` and `AuthService`.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Decorator Definition**:
    *   Define a function `CurrentUser` that uses NestJS's `createParamDecorator`.
    *   The factory function provided to `createParamDecorator` receives `data` (optional argument passed to the decorator, e.g., `@CurrentUser('id')`) and `ctx` (the `ExecutionContext`).
    *   Inside the factory, extract the `request` object from the `ExecutionContext` (e.g., `ctx.switchToHttp().getRequest()`).
    *   Access `request.user`.
    *   If `data` is provided, return `request.user[data]`; otherwise, return `request.user` entirely.
2.  **Usage in Controllers**:
    *   Controller methods requiring the authenticated user will import and use `@CurrentUser()`.
    *   Example: `async getProfile(@CurrentUser() user: UserEntity)` or `async getUserId(@CurrentUser('id') userId: number)`
3.  **Error and Exception Handling**:
    *   The decorator itself should not throw an error if `request.user` is `undefined`. Instead, it should return `undefined`. It is the responsibility of the calling controller method (or an upstream guard/pipe) to handle cases where `user` might be missing (e.g., if the endpoint doesn't require authentication or `AuthGuard` was bypassed). For authenticated endpoints, the `AuthGuard` should prevent unauthenticated requests from reaching the controller.
4.  **Logging and Metrics**: N/A.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | Request Object | Reads the `user` property attached by the `AuthGuard`. |
| Write | N/A | Does not modify state; purely retrieves data. |
| Cache | N/A | N/A |
| Audit | N/A | N/A |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
    participant CLIENT as "Client"
    participant GATEWAY as "API Gateway"
    participant AUTH_GUARD as "AuthGuard"
    participant CONTROLLER as "projects.controller.ts"
    participant CURRENT_USER_DECORATOR as "@CurrentUser Decorator"
    participant HTTP_REQUEST as "HTTP Request Object"

    CLIENT->>GATEWAY: GET /projects (with JWT)
    activate GATEWAY
    GATEWAY->>AUTH_GUARD: Call guard
    activate AUTH_GUARD
    AUTH_GUARD->>HTTP_REQUEST: Validate JWT & attach user
    AUTH_GUARD-->>GATEWAY: Authorized
    deactivate AUTH_GUARD
    GATEWAY->>CONTROLLER: Call getProjects()
    activate CONTROLLER
    CONTROLLER->>CURRENT_USER_DECORATOR: Parameter injection
    activate CURRENT_USER_DECORATOR
    CURRENT_USER_DECORATOR->>HTTP_REQUEST: Extract request.user
    HTTP_REQUEST-->>CURRENT_USER_DECORATOR: User object
    CURRENT_USER_DECORATOR-->>CONTROLLER: Injected user
    deactivate CURRENT_USER_DECORATOR
    CONTROLLER->>CONTROLLER: Use user object (e.g., user.id)
    CONTROLLER-->>GATEWAY: Projects data
    deactivate CONTROLLER
    GATEWAY-->>CLIENT: Projects data
    deactivate GATEWAY
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| No user attached (AuthGuard failed) | E_UNAUTHORIZED | 401 | Not authenticated to access this resource. |
| User property missing | E_SERVER_ERROR | 500 | Internal error: User data corrupted. |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): Required for JWT transmission.
*   Authentication (JWT Verification Process): Precedes the decorator. `AuthGuard` performs the actual verification.
*   Log Event Naming and Field Standards: N/A directly for decorator.
*   Metric Naming: N/A directly for decorator.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a request authenticated by `AuthGuard` (attaching `user` object to `request`)
*   ✅ When a controller method uses `@CurrentUser()`
*   ✅ Then the `User` object attached by the guard is correctly injected into the method parameter.

*   ✅ Given a request authenticated by `AuthGuard` (attaching `user` object with specific properties)
*   ✅ When a controller method uses `@CurrentUser('property_name')`
*   ✅ Then the specific property from the `User` object is correctly injected.

*   ✅ Given an unauthenticated request (without `AuthGuard` or `AuthGuard` failed) to an endpoint *not* protected by `AuthGuard`
*   ✅ When a controller method uses `@CurrentUser()`
*   ✅ Then `undefined` is injected, allowing for optional user context.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | The decorator's sole responsibility is to extract the user from the request. |
| Independence | ✅ | It's a standalone utility that can be used across any module. |
| Testability | ✅ | Easily testable by mocking `ExecutionContext` and `Request` objects. |
| Small Subset Testing | ✅ | Unit tests can verify its behavior in isolation. |

### 🔹 **Code Location**

```
apps/backend/src/common/decorators/current-user.decorator.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **TASK-SYS-SEC-HASH-01-01**: Create a PasswordService to encapsulate bcrypt hashing logic

**Related Epic**: [System-wide]

**Related Story**: EPIC-000-S1 User Registration

**Source SYS-ID**: SYS-SEC-HASH-01

**Related UX-ID:** UX-001: Validates unique email, password strength.

**Related UI-ID:** N/A

**Task Name**: Create a PasswordService to encapsulate bcrypt hashing logic

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: SYS-PLAT-BE-01

**DECISION-REF**: DECISION-002 (Password complexity rules are outside this service's scope, this service only handles hashing after validation)

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: Handles string inputs (plaintext password, hash). Assumes password strength validation is done upstream (e.g., in DTO or pipe).
- Exceptions: Handles potential errors during bcrypt operations (e.g., invalid salt rounds).
- API/Protocol: Internal service methods, consumed by `UserService` (for registration) and `AuthService` (for login).
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: Provides secure password hashing and comparison functionalities.
- Business Boundary Condition: This service performs cryptographic operations; it does not handle password complexity rules.
- Observability: Log hashing/comparison failures.
- Performance Considerations: Bcrypt is intentionally slow. Salt rounds should be configurable.
- Non-Functional: Configurable salt rounds for bcrypt.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   `hashPassword` Input: `password: string` (e.g., `"MyPassword123"`)
    *   `hashPassword` Output: `hashedPassword: string` (e.g., `"$2b$10$abcdefghijklmnopqrstuvwxyz1234567890..."`)
    *   `comparePassword` Input: `password: string`, `hash: string`
    *   `comparePassword` Output: `isMatch: boolean` (e.g., `true`)
*   **Decision point application**: DECISION-002: This `PasswordService` will *not* implement password complexity validation (e.g., checking for uppercase, lowercase, numbers). Its responsibility is strictly hashing and comparison. Password complexity will be handled by DTO validation (e.g., `class-validator`) in the `Auth` module for registration.
*   **Main Function/Class Design**
    *   Class: `PasswordService` (NestJS injectable service).
    *   Methods:
        *   `hashPassword(password: string): Promise<string>`: Takes a plaintext password and returns its bcrypt hash.
        *   `comparePassword(password: string, hash: string): Promise<boolean>`: Takes a plaintext password and a hash, returns `true` if they match, `false` otherwise.
    *   Responsibilities: Encapsulate all password hashing and comparison logic using the `bcrypt` library, abstracting away the direct `bcrypt` calls from other services.
*   Code Location: `apps/backend/src/modules/auth/password.service.ts` (or potentially `src/common/security/password.service.ts` if a shared security module is created, but placing in `auth` is fine for now).
*   **Call Chain**
    *   `AuthService` (or `UserService`) for user registration: `register(dto)` → `passwordService.hashPassword(dto.password)` → `userRepository.create(...)`.
    *   `AuthService` for user login: `validateUser(email, password)` → `passwordService.comparePassword(password, user.password_hash)`.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: `bcrypt` is computationally intensive by design to deter brute-force attacks. The salt rounds configuration directly impacts performance. Defaulting to 10-12 rounds is a good balance.
    *   **Security**:
        *   Use `bcrypt` (or `argon2`) which incorporates salting automatically.
        *   Salt rounds should be configured via environment variables and accessed through `ConfigService`.
        *   Never log plaintext passwords.
    *   **Logging**: Log any errors from `bcrypt` operations (e.g., hashing or comparison failures) as `error` level.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Service Definition (`PasswordService`)**:
    *   Declare `PasswordService` as an `@Injectable()` in NestJS.
    *   Inject `ConfigService` to retrieve the `BCRYPT_SALT_ROUNDS` configuration.
2.  **`hashPassword` Method**:
    *   Takes a `password` string as input.
    *   Uses `bcrypt.hash(password, saltRounds)` to generate a hash. `saltRounds` will be retrieved from `ConfigService`.
    *   Returns the resulting hash string.
3.  **`comparePassword` Method**:
    *   Takes a `password` string (plaintext) and a `hash` string as input.
    *   Uses `bcrypt.compare(password, hash)` to compare them securely.
    *   Returns a boolean indicating if they match.
4.  **Error and Exception Handling**:
    *   Wrap `bcrypt` calls in `try-catch` blocks. If `bcrypt.hash` or `bcrypt.compare` throws an error (e.g., due to internal issues), log the error and throw a custom `InternalServerErrorException` (e.g., `E_PASSWORD_HASH_FAILED`).
5.  **Logging and Metrics**:
    *   Log `PasswordService` method entries/exits (debug level).
    *   Log any `bcrypt` operation failures (error level).
    *   `logger.error('Bcrypt hashing failed: %s', error.message);`

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | N/A | Passwords are input directly as method arguments. |
| Write | N/A | Returns computed hash/boolean; no direct persistence in this service. |
| Cache | N/A | N/A |
| Audit | Log Event | Log `SECURITY_PASSWORD_HASH_FAILED` or `SECURITY_PASSWORD_COMPARE_FAILED` on errors. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
    participant REG_CTRL as "auth.controller.ts"
    participant USER_SVC as "users.service.ts"
    participant AUTH_SVC as "auth.service.ts"
    participant PWD_SVC as "password.service.ts"
    participant CONFIG_SVC as "ConfigService"
    participant BCRYPT as "bcrypt library"
    participant DB_USERS as "users Table"

    REG_CTRL->>USER_SVC: register(registrationDto)
    activate USER_SVC
    USER_SVC->>USER_SVC: Validate input (DECISION-002 handled upstream)
    USER_SVC->>PWD_SVC: hashPassword(dto.password)
    activate PWD_SVC
    PWD_SVC->>CONFIG_SVC: get('BCRYPT_SALT_ROUNDS')
    activate CONFIG_SVC
    CONFIG_SVC-->>PWD_SVC: 10 (salt rounds)
    deactivate CONFIG_SVC
    PWD_SVC->>BCRYPT: hash(password, saltRounds)
    activate BCRYPT
    BCRYPT-->>PWD_SVC: hashedPassword
    deactivate BCRYPT
    PWD_SVC-->>USER_SVC: hashedPassword
    deactivate PWD_SVC
    USER_SVC->>DB_USERS: Create user (email, hashedPassword)
    activate DB_USERS
    DB_USERS-->>USER_SVC: New user record
    deactivate DB_USERS
    USER_SVC-->>REG_CTRL: User created
    deactivate USER_SVC

    AUTH_SVC->>PWD_SVC: comparePassword(password, storedHash)
    activate PWD_SVC
    PWD_SVC->>BCRYPT: compare(password, storedHash)
    activate BCRYPT
    BCRYPT-->>PWD_SVC: isMatch (boolean)
    deactivate BCRYPT
    PWD_SVC-->>AUTH_SVC: isMatch
    deactivate PWD_SVC
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Hashing failed | E_PASSWORD_HASH_FAILED | 500 | System error occurred during password processing. |
| Comparison failed (internal) | E_PASSWORD_COMPARE_FAILED | 500 | System error occurred during password verification. |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): Encrypts password in transit to the backend.
*   Authentication (JWT Verification Process): This service is a dependency for the initial authentication step.
*   Log Event Naming and Field Standards: `security.password.hash.failed`, `security.password.compare.failed`, `error.message`.
*   Metric Naming: `security_password_hash_duration_seconds` (histogram), `security_password_compare_duration_seconds` (histogram), `security_password_hash_failures_total` (counter).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a plaintext password
*   ✅ When `PasswordService.hashPassword` is called
*   ✅ Then a valid bcrypt hash is returned, and repeated calls with the same password yield different hashes due to salting.

*   ✅ Given a plaintext password and its corresponding bcrypt hash
*   ✅ When `PasswordService.comparePassword` is called
*   ✅ Then `true` is returned.

*   ✅ Given a plaintext password and a non-matching bcrypt hash
*   ✅ When `PasswordService.comparePassword` is called
*   ✅ Then `false` is returned.

*   ✅ Given an invalid input to bcrypt (e.g., non-string)
*   ✅ When `PasswordService` methods are called
*   ✅ Then an appropriate `InternalServerErrorException` is thrown.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Solely responsible for password hashing and comparison using bcrypt. |
| Independence | ✅ | Fully encapsulated, depends only on `bcrypt` and `ConfigService`. |
| Testability | ✅ | Easily testable by mocking `ConfigService` and `bcrypt` calls. |
| Small Subset Testing | ✅ | Unit tests can verify both hashing and comparison methods in isolation. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/password.service.ts
apps/backend/src/modules/auth/auth.module.ts (to provide the service)
apps/backend/src/config/configuration.ts (for BCRYPT_SALT_ROUNDS environment variable)
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-SEC-AUTH-01-03 | 1 | ✅ exactly one |
| TASK-SYS-SEC-AUTH-01-04 | 1 | ✅ exactly one |
| TASK-SYS-SEC-HASH-01-01 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-SEC-HASH-01-02::SYS-SEC-HASH-01::[N/A]::TASK-SYS-SEC-HASH-01-03::SYS-SEC-HASH-01::[N/A]::TASK-SYS-CORE-USER-01-01::SYS-CORE-USER-01::UX-001 -->

## **TASK-SYS-SEC-HASH-01-02**: Implement hash and compare methods in PasswordService

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-SEC-HASH-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Implement hash and compare methods in PasswordService

**Task Type**: Backend

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-SEC-HASH-01-01

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: Ensure password string is not empty or undefined.
- Exceptions: Handle potential errors from bcrypt (e.g., hashing failure).
- API/Protocol: Internal service methods, not exposed via HTTP.
- Database Changes: Not applicable, this service focuses on password transformation.
- UI/Components: Not applicable.
- Interaction Logic: Service provides `hash` and `compare` methods to `AuthService`.
- Business Boundary Condition: Hashing must be robust against brute-force attacks.
- Observability: Log any errors during hashing or comparison.
- Performance Considerations: Hashing is computationally intensive, ensure appropriate salt rounds for security vs. performance. Comparison must prevent timing attacks.
- Non-Functional: Security (strong hashing algorithm), maintainability.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   `hash(password: string)`:
        *   Input: `password: "MySecurePassword123"`
        *   Output: `passwordHash: "$2b$10$abcdefghijklmnopqrstuvwxyz..."`
    *   `compare(password: string, passwordHash: string)`:
        *   Input: `password: "MySecurePassword123"`, `passwordHash: "$2b$10$abcdefghijklmnopqrstuvwxyz..."`
        *   Output: `isMatch: boolean`
*   **Decision point application**: No specific DECISION-REF applies directly to the internal mechanics of hashing, but the choice of `bcrypt` as per `SYS-SEC-HASH-01` is followed. The salt rounds will be chosen to balance security and performance, typically `10` rounds.
*   **Main Function/Class Design**
    *   `PasswordService` (NestJS injectable service):
        *   `hash(password: string): Promise<string>`: Takes a plain text password and returns its hash.
        *   `compare(password: string, hash: string): Promise<boolean>`: Compares a plain text password with a hash.
*   **Code Location**
    *   `apps/backend/src/modules/auth/password.service.ts`
*   **Call Chain**
    *   `AuthService` -> `PasswordService.hash()`
    *   `AuthService` -> `PasswordService.compare()`
*   **Performance/Security/Logging Considerations**
    *   **Performance**: `bcrypt` is intentionally slow. The salt rounds (e.g., 10) are configured once in the service constructor or module. Avoid calling `hash` in tight loops.
    *   **Security**: Use `bcrypt` for strong, salted hashing. The `compare` function is constant-time to mitigate timing attacks.
    *   **Logging**: Log `error` level if bcrypt operations fail unexpectedly.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Service Definition**:
    *   Define `PasswordService` as an `@Injectable()` class within the `AuthModule`.
2.  **`hash` Method**:
    *   Receive `password: string`.
    *   Validate `password` is a non-empty string. If not, throw a `BadRequestException` or similar.
    *   Use `bcrypt.hash(password, saltRounds)` to generate the hash.
    *   `saltRounds` constant (e.g., `10`) should be defined, potentially via configuration service.
    *   Handle any potential exceptions from `bcrypt.hash` (e.g., promise rejection) by logging and re-throwing a generic `InternalServerErrorException`.
    *   Return the generated hash string.
3.  **`compare` Method**:
    *   Receive `password: string` and `hash: string`.
    *   Validate both inputs are non-empty strings. If not, throw a `BadRequestException`.
    *   Use `bcrypt.compare(password, hash)` to perform the comparison.
    *   Handle any potential exceptions from `bcrypt.compare` by logging and re-throwing a generic `InternalServerErrorException`.
    *   Return the boolean result of the comparison.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | N/A | No direct database reads. |
| Write | N/A | No direct database writes. |
| Cache | N/A | Not applicable. |
| Audit | Log Event | Log `password_hash_failed` or `password_compare_failed` with error details if an exception occurs during bcrypt operation. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
Participant ASVC as "AuthService"
Participant PSVC as "PasswordService"
ASVC->>PSVC: call hash(password)
activate PSVC
PSVC-->>ASVC: return passwordHash
deactivate PSVC
ASVC->>PSVC: call compare(password, hash)
activate PSVC
PSVC-->>ASVC: return isMatch
deactivate PSVC
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Invalid Password Input | INVALID_PASSWORD_INPUT | 400 | Invalid password provided. |
| Hashing Failure | PASSWORD_HASH_FAILED | 500 | Failed to process password securely. |
| Comparison Failure | PASSWORD_COMPARE_FAILED | 500 | Failed to compare password securely. |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: N/A for internal service.
*   **Authentication**: N/A for internal service.
*   **Log Event Naming and Field Standards**:
    *   Error logs for `PasswordService` should include method name (`hash` or `compare`), error message, and stack trace.
    *   Example: `{"level": "error", "event": "password_hash_failed", "method": "hash", "message": "Bcrypt error", "stack": "..."}`
*   **Metric Naming**: Not critical for direct metrics, but overall `AuthService` performance will reflect `PasswordService` calls.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a plain text password, when `hash` is called, then a unique bcrypt hash string should be returned.
*   ✅ Given a plain text password and its corresponding hash, when `compare` is called, then it should return `true`.
*   ✅ Given a plain text password and a non-matching hash, when `compare` is called, then it should return `false`.
*   ✅ Given an empty string as password for `hash`, when `hash` is called, then it should throw a `BadRequestException`.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on password hashing and comparison. |
| Independence | ✅ | Does not depend on any other application-specific services. |
| Testability | ✅ | Easily testable with unit tests by mocking bcrypt if needed (though not strictly necessary for direct bcrypt calls). |
| Small Subset Testing | ✅ | `hash` and `compare` methods can be tested in isolation. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/password.service.ts
```

## **TASK-SYS-SEC-HASH-01-03**: Write unit tests for PasswordService

**Related Epic**: [System-wide]

**Related Story**: [System-wide]

**Source SYS-ID**: SYS-SEC-HASH-01

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Write unit tests for PasswordService

**Task Type**: Backend-Test

**Priority/Phase**: T0-INFRA

**Dependency**: TASK-SYS-SEC-HASH-01-02

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Unit Tests: Cover `hash` and `compare` methods of `PasswordService`.
- Edge Cases: Empty passwords, incorrect hashes, `bcrypt` internal errors (mocked).
- Test Runner: Jest, standard for NestJS projects.
- Assertions: Verify expected return values and thrown exceptions.
- Code Coverage: Aim for high coverage for `password.service.ts`.
- Non-Functional: Test reliability, ensure service functions correctly under various conditions.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Test cases will provide string inputs for passwords and hashes.
    *   Assertions will check for `string` output for `hash`, `boolean` for `compare`, and `Error` instances for exceptions.
*   **Decision point application**: No specific DECISION-REF, but adherence to standard Jest testing practices.
*   **Main Function/Class Design**
    *   Jest test file: `password.service.spec.ts`.
    *   `describe('PasswordService', ...)` block to group tests.
    *   `it('should hash a password correctly', ...)`: Test `hash` method.
    *   `it('should compare a matching password and hash', ...)`: Test `compare` for true.
    *   `it('should return false for a non-matching password', ...)`: Test `compare` for false.
    *   `it('should throw BadRequestException for empty password on hash', ...)`: Test input validation.
    *   `it('should handle bcrypt hash error', ...)`: Mock `bcrypt` to throw error and assert `InternalServerErrorException`.
*   **Code Location**
    *   `apps/backend/src/modules/auth/password.service.spec.ts`
*   **Call Chain**
    *   Jest Test Runner -> `PasswordService` methods.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Unit tests should run quickly. Avoid excessive iterations for hashing/comparing within tests; focus on correctness.
    *   **Security**: Ensure `bcrypt`'s salt rounds are not mocked to be too low during actual service instantiation (though for unit tests, mocking `bcrypt` directly is sometimes needed to test error paths).
    *   **Logging**: Tests should assert that appropriate error logs *would* be generated if service's error handling path is triggered.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process (Testing)**

1.  **Test File Creation**:
    *   Create `password.service.spec.ts` alongside `password.service.ts`.
2.  **Test Bed Setup**:
    *   Use `Test.createTestingModule` from `@nestjs/testing` to create an isolated testing module for `PasswordService`.
    *   `beforeEach` block to initialize `PasswordService` instance.
3.  **Test `hash` Method**:
    *   Test with a valid password string: call `service.hash()`, assert the output is a string, starts with `'$2b$'`, and has a reasonable length for a bcrypt hash.
    *   Test with an empty password string: call `service.hash()`, expect it to throw a `BadRequestException` (as per service implementation).
    *   (Optional advanced) Mock `bcrypt.hash` to throw an error: assert that `service.hash()` re-throws an `InternalServerErrorException`.
4.  **Test `compare` Method**:
    *   Generate a hash using `service.hash()` (or use a known valid hash/password pair).
    *   Test with matching password and hash: call `service.compare()`, assert it returns `true`.
    *   Test with non-matching password and hash: call `service.compare()`, assert it returns `false`.
    *   Test with empty password/hash strings: call `service.compare()`, expect it to throw `BadRequestException`.
    *   (Optional advanced) Mock `bcrypt.compare` to throw an error: assert that `service.compare()` re-throws an `InternalServerErrorException`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | N/A | No external data reads. |
| Write | N/A | No external data writes. |
| Cache | N/A | Not applicable. |
| Audit | Log Event | Test framework logs (e.g., Jest output) indicate test results. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
Participant TEST_RUNNER as "Jest Test Runner"
Participant PSVC as "PasswordService"
TEST_RUNNER->>PSVC: instantiate()
activate PSVC
TEST_RUNNER->>PSVC: call hash(password)
PSVC-->>TEST_RUNNER: return hashString
TEST_RUNNER->>PSVC: call compare(password, hashString)
PSVC-->>TEST_RUNNER: return true/false
deactivate PSVC
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Invalid Input Test | INVALID_PASSWORD_INPUT | 400 | (Expected exception in test) |
| Hashing Failure Test | PASSWORD_HASH_FAILED | 500 | (Expected exception in test) |
| Comparison Failure Test | PASSWORD_COMPARE_FAILED | 500 | (Expected exception in test) |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: N/A for unit tests.
*   **Authentication**: N/A for unit tests.
*   **Log Event Naming and Field Standards**: Tests confirm that the service logs appropriate error messages when exceptions occur.
*   **Metric Naming**: Not applicable for unit tests.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given `PasswordService` is initialized, when `hash` is called with a valid password, then it returns a non-empty string different from the input.
*   ✅ Given `PasswordService` is initialized, when `compare` is called with a valid password and its hash, then it returns `true`.
*   ✅ Given `PasswordService` is initialized, when `compare` is called with a valid password and a non-matching hash, then it returns `false`.
*   ✅ Given `PasswordService` is initialized, when `hash` is called with an empty password, then it throws `BadRequestException`.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Tests only `PasswordService` functionality. |
| Independence | ✅ | Tests do not rely on other application components or external systems. |
| Testability | ✅ | The service is designed to be easily testable. |
| Small Subset Testing | ✅ | Each test case focuses on a specific method or scenario in isolation. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/password.service.spec.ts
```

## **TASK-SYS-CORE-USER-01-01**: Backend: Create auth.controller with POST /auth/register endpoint

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S1

**Source SYS-ID**: SYS-CORE-USER-01

**Related UX-ID:** UX-001

**Related UI-ID:** [N/A]

**Task Name**: Backend: Create auth.controller with POST /auth/register endpoint

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: SYS-PLAT-BE-01, TASK-SYS-SEC-HASH-01-02

**DECISION-REF**: DECISION-002

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: Email format, password length (min 8 characters), one uppercase, one lowercase, one number (as per DECISION-002).
- Exceptions: Email already exists (409 Conflict), Invalid input (400 Bad Request), Internal server errors (500).
- API/Protocol: `POST /auth/register` endpoint as defined in OpenAPI spec.
- Database Changes: Inserts a new row into the `users` table.
- UI/Components: Not applicable for backend.
- Interaction Logic: Receives request, validates, calls service, returns response.
- Business Boundary Condition: Email must be unique, password must meet complexity rules.
- Observability: Logs registration attempts, successes, and failures. Metrics for request count and latency.
- Performance Considerations: Input validation should be fast. Database insertion performance is key.
- Non-Functional: Security (input validation, password hashing), internationalization (error messages).

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   **Request Body (Input)**: `CreateUserDto` (shared/types/user.dto.ts)
        ```typescript
        // Example for CreateUserDto
        {
          email: "newuser@example.com",
          password: "StrongPassword123"
        }
        ```
    *   **Response Body (Output)**: `UserResponseDto` (shared/types/user.dto.ts)
        ```typescript
        // Example for UserResponseDto (sensitive data removed)
        {
          id: "12345",
          email: "newuser@example.com",
          username: "newuser123", // Auto-generated or default
          createdAt: "2023-10-27T10:00:00Z"
        }
        ```
*   **Decision point application**: DECISION-002: The password validation logic within the `CreateUserDto` will enforce a minimum of 8 characters, at least one uppercase letter, one lowercase letter, and one number. Special characters are not enforced.
*   **Main Function/Class Design**
    *   `AuthController` (NestJS Controller):
        *   `@Post('register')`: Handles `POST /auth/register` requests.
        *   `register(@Body() createUserDto: CreateUserDto)`: Validates the DTO, calls `AuthService.register`.
    *   `AuthService` (NestJS Service, orchestrates `PasswordService` and `UserService`):
        *   `register(createUserDto: CreateUserDto): Promise<UserResponseDto>`:
            *   Checks for existing email.
            *   Hashes password using `PasswordService`.
            *   Creates user in database via `PrismaService` or `UserService`.
            *   Returns created user data.
    *   `UserService` (NestJS Service, handles user data persistence and queries):
        *   `create(data: Prisma.UserCreateInput): Promise<User>`: Wrapper around Prisma for creating users.
        *   `findByEmail(email: string): Promise<User | null>`: Wrapper around Prisma for finding users.
*   **Code Location**
    *   `apps/backend/src/modules/auth/auth.controller.ts`
    *   `apps/backend/src/modules/auth/auth.service.ts`
    *   `apps/backend/src/modules/users/users.service.ts` (if `UserService` is separate)
    *   `apps/backend/src/modules/auth/dto/create-user.dto.ts` (for DTO)
*   **Call Chain**
    *   Client -> `AuthController.register()` -> `AuthService.register()` -> `UserService.findByEmail()` / `PasswordService.hash()` / `UserService.create()` -> `PrismaService` -> PostgreSQL
*   **Performance/Security/Logging Considerations**
    *   **Performance**: `@nestjs/common/ValidationPipe` performs input validation efficiently. Database queries for email uniqueness and insertion are critical.
    *   **Security**:
        *   Input validation prevents common attack vectors (e.g., SQL injection via malformed email, weak passwords).
        *   Passwords are never stored in plain text, only bcrypt hashes from `PasswordService`.
        *   Only non-sensitive user data is returned in the response.
    *   **Logging**:
        *   `info` level for successful registrations: `user_registered`, user ID, email (hashed/masked if PII sensitivity is very high).
        *   `warn` level for registration attempts with existing emails: `user_registration_failed_email_exists`.
        *   `error` level for internal server errors during registration: `user_registration_failed_internal_error`.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling (Controller)**:
    *   **Location**: `apps/backend/src/modules/auth/auth.controller.ts`
    *   Define `AuthController` with `@Controller('auth')`.
    *   Add `@Post('register')` decorator to the `register` method.
    *   Use `@Body()` decorator with `CreateUserDto` to automatically parse and validate the request body.
    *   Inject `AuthService` into the controller.
    *   Call `this.authService.register(createUserDto)`.
    *   Handle `HttpException` (e.g., `ConflictException` for email already exists) thrown by the service.
    *   Return the `UserResponseDto` with HTTP status `201 Created`.
2.  **DTO Definition**:
    *   **Location**: `apps/backend/src/modules/auth/dto/create-user.dto.ts`
    *   Define `CreateUserDto` using `class-validator` and `class-transformer` decorators.
    *   `@IsEmail()` for email format validation.
    *   `@IsString()`, `@MinLength(8)` decorators for password length.
    *   `@Matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).*$/, { message: 'Password must contain at least one uppercase letter, one lowercase letter, and one number.' })` for password complexity (DECISION-002).
3.  **Business Logic (AuthService)**:
    *   **Location**: `apps/backend/src/modules/auth/auth.service.ts`
    *   Inject `UserService` and `PasswordService`.
    *   `register` method:
        *   Call `this.userService.findByEmail(createUserDto.email)` to check for existing user.
        *   If user exists, throw `ConflictException` (HTTP 409) with a specific error code (e.g., `E_AUTH_EMAIL_EXISTS`).
        *   Call `this.passwordService.hash(createUserDto.password)` to hash the password.
        *   Call `this.userService.create({ email: createUserDto.email, password_hash: hashedPassword, username: 'user-' + Date.now() })` (auto-generate a simple username for now, or allow it in DTO).
        *   Return a new `UserResponseDto` mapping the created user entity, ensuring password hash is *not* included.
4.  **Data Access (UserService / PrismaService)**:
    *   **Location**: `apps/backend/src/modules/users/users.service.ts`
    *   Inject `PrismaService`.
    *   `findByEmail`: Uses `this.prisma.user.findUnique({ where: { email } })`.
    *   `create`: Uses `this.prisma.user.create({ data })`.
5.  **Error and Exception Handling**:
    *   Use NestJS's built-in `ValidationPipe` for DTO validation, which automatically returns 400 Bad Request for invalid input.
    *   Custom `ConflictException` for email existence.
    *   Global exception filter (SYS-INFRA-ERROR-01) will catch unhandled errors and format them consistently (e.g., 500 Internal Server Error).
6.  **Logging and Metrics**:
    *   Use a structured logger (Winston/Pino) injected into `AuthService`.
    *   Log successful registrations and different types of failures.
    *   Monitor `auth_register_requests_total` and `auth_register_success_total` metrics.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | `users` table | Check if `email` already exists to prevent duplicate registrations. |
| Write | `users` table | Insert a new user record with `email`, `password_hash`, `username`, `created_at`, `updated_at`. |
| Cache | N/A | No caching involved in this initial registration step. |
| Audit | Log Event | Log `user_registered` on success, `user_registration_failed_email_exists` or `user_registration_failed_validation` on failure. Include user ID on success. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
Participant CLIENT as "Client (UX-001)"
Participant AUTH_CTRL as "auth.controller"
Participant AUTH_SVC as "auth.service"
Participant USER_SVC as "users.service"
Participant PW_SVC as "password.service"
Participant DB as "PostgreSQL (Prisma)"

CLIENT->>AUTH_CTRL: POST /auth/register (CreateUserDto)
activate AUTH_CTRL
AUTH_CTRL->>AUTH_SVC: register(createUserDto)
activate AUTH_SVC
AUTH_SVC->>USER_SVC: findByEmail(email)
activate USER_SVC
USER_SVC->>DB: SELECT * FROM "users" WHERE email = $1
activate DB
DB-->>USER_SVC: User | null
deactivate DB
USER_SVC-->>AUTH_SVC: existingUser
deactivate USER_SVC

alt User already exists
AUTH_SVC->>AUTH_SVC: Throw ConflictException
AUTH_SVC-->>AUTH_CTRL: ConflictException
deactivate AUTH_SVC
AUTH_CTRL-->>CLIENT: 409 Conflict (E_AUTH_EMAIL_EXISTS)
else User does not exist
AUTH_SVC->>PW_SVC: hash(password)
activate PW_SVC
PW_SVC-->>AUTH_SVC: hashedPassword
deactivate PW_SVC
AUTH_SVC->>USER_SVC: create(userCreateInput)
activate USER_SVC
USER_SVC->>DB: INSERT INTO "users" ...
activate DB
DB-->>USER_SVC: newUserRecord
deactivate DB
USER_SVC-->>AUTH_SVC: createdUser
deactivate USER_SVC
AUTH_SVC-->>AUTH_CTRL: UserResponseDto
deactivate AUTH_SVC
AUTH_CTRL-->>CLIENT: 201 Created (UserResponseDto)
deactivate AUTH_CTRL
end
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Invalid Input (email format, password strength) | E_VALIDATION_FAILED | 400 | "Invalid email format" or "Password must contain at least one uppercase letter, one lowercase letter, and one number." (DECISION-002) |
| Email Already Exists | E_AUTH_EMAIL_EXISTS | 409 | "The email address is already registered." |
| Internal Server Error | E_INTERNAL_SERVER_ERROR | 500 | "An unexpected error occurred. Please try again." |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: The API Gateway (or reverse proxy like Nginx/Cloudflare) ensures all traffic to `/auth/register` is encrypted via HTTPS/TLS (SYS-INFRA-SEC-01).
*   **Authentication**: Not applicable for registration itself, but critical for subsequent login. This endpoint is public.
*   **Log Event Naming and Field Standards**:
    *   `event: "user_registered"`, `userId`, `email_hash` (for PII), `ipAddress`, `userAgent`.
    *   `event: "user_registration_failed"`, `reason`, `email_attempted_hash`, `ipAddress`, `userAgent`.
*   **Metric Naming**:
    *   `auth_register_requests_total`: Counter for all registration attempts.
    *   `auth_register_success_total`: Counter for successful registrations.
    *   `auth_register_errors_total{reason="email_exists", ...}`: Counter for specific failure reasons.
    *   `auth_register_request_duration_seconds_bucket`: Histogram for request latency.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a valid email and a strong password (min 8 chars, 1 uppercase, 1 lowercase, 1 number), when a POST request is sent to `/auth/register`, then a new user account is created in the database and a 201 Created response is returned with the user's non-sensitive details.
*   ✅ Given an email that is already registered, when a POST request is sent to `/auth/register`, then a 409 Conflict response is returned with `E_AUTH_EMAIL_EXISTS` error code.
*   ✅ Given a password that does not meet the complexity requirements (e.g., less than 8 characters, missing uppercase/lowercase/number), when a POST request is sent to `/auth/register`, then a 400 Bad Request response is returned with a validation error message.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Controller focuses on request handling, service on business logic, user service on data persistence. |
| Independence | ✅ | The `auth` module encapsulates its logic. `UserService` and `PasswordService` are distinct dependencies. |
| Testability | ✅ | Controller, `AuthService`, `UserService` can be unit tested in isolation using mocks for dependencies. |
| Small Subset Testing | ✅ | Each method and DTO validation rule can be tested individually. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/auth.controller.ts
apps/backend/src/modules/auth/auth.service.ts
apps/backend/src/modules/users/users.service.ts
apps/backend/src/modules/auth/dto/create-user.dto.ts
```

---

### 【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-SEC-HASH-01-02 | 1 | ✅ exactly one |
| TASK-SYS-SEC-HASH-01-03 | 1 | ✅ exactly one |
| TASK-SYS-CORE-USER-01-01 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-CORE-USER-01-02::SYS-CORE-USER-01::UX-001::TASK-SYS-CORE-USER-01-03::SYS-CORE-USER-01::UX-001::TASK-SYS-CORE-USER-01-04::SYS-CORE-USER-01::UX-001 -->

## 【Task Pre-parse】

| Seq | Task-ID | Task Name |
| --- | --- | --- |
| 1 | TASK-SYS-CORE-USER-01-02 | Backend: Create and validate RegisterUserDto for request body |
| 2 | TASK-SYS-CORE-USER-01-03 | Backend: Implement auth.service logic to check for existing user and hash password |
| 3 | TASK-SYS-CORE-USER-01-04 | Backend: Implement users.repository method to create a new user in the database |

---

## **TASK-SYS-CORE-USER-01-02**: Backend: Create and validate RegisterUserDto for request body

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S1

**Source SYS-ID**: SYS-CORE-USER-01

**Related UX-ID:** UX-001

**Task Name**: Backend: Create and validate RegisterUserDto for request body

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-01-01

**DECISION-REF**: DECISION-002

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: Email format, password length (min 8), password complexity (uppercase, lowercase, number). Phone number optional but unique.
- DTO Definition: `RegisterUserDto` for NestJS.
- Exceptions: Validation errors (HTTP 400).
- API/Protocol: `POST /auth/register` request body.
- Database Changes: Not Covered (DTO definition only).
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: Email uniqueness is not checked at DTO level, but in service. Password strength based on `DECISION-002`.
- Observability: N/A
- Performance Considerations: DTO validation should be fast, using class-validator.
- Non-Functional: Internationalization (validation error messages).

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

N/A

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   **Input DTO (`RegisterUserDto`)**:
        ```typescript
        // packages/shared/src/types/auth.ts
        export class RegisterUserDto {
          @IsEmail({}, { message: 'auth.email.invalidFormat' })
          @IsNotEmpty({ message: 'auth.email.required' })
          email: string; // example: "user@example.com"

          @IsString({ message: 'auth.password.invalidType' })
          @MinLength(8, { message: 'auth.password.minLength' })
          @Matches(/[A-Z]/, { message: 'auth.password.missingUppercase' })
          @Matches(/[a-z]/, { message: 'auth.password.missingLowercase' })
          @Matches(/[0-9]/, { message: 'auth.password.missingNumber' })
          @IsNotEmpty({ message: 'auth.password.required' })
          password: string; // example: "StrongPass123!"

          @IsOptional()
          @IsString({ message: 'auth.phone.invalidType' })
          @IsPhoneNumber(null, { message: 'auth.phone.invalidFormat' })
          phone?: string; // example: "+15551234567"
        }
        ```
    *   **Output (Validation Errors)**: NestJS `ValidationPipe` will automatically transform validation errors into an HTTP 400 response with error details.
        ```json
        {
          "statusCode": 400,
          "message": [
            "auth.email.invalidFormat",
            "auth.password.minLength"
          ],
          "error": "Bad Request"
        }
        ```
*   **Decision point application**: `DECISION-002` is applied by defining `MinLength(8)`, `Matches(/[A-Z]/)`, `Matches(/[a-z]/)`, and `Matches(/[0-9]/)` decorators for the password field. Special characters are not enforced.
*   **Main Function/Class Design**
    *   A `RegisterUserDto` class will be defined in `apps/backend/src/modules/auth/dto/register-user.dto.ts`.
    *   This DTO will utilize `class-validator` decorators to define validation rules for email, password, and optional phone number.
    *   The `AuthController` will use `@Body()` with this DTO, and NestJS `ValidationPipe` will handle automatic validation.
*   **Code Location**
    *   `apps/backend/src/modules/auth/dto/register-user.dto.ts`
*   **Call Chain**
    *   Frontend (HTTP POST) → `AuthController.register()` → `ValidationPipe` applies `RegisterUserDto` validation.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: `class-validator` performs synchronous validation, which is efficient for typical request sizes.
    *   **Security**: Ensures well-formed data before business logic, preventing common injection vectors and malformed data issues. Password rules align with `DECISION-002`.
    *   **Logging**: Validation errors are typically logged at an `info` or `warn` level with request context for debugging.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling (Controller or Route)**
    *   The `AuthController` will have a `POST /auth/register` endpoint.
    *   It will accept `RegisterUserDto` as its body parameter, decorated with `@Body()`.
    *   The `ValidationPipe` (globally configured or at method level) will automatically validate the incoming request body against the `RegisterUserDto` rules.
2.  **Business Logic (Service Methods + Dependent Capability Calls)**
    *   If validation passes, the DTO object is passed to `AuthService.register()`.
    *   If validation fails, the `ValidationPipe` throws a `BadRequestException` before the controller method is executed, returning a 400 HTTP status code with error details.
3.  **Data Access (Prisma Models and Query Methods)**
    *   N/A (This task focuses solely on DTO definition and validation).
4.  **Error and Exception Handling**
    *   The `ValidationPipe` will catch validation errors and respond with HTTP 400 Bad Request.
    *   Custom exception filters could format these errors further, but the default `BadRequestException` from NestJS is sufficient.
5.  **Logging and Metrics**
    *   Validation failures will be logged (e.g., `logger.warn('RegisterUserDto validation failed', { errors: validationErrors })`) to provide insights into malformed requests without revealing sensitive data.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| ---- | ----------------- | ----------- |
| Read | HTTP Request Body | `email`, `password`, `phone` fields from client. |
| Write | N/A | No data persistence in this task. |
| Audit | Log Event | Log `REGISTER_DTO_VALIDATION_FAILURE` if validation fails. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
    participant FE as Frontend (UX-001)
    participant AC as AuthController
    participant VP as ValidationPipe
    FE->>AC: POST /auth/register (RegisterUserDto)
    activate AC
    AC->>VP: Validate RegisterUserDto
    activate VP
    VP->>VP: Apply @IsEmail, @MinLength, @Matches, etc.
    alt Validation fails
        VP-->>AC: BadRequestException (Validation Errors)
        deactivate VP
        AC-->>FE: HTTP 400 Bad Request
    else Validation succeeds
        VP-->>AC: Validated RegisterUserDto
        deactivate VP
        AC->>AC: Pass DTO to AuthService
    end
    deactivate AC
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Invalid Email Format | AUTH_EMAIL_INVALID_FORMAT | 400 | The email address is not valid. |
| Missing Email | AUTH_EMAIL_REQUIRED | 400 | Email is required. |
| Password Too Short | AUTH_PASSWORD_MIN_LENGTH | 400 | Password must be at least 8 characters. |
| Password Missing Uppercase | AUTH_PASSWORD_MISSING_UPPERCASE | 400 | Password must contain at least one uppercase letter. |
| Password Missing Lowercase | AUTH_PASSWORD_MISSING_LOWERCASE | 400 | Password must contain at least one lowercase letter. |
| Password Missing Number | AUTH_PASSWORD_MISSING_NUMBER | 400 | Password must contain at least one number. |
| Invalid Phone Format | AUTH_PHONE_INVALID_FORMAT | 400 | The phone number is not valid. |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: All API communication over HTTPS/TLS is enforced by `SYS-INFRA-SEC-01`.
*   **Authentication**: N/A (this is a public registration endpoint).
*   **Log Event Naming and Field Standards**: `auth.register.dto_validation_failed` with `level: 'warn'`, `errorDetails: []` (list of validation messages), `requestIp`, `userAgent`.
*   **Metric Naming**: Potentially `auth_register_validation_failed_total` (counter).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given an API request to `/auth/register`
*   ✅ When the request body contains a valid email and a password adhering to `DECISION-002` (min 8 chars, 1 uppercase, 1 lowercase, 1 number)
*   ✅ Then the `RegisterUserDto` validation should pass.
*   ✅ Given an API request to `/auth/register`
*   ✅ When the request body contains an invalid email format (e.g., "invalid-email")
*   ✅ Then the `RegisterUserDto` validation should fail with `AUTH_EMAIL_INVALID_FORMAT` (HTTP 400).
*   ✅ Given an API request to `/auth/register`
*   ✅ When the request body contains a password shorter than 8 characters or missing required complexity characters
*   ✅ Then the `RegisterUserDto` validation should fail with corresponding `AUTH_PASSWORD_*` error codes (HTTP 400).
*   ✅ Given an API request to `/auth/register`
*   ✅ When the request body includes an optional `phone` field with an invalid format
*   ✅ Then the `RegisterUserDto` validation should fail with `AUTH_PHONE_INVALID_FORMAT` (HTTP 400).

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅ | Focuses solely on defining request body structure and validation rules. |
| Independence | ✅ | The DTO can be used independently by any controller needing user registration data. |
| Testability | ✅ | DTO validation logic is testable in isolation using `class-validator`'s `validate` function. |
| Small Subset Testing | ✅ | Easily testable with unit tests for various valid/invalid inputs. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/dto/register-user.dto.ts
```

---

## **TASK-SYS-CORE-USER-01-03**: Backend: Implement auth.service logic to check for existing user and hash password

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S1

**Source SYS-ID**: SYS-CORE-USER-01

**Related UX-ID:** UX-001

**Task Name**: Backend: Implement auth.service logic to check for existing user and hash password

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-01-02, SYS-SEC-HASH-01

**DECISION-REF**: DECISION-002

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Business Logic: Check for existing user by email. Hash new user's password.
- Service Layer: `AuthService` method for registration.
- Dependency Injection: `UsersService` (or `UsersRepository`), `BcryptService`.
- Exceptions: User already exists (HTTP 409).
- API/Protocol: Called by `AuthController`.
- Database Changes: Not directly, but prepares data for `UsersRepository`.
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: Email uniqueness validation.
- Observability: Log existing user attempts, successful hashing.
- Performance Considerations: Password hashing is computationally intensive; use appropriate work factor.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

N/A

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   **Input (`RegisterUserDto`)**: Same as `TASK-SYS-CORE-USER-01-02`.
    *   **Internal Output (Hashed Password)**: A string representing the bcrypt hash.
        ```
        // Example hashed password
        "$2b$10$abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789./"
        ```
    *   **Output (User Creation Data)**: An object suitable for passing to `UsersRepository.create()`.
        ```typescript
        // apps/backend/src/modules/users/dto/create-user.dto.ts
        export class CreateUserDto {
          email: string;
          passwordHash: string;
          phone?: string;
          // ... other fields like username, avatarUrl if populated later
        }
        ```
*   **Decision point application**: `DECISION-002` guides the *validation* rules for password, which would have been applied at the DTO level (TASK-SYS-CORE-USER-01-02). This task *hashes* the password, applying `SYS-SEC-HASH-01` (bcrypt) after validation. The password strength validated by `DECISION-002` ensures that a reasonably strong password is being hashed.
*   **Main Function/Class Design**
    *   `AuthService` will contain a `register` method.
    *   This method will:
        1.  Receive `RegisterUserDto`.
        2.  Call `UsersService.findByEmail()` (or directly `UsersRepository.findByEmail()`) to check if a user with the given email already exists.
        3.  If a user exists, throw a `ConflictException` (HTTP 409).
        4.  If not, call `BcryptService.hashPassword()` to hash the plain password from the DTO.
        5.  Construct a `CreateUserDto` (or similar object) with the email, hashed password, and optional phone.
        6.  Pass this data to `UsersService.create()` (or directly `UsersRepository.create()`) to persist the user.
        7.  Return the newly created user object (without password hash).
*   **Code Location**
    *   `apps/backend/src/modules/auth/auth.service.ts`
    *   `apps/backend/src/modules/users/users.service.ts` (for user existence check and creation)
    *   `apps/backend/src/common/services/bcrypt.service.ts` (for password hashing, based on `SYS-SEC-HASH-01`)
*   **Call Chain**
    *   `AuthController.register()` → `AuthService.register()`
    *   `AuthService.register()` → `UsersService.findByEmail()`
    *   `AuthService.register()` → `BcryptService.hashPassword()`
    *   `AuthService.register()` → `UsersService.create()`
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Password hashing with `bcrypt` is intentionally slow to deter brute-force attacks. The work factor should be configured appropriately (e.g., 10-12). Database lookup for email uniqueness should be indexed for fast performance.
    *   **Security**: Use `bcrypt` (SYS-SEC-HASH-01) for strong password hashing. Never store plain text passwords. Ensure sensitive user data (password hash) is not returned to the client.
    *   **Logging**: Log user registration attempts (e.g., `info` for successful registration, `warn` for attempts with existing emails). Log `AUTH_PASSWORD_HASH_SUCCESS` or `AUTH_REGISTER_USER_EXISTS` events.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling (Controller or Route)**
    *   The `AuthController` will receive the validated `RegisterUserDto` from the `ValidationPipe` and inject `AuthService`.
    *   It will then call `authService.register(registerUserDto)`.
2.  **Business Logic (Service Methods + Dependent Capability Calls)**
    *   **`AuthService.register(registerUserDto: RegisterUserDto)`**:
        *   Inject `UsersService` and `BcryptService`.
        *   Call `usersService.findByEmail(registerUserDto.email)`.
        *   **If user exists**:
            *   Log `warn` message: `User with email ${registerUserDto.email} already exists.`
            *   Throw `ConflictException` with error code `AUTH_EMAIL_ALREADY_EXISTS`.
        *   **If user does not exist**:
            *   Call `bcryptService.hashPassword(registerUserDto.password)`.
            *   Log `info` message: `Password hashed successfully for user ${registerUserDto.email}.`
            *   Construct a `CreateUserDto` object including `email`, `passwordHash`, and `phone` (if provided).
            *   Call `usersService.create(createUserDto)`.
            *   Return the created user object, excluding the `passwordHash`.
3.  **Data Access (Prisma Models and Query Methods)**
    *   `UsersService.findByEmail()` will call `UsersRepository.findByEmail()` which uses Prisma to query the `users` table.
    *   `UsersService.create()` will call `UsersRepository.create()` which uses Prisma to insert into the `users` table. (This is implemented in TASK-SYS-CORE-USER-01-04).
4.  **Error and Exception Handling**
    *   `ConflictException` (HTTP 409) will be thrown if the email already exists.
    *   Potential `InternalServerErrorException` if hashing fails unexpectedly, or if database operations in the `usersService.create` fail.
5.  **Logging and Metrics**
    *   Log `auth.register.email_check_success` (user not found, proceeding).
    *   Log `auth.register.email_check_failure` (user found, returning 409).
    *   Log `auth.register.password_hash_success`.
    *   Measure `auth_register_email_check_duration_seconds`.
    *   Measure `auth_register_password_hash_duration_seconds`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| ---- | ----------------- | ----------- |
| Read | `users` table | Check for existing user by email. |
| Write | N/A | No direct write in this task, prepares data for write. |
| Audit | Log Event | Log `AUTH_REGISTER_USER_EXISTS` or `AUTH_PASSWORD_HASH_SUCCESS`. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
    participant AC as AuthController
    participant AS as AuthService
    participant US as UsersService
    participant BC as BcryptService
    participant DB as Database (Prisma)

    AC->>AS: register(RegisterUserDto)
    activate AS
    AS->>US: findByEmail(email)
    activate US
    US->>DB: SELECT * FROM users WHERE email=?
    activate DB
    DB-->>US: User | null
    deactivate DB
    deactivate US

    alt User already exists
        AS-->>AC: ConflictException (AUTH_EMAIL_ALREADY_EXISTS)
    else User does not exist
        AS->>BC: hashPassword(plainPassword)
        activate BC
        BC->>BC: Apply bcrypt hashing
        BC-->>AS: hashedPassword
        deactivate BC
        AS->>US: create(CreateUserDto)
        activate US
        US->>DB: INSERT INTO users (...)
        activate DB
        DB-->>US: New user data (without hash)
        deactivate DB
        US-->>AS: New user data (without hash)
        deactivate US
        AS-->>AC: New user data (without hash)
    end
    deactivate AS
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Email Already Exists | AUTH_EMAIL_ALREADY_EXISTS | 409 | An account with this email already exists. |
| Hashing Error | AUTH_PASSWORD_HASH_FAILED | 500 | Failed to process password. Please try again. |
| Internal Server Error | INTERNAL_SERVER_ERROR | 500 | An unexpected error occurred. |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: All API communication over HTTPS/TLS is enforced by `SYS-INFRA-SEC-01`.
*   **Authentication**: N/A.
*   **Log Event Naming and Field Standards**:
    *   `auth.register.email_check`: `level: info/warn`, `email`, `status: 'found' | 'not_found'`.
    *   `auth.register.password_hash`: `level: info`, `email`, `status: 'success' | 'failure'`.
*   **Metric Naming**:
    *   `auth_register_attempt_total`: counter, labeled by `status: 'success' | 'email_exists' | 'hash_failed'`.
    *   `auth_password_hash_duration_seconds`: histogram.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a valid `RegisterUserDto` and no existing user with the same email
*   ✅ When `AuthService.register` is called
*   ✅ Then `UsersService.findByEmail` is called, `BcryptService.hashPassword` is called, and `UsersService.create` is called with the hashed password.
*   ✅ Given a valid `RegisterUserDto` but a user with the same email already exists in the database
*   ✅ When `AuthService.register` is called
*   ✅ Then `UsersService.findByEmail` identifies the existing user, and `AuthService` throws a `ConflictException`.
*   ✅ Given a valid `RegisterUserDto` and successful password hashing
*   ✅ When `AuthService.register` processes the request
*   ✅ Then the returned user object does not contain the `passwordHash` field.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅ | Orchestrates user existence check, password hashing, and user creation. |
| Independence | ✅ | Relies on `UsersService` and `BcryptService` as injected dependencies, promoting modularity. |
| Testability | ✅ | Easily testable by mocking `UsersService` and `BcryptService` dependencies. |
| Small Subset Testing | ✅ | Unit tests can cover success path, email conflict, and hashing failures. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/auth.service.ts
apps/backend/src/modules/users/users.service.ts
apps/backend/src/common/services/bcrypt.service.ts
```

---

## **TASK-SYS-CORE-USER-01-04**: Backend: Implement users.repository method to create a new user in the database

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S1

**Source SYS-ID**: SYS-CORE-USER-01

**Related UX-ID:** UX-001

**Task Name**: Backend: Implement users.repository method to create a new user in the database

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-01-03, SYS-PLAT-DB-01

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Database Access: Create a new user record in the `users` table.
- Repository Layer: `UsersRepository` or direct `PrismaService` integration in `UsersService`.
- Prisma Schema: `User` model, `password_hash` field.
- Exceptions: Database errors (e.g., connection issues, data integrity).
- API/Protocol: Called by `UsersService` (which is called by `AuthService`).
- Database Changes: Insertion into `users` table.
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: N/A (data already validated and hashed).
- Observability: Log database write operations.
- Performance Considerations: Efficient Prisma query.

### 🔹 UI_SPEC_CONSUMPTION (Required for Frontend Tasks)

N/A

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   **Input (`CreateUserDto`)**:
        ```typescript
        // apps/backend/src/modules/users/dto/create-user.dto.ts
        export class CreateUserDto {
          email: string; // example: "newuser@example.com"
          passwordHash: string; // example: "$2b$10$..."
          phone?: string; // example: "+15551234567"
        }
        ```
    *   **Output (`User` Prisma Model)**:
        ```typescript
        // Prisma's generated User type
        interface User {
          id: bigint;
          email: string;
          phone: string | null;
          password_hash: string;
          username: string | null;
          avatar_url: string | null;
          created_at: Date;
          updated_at: Date;
        }
        ```
*   **Decision point application**: N/A for this task. This task is purely about data persistence.
*   **Main Function/Class Design**
    *   A `UsersRepository` class (or directly in `UsersService` if repository pattern is lightweight) will expose a `create` method.
    *   This method will inject `PrismaService` and use it to perform an `INSERT` operation on the `users` table.
    *   It will map the `CreateUserDto` to the Prisma `UserCreateInput` type.
    *   It will return the created user object, excluding the `password_hash` field for external consumption.
*   **Code Location**
    *   `apps/backend/src/modules/users/users.repository.ts` (if a separate repository class is used)
    *   `apps/backend/src/modules/users/users.service.ts` (if Prisma calls are directly within service)
    *   `apps/backend/src/prisma/prisma.service.ts` (the Prisma client instance)
    *   `apps/backend/src/prisma/schema.prisma` (user model definition)
*   **Call Chain**
    *   `AuthService.register()` → `UsersService.create()` → `UsersRepository.create()` → `PrismaService.user.create()`.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Prisma's `create` operation is optimized. Ensure efficient database connection pooling.
    *   **Security**: Ensure no sensitive data (like plain password) is passed to Prisma. Prisma handles SQL injection prevention.
    *   **Logging**: Log successful user creation (`info`) including user ID and email (sensitive, ensure logging policy compliance). Log database errors (`error`) with relevant details.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling (Controller or Route)**
    *   N/A. This is a data access layer task.
2.  **Business Logic (Service Methods + Dependent Capability Calls)**
    *   **`UsersService.create(createUserDto: CreateUserDto)`**:
        *   Inject `UsersRepository` (or `PrismaService`).
        *   Call `usersRepository.create(createUserDto)`.
        *   Map the returned Prisma `User` object to a DTO suitable for business logic return (e.g., `UserResponseDto`) to omit `password_hash`.
        *   Return the mapped user object.
3.  **Data Access (Prisma Models and Query Methods)**
    *   **`UsersRepository.create(createUserDto: CreateUserDto)`**:
        *   Inject `PrismaService`.
        *   Execute: `this.prisma.user.create({ data: { email: createUserDto.email, password_hash: createUserDto.passwordHash, phone: createUserDto.phone, // ... other fields if needed }, select: { id: true, email: true, phone: true, username: true, avatar_url: true, created_at: true, updated_at: true } })`. The `select` ensures `password_hash` is not returned even internally.
        *   Handle potential Prisma client errors (e.g., `PrismaClientKnownRequestError` for unique constraint violations, though this should be caught by `AuthService`'s email check).
        *   Return the created user object from Prisma.
4.  **Error and Exception Handling**
    *   Catch `PrismaClientKnownRequestError` (e.g., `P2002` for unique constraint if `AuthService` somehow misses it, though this is a fallback).
    *   Propagate generic `InternalServerErrorException` for unexpected database issues.
5.  **Logging and Metrics**
    *   Log `db.user.create` at `info` level, including `userId`, `email` (ensure compliance for sensitive data).
    *   Log `db.user.create_failed` at `error` level, including `email` and `errorDetails`.
    *   Measure `db_user_create_duration_seconds`.
    *   Increment `db_user_create_total`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| ---- | ----------------- | ----------- |
| Read | N/A | No reads for user creation. |
| Write | `users` table | Insert new user record. |
| Audit | Log Event | `DB_USER_CREATE_SUCCESS` or `DB_USER_CREATE_FAILURE`. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
    participant AS as AuthService
    participant US as UsersService
    participant UR as UsersRepository
    participant PS as PrismaService
    participant DB as Database (PostgreSQL)

    AS->>US: create(CreateUserDto)
    activate US
    US->>UR: create(CreateUserDto)
    activate UR
    UR->>PS: user.create({...})
    activate PS
    PS->>DB: INSERT INTO "users" (...) VALUES (...) RETURNING *
    activate DB
    DB-->>PS: New User Row
    deactivate DB
    PS-->>UR: Prisma User Object
    deactivate PS
    UR-->>US: Prisma User Object (excluding hash)
    deactivate UR
    US-->>AS: Created User DTO (excluding hash)
    deactivate US
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Database Connection Failed | DB_CONNECTION_ERROR | 500 | Database connection failed. |
| Unique Constraint Violation | DB_UNIQUE_CONSTRAINT_VIOLATION | 409 | A record with this unique identifier already exists. |
| Other DB Error | DB_OPERATION_FAILED | 500 | Database operation failed. |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: Database connections should use TLS.
*   **Authentication**: N/A.
*   **Log Event Naming and Field Standards**:
    *   `db.user.create_success`: `level: info`, `userId`, `email`.
    *   `db.user.create_failure`: `level: error`, `email`, `dbErrorDetails`.
*   **Metric Naming**:
    *   `db_user_create_total`: counter, labeled by `status: 'success' | 'failure'`.
    *   `db_user_create_duration_seconds`: histogram.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a valid `CreateUserDto` with a unique email
*   ✅ When `UsersRepository.create` is called
*   ✅ Then a new user record is successfully inserted into the `users` table, and the returned object matches the `User` schema (excluding `password_hash`).
*   ✅ Given a `CreateUserDto` with an email that already exists (and assuming `AuthService` failed to catch it)
*   ✅ When `UsersRepository.create` is called
*   ✅ Then a `PrismaClientKnownRequestError` (P2002) is thrown, indicating a unique constraint violation.
*   ✅ Given a `CreateUserDto`
*   ✅ When `UsersRepository.create` is called and a database error occurs (e.g., connection issue)
*   ✅ Then an appropriate database error is thrown and handled.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅ | Responsible solely for persisting user data to the database. |
| Independence | ✅ | Relies only on `PrismaService` and `CreateUserDto`, making it independent of higher-level business logic. |
| Testability | ✅ | Testable by mocking `PrismaService` or using an in-memory/test database. |
| Small Subset Testing | ✅ | Unit tests for successful insertion and various error scenarios are straightforward. |

### 🔹 **Code Location**

```
apps/backend/src/modules/users/users.repository.ts
apps/backend/src/prisma/schema.prisma
```

---

## 【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| --- | --- | --- |
| TASK-SYS-CORE-USER-01-02 | 1 | ✅ exactly one |
| TASK-SYS-CORE-USER-01-03 | 1 | ✅ exactly one |
| TASK-SYS-CORE-USER-01-04 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-CORE-USER-01-05::SYS-CORE-USER-01::UX-001::TASK-SYS-CORE-USER-01-06::SYS-CORE-USER-01::UX-001::TASK-SYS-CORE-USER-02-01::SYS-CORE-USER-02::UX-002 -->

## **Task-ID**: TASK-SYS-CORE-USER-01-05

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S1

**Source SYS-ID**: SYS-CORE-USER-01

**Related UX-ID:** UX-001

**Related UI-ID:** N/A

**Task Name**: Backend: Write unit tests for auth.service registration logic

**Task Type**: Backend-Test

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-01-03

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   **Unit Testing**: Covers `AuthService.register` method.
-   **Scenarios**:
    *   Successful user registration with unique email and valid password.
    *   Attempt to register with an already existing email (expect 409 Conflict).
    *   Attempt to register with an invalid password (e.g., too short, missing character types based on `DECISION-002`) (expect 400 Bad Request).
    *   Ensures password hashing is applied before persistence.
    *   Ensures `updated_at` field is managed automatically by database trigger (not directly tested by service, but assumed).
-   **Mocking**: Prisma ORM client and password hashing service are mocked.
-   **Error Handling**: Verifies correct error types and messages are thrown for business logic failures.
-   **Logging**: Ensures logging calls are made for registration attempts and outcomes.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   **Input**: `RegisterUserDto` (email: string, password: string)
        ```typescript
        // Example RegisterUserDto
        {
          "email": "test@example.com",
          "password": "ValidPassword123"
        }
        ```
    *   **Output (Success)**: `User` entity (id, email, username, avatarUrl, createdAt, updatedAt)
        ```typescript
        // Example User entity (after successful registration)
        {
          "id": 1,
          "email": "test@example.com",
          "username": null,
          "avatarUrl": null,
          "createdAt": "2023-10-27T10:00:00Z",
          "updatedAt": "2023-10-27T10:00:00Z"
        }
        ```
    *   **Output (Failure)**: Throws `ConflictException` (for existing email) or `BadRequestException` (for invalid password).
*   **Decision point application**: No specific `DECISION-REF` is directly linked to this task, but `DECISION-002` (Password validation rules) implies the service logic being tested must adhere to those rules. The unit tests will verify this.
*   **Main Function/Class Design**
    *   `AuthService`: Contains the `register` method, which orchestrates user creation and password hashing.
    *   `AuthServiceSpec`: The test suite for `AuthService`.
*   **Code Location**: `apps/backend/src/modules/auth/auth.service.spec.ts`
*   **Call Chain**
    *   `AuthServiceSpec` tests `AuthService.register` method.
    *   `AuthService.register` internally calls `BcryptService.hashPassword` and `PrismaService.user.create` (or `PrismaService.user.findUnique`).
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Unit tests should execute quickly, ensuring test suite efficiency.
    *   **Security**: Tests explicitly verify that passwords are hashed by `BcryptService` before being passed to the mocked Prisma client.
    *   **Logging**: Mocks are used to ensure the `Logger` service is called with appropriate messages for success and failure scenarios.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Test Setup**:
    *   Use NestJS `TestingModule` to create an isolated testing environment for `AuthService`.
    *   Provide mock implementations for `PrismaService` (for database interactions) and `BcryptService` (for password hashing).
    *   Provide a mock for `LoggerService`.
2.  **Test Case: Successful Registration**:
    *   Arrange: Define a `RegisterUserDto` with unique email and valid password. Mock `PrismaService.user.findUnique` to return `null` (no existing user). Mock `BcryptService.hashPassword` to return a hashed password. Mock `PrismaService.user.create` to return a new `User` object.
    *   Act: Call `authService.register(registerUserDto)`.
    *   Assert: Expect the returned `User` object to match the created user. Expect `PrismaService.user.create` and `BcryptService.hashPassword` to have been called with correct arguments. Expect `logger.log` to be called for success.
3.  **Test Case: Email Already Exists**:
    *   Arrange: Define `RegisterUserDto`. Mock `PrismaService.user.findUnique` to return an existing `User` object.
    *   Act: Call `authService.register(registerUserDto)`.
    *   Assert: Expect `ConflictException` to be thrown. Expect `logger.warn` or `logger.error` to be called for the conflict.
4.  **Test Case: Invalid Password**:
    *   Arrange: Define `RegisterUserDto` with a password violating `DECISION-002` (e.g., "short1"). This scenario would typically be handled by a DTO validation pipe *before* reaching the service, but the service should also throw an error if an invalid password somehow bypasses validation or if additional rules exist. Assuming `AuthService` itself has a validation step, or the DTO validation is part of the test scope implicitly. If DTO validation pipe handles this, the test would target the pipe, not directly the service. For this task, we assume the service *can* encounter an invalid password and should handle it. Mock `PrismaService.user.findUnique` to return `null`.
    *   Act: Call `authService.register(registerUserDto)` with an invalid password.
    *   Assert: Expect `BadRequestException` to be thrown (or equivalent validation error). Expect `logger.warn` or `logger.error` to be called.
5.  **Test Case: Database Error**:
    *   Arrange: Define `RegisterUserDto`. Mock `PrismaService.user.findUnique` to throw a generic `Error` or `PrismaClientKnownRequestError`.
    *   Act: Call `authService.register(registerUserDto)`.
    *   Assert: Expect a generic `InternalServerErrorException` (or specific database error) to be thrown. Expect `logger.error` to be called.

### 🔹 **Data Flow and State Change**

| Type  | Read/Write Target                  | Description                                            |
| ----- | ---------------------------------- | ------------------------------------------------------ |
| Read  | Mocked `PrismaService.user`        | Simulates checking for existing user by email.         |
| Write | Mocked `PrismaService.user`        | Simulates creating a new user record.                  |
| Write | Mocked `BcryptService`             | Simulates hashing the password.                        |
| Audit | Mocked `LoggerService` (info/warn) | Records registration attempts, successes, and failures. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant TEST as "auth.service.spec.ts"
participant SVC as "AuthService"
participant BCRYPT as "BcryptService (Mock)"
participant PRISMA as "PrismaService (Mock)"
activate TEST
TEST->>SVC: Call register(RegisterUserDto)
activate SVC
SVC->>PRISMA: findUnique(email)
activate PRISMA
PRISMA-->>SVC: Existing User | null
deactivate PRISMA
alt User already exists
    SVC-->>TEST: Throws ConflictException
else User does not exist
    SVC->>BCRYPT: hashPassword(password)
    activate BCRYPT
    BCRYPT-->>SVC: Hashed password
    deactivate BCRYPT
    SVC->>PRISMA: create(User data with hash)
    activate PRISMA
    PRISMA-->>SVC: Created User entity
    deactivate PRISMA
    SVC-->>TEST: Returns Created User
end
deactivate SVC
deactivate TEST
```

### 🔹 **Error and Exception Mapping**

| Scenario                 | Error Code               | HTTP Status | User Prompt                               |
| ------------------------ | ------------------------ | ----------- | ----------------------------------------- |
| Email Already Registered | ACCOUNT_EXISTS           | 409         | "This email is already registered."       |
| Invalid Password         | INVALID_PASSWORD_FORMAT  | 400         | "Password does not meet requirements."    |
| Internal Server Error    | INTERNAL_SERVER_ERROR    | 500         | "An unexpected error occurred."           |

### 🔹 **Security and Observability Hooks**

*   **Security**: Unit tests verify that `BcryptService.hashPassword` is called with the plaintext password, ensuring proper hashing.
*   **Log Event Naming and Field Standards**: Tests assert that `logger.log` (for success) and `logger.warn`/`logger.error` (for failures like existing email or invalid password) are invoked with specific messages indicating the event (`UserRegistrationSuccess`, `UserRegistrationConflict`, `UserRegistrationInvalidPassword`).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a unique email and a valid password
*   ✅ When `AuthService.register` is called
*   ✅ Then a new user account is successfully created and returned.
*   ✅ Given an email that already exists
*   ✅ When `AuthService.register` is called with that email
*   ✅ Then a `ConflictException` is thrown.
*   ✅ Given an invalid password (e.g., short, missing required chars based on `DECISION-002`)
*   ✅ When `AuthService.register` is called with that password
*   ✅ Then a `BadRequestException` is thrown (assuming service-level validation or DTO pipe handling is covered).
*   ✅ Given any registration attempt
*   ✅ When `AuthService.register` is called
*   ✅ Then appropriate logging events are recorded.

### 🔹 **Atomization Checklist**

| Dimension          | Pass or Fail | Description                                                        |
| ------------------ | ------------ | ------------------------------------------------------------------ |
| Single Responsibility | ✅            | Tests specifically for the `register` method of `AuthService`.       |
| Independence       | ✅            | Tests use mocks, making them independent of actual DB or Bcrypt impl. |
| Testability        | ✅            | `AuthService` is designed with dependency injection, making it easy to mock. |
| Small Subset Testing | ✅            | Each test case focuses on a specific `register` scenario.          |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/auth.service.spec.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **Task-ID**: TASK-SYS-CORE-USER-01-06

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S1

**Source SYS-ID**: SYS-CORE-USER-01

**Related UX-ID:** UX-001

**Related UI-ID:** N/A

**Task Name**: Backend: Write integration test for the POST /auth/register endpoint

**Task Type**: Backend-Test

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-01-04

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   **Integration Testing**: Covers the `POST /auth/register` endpoint, including controller, service, password hashing, and actual database interaction.
-   **Scenarios**:
    *   Successful registration via HTTP request.
    *   Attempt to register with an existing email.
    *   Attempt to register with an invalid request body (missing fields, invalid email format, invalid password format per `DECISION-002`).
    *   Verifies correct HTTP status codes (201, 400, 409).
    *   Verifies the structure of success and error response bodies.
    *   Confirms a new user entry is created in the database.
-   **Database Interaction**: Performs actual database reads/writes via Prisma client.
-   **Security**: Verifies that passwords are not stored in plaintext by querying the database directly after registration (or indirectly by attempting login).
-   **Logging**: Ensures logging occurs at the controller level for API requests and responses.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   **Input (Request Body)**: `RegisterUserDto`
        ```json
        {
          "email": "integration@example.com",
          "password": "SecurePassword123!"
        }
        ```
    *   **Output (Success, HTTP 201)**: `User` entity (excluding password hash)
        ```json
        {
          "id": "1",
          "email": "integration@example.com",
          "username": null,
          "avatarUrl": null,
          "createdAt": "2023-10-27T10:00:00Z",
          "updatedAt": "2023-10-27T10:00:00Z"
        }
        ```
    *   **Output (Failure, HTTP 409)**: `Error` schema
        ```json
        {
          "errorCode": "ACCOUNT_EXISTS",
          "message": "This email is already registered."
        }
        ```
    *   **Output (Failure, HTTP 400)**: `Error` schema (for validation errors)
        ```json
        {
          "errorCode": "INVALID_INPUT",
          "message": "Validation failed",
          "details": [
            {"property": "password", "constraints": ["password must be longer than or equal to 8 characters"]}
          ]
        }
        ```
*   **Decision point application**: `DECISION-002` (password validation rules) is crucial here. The integration tests will send requests with passwords both conforming and violating these rules to ensure the API responds correctly (HTTP 201 vs. HTTP 400).
*   **Main Function/Class Design**
    *   `AuthE2ESpec`: The integration test suite for `AuthModule`.
    *   Uses `Supertest` for making HTTP requests to the NestJS application.
*   **Code Location**: `apps/backend/src/modules/auth/auth.e2e-spec.ts`
*   **Call Chain**
    *   `Supertest` client sends HTTP request to `/auth/register`.
    *   NestJS application routes to `AuthModule` -> `AuthController.register`.
    *   `AuthController` calls `AuthService.register`.
    *   `AuthService` interacts with `BcryptService` and `PrismaService`.
    *   `PrismaService` interacts with PostgreSQL database.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Integration tests are slower than unit tests but cover critical end-to-end flows. Test data setup and teardown should be optimized.
    *   **Security**: Verify that the response payload for successful registration does NOT include the `password_hash`. Post-registration, check the database for hashed password.
    *   **Logging**: Confirm that controller-level logs indicate API access, and service-level logs indicate business logic outcomes.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Test Setup**:
    *   Use NestJS `TestingModule` to create a full NestJS application instance.
    *   Initialize `Supertest` with the application's HTTP listener.
    *   Before each test, clear the `users` table in the test database to ensure a clean state.
    *   After all tests, close the application gracefully.
2.  **Test Case: Successful Registration (HTTP 201)**:
    *   Arrange: Prepare a `RegisterUserDto` with a unique email and a valid password (adhering to `DECISION-002`).
    *   Act: Send a `POST` request to `/auth/register` with the `RegisterUserDto`.
    *   Assert: Expect HTTP status 201. Expect the response body to contain the new user's `id`, `email`, `createdAt`, `updatedAt` (without `password_hash`). Query the database directly to confirm the user exists and their `password_hash` is not null and is indeed hashed (e.g., check length, non-plaintext value).
3.  **Test Case: Register with Existing Email (HTTP 409)**:
    *   Arrange: First, register a user successfully. Then, prepare a new `RegisterUserDto` with the *same email* but a different valid password.
    *   Act: Send a `POST` request to `/auth/register` with the duplicate email.
    *   Assert: Expect HTTP status 409. Expect the response body `errorCode` to be `ACCOUNT_EXISTS`.
4.  **Test Case: Register with Invalid Password (HTTP 400)**:
    *   Arrange: Prepare a `RegisterUserDto` with a unique email and an invalid password (e.g., "weak", violating `DECISION-002`).
    *   Act: Send a `POST` request to `/auth/register` with the invalid password.
    *   Assert: Expect HTTP status 400. Expect the response body `errorCode` to be `INVALID_INPUT` and `details` to indicate password validation failure.
5.  **Test Case: Register with Invalid Email Format (HTTP 400)**:
    *   Arrange: Prepare a `RegisterUserDto` with an invalid email format (e.g., "invalid-email").
    *   Act: Send a `POST` request to `/auth/register` with the invalid email.
    *   Assert: Expect HTTP status 400. Expect the response body `errorCode` to be `INVALID_INPUT` and `details` to indicate email format error.
6.  **Test Case: Missing Required Fields (HTTP 400)**:
    *   Arrange: Prepare a `RegisterUserDto` missing either `email` or `password`.
    *   Act: Send a `POST` request to `/auth/register`.
    *   Assert: Expect HTTP status 400. Expect the response body `errorCode` to be `INVALID_INPUT` and `details` to indicate missing fields.

### 🔹 **Data Flow and State Change**

| Type  | Read/Write Target | Description                                                 |
| ----- | ----------------- | ----------------------------------------------------------- |
| Read  | `users` table     | Check for existing user; verify created user.               |
| Write | `users` table     | Insert new user record.                                     |
| Audit | Log Event         | Records API request/response and service outcomes.          |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant TEST as "auth.e2e-spec.ts"
participant CLIENT as "Supertest"
participant CONTROLLER as "AuthController"
participant SVC as "AuthService"
participant BCRYPT as "BcryptService"
participant PRISMA as "PrismaService"
participant DB as "PostgreSQL DB"
activate TEST
TEST->>CLIENT: Send POST /auth/register
activate CLIENT
CLIENT->>CONTROLLER: HTTP POST Request
activate CONTROLLER
CONTROLLER->>SVC: call register(RegisterUserDto)
activate SVC
SVC->>PRISMA: findUnique(email)
activate PRISMA
PRISMA->>DB: SELECT * FROM "users"
activate DB
DB-->>PRISMA: Existing User | null
deactivate DB
PRISMA-->>SVC: Existing User | null
deactivate PRISMA
alt User already exists
    SVC-->>CONTROLLER: Throws ConflictException
    CONTROLLER-->>CLIENT: HTTP 409 Conflict
else User does not exist
    SVC->>BCRYPT: hashPassword(password)
    activate BCRYPT
    BCRYPT-->>SVC: Hashed password
    deactivate BCRYPT
    SVC->>PRISMA: create(User data with hash)
    activate PRISMA
    PRISMA->>DB: INSERT INTO "users"
    activate DB
    DB-->>PRISMA: User row
    deactivate DB
    PRISMA-->>SVC: Created User entity
    deactivate PRISMA
    SVC-->>CONTROLLER: Returns Created User
    CONTROLLER-->>CLIENT: HTTP 201 Created
end
deactivate SVC
deactivate CONTROLLER
CLIENT-->>TEST: HTTP Response
deactivate CLIENT
deactivate TEST
```

### 🔹 **Error and Exception Mapping**

| Scenario                 | Error Code               | HTTP Status | User Prompt                               |
| ------------------------ | ------------------------ | ----------- | ----------------------------------------- |
| Email Already Registered | ACCOUNT_EXISTS           | 409         | "This email is already registered."       |
| Invalid Input (password) | INVALID_INPUT            | 400         | "Password does not meet requirements."    |
| Invalid Input (email)    | INVALID_INPUT            | 400         | "Invalid email format."                   |
| Missing Required Fields  | INVALID_INPUT            | 400         | "Email and password are required."        |
| Internal Server Error    | INTERNAL_SERVER_ERROR    | 500         | "An unexpected error occurred."           |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: The tests assume HTTPS/TLS is in place for the actual deployment, but `Supertest` interacts directly with the HTTP server for testing.
*   **Authentication**: N/A for registration endpoint itself, as it's unauthenticated.
*   **Log Event Naming and Field Standards**: Tests should verify that the application logs events such as `HttpRequestReceived`, `UserRegistrationSuccess`, `UserRegistrationConflict`, `UserRegistrationValidationError` with relevant fields like IP, user-agent, email (for success/conflict), and error details.
*   **Metric Naming**: Not directly tested, but successful registrations could increment `auth_register_success_total` and failed attempts `auth_register_failure_total`.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a unique email and a valid password (per `DECISION-002`)
*   ✅ When a `POST` request is sent to `/auth/register`
*   ✅ Then the system responds with HTTP 201 and a User object (excluding password hash), and a new user record exists in the database with a hashed password.
*   ✅ Given an attempt to register with an email that already exists
*   ✅ When a `POST` request is sent to `/auth/register`
*   ✅ Then the system responds with HTTP 409 and an `ACCOUNT_EXISTS` error code.
*   ✅ Given a request with an invalid password (violating `DECISION-002`)
*   ✅ When a `POST` request is sent to `/auth/register`
*   ✅ Then the system responds with HTTP 400 and an `INVALID_INPUT` error code detailing the password requirements.
*   ✅ Given a request with an invalid email format or missing required fields
*   ✅ When a `POST` request is sent to `/auth/register`
*   ✅ Then the system responds with HTTP 400 and an `INVALID_INPUT` error code.

### 🔹 **Atomization Checklist**

| Dimension          | Pass or Fail | Description                                                        |
| ------------------ | ------------ | ------------------------------------------------------------------ |
| Single Responsibility | ✅            | Focuses on end-to-end behavior of the `/auth/register` endpoint.   |
| Independence       | ✅            | Clears database before each test run, ensuring isolation.          |
| Testability        | ✅            | The NestJS application is designed for e2e testing.                |
| Small Subset Testing | ✅            | Each test case covers a distinct scenario for the registration API. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/auth.e2e-spec.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **Task-ID**: TASK-SYS-CORE-USER-02-01

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S2

**Source SYS-ID**: SYS-CORE-USER-02

**Related UX-ID:** UX-002

**Related UI-ID:** N/A

**Task Name**: Backend: Create auth.controller with POST /auth/login endpoint

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: SYS-PLAT-BE-01

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   **API Endpoint**: Creation of `POST /auth/login` endpoint as per OpenAPI specification.
-   **Request Handling**: Defines the request DTO (`LoginUserDto`) for email and password.
-   **Service Integration**: Delegates authentication logic to `AuthService.login`.
-   **Response**: Returns an `accessToken` (JWT) on successful authentication.
-   **Error Handling**: Catches exceptions from `AuthService` (e.g., `UnauthorizedException` for invalid credentials) and maps them to appropriate HTTP responses (e.g., 401 Unauthorized).
-   **Input Validation**: Uses NestJS DTO validation for incoming request body (email format, password presence).
-   **Logging**: Logs API request and response events.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   **Input (Request Body)**: `LoginUserDto`
        ```typescript
        // Example LoginUserDto
        {
          "email": "user@example.com",
          "password": "StrongPass123!"
        }
        ```
    *   **Output (Success, HTTP 200)**: `AccessTokenDto`
        ```json
        {
          "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
        }
        ```
    *   **Output (Failure, HTTP 401)**: `Error` schema
        ```json
        {
          "errorCode": "E_AUTH_INVALID_CREDENTIALS",
          "message": "Incorrect email or password."
        }
        ```
*   **Decision point application**: No specific `DECISION-REF` applies directly to the *creation* of this controller, but the controller will leverage the `AuthService` which adheres to the password hashing (SYS-SEC-HASH-01) and JWT generation (SYS-SEC-AUTH-01) principles defined in the system backlog.
*   **Main Function/Class Design**
    *   `AuthController`: A NestJS controller responsible for handling authentication-related HTTP requests.
    *   `AuthService`: Injected into `AuthController` to perform the core login business logic.
    *   `LoginUserDto`: Data Transfer Object for validating incoming login request payloads.
    *   `AccessTokenDto`: Data Transfer Object for the successful login response.
*   **Code Location**: `apps/backend/src/modules/auth/auth.controller.ts`
*   **Call Chain**
    *   Client sends `POST /auth/login`.
    *   NestJS routing directs to `AuthController.login` method.
    *   `AuthController.login` calls `AuthService.login(email, password)`.
    *   `AuthService.login` performs user lookup, password comparison, and JWT generation (not part of this task, but assumed as `AuthService` capability).
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Controller layer should be thin, delegating heavy logic to services. Input validation happens early to prevent unnecessary processing.
    *   **Security**: The controller should not handle sensitive logic like password comparison or JWT signing directly. It relies on the `AuthService` for these secure operations. DTO validation (`class-validator`) protects against common injection attacks and ensures data integrity.
    *   **Logging**: Log incoming requests (method, path, IP), successful logins (user ID), and failed login attempts (email, reason). Use structured logging for easy analysis.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Controller Definition**:
    *   Create `AuthController` class in `auth.controller.ts`.
    *   Decorate the class with `@Controller('auth')`.
    *   Inject `AuthService` into the constructor.
2.  **Login Endpoint Definition**:
    *   Define a method `login` within `AuthController`.
    *   Decorate the method with `@Post('login')`.
    *   Add `@HttpCode(HttpStatus.OK)` decorator to ensure HTTP 200 is returned on success, as `POST` typically returns 201.
    *   Use `@Body()` decorator with `LoginUserDto` to automatically validate the request body.
3.  **LoginUserDto Definition**:
    *   Create `LoginUserDto` class in `auth.dto.ts` (or similar location).
    *   Decorate `email` property with `@IsEmail()` and `@IsNotEmpty()`.
    *   Decorate `password` property with `@IsString()` and `@IsNotEmpty()`.
4.  **AccessTokenDto Definition**:
    *   Create `AccessTokenDto` class for the response structure.
    *   Decorate `accessToken` property with `@IsString()` and `@IsNotEmpty()`.
5.  **Business Logic Delegation**:
    *   Inside the `login` method, call `this.authService.login(loginUserDto.email, loginUserDto.password)`.
    *   Handle the successful response by returning an `AccessTokenDto`.
    *   Implement an exception filter or use NestJS's built-in `ExceptionFilter` mechanism to catch `UnauthorizedException` (or similar custom exception from `AuthService`) and map it to an HTTP 401 response with the specified `E_AUTH_INVALID_CREDENTIALS` error code.
6.  **Logging**:
    *   Use an injected `LoggerService` to log the incoming `POST /auth/login` request.
    *   Log successful login events, including the authenticated user's ID.
    *   Log failed login attempts (e.g., with obfuscated email and the reason for failure).

### 🔹 **Data Flow and State Change**

| Type  | Read/Write Target | Description                                                 |
| ----- | ----------------- | ----------------------------------------------------------- |
| Read  | Request Body      | Client-provided email and password for authentication.      |
| Write | Response Body     | JWT `accessToken` on success, or error details on failure.  |
| Audit | Log Event         | Records login attempts, successful authentications, failures. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLIENT as "User Client (UX-002)"
participant API_GW as "API Gateway"
participant CONTROLLER as "AuthController"
participant SVC as "AuthService"
activate CLIENT
CLIENT->>API_GW: POST /auth/login (email, password)
activate API_GW
API_GW->>CONTROLLER: Forward Request
activate CONTROLLER
CONTROLLER->>CONTROLLER: Validate LoginUserDto
alt DTO validation fails
    CONTROLLER-->>API_GW: HTTP 400 Bad Request (Invalid Input)
else DTO validation passes
    CONTROLLER->>SVC: call login(email, password)
    activate SVC
    SVC-->>CONTROLLER: Returns { accessToken: JWT } | Throws UnauthorizedException
    deactivate SVC
    alt Login successful
        CONTROLLER-->>API_GW: HTTP 200 OK ({ accessToken: JWT })
    else Login failed
        CONTROLLER-->>API_GW: HTTP 401 Unauthorized (E_AUTH_INVALID_CREDENTIALS)
    end
end
deactivate CONTROLLER
API_GW-->>CLIENT: HTTP Response
deactivate API_GW
deactivate CLIENT
```

### 🔹 **Error and Exception Mapping**

| Scenario             | Error Code               | HTTP Status | User Prompt                               |
| -------------------- | ------------------------ | ----------- | ----------------------------------------- |
| Invalid Credentials  | E_AUTH_INVALID_CREDENTIALS | 401         | "Incorrect email or password."            |
| Invalid Input Format | INVALID_INPUT            | 400         | "Invalid email format or missing fields." |
| Internal Server Error | INTERNAL_SERVER_ERROR    | 500         | "An unexpected error occurred."           |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: All API communication for login MUST use HTTPS/TLS. The API Gateway will enforce this (SYS-INFRA-SEC-01).
*   **Authentication**: This endpoint is the entry point for authentication. Upon successful login, a JWT is issued.
*   **Log Event Naming and Field Standards**:
    *   `auth.login.request`: records incoming login request (email, IP, User-Agent).
    *   `auth.login.success`: records successful login (user ID, token expiration).
    *   `auth.login.failure`: records failed login attempts (email, reason, IP).
*   **Metric Naming**:
    *   `auth_login_attempts_total`: Counter for all login attempts.
    *   `auth_login_success_total`: Counter for successful logins.
    *   `auth_login_failure_total`: Counter for failed logins.
    *   `auth_login_duration_seconds`: Histogram for login response times.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a registered user with valid credentials
*   ✅ When a `POST` request is sent to `/auth/login` with correct email and password
*   ✅ Then the system responds with HTTP 200 and an `accessToken` (JWT).
*   ✅ Given an unregistered email or incorrect password
*   ✅ When a `POST` request is sent to `/auth/login` with invalid credentials
*   ✅ Then the system responds with HTTP 401 and an `E_AUTH_INVALID_CREDENTIALS` error code.
*   ✅ Given a request with an invalid email format or missing `email`/`password`
*   ✅ When a `POST` request is sent to `/auth/login`
*   ✅ Then the system responds with HTTP 400 and an `INVALID_INPUT` error code.
*   ✅ Given any login attempt
*   ✅ When a `POST` request is sent to `/auth/login`
*   ✅ Then appropriate logging events for request, success, or failure are recorded.

### 🔹 **Atomization Checklist**

| Dimension          | Pass or Fail | Description                                                        |
| ------------------ | ------------ | ------------------------------------------------------------------ |
| Single Responsibility | ✅            | `AuthController.login` is solely responsible for handling the `/auth/login` API route and delegating to `AuthService`. |
| Independence       | ✅            | The controller depends on `AuthService` through DI, but does not implement core auth logic itself. |
| Testability        | ✅            | Easy to unit test by mocking `AuthService` and verifying call patterns. |
| Small Subset Testing | ✅            | Focuses on the API surface and DTO validation.                     |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/auth.controller.ts
apps/backend/src/modules/auth/dto/login-user.dto.ts
apps/backend/src/modules/auth/dto/access-token.dto.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## 【Task Coverage Index (for AI Self-Check)】

| Task-ID                  | Output Count | Status          |
| ------------------------ | ------------ | --------------- |
| TASK-SYS-CORE-USER-01-05 | 1            | ✅ exactly one  |
| TASK-SYS-CORE-USER-01-06 | 1            | ✅ exactly one  |
| TASK-SYS-CORE-USER-02-01 | 1            | ✅ exactly one  |

<!-- impl-batch:TASK-SYS-CORE-USER-02-02::SYS-CORE-USER-02::UX-002::TASK-SYS-CORE-USER-02-03::SYS-CORE-USER-02::UX-002::TASK-SYS-CORE-USER-02-04::SYS-CORE-USER-02::UX-002 -->

## Task List Index Table

| Seq | Task-ID | Task Name |
| --- | ------- | --------- |
| 1 | TASK-SYS-CORE-USER-02-02 | Backend: Create and validate LoginUserDto for request body |
| 2 | TASK-SYS-CORE-USER-02-03 | Backend: Implement auth.service logic to validate credentials and generate JWT |
| 3 | TASK-SYS-CORE-USER-02-04 | Backend: Implement users.repository method to find user by email |

## **TASK-SYS-CORE-USER-02-02**: Backend: Create and validate LoginUserDto for request body

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S2 User Login

**Source SYS-ID**: SYS-CORE-USER-02

**Related UX-ID:** UX-002

**Related UI-ID:** N/A

**Task Name**: Backend: Create and validate LoginUserDto for request body

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-02-01 (Assuming previous task was creating AuthController skeleton)

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: Email format, password presence.
- Exceptions: Invalid DTO structure handled by NestJS `ValidationPipe`.
- API/Protocol: `POST /auth/login` request body.
- Database Changes: Not Covered
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: N/A
- Observability: Implicitly handled by `ValidationPipe` for bad requests.
- Performance Considerations: Low overhead, standard validation.
- Non-Functional: Internationalization (validation error messages).

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `LoginUserDto` (email: string, password: string)
        ```typescript
        // Example Request Body
        {
          "email": "user@example.com",
          "password": "StrongPass123!"
        }
        ```
    *   Output: Validated `LoginUserDto` instance.
*   **Decision point application**: N/A for this task.
*   **Main Function/Class Design**
    *   `LoginUserDto` class will define the structure and validation rules for the login request body.
    *   It will utilize NestJS `class-validator` decorators.
*   **Code Location (by Monorepo directory: apps/api/core/infra, etc.)**
    *   `apps/backend/src/modules/auth/dto/login-user.dto.ts`
*   **Call Chain**
    *   `Auth.Controller` receives request -> `ValidationPipe` applies `LoginUserDto` validation -> `Auth.Service` receives validated DTO.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: `class-validator` is optimized for performance.
    *   **Security**: Ensures only expected and valid data types/formats are passed to the service layer, preventing basic injection attempts via malformed inputs.
    *   **Logging**: `ValidationPipe` automatically logs validation errors at a debug/verbose level.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling (Controller or Route)**: The `AuthController` will define the `/auth/login` endpoint with `@Body()` decorator using `LoginUserDto`.
2.  **Business Logic (Service Methods + Dependent Capability Calls)**: N/A, this task focuses on DTO definition.
3.  **Data Access (Prisma Models and Query Methods)**: N/A.
4.  **Error and Exception Handling**: NestJS `ValidationPipe` will automatically catch validation errors and return `HTTP Status 400 Bad Request` with detailed error messages.
5.  **Logging and Metrics**: Default NestJS logging will capture 400 errors.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| --- | ----------------- | ----------- |
| Read | Request Body      | Raw JSON input from client. |
| Write | N/A               | No state changes at this stage. |
| Cache | N/A               | N/A         |
| Audit | Log Event         | `auth_login_request_received`, `auth_login_validation_failed` (if validation fails). |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant CLIENT as "Client App"
participant AUTH_CONTROLLER as "auth.controller.ts"
participant VALIDATION_PIPE as "ValidationPipe"
participant AUTH_SERVICE as "auth.service.ts"

CLIENT->>AUTH_CONTROLLER: POST /auth/login (raw body)
activate AUTH_CONTROLLER
AUTH_CONTROLLER->>VALIDATION_PIPE: Apply LoginUserDto validation
activate VALIDATION_PIPE
alt Validation Success
VALIDATION_PIPE-->>AUTH_CONTROLLER: Validated LoginUserDto
AUTH_CONTROLLER->>AUTH_SERVICE: Call login method
deactivate VALIDATION_PIPE
else Validation Failure
VALIDATION_PIPE-->>AUTH_CONTROLLER: HTTP 400 Error response
deactivate VALIDATION_PIPE
AUTH_CONTROLLER-->>CLIENT: HTTP 400 Bad Request
end
deactivate AUTH_CONTROLLER
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Missing Email | BAD_REQUEST | 400         | "Email is required." |
| Invalid Email Format | BAD_REQUEST | 400         | "Email must be a valid email address." |
| Missing Password | BAD_REQUEST | 400         | "Password is required." |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: Assumed HTTPS/TLS is handled at API Gateway/Load Balancer.
*   **Authentication**: N/A at DTO level.
*   **Log Event Naming and Field Standards**: `auth_login_dto_validation_error` with fields `validationErrors`, `timestamp`, `correlationId`.
*   **Metric Naming**: `auth_login_validation_attempts_total`, `auth_login_validation_errors_total`.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given an API request to `POST /auth/login`
*   ✅ When the request body contains a valid email and password
*   ✅ Then `LoginUserDto` should successfully validate the input.
*   ✅ Given an API request to `POST /auth/login`
*   ✅ When the request body contains an invalid email format (e.g., "invalid-email")
*   ✅ Then NestJS `ValidationPipe` should return a 400 Bad Request with an appropriate error message.
*   ✅ Given an API request to `POST /auth/login`
*   ✅ When the request body is missing the `email` field
*   ✅ Then NestJS `ValidationPipe` should return a 400 Bad Request with an appropriate error message.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅           | The DTO is solely responsible for defining the structure and validation rules for the login request body. |
| Independence | ✅           | The DTO class can be used independently without direct dependencies on services or controllers. |
| Testability | ✅           | Can be unit tested by instantiating and validating using `class-validator` functions. |
| Small Subset Testing | ✅           | Focuses only on data structure and validation. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/dto/login-user.dto.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **TASK-SYS-CORE-USER-02-03**: Backend: Implement auth.service logic to validate credentials and generate JWT

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S2 User Login

**Source SYS-ID**: SYS-CORE-USER-02

**Related UX-ID:** UX-002

**Related UI-ID:** N/A

**Task Name**: Backend: Implement auth.service logic to validate credentials and generate JWT

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-02-02, SYS-SEC-AUTH-01, SYS-SEC-HASH-01, TASK-SYS-CORE-USER-02-04

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: Accepts validated `LoginUserDto`.
- Exceptions: Invalid credentials (email/password mismatch) -> 401. User not found -> 401.
- API/Protocol: Called by `AuthController`. Returns JWT on success.
- Database Changes: Not directly, but relies on `UsersService` to read user data.
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: Correct email/password combination.
- Observability: Logs login attempts, success, and failure reasons.
- Performance Considerations: Hashing comparison and JWT generation should be fast.
- Non-Functional: Security (bcrypt, JWT signing).

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `LoginUserDto` (from `TASK-SYS-CORE-USER-02-02`)
        ```typescript
        // Example LoginUserDto
        {
          "email": "user@example.com",
          "password": "StrongPass123!"
        }
        ```
    *   Output: `accessToken: string` (JWT)
        ```typescript
        // Example Output
        {
          "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
        }
        ```
*   **Decision point application**: N/A for this task.
*   **Main Function/Class Design**
    *   `AuthService.login` method:
        1.  Receives validated `LoginUserDto`.
        2.  Calls `UsersService.findUserByEmail` (from `TASK-SYS-CORE-USER-02-04`).
        3.  If user found, compares provided password with `password_hash` using `bcrypt.compare`.
        4.  If passwords match, generates a JWT using `JwtService`.
        5.  Returns the JWT.
*   **Code Location (by Monorepo directory: apps/api/core/infra, etc.)**
    *   `apps/backend/src/modules/auth/auth.service.ts`
*   **Call Chain**
    *   `AuthController` -> `AuthService.login` -> `UsersService.findUserByEmail` -> `bcrypt.compare` -> `JwtService.sign`
*   **Performance/Security/Logging Considerations**
    *   **Performance**: `bcrypt.compare` is computationally intensive but necessary for security. JWT generation is fast. Overall API response time should remain <200ms as per NFR.
    *   **Security**: `bcrypt` for password comparison (SYS-SEC-HASH-01). JWT signing for secure token generation (SYS-SEC-AUTH-01).
    *   **Logging**: Log `auth_login_attempt` (email, status: success/failure), `auth_login_success`, `auth_login_failure` (reason: user not found, invalid password).

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling (Controller or Route)**: `AuthController` calls `AuthService.login`.
2.  **Business Logic (Service Methods + Dependent Capability Calls)**
    *   Inject `UsersService` and `JwtService` into `AuthService`.
    *   `AuthService.login(email, password)` method:
        *   Call `this.usersService.findUserByEmail(email)`.
        *   If user is null or undefined, throw `UnauthorizedException` (e.g., `E_AUTH_INVALID_CREDENTIALS`).
        *   Use `bcrypt.compare(password, user.password_hash)` to validate.
        *   If `bcrypt.compare` returns `false`, throw `UnauthorizedException`.
        *   If valid, create a JWT payload (e.g., `{ sub: user.id, email: user.email }`).
        *   Sign the payload using `this.jwtService.sign(payload)`.
        *   Return `{ accessToken: token }`.
3.  **Data Access (Prisma Models and Query Methods)**: `AuthService` delegates user lookup to `UsersService` (which uses Prisma).
4.  **Error and Exception Handling**:
    *   `UnauthorizedException` for invalid credentials, caught by global exception filter, resulting in `HTTP Status 401`.
    *   Log detailed error reasons internally for auditing.
5.  **Logging and Metrics**:
    *   `logger.log('info', 'Login attempt', { email, status: 'pending' })`.
    *   `logger.log('info', 'Login success', { userId: user.id, email })`.
    *   `logger.warn('warn', 'Login failure', { email, reason: 'invalid_credentials' })`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| --- | ----------------- | ----------- |
| Read | `users` table     | Query user by email to retrieve `password_hash`. |
| Write | N/A               | No direct writes by `AuthService` in this login flow. |
| Cache | N/A               | Token is returned, no server-side cache for this specific flow. |
| Audit | Log Event         | `auth_login_attempt`, `auth_login_success`, `auth_login_failure`. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant AUTH_CONTROLLER as "auth.controller.ts"
participant AUTH_SERVICE as "auth.service.ts"
participant USERS_SERVICE as "users.service.ts"
participant BCRYPT as "bcrypt"
participant JWT_SERVICE as "JwtService"
participant DB as "PostgreSQL (Prisma)"

AUTH_CONTROLLER->>AUTH_SERVICE: Call login(LoginUserDto)
activate AUTH_SERVICE
AUTH_SERVICE->>USERS_SERVICE: findUserByEmail(email)
activate USERS_SERVICE
USERS_SERVICE->>DB: SELECT id, email, password_hash FROM users WHERE email=?
activate DB
DB-->>USERS_SERVICE: User data / null
deactivate DB
USERS_SERVICE-->>AUTH_SERVICE: User data / null
deactivate USERS_SERVICE

alt User not found
AUTH_SERVICE-->>AUTH_CONTROLLER: Throw UnauthorizedException
else User found
AUTH_SERVICE->>BCRYPT: compare(password, user.password_hash)
activate BCRYPT
BCRYPT-->>AUTH_SERVICE: Is match (boolean)
deactivate BCRYPT

alt Passwords do not match
AUTH_SERVICE-->>AUTH_CONTROLLER: Throw UnauthorizedException
else Passwords match
AUTH_SERVICE->>JWT_SERVICE: sign({ sub: user.id, email: user.email })
activate JWT_SERVICE
JWT_SERVICE-->>AUTH_SERVICE: accessToken (JWT)
deactivate JWT_SERVICE
AUTH_SERVICE-->>AUTH_CONTROLLER: Return { accessToken }
end
end
deactivate AUTH_SERVICE
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Invalid Credentials | E_AUTH_INVALID_CREDENTIALS | 401         | "Incorrect email or password." |
| Internal Server Error | E_INTERNAL_SERVER_ERROR | 500         | "An unexpected error occurred. Please try again." |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: Assumed HTTPS/TLS is handled at API Gateway/Load Balancer.
*   **Authentication**: JWTs are generated with configurable secret/private key (SYS-SEC-AUTH-01). Password hashing with bcrypt (SYS-SEC-HASH-01).
*   **Log Event Naming and Field Standards**:
    *   `auth_login_attempt`: `{ email, correlationId }`
    *   `auth_login_success`: `{ userId, email, correlationId, durationMs }`
    *   `auth_login_failure`: `{ email, reason, correlationId, durationMs }`
*   **Metric Naming**:
    *   `auth_login_total`: Counter for all login attempts.
    *   `auth_login_success_total`: Counter for successful logins.
    *   `auth_login_failure_total`: Counter for failed logins (with `reason` label).
    *   `auth_login_duration_ms`: Histogram for login processing time.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a valid `LoginUserDto`
*   ✅ When `AuthService.login` is called with correct email and password
*   ✅ Then it should return an object containing a valid JWT accessToken.
*   ✅ Given a `LoginUserDto` with a non-existent email
*   ✅ When `AuthService.login` is called
*   ✅ Then it should throw an `UnauthorizedException` (e.g., 'E_AUTH_INVALID_CREDENTIALS').
*   ✅ Given a `LoginUserDto` with an existing email but incorrect password
*   ✅ When `AuthService.login` is called
*   ✅ Then it should throw an `UnauthorizedException` (e.g., 'E_AUTH_INVALID_CREDENTIALS').
*   ✅ Given a valid `LoginUserDto`
*   ✅ When `AuthService.login` is called
*   ✅ Then a `auth_login_success` log entry should be created.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅           | `AuthService.login` handles the core business logic of authentication and token generation. It delegates data access and hashing to dedicated services. |
| Independence | ✅           | It relies on `UsersService` and `JwtService` but can be tested by mocking these dependencies. |
| Testability | ✅           | Highly testable with mocked `UsersService`, `JwtService`, and `bcrypt` utility. |
| Small Subset Testing | ✅           | Focuses on the credential validation and JWT issuance logic. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/auth.service.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## **TASK-SYS-CORE-USER-02-04**: Backend: Implement users.repository method to find user by email

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S2 User Login

**Source SYS-ID**: SYS-CORE-USER-02

**Related UX-ID:** UX-002

**Related UI-ID:** N/A

**Task Name**: Backend: Implement users.repository method to find user by email

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-02-03, SYS-PLAT-DB-01

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Input Validation: Accepts a string email.
- Exceptions: Database errors (e.g., connection issues) -> 500. User not found returns null.
- API/Protocol: Internal method, called by `AuthService`.
- Database Changes: Reads from `users` table.
- UI/Components: N/A
- Interaction Logic: N/A
- Business Boundary Condition: Email string must be provided.
- Observability: Logs database queries, errors.
- Performance Considerations: Efficient indexed lookup on `email` field.
- Non-Functional: Database robustness, error handling.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `email: string`
        ```typescript
        // Example Input
        "user@example.com"
        ```
    *   Output: `User` object (Prisma `User` model) or `null` if not found.
        ```typescript
        // Example Output (partial User object)
        {
          "id": 1,
          "email": "user@example.com",
          "password_hash": "$2b$10$..."
          // ... other user fields
        }
        ```
*   **Decision point application**: N/A for this task.
*   **Main Function/Class Design**
    *   `UsersService.findUserByEmail` method (acting as a repository method for now, or could be a dedicated `UsersRepository`).
    *   Uses Prisma client to query the `users` table.
*   **Code Location (by Monorepo directory: apps/api/core/infra, etc.)**
    *   `apps/backend/src/modules/users/users.service.ts`
    *   `apps/backend/src/prisma/schema.prisma` (defines `User` model)
*   **Call Chain**
    *   `AuthService` -> `UsersService.findUserByEmail` -> `PrismaClient` -> PostgreSQL.
*   **Performance/Security/Logging Considerations**
    *   **Performance**: Utilizes `idx_users_email` index for fast lookups. Should be very quick (<10ms).
    *   **Security**: Prisma prevents SQL injection.
    *   **Logging**: Log database query attempts, success, and errors. Ensure sensitive data like `password_hash` is not logged directly.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Request Handling (Controller or Route)**: N/A, this is an internal service method.
2.  **Business Logic (Service Methods + Dependent Capability Calls)**: `UsersService.findUserByEmail` will be called by `AuthService`. It directly performs data access.
3.  **Data Access (Prisma Models and Query Methods)**
    *   Inject `PrismaService` into `UsersService`.
    *   `UsersService.findUserByEmail(email: string)` method:
        *   `return this.prisma.user.findUnique({ where: { email } });`
4.  **Error and Exception Handling**:
    *   Prisma will throw exceptions for database connection issues or other fundamental errors. These should be caught by a global exception filter and converted to `HTTP Status 500 Internal Server Error`.
    *   If no user is found, Prisma `findUnique` returns `null`, which is then handled by `AuthService`.
5.  **Logging and Metrics**:
    *   `logger.debug('debug', 'Querying user by email', { email })`.
    *   `logger.error('error', 'Database error finding user', { email, error })`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| --- | ----------------- | ----------- |
| Read | `users` table     | Select user record where `email` matches. |
| Write | N/A               | No writes.  |
| Cache | N/A               | No caching implemented at this layer for `findUnique` by email. |
| Audit | Log Event         | `db_user_find_by_email_query`, `db_user_find_by_email_success`, `db_user_find_by_email_failure`. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant AUTH_SERVICE as "auth.service.ts"
participant USERS_SERVICE as "users.service.ts"
participant PRISMA_SERVICE as "prisma.service.ts"
participant DB as "PostgreSQL (Prisma)"

AUTH_SERVICE->>USERS_SERVICE: findUserByEmail(email)
activate USERS_SERVICE
USERS_SERVICE->>PRISMA_SERVICE: Call prisma.user.findUnique({ where: { email } })
activate PRISMA_SERVICE
PRISMA_SERVICE->>DB: SELECT id, email, password_hash FROM "users" WHERE email=$1
activate DB
DB-->>PRISMA_SERVICE: User record / null
deactivate DB
PRISMA_SERVICE-->>USERS_SERVICE: User record / null
deactivate PRISMA_SERVICE
USERS_SERVICE-->>AUTH_SERVICE: User record / null
deactivate USERS_SERVICE
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| -------- | ---------- | ----------- | ----------- |
| Database Connection Error | E_DB_CONNECTION_FAILED | 500         | "System is currently unavailable. Please try again later." |
| Database Query Error | E_DB_QUERY_FAILED | 500         | "An internal database error occurred." |

### 🔹 **Security and Observability Hooks**

*   **Transport Security**: Database connection is encrypted (e.g., via RDS TLS).
*   **Authentication**: N/A, internal method.
*   **Log Event Naming and Field Standards**:
    *   `db_user_find_by_email_start`: `{ email, correlationId }`
    *   `db_user_find_by_email_success`: `{ email, userId: user?.id, correlationId, durationMs }`
    *   `db_user_find_by_email_failure`: `{ email, error, correlationId, durationMs }`
*   **Metric Naming**:
    *   `db_user_find_by_email_total`: Counter for all attempts.
    *   `db_user_find_by_email_duration_ms`: Histogram for query duration.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given an email of an existing user
*   ✅ When `UsersService.findUserByEmail` is called with that email
*   ✅ Then it should return the corresponding `User` object (including `password_hash`).
*   ✅ Given an email of a non-existent user
*   ✅ When `UsersService.findUserByEmail` is called with that email
*   ✅ Then it should return `null`.
*   ✅ Given a database connection issue
*   ✅ When `UsersService.findUserByEmail` is called
*   ✅ Then it should propagate the database error (which will be handled by the global exception filter).

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| --------- | ------------ | ----------- |
| Single Responsibility | ✅           | This method is solely responsible for querying a user by email from the database. |
| Independence | ✅           | It depends only on `PrismaService` which is a fundamental data access layer. |
| Testability | ✅           | Highly testable by mocking `PrismaService` and its `user.findUnique` method. |
| Small Subset Testing | ✅           | Focuses only on the database read operation for a specific entity and field. |

### 🔹 **Code Location**

```
apps/backend/src/modules/users/users.service.ts
apps/backend/src/prisma/schema.prisma
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added

---

## Task Coverage Index (for AI Self-Check)

| Task-ID | Output Count | Status |
| --- | ------------ | ------------- |
| TASK-SYS-CORE-USER-02-02 | 1 | ✅ exactly one |
| TASK-SYS-CORE-USER-02-03 | 1 | ✅ exactly one |
| TASK-SYS-CORE-USER-02-04 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-CORE-USER-02-05::SYS-CORE-USER-02::UX-002::TASK-SYS-CORE-USER-02-06::SYS-CORE-USER-02::UX-002::TASK-SYS-CORE-PROJ-01-01::SYS-CORE-PROJ-01::[N/A] -->

## **Task-ID**: TASK-SYS-CORE-USER-02-05

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S2

**Source SYS-ID**: SYS-CORE-USER-02

**Related UX-ID**: UX-002

**Related UI-ID**: N/A

**Task Name**: Backend: Write unit tests for auth.service login logic

**Task Type**: Backend-Test

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-02-03

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input)**: N/A

### **Coverage**:

- Test `AuthService.login` for successful authentication.
- Test `AuthService.login` for invalid credentials (incorrect password).
- Test `AuthService.login` for a non-existent user.
- Verify that `UserService.findByEmail` is called with the correct email.
- Verify that `bcrypt.compare` (or equivalent password hashing check) is called with the correct plain password and hash.
- Verify that `JwtService.sign` is called with the correct user payload to generate a token.
- Ensure `UnauthorizedException` is thrown for failed login attempts.
- Observability: No direct logging in unit tests; focused on service logic correctness.

### 🔹 UI_SPEC_CONSUMPTION

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
| Spec Section (from UI-SPEC-REF) | Implementation Unit (file/module) | Responsibility | Notes |
| --- | --- | --- | --- |
| N/A | N/A | N/A | This is a backend task, UI_SPEC_CONSUMPTION is not applicable. |

**Style Carryover Strategy**
- N/A

**UI Parity Checklist (Acceptance Gate)**
- N/A

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `{ email: string, password: string }` e.g., `{ email: "test@example.com", password: "Password123!" }`
    *   Output (Success): `{ accessToken: string }` e.g., `{ accessToken: "eyJhbGciOiJIUzI1Ni..." }`
    *   Output (Failure): `UnauthorizedException`
*   **Decision point application**: No specific `DECISION-REF` applies directly to this unit testing task. The tests will validate the login logic, which is expected to conform to `DECISION-002` (password strength checked during registration, not login) and `SYS-SEC-HASH-01` (bcrypt usage).
*   **Main Function/Class Design**
    *   `AuthService`: The service under test, responsible for user authentication and JWT generation.
    *   Mocks: `UserService` (to simulate user retrieval) and `JwtService` (to simulate token signing).
*   Code Location: `apps/backend/src/modules/auth/auth.service.spec.ts`
*   **Call Chain**: `AuthService.login` -> `UserService.findByEmail` (mocked) -> `bcrypt.compare` (mocked) -> `JwtService.sign` (mocked).
*   **Performance/Security/Logging Considerations**
    *   Performance: Unit tests should run quickly. Mocking external services ensures this.
    *   Security: Tests verify the correct application of password hashing comparison and JWT token creation logic.
    *   Logging: Unit tests typically do not perform logging but ensure the service's logic is sound, which indirectly contributes to correct logging in production.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Test Setup**:
    *   Use `Test.createTestingModule` to instantiate `AuthService` and provide mocked dependencies for `UserService` and `JwtService`.
    *   Mock `UserService.findByEmail` to return a `User` object or `null` as needed.
    *   Mock `bcrypt.compare` to return `true` or `false` based on the test scenario.
    *   Mock `JwtService.sign` to return a dummy JWT token.
2.  **Test Case 1: Successful Login**:
    *   Call `AuthService.login` with valid email and password.
    *   Assert that `UserService.findByEmail`, `bcrypt.compare`, and `JwtService.sign` are called once with expected arguments.
    *   Assert that the returned object matches `{ accessToken: 'mockToken' }`.
3.  **Test Case 2: Incorrect Password**:
    *   Mock `UserService.findByEmail` to return a user.
    *   Mock `bcrypt.compare` to return `false`.
    *   Call `AuthService.login` with a valid email and incorrect password.
    *   Assert that `UnauthorizedException` is thrown.
4.  **Test Case 3: User Not Found**:
    *   Mock `UserService.findByEmail` to return `null`.
    *   Call `AuthService.login` with a non-existent email.
    *   Assert that `UnauthorizedException` is thrown.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | `UserService` (mock) | Simulates reading user data by email. |
| Read | Password (mock) | Simulates password hash comparison. |
| Write | JWT (mock) | Simulates JWT token generation. |
| Audit | Test logs | Records test execution and results. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant TEST as "auth.service.spec.ts"
participant AUTH_SVC as "AuthService"
participant USER_SVC as "UserService (Mock)"
participant BCRYPT as "bcrypt (Mock)"
participant JWT_SVC as "JwtService (Mock)"

TEST->>AUTH_SVC: call login(credentials)
activate AUTH_SVC
AUTH_SVC->>USER_SVC: findByEmail(email)
activate USER_SVC
USER_SVC-->>AUTH_SVC: return User object or null
deactivate USER_SVC

alt User found and password matches
AUTH_SVC->>BCRYPT: compare(password, hash)
activate BCRYPT
BCRYPT-->>AUTH_SVC: return true
deactivate BCRYPT
AUTH_SVC->>JWT_SVC: sign(payload)
activate JWT_SVC
JWT_SVC-->>AUTH_SVC: return accessToken
deactivate JWT_SVC
AUTH_SVC-->>TEST: return { accessToken }
else User not found or password mismatch
AUTH_SVC-->>TEST: throw UnauthorizedException
end
deactivate AUTH_SVC
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Incorrect Password | E_AUTH_INVALID_CREDENTIALS | 401 | Incorrect email or password. |
| User Not Found | E_AUTH_INVALID_CREDENTIALS | 401 | Incorrect email or password. |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): N/A (unit tests)
*   Authentication (JWT Verification Process): Unit tests ensure `AuthService` correctly signs JWTs and integrates with password hashing.
*   Log Event Naming and Field Standards: N/A for unit tests.
*   Metric Naming: N/A for unit tests.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given an existing user with correct credentials, When `AuthService.login` is called, Then it should return an access token.
*   ✅ Given an existing user with an incorrect password, When `AuthService.login` is called, Then it should throw an `UnauthorizedException`.
*   ✅ Given a non-existent email, When `AuthService.login` is called, Then it should throw an `UnauthorizedException`.
*   ✅ Given valid login, When `AuthService.login` is called, Then `UserService.findByEmail` and `JwtService.sign` are called with appropriate arguments.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Tests focus solely on `AuthService.login` method logic. |
| Independence | ✅ | Each test case is independent and doesn't rely on the state of other tests. |
| Testability | ✅ | Dependencies are mocked, allowing isolated testing of `AuthService`. |
| Small Subset Testing | ✅ | Tests cover specific branches and conditions within the login logic. |

### 🔹 **Code Location**

```
apps/backend/src/modules/auth/auth.service.spec.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **Task-ID**: TASK-SYS-CORE-USER-02-06

**Related Epic**: User & Account Management

**Related Story**: EPIC-000-S2

**Source SYS-ID**: SYS-CORE-USER-02

**Related UX-ID**: UX-002

**Related UI-ID**: N/A

**Task Name**: Backend: Write integration test for the POST /auth/login endpoint

**Task Type**: Backend-Test

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-USER-02-04

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input)**: N/A

### **Coverage**:

- Test `POST /auth/login` endpoint for successful user authentication.
- Verify that a valid JWT `accessToken` is returned upon successful login (200 OK).
- Test `POST /auth/login` for invalid credentials (e.g., wrong password, non-existent email), expecting a 401 Unauthorized response.
- Test `POST /auth/login` for invalid request body (e.g., missing email or password), expecting a 400 Bad Request response.
- Ensure the integration between `AuthController`, `AuthService`, and `UserService` (with mocked database interaction) works as expected.
- Observability: No direct logging in integration tests; verifies API contract.

### 🔹 UI_SPEC_CONSUMPTION

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
| Spec Section (from UI-SPEC-REF) | Implementation Unit (file/module) | Responsibility | Notes |
| --- | --- | --- | --- |
| N/A | N/A | N/A | This is a backend task, UI_SPEC_CONSUMPTION is not applicable. |

**Style Carryover Strategy**
- N/A

**UI Parity Checklist (Acceptance Gate)**
- N/A

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Request: `POST /auth/login`, Body: `{ email: "user@example.com", password: "Password123!" }`
    *   Response (Success 200): `{ "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }`
    *   Response (Failure 401): `{ "statusCode": 401, "message": "Incorrect email or password.", "error": "Unauthorized" }`
    *   Response (Failure 400): `{ "statusCode": 400, "message": ["email should not be empty"], "error": "Bad Request" }` (due to NestJS validation pipes)
*   **Decision point application**: No specific `DECISION-REF` applies directly to this integration testing task. The tests will validate the endpoint's behavior based on existing login logic and input validation rules.
*   **Main Function/Class Design**
    *   `AuthModule`: The module containing `AuthController` and `AuthService`.
    *   `TestingApp`: A NestJS test application instance created using `Test.createTestingModule`.
    *   `supertest`: HTTP client for making requests to the test application.
    *   Mocks: `PrismaService` (to prevent actual database calls and control test data).
*   Code Location: `apps/backend/test/auth.e2e-spec.ts`
*   **Call Chain**: `supertest` -> `AuthController` -> `AuthService` -> `UserService` (uses mocked Prisma) -> `JwtService`.
*   **Performance/Security/Logging Considerations**
    *   Performance: Using mocked `PrismaService` speeds up tests by avoiding actual database I/O.
    *   Security: Tests verify that only valid credentials result in a successful login and JWT issuance, ensuring the endpoint's security mechanisms are functional.
    *   Logging: Integration tests verify that the endpoint responds correctly to various inputs, implying robust handling, but do not directly test logging infrastructure.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Test Setup (`beforeAll`)**:
    *   Create a NestJS `TestingModule` for `AuthModule`.
    *   Provide a mock `PrismaService` (e.g., using `jest-mock-extended`) to control database interactions.
    *   Initialize the test application and get `supertest` instance.
    *   Before each test, clear and reset mock calls (`beforeEach`).
    *   (Optional but recommended for consistency) Create a dummy user in the mocked `PrismaService` for login tests, ensuring their password is pre-hashed correctly using `bcrypt.hash`.
2.  **Test Case 1: Successful Login**:
    *   Mock `prisma.user.findUnique` to return a user with a pre-hashed password.
    *   Use `supertest` to `POST /auth/login` with correct credentials.
    *   Assert HTTP status is 200 OK.
    *   Assert response body contains `accessToken` (and that it's a string).
3.  **Test Case 2: Incorrect Password**:
    *   Mock `prisma.user.findUnique` to return a user.
    *   Use `supertest` to `POST /auth/login` with an incorrect password.
    *   Assert HTTP status is 401 Unauthorized.
    *   Assert response body contains the expected error message (`"Incorrect email or password."`).
4.  **Test Case 3: Non-existent User**:
    *   Mock `prisma.user.findUnique` to return `null`.
    *   Use `supertest` to `POST /auth/login` with a non-existent email.
    *   Assert HTTP status is 401 Unauthorized.
    *   Assert response body contains the expected error message.
5.  **Test Case 4: Invalid Request Body (e.g., missing email)**:
    *   Use `supertest` to `POST /auth/login` with a request body like `{ password: "password" }`.
    *   Assert HTTP status is 400 Bad Request.
    *   Assert response body contains validation errors.
6.  **Test Teardown (`afterAll`)**:
    *   Close the test application.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | `PrismaService` (mock) | Simulates fetching user details from the database. |
| Write | N/A | Login is a read-only operation from a data perspective. |
| Cache | N/A | Not directly involved in this test. |
| Audit | N/A | Test focuses on functional API response, not audit logging. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant TEST_RUNNER as "e2e-spec.ts"
participant HTTP_CLIENT as "Supertest"
participant AUTH_CTRL as "AuthController"
participant AUTH_SVC as "AuthService"
participant USER_SVC as "UserService"
participant PRISMA_MOCK as "PrismaService (Mock)"
participant BCRYPT_LIB as "bcrypt"
participant JWT_SVC as "JwtService"

TEST_RUNNER->>HTTP_CLIENT: POST /auth/login
activate HTTP_CLIENT
HTTP_CLIENT->>AUTH_CTRL: Request with credentials
activate AUTH_CTRL
AUTH_CTRL->>AUTH_SVC: call login(credentials)
activate AUTH_SVC
AUTH_SVC->>USER_SVC: call findByEmail(email)
activate USER_SVC
USER_SVC->>PRISMA_MOCK: user.findUnique(email)
activate PRISMA_MOCK
PRISMA_MOCK-->>USER_SVC: return User (mocked)
deactivate PRISMA_MOCK
USER_SVC-->>AUTH_SVC: return User
deactivate USER_SVC

alt User found and password matches
AUTH_SVC->>BCRYPT_LIB: compare(password, hash)
activate BCRYPT_LIB
BCRYPT_LIB-->>AUTH_SVC: return true
deactivate BCRYPT_LIB
AUTH_SVC->>JWT_SVC: sign(payload)
activate JWT_SVC
JWT_SVC-->>AUTH_SVC: return accessToken
deactivate JWT_SVC
AUTH_SVC-->>AUTH_CTRL: return { accessToken }
deactivate AUTH_SVC
AUTH_CTRL-->>HTTP_CLIENT: 200 OK, { accessToken }
else User not found or password mismatch
AUTH_SVC-->>AUTH_CTRL: throw UnauthorizedException
deactivate AUTH_SVC
AUTH_CTRL-->>HTTP_CLIENT: 401 Unauthorized
end
deactivate AUTH_CTRL
HTTP_CLIENT-->>TEST_RUNNER: receive response
deactivate HTTP_CLIENT
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Invalid Request Body | INVALID_INPUT_FORMAT | 400 | Please check your input. |
| Incorrect Password | E_AUTH_INVALID_CREDENTIALS | 401 | Incorrect email or password. |
| User Not Found | E_AUTH_INVALID_CREDENTIALS | 401 | Incorrect email or password. |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): This test assumes HTTPS is configured at the gateway level.
*   Authentication (JWT Verification Process): This test verifies the endpoint successfully issues a JWT upon valid authentication.
*   Log Event Naming and Field Standards: N/A for test.
*   Metric Naming: N/A for test.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a mocked user in the database, When a POST request to `/auth/login` is made with correct credentials, Then the API should respond with 200 OK and an access token.
*   ✅ Given a mocked user in the database, When a POST request to `/auth/login` is made with an incorrect password, Then the API should respond with 401 Unauthorized.
*   ✅ Given a non-existent user email, When a POST request to `/auth/login` is made, Then the API should respond with 401 Unauthorized.
*   ✅ Given an invalid request body (e.g., missing email), When a POST request to `/auth/login` is made, Then the API should respond with 400 Bad Request.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Tests focus on the `/auth/login` endpoint's behavior. |
| Independence | ✅ | Each test case can run independently due to mock setup. |
| Testability | ✅ | The endpoint is tested by making HTTP requests to a test instance of the app. |
| Small Subset Testing | ✅ | Covers specific interaction flows of the API endpoint. |

### 🔹 **Code Location**

```
apps/backend/test/auth.e2e-spec.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **Task-ID**: TASK-SYS-CORE-PROJ-01-01

**Related Epic**: 3D Interactive Design Core

**Related Story**: EPIC-001-S1, EPIC-006-S4

**Source SYS-ID**: SYS-CORE-PROJ-01

**Related UX-ID**: N/A

**Related UI-ID**: N/A

**Task Name**: Backend: Add projects and project_members tables to Prisma schema

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: SYS-PLAT-DB-01

**DECISION-REF**: N/A

**UI-SPEC-REF (Static HTML, inherit from input)**: N/A

### **Coverage**:

- Define `Project` model in `schema.prisma` mapping to the `projects` table.
- Define `ProjectMember` model in `schema.prisma` mapping to the `project_members` table.
- Define an `enum` for `ProjectMemberRole` (`viewer`, `editor`, `admin`).
- Establish `Project` to `User` (owner) one-to-many relationship with `onDelete: Restrict`.
- Establish `ProjectMember` to `Project` many-to-one relationship with `onDelete: Cascade`.
- Establish `ProjectMember` to `User` many-to-one relationship with `onDelete: Cascade`.
- Add `createdAt` and `updatedAt` fields with default values for `Project`.
- Add `createdAt` field with a default value for `ProjectMember`.
- Ensure primary keys and unique constraints are defined as per DDL.
- Generate a new Prisma migration script.

### 🔹 UI_SPEC_CONSUMPTION

**Static Spec Source of Truth**
- UI-SPEC-REF: N/A

**Spec → Implementation Mapping**
| Spec Section (from UI-SPEC-REF) | Implementation Unit (file/module) | Responsibility | Notes |
| --- | --- | --- | --- |
| N/A | N/A | N/A | This is a backend task, UI_SPEC_CONSUMPTION is not applicable. |

**Style Carryover Strategy**
- N/A

**UI Parity Checklist (Acceptance Gate)**
- N/A

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   No direct input/output in this task, but defines the structure for `Project` and `ProjectMember` entities.
    *   `Project` example: `{ id: 1, name: "My First LED Circuit", ownerId: 101, projectDataUrl: "https://s3.aws/proj_abcde.json", createdAt: "2023-01-01T12:00:00Z", updatedAt: "2023-01-01T12:00:00Z" }`
    *   `ProjectMember` example: `{ projectId: 1, userId: 102, role: "editor", createdAt: "2023-01-01T12:05:00Z" }`
*   **Decision point application**: No specific `DECISION-REF` applies directly to this schema definition task. It directly implements the DDL from the Module Context.
*   **Main Function/Class Design**
    *   `schema.prisma`: The central file where the models will be defined.
*   Code Location: `apps/backend/prisma/schema.prisma`
*   **Call Chain**: N/A (Schema definition).
*   **Performance/Security/Logging Considerations**
    *   Performance: Proper indexing (implicitly handled by Prisma for FKs) is critical for query performance, as defined in the DDL.
    *   Security: `onDelete: Restrict` for `ownerId` prevents accidental deletion of a user if they own projects, upholding data integrity. `onDelete: Cascade` for `project_members` ensures related members are removed when a project is deleted.
    *   Logging: N/A (Schema definition).

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Modify `apps/backend/prisma/schema.prisma`**:
    *   Add the `ProjectMemberRole` enum:
        ```prisma
        enum ProjectMemberRole {
          viewer
          editor
          admin
        }
        ```
    *   Add the `Project` model, including fields, relations, and `@@map`:
        ```prisma
        model Project {
          id             BigInt   @id @default(autoincrement())
          name           String   @db.VarChar(255)
          description    String?
          ownerId        BigInt
          owner          User     @relation(name: "OwnedProjects", fields: [ownerId], references: [id], onDelete: Restrict) // Changed from 'users' to 'User'
          projectDataUrl String?  @db.Text
          createdAt      DateTime @default(now()) @db.Timestamptz(6)
          updatedAt      DateTime @updatedAt @db.Timestamptz(6)

          members ProjectMember[]

          @@map("projects")
        }
        ```
    *   Add the `ProjectMember` model, including fields, relations, and `@@map`:
        ```prisma
        model ProjectMember {
          projectId BigInt
          userId    BigInt
          role      ProjectMemberRole
          createdAt DateTime          @default(now()) @db.Timestamptz(6)

          project Project @relation(fields: [projectId], references: [id], onDelete: Cascade)
          user    User    @relation(name: "JoinedProjects", fields: [userId], references: [id], onDelete: Cascade) // Changed from 'users' to 'User'

          @@id([projectId, userId])
          @@map("project_members")
        }
        ```
    *   Ensure the existing `User` model is correctly referenced (e.g., `projects Project[] @relation(name: "OwnedProjects")`, `projectMembers ProjectMember[] @relation(name: "JoinedProjects")`).
2.  **Generate and Apply Migration**:
    *   Run `npx prisma migrate dev --name add_projects_and_project_members` in the backend directory.
    *   Review the generated SQL migration file to ensure it matches the DDL requirements and desired schema changes.
    *   Confirm the migration is applied to the database.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | `schema.prisma` | Updates the database schema definition. |
| Write | PostgreSQL DB | `npx prisma migrate dev` creates/alters tables as per schema. |
| Audit | `_prisma_migrations` | Records the migration applied to the database. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
participant DEVELOPER as "Developer"
participant PRISMA_SCHEMA as "schema.prisma"
participant PRISMA_CLI as "Prisma CLI"
participant POSTGRES_DB as "PostgreSQL DB"

DEVELOPER->>PRISMA_SCHEMA: Edit schema.prisma
activate PRISMA_SCHEMA
PRISMA_SCHEMA-->>DEVELOPER: New Project, ProjectMember models
deactivate PRISMA_SCHEMA
DEVELOPER->>PRISMA_CLI: Run 'prisma migrate dev'
activate PRISMA_CLI
PRISMA_CLI->>POSTGRES_DB: Detect schema changes
activate POSTGRES_DB
POSTGRES_DB-->>PRISMA_CLI: Report current schema
deactivate POSTGRES_DB
PRISMA_CLI->>PRISMA_CLI: Generate SQL migration
PRISMA_CLI->>POSTGRES_DB: Apply SQL migration
activate POSTGRES_DB
POSTGRES_DB-->>PRISMA_CLI: Confirm table creation
deactivate POSTGRES_DB
PRISMA_CLI-->>DEVELOPER: Migration successful
deactivate PRISMA_CLI
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Schema Syntax Error | PRISMA_SCHEMA_ERROR | N/A | Correct schema syntax in `schema.prisma`. |
| Migration Conflict | PRISMA_MIGRATE_ERROR | N/A | Resolve migration conflicts or rebase. |
| DB Connection Error | DB_CONNECTION_FAILED | N/A | Check database connection settings. |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): N/A (Schema definition).
*   Authentication (JWT Verification Process): N/A (Schema definition).
*   Log Event Naming and Field Standards: N/A (Schema definition).
*   Metric Naming: N/A (Schema definition).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given the `schema.prisma` file is updated with `Project` and `ProjectMember` models and `ProjectMemberRole` enum, When `npx prisma migrate dev --name add_projects_and_project_members` is executed, Then a new migration file is created and applied to the PostgreSQL database.
*   ✅ Given the migration is applied, When inspecting the PostgreSQL database, Then `projects` and `project_members` tables exist with the correct columns, types, primary keys, and foreign key relationships including `onDelete` actions.
*   ✅ Given the migration is applied, When querying the `_prisma_migrations` table, Then a new entry for `add_projects_and_project_members` exists.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on defining database models and relationships. |
| Independence | ✅ | Schema definition is self-contained. |
| Testability | ✅ | The schema can be validated by Prisma CLI and applied to a test database. |
| Small Subset Testing | ✅ | Changes are limited to adding new models and relations. |

### 🔹 **Code Location**

```
apps/backend/prisma/schema.prisma
apps/backend/prisma/migrations/<timestamp>_add_projects_and_project_members/migration.sql
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-CORE-USER-02-05 | 1 | ✅ exactly one |
| TASK-SYS-CORE-USER-02-06 | 1 | ✅ exactly one |
| TASK-SYS-CORE-PROJ-01-01 | 1 | ✅ exactly one |

<!-- impl-batch:TASK-SYS-CORE-PROJ-01-02::SYS-CORE-PROJ-01::[N/A]::TASK-SYS-CORE-PROJ-01-03::SYS-CORE-PROJ-01::[N/A]::TASK-SYS-CORE-PROJ-01-04::SYS-CORE-PROJ-01::[N/A] -->

## **Task-ID**: TASK-SYS-CORE-PROJ-01-02

**Related Epic**: 3D Interactive Design Core

**Related Story**: EPIC-001-S1 (Fetches project data for 3D rendering), EPIC-006-S4 (Handles automatic background saving to the cloud)

**Source SYS-ID**: SYS-CORE-PROJ-01 (Project Data Model & Storage)

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Backend: Generate and apply database migration for project tables

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-PROJ-01-01 (Prisma setup)

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

- Database Changes: Create `projects` and `project_members` tables with appropriate fields and relationships as per DDL.
- API/Protocol: N/A (Internal database change)
- Data Entities: `Project`, `ProjectMember` models in Prisma.
- Interaction Logic: N/A
- Business Boundary Condition: Enforce foreign key constraints, `owner_id` cannot be null, `role` enum values.
- Observability: Log successful migration application.
- Performance Considerations: Index creation for `owner_id` and `user_id` in `project_members` for efficient lookups.
- Non-Functional: Ensured schema versioning through Prisma migrations.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: `schema.prisma` definitions for `Project` and `ProjectMember`.
    *   Output: Generated SQL migration file, updated database schema.
    *   Example `Project` model in Prisma:
        ```typescript
        model Project {
          id             BigInt        @id @default(autoincrement())
          name           String        @db.VarChar(255)
          description    String?
          ownerId        BigInt
          owner          User          @relation(fields: [ownerId], references: [id], onDelete: Restrict)
          projectDataKey String?       @db.Text // Renamed from project_data_url to store S3 key
          createdAt      DateTime      @default(now()) @db.Timestamptz(6)
          updatedAt      DateTime      @updatedAt @db.Timestamptz(6)
          members        ProjectMember[]
        }
        ```
    *   Example `ProjectMember` model in Prisma:
        ```typescript
        model ProjectMember {
          projectId  BigInt    @map("project_id")
          project    Project   @relation(fields: [projectId], references: [id], onDelete: Cascade)
          userId     BigInt    @map("user_id")
          user       User      @relation(fields: [userId], references: [id], onDelete: Cascade)
          role       String    @db.VarChar(50) // 'viewer', 'editor', 'admin'
          createdAt  DateTime  @default(now()) @db.Timestamptz(6)

          @@id([projectId, userId])
          @@unique([projectId, userId]) // Prisma automatically adds unique for @@id, but explicit is clear.
        }
        ```
*   **Decision point application**: N/A
*   **Main Function/Class Design** (including responsibilities)
    *   `prisma/schema.prisma`: Defines the database schema for `Project` and `ProjectMember` models.
    *   Prisma CLI: Responsible for generating SQL migration files (`prisma migrate dev`) and applying them (`prisma migrate deploy`).
*   Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    *   `apps/backend/prisma/schema.prisma`
    *   `apps/backend/prisma/migrations/{timestamp}_init_projects_tables/migration.sql` (generated)
*   **Call Chain** (prefix → current task → downstream)
    *   Developer/CI/CD Trigger → `prisma migrate dev` (generates migration) → `prisma migrate deploy` (applies migration) → PostgreSQL database (schema updated).
*   **Performance/Security/Logging Considerations**
    *   Performance: Indexes defined in DDL will be generated by Prisma.
    *   Security: Foreign key constraints ensure data integrity.
    *   Logging: Prisma CLI will log migration progress and success/failure.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **Schema Definition**:
    *   Modify `apps/backend/prisma/schema.prisma` to add `Project` and `ProjectMember` models based on the provided DDL.
    *   Ensure `ownerId` in `Project` references `User.id` with `onDelete: Restrict`.
    *   Ensure `projectId` and `userId` in `ProjectMember` reference `Project.id` and `User.id` respectively with `onDelete: Cascade`.
    *   Define `role` in `ProjectMember` as a `String` (NestJS will handle validation for specific values 'viewer', 'editor', 'admin').
    *   Update `project_data_url` to `projectDataKey` (TEXT) in `Project` model, as it will store the S3 key, not a full URL.
2.  **Migration Generation**:
    *   Run `npx prisma migrate dev --name init_project_tables` from the `apps/backend` directory. This command will:
        *   Compare the current `schema.prisma` with the database state.
        *   Generate a new migration file (e.g., `2023..._init_project_tables.sql`) under `prisma/migrations`.
        *   Apply the migration to the development database.
3.  **Migration Application**:
    *   For production environments, the migration will be applied using `npx prisma migrate deploy` in the CI/CD pipeline.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | `projects` table | Table creation, index creation, foreign key constraints. |
| Write | `project_members` table | Table creation, index creation, foreign key constraints. |
| Audit | Database logs | Record schema changes. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
  participant DEV as "Developer/CI/CD"
  participant PRISMA_CLI as "Prisma CLI"
  participant DB_SCHEMA as "PostgreSQL Schema"

  DEV->>PRISMA_CLI: Run 'prisma migrate dev'
  activate PRISMA_CLI
  PRISMA_CLI->>DB_SCHEMA: Read current schema
  DB_SCHEMA-->>PRISMA_CLI: Return schema details
  PRISMA_CLI->>PRISMA_CLI: Compare schema.prisma to DB
  PRISMA_CLI->>PRISMA_CLI: Generate SQL migration file
  PRISMA_CLI->>DB_SCHEMA: Apply SQL migration
  activate DB_SCHEMA
  DB_SCHEMA-->>PRISMA_CLI: Report success/failure
  deactivate DB_SCHEMA
  PRISMA_CLI-->>DEV: Migration applied successfully
  deactivate PRISMA_CLI
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Schema Conflict | MIGRATION_CONFLICT | 500 | Automatic migration failed due to schema conflict. |
| Database Connection Error | DB_CONNECT_ERROR | 500 | Could not connect to the database. |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): Not directly applicable to Prisma CLI, but database connections should use TLS.
*   Authentication (JWT Verification Process): N/A
*   Log Event Naming and Field Standards: Prisma CLI logs provide timestamp, migration name, and status.
*   Metric Naming: N/A

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a `schema.prisma` with `Project` and `ProjectMember` models
*   ✅ When `prisma migrate dev` is executed
*   ✅ Then migration files are generated and applied to the database, creating the specified tables with correct schema and relationships.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses solely on database schema definition and migration. |
| Independence | ✅ | Relies only on Prisma and PostgreSQL. |
| Testability | ✅ | Schema can be validated, migration can be run against a test database. |
| Small Subset Testing | ✅ | Changes can be tested in isolation. |

### 🔹 **Code Location**

```
apps/backend/prisma/schema.prisma
apps/backend/prisma/migrations/{{timestamp}}_init_project_tables/migration.sql
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **Task-ID**: TASK-SYS-CORE-PROJ-01-03

**Related Epic**: 3D Interactive Design Core

**Related Story**: EPIC-001-S1 (Fetches project data for 3D rendering), EPIC-006-S4 (Handles automatic background saving to the cloud)

**Source SYS-ID**: SYS-CORE-PROJ-01 (Project Data Model & Storage)

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Infra: Setup S3 bucket for project data storage using IaC (e.g., Terraform/CloudFormation)

**Task Type**: Infra

**Priority/Phase**: T0-CORE

**Dependency**: -

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   Infrastructure: Create an AWS S3 bucket for storing project data.
-   Configuration: Bucket name, region, versioning, access control, encryption.
-   API/Protocol: AWS S3 API (via Terraform)
-   Non-Functional: Data resilience, versioning for rollback capability (EPIC-006-S2), logging.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   Input: Terraform configuration files (`.tf`).
    *   Output: Deployed AWS S3 bucket.
    *   Example Terraform `aws_s3_bucket` resource definition:
        ```terraform
        resource "aws_s3_bucket" "project_data_bucket" {
          bucket = "wiringking-project-data-${var.environment}"
          acl    = "private" # Restrict public access, control via IAM

          versioning {
            enabled = true # Supports EPIC-006-S2 for version history/rollback
          }

          server_side_encryption_configuration {
            rule {
              apply_server_side_encryption_by_default {
                sse_algorithm = "AES256"
              }
            }
          }

          tags = {
            Environment = var.environment
            ManagedBy   = "Terraform"
            Service     = "WiringKingProjectData"
          }
        }

        # Block public access to the bucket
        resource "aws_s3_bucket_public_access_block" "project_data_bucket_access_block" {
          bucket = aws_s3_bucket.project_data_bucket.id

          block_public_acls       = true
          block_public_policy     = true
          ignore_public_acls      = true
          restrict_public_buckets = true
        }

        # Policy for the backend service to access this bucket
        resource "aws_iam_policy" "project_data_access_policy" {
          name        = "wiringking-backend-s3-project-data-policy-${var.environment}"
          description = "Allows backend service to access project data S3 bucket"

          policy = jsonencode({
            Version = "2012-10-17"
            Statement = [
              {
                Effect = "Allow",
                Action = [
                  "s3:GetObject",
                  "s3:PutObject",
                  "s3:DeleteObject",
                  "s3:ListBucket",
                  "s3:PutObjectAcl",
                  "s3:GetObjectAcl"
                ],
                Resource = [
                  aws_s3_bucket.project_data_bucket.arn,
                  "${aws_s3_bucket.project_data_bucket.arn}/*"
                ]
              }
            ]
          })
        }
        ```
*   **Decision point application**: N/A
*   **Main Function/Class Design** (including responsibilities)
    *   `main.tf`: Defines the S3 bucket, its properties, and associated public access block.
    *   `iam.tf`: Defines the IAM policy that grants the backend service necessary permissions to interact with the S3 bucket. This policy will be attached to the Kubernetes service account/IAM role for the backend application.
*   Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    *   `infra/aws/terraform/s3/main.tf`
    *   `infra/aws/terraform/s3/iam.tf`
*   **Call Chain** (prefix → current task → downstream)
    *   `terraform init` → `terraform plan` → `terraform apply` → AWS S3 service (bucket created).
*   **Performance/Security/Logging Considerations**
    *   Performance: S3 is highly scalable for object storage.
    *   Security:
        *   `acl = "private"` and `aws_s3_bucket_public_access_block` ensure no public read/write access.
        *   Server-side encryption (SSE-S3) protects data at rest.
        *   IAM policy grants *least privilege* access to the backend service.
    *   Logging: S3 bucket access logging can be enabled to CloudWatch or another S3 bucket for auditing.

### 🔹 **Implementation Logic Decomposition**

**Infra Process**

1.  **Define S3 Bucket Resource**:
    *   Create a Terraform file (e.g., `main.tf`) for the S3 bucket resource (`aws_s3_bucket`).
    *   Set the bucket name dynamically using `var.environment` for environment-specific naming (e.g., `wiringking-project-data-dev`, `wiringking-project-data-prod`).
    *   Configure `acl = "private"` to ensure no public access by default.
    *   Enable `versioning` for data recovery and the project versioning feature (EPIC-006-S2).
    *   Enable `server_side_encryption_configuration` with AES256 for data at rest encryption.
    *   Add relevant tags for resource management and cost allocation.
2.  **Block Public Access**:
    *   Add `aws_s3_bucket_public_access_block` to enforce strict public access prevention.
3.  **Define IAM Policy for Backend Access**:
    *   Create a Terraform file (e.g., `iam.tf`) to define an `aws_iam_policy`.
    *   Grant actions `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket` for the specific bucket and its objects (`bucket.arn/*`).
    *   This policy will be attached to the IAM role that the backend NestJS application assumes (e.g., via Kube2IAM or service account annotations in EKS/GKE).
4.  **Apply Terraform**:
    *   Run `terraform init`, `terraform plan`, and `terraform apply` within the `infra/aws/terraform/s3` directory to provision the resources.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Write | AWS S3 Service | Creation of new S3 bucket with specified configurations. |
| Write | AWS IAM Service | Creation of new IAM policy. |
| Audit | AWS CloudTrail | Logs `CreateBucket`, `PutBucketVersioning`, `PutBucketEncryption` events. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
  participant DEV as "Developer/CI/CD"
  participant TF_CLI as "Terraform CLI"
  participant AWS_S3 as "AWS S3 Service"
  participant AWS_IAM as "AWS IAM Service"

  DEV->>TF_CLI: Run 'terraform apply'
  activate TF_CLI
  TF_CLI->>AWS_S3: Create S3 Bucket (wiringking-project-data-env)
  activate AWS_S3
  AWS_S3-->>TF_CLI: Bucket created successfully
  deactivate AWS_S3
  TF_CLI->>AWS_S3: Configure Bucket (Versioning, Encryption, Public Access Block)
  activate AWS_S3
  AWS_S3-->>TF_CLI: Configuration applied
  deactivate AWS_S3
  TF_CLI->>AWS_IAM: Create S3 Access Policy
  activate AWS_IAM
  AWS_IAM-->>TF_CLI: Policy created
  deactivate AWS_IAM
  TF_CLI-->>DEV: Infrastructure deployment complete
  deactivate TF_CLI
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| Bucket Name Conflict | BUCKET_NAME_TAKEN | 409 (AWS API) | S3 bucket name already exists. |
| Invalid IAM Permissions | IAM_PERMISSIONS_ERROR | 403 (AWS API) | Insufficient permissions to create AWS resources. |
| Terraform Syntax Error | TF_SYNTAX_ERROR | 400 (CLI) | Invalid Terraform configuration. |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): All communication with AWS APIs is over HTTPS.
*   Authentication (JWT Verification Process): N/A (IAM roles/credentials for Terraform and backend service).
*   Log Event Naming and Field Standards: AWS CloudTrail records all API calls related to S3 and IAM.
*   Metric Naming: N/A (Infrastructure provisioning, not runtime metrics).

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given a valid Terraform configuration for an S3 bucket and IAM policy
*   ✅ When `terraform apply` is executed
*   ✅ Then an S3 bucket named `wiringking-project-data-<environment>` is created, with versioning enabled, server-side encryption, and public access blocked.
*   ✅ And an IAM policy for S3 read/write access to this bucket is created.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Focuses on S3 bucket and associated IAM permissions. |
| Independence | ✅ | Manages a specific AWS resource, configurable via variables. |
| Testability | ✅ | Can be tested by applying to a dev AWS account and verifying resources. |
| Small Subset Testing | ✅ | The S3 module can be developed and applied independently. |

### 🔹 **Code Location**

```
infra/aws/terraform/s3/main.tf
infra/aws/terraform/s3/iam.tf
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

## **Task-ID**: TASK-SYS-CORE-PROJ-01-04

**Related Epic**: 3D Interactive Design Core

**Related Story**: EPIC-001-S1 (Fetches project data for 3D rendering), EPIC-006-S4 (Handles automatic background saving to the cloud)

**Source SYS-ID**: SYS-CORE-PROJ-01 (Project Data Model & Storage)

**Related UX-ID:** [N/A]

**Related UI-ID:** [N/A]

**Task Name**: Backend: Create an S3Service to handle uploading and retrieving files from the bucket

**Task Type**: Backend

**Priority/Phase**: T0-CORE

**Dependency**: TASK-SYS-CORE-PROJ-01-03 (S3 bucket setup)

**DECISION-REF**: [N/A]

**UI-SPEC-REF (Static HTML, inherit from input):** N/A

### **Coverage**:

-   Backend Service: `S3Service` responsible for S3 interactions.
-   File Operations: Uploading project data (JSON) and generating presigned URLs for retrieval.
-   Dependency Injection: Integrate `S3Client` and `ConfigService` for configuration.
-   Error Handling: Graceful handling of S3 API errors.
-   Logging: Record S3 operations.

### 🔹 **Implementation Key Points**

*   **Input → Output Data Structure (including type examples)**
    *   `uploadProjectData`:
        *   Input: `key: string` (S3 object key), `data: string` (project JSON content), `contentType: string` (e.g., `application/json`).
        *   Output: `Promise<string>` (the S3 key of the uploaded object).
    *   `getProjectDataPresignedUrl`:
        *   Input: `key: string` (S3 object key).
        *   Output: `Promise<string>` (presigned URL to access the object).
*   **Decision point application**: N/A
*   **Main Function/Class Design** (including responsibilities)
    *   `S3Service` (injectable):
        *   Initializes `S3Client` using AWS SDK v3.
        *   Methods: `uploadProjectData`, `getProjectDataPresignedUrl`.
        *   Responsibilities: Abstract away direct S3 API calls, provide a clear interface for other services to interact with S3 for project data.
*   Code Location (by Monorepo directory: apps/api/core/infra, etc.)
    *   `apps/backend/src/modules/s3/s3.service.ts`
    *   `apps/backend/src/modules/s3/s3.module.ts`
*   **Call Chain** (prefix → current task → downstream)
    *   `ProjectsService` (or `ProjectsGateway`) → `S3Service` (current task) → AWS S3 API.
*   **Performance/Security/Logging Considerations**
    *   Performance: Utilize AWS SDK's efficient stream handling for large objects (if applicable, though project JSON might be smaller).
    *   Security:
        *   Use environment variables or NestJS `ConfigService` for AWS credentials and bucket name.
        *   The backend service must have an IAM role with `s3:PutObject` and `s3:GetObject` permissions on the designated bucket (addressed in TASK-SYS-CORE-PROJ-01-03).
        *   Presigned URLs are time-limited, enhancing security compared to permanent public URLs.
    *   Logging: Log successful S3 operations and any failures.

### 🔹 **Implementation Logic Decomposition**

**Back-End Process**

1.  **S3 Module Setup**:
    *   Create `S3Module` (`apps/backend/src/modules/s3/s3.module.ts`).
    *   `S3Service` will be provided by this module.
2.  **S3Service Implementation (`apps/backend/src/modules/s3/s3.service.ts`)**:
    *   **Constructor**:
        *   Inject `ConfigService` (from `@nestjs/config`) to retrieve AWS region, S3 bucket name (`PROJECT_DATA_S3_BUCKET_NAME`), and potentially AWS credentials.
        *   Initialize `S3Client` from `@aws-sdk/client-s3`.
        *   Initialize `getSignedUrl` utility from `@aws-sdk/s3-request-presigner`.
    *   **`uploadProjectData(key: string, data: string, contentType: string)` method**:
        *   Use `PutObjectCommand` from `@aws-sdk/client-s3`.
        *   Parameters: `Bucket` (from config), `Key` (provided `key`), `Body` (project `data`), `ContentType`.
        *   Execute the command using `this.s3Client.send()`.
        *   Log the upload event.
        *   Return the `Key` upon successful upload.
    *   **`getProjectDataPresignedUrl(key: string)` method**:
        *   Use `GetObjectCommand` from `@aws-sdk/client-s3`.
        *   Parameters: `Bucket` (from config), `Key` (provided `key`).
        *   Generate a presigned URL using `getSignedUrl(this.s3Client, command, { expiresIn: 3600 })`. (Default to 1 hour expiration for now).
        *   Log the URL generation event.
        *   Return the presigned URL.
3.  **Error Handling**:
    *   Wrap S3 operations in `try-catch` blocks.
    *   Throw custom exceptions (e.g., `S3UploadError`, `S3DownloadError`) or NestJS `HttpException` (e.g., `InternalServerErrorException`) for failures, providing clear error messages.
4.  **Configuration**:
    *   Ensure `PROJECT_DATA_S3_BUCKET_NAME` and `AWS_REGION` are defined in environment variables (e.g., `.env` file or Kubernetes secrets) and accessible via `ConfigService`.

### 🔹 **Data Flow and State Change**

| Type | Read/Write Target | Description |
| -- | --------- | --------- |
| Read | Configuration | `PROJECT_DATA_S3_BUCKET_NAME`, `AWS_REGION` |
| Write | AWS S3 Bucket | Project JSON data uploaded to specific S3 key. |
| Read | AWS S3 Bucket | Retrieve project JSON data. |
| Audit | Log Event | Record S3 `PutObject` and `GetObject` attempts and outcomes. |

### 🔹 **Sequence Diagram (Mermaid)**

```mermaid
sequenceDiagram
  participant PROJECTS_SVC as "ProjectsService"
  participant S3_SVC as "S3Service"
  participant CONFIG_SVC as "ConfigService"
  participant S3_CLIENT as "AWS S3Client"
  participant AWS_S3_API as "AWS S3 API"

  PROJECTS_SVC->>S3_SVC: uploadProjectData(key, data, contentType)
  activate S3_SVC
  S3_SVC->>CONFIG_SVC: Get S3 Bucket Name and Region
  activate CONFIG_SVC
  CONFIG_SVC-->>S3_SVC: Return bucket name and region
  deactivate CONFIG_SVC
  S3_SVC->>S3_CLIENT: Send PutObjectCommand
  activate S3_CLIENT
  S3_CLIENT->>AWS_S3_API: PUT object to bucket
  activate AWS_S3_API
  AWS_S3_API-->>S3_CLIENT: Object uploaded confirmation
  deactivate AWS_S3_API
  S3_CLIENT-->>S3_SVC: Upload successful
  deactivate S3_CLIENT
  S3_SVC-->>PROJECTS_SVC: Return S3 key

  PROJECTS_SVC->>S3_SVC: getProjectDataPresignedUrl(key)
  activate S3_SVC
  S3_SVC->>CONFIG_SVC: Get S3 Bucket Name and Region
  activate CONFIG_SVC
  CONFIG_SVC-->>S3_SVC: Return bucket name and region
  deactivate CONFIG_SVC
  S3_SVC->>S3_CLIENT: Send GetObjectCommand for URL generation
  activate S3_CLIENT
  S3_CLIENT->>AWS_S3_API: Request presigned URL
  activate AWS_S3_API
  AWS_S3_API-->>S3_CLIENT: Return presigned URL
  deactivate AWS_S3_API
  S3_CLIENT-->>S3_SVC: Return presigned URL
  deactivate S3_CLIENT
  S3_SVC-->>PROJECTS_SVC: Return presigned URL
  deactivate S3_SVC
```

### 🔹 **Error and Exception Mapping**

| Scenario | Error Code | HTTP Status | User Prompt |
| ----- | -------------- | ------- | ------ |
| S3 Upload Failure | S3_UPLOAD_FAILED | 500 | Failed to save project data. |
| S3 Retrieval Failure | S3_RETRIEVAL_FAILED | 500 | Failed to retrieve project data. |
| Invalid S3 Key | S3_INVALID_KEY | 400 | The requested project data could not be found. |
| Configuration Missing | S3_CONFIG_MISSING | 500 | S3 service is misconfigured. |

### 🔹 **Security and Observability Hooks**

*   Transport Security (HTTPS/TLS): AWS SDK uses HTTPS for all API calls. Presigned URLs are also HTTPS.
*   Authentication (JWT Verification Process): The backend service's IAM role (not JWT) authenticates with AWS S3.
*   Log Event Naming and Field Standards: Use structured logs (e.g., Winston/Pino) with fields like `eventType: "S3_UPLOAD"`, `key: "projects/123/data.json"`, `status: "success"/"failure"`, `durationMs`.
*   Metric Naming: `s3_upload_total`, `s3_upload_duration_seconds`, `s3_get_presigned_url_total`.

### 🔹 **Acceptance Criteria (GWT)**

*   ✅ Given an initialized `S3Service` with valid AWS configuration
*   ✅ When `uploadProjectData` is called with a key, JSON data, and content type
*   ✅ Then the data is successfully uploaded to the configured S3 bucket, and the S3 key is returned.
*   ✅ When `getProjectDataPresignedUrl` is called with an existing S3 key
*   ✅ Then a time-limited presigned URL is returned, allowing temporary access to the object.
*   ✅ When an S3 operation fails (e.g., invalid bucket, permission error)
*   ✅ Then an appropriate error is thrown and logged.

### 🔹 **Atomization Checklist**

| Dimension | Pass or Fail | Description |
| ----- | ----- | -- |
| Single Responsibility | ✅ | Handles only S3 interactions for project data. |
| Independence | ✅ | Decoupled from other business logic, depends only on AWS SDK and configuration. |
| Testability | ✅ | Can be unit tested using mocks for `S3Client` and `ConfigService`. Integration tests can use a dedicated test S3 bucket. |
| Small Subset Testing | ✅ | Each method (`uploadProjectData`, `getProjectDataPresignedUrl`) can be tested individually. |

### 🔹 **Code Location**

```
apps/backend/src/modules/s3/s3.module.ts
apps/backend/src/modules/s3/s3.service.ts
```

### 🔹 **Additional Tags**

*   **New Requirement**: Added
*   **Requirement to be Clarified**: N/A

---

【Task Coverage Index (for AI Self-Check)】

| Task-ID | Output Count | Status |
| ------- | ------------ | ------------- |
| TASK-SYS-CORE-PROJ-01-02 | 1 | ✅ exactly one |
| TASK-SYS-CORE-PROJ-01-03 | 1 | ✅ exactly one |
| TASK-SYS-CORE-PROJ-01-04 | 1 | ✅ exactly one |