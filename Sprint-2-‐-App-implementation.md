# Sprint 2 – App implementation 

<html><head></head><body><h1>Architectural Design</h1>
<blockquote>
<p><strong>Fluxo</strong> — ISIS-3510 · Mobile Application Development<br>
This page documents the complete architectural design of the SmartFinance Android application: the layered structure, design patterns, data flow, and the rationale behind every decision.</p>
</blockquote>
<hr>

<h2>0. System Overview</h2>
<p>Fluxo is a native Android application written in Kotlin. It allows users to register, sign in, and receive a dynamically calculated personal spending plan based on their income, expenses, savings goal, and next payday.</p>
<p>The backend is entirely powered by <strong>Supabase</strong>, which provides three services consumed by the app:</p>

Supabase Service | Used For
-- | --
Auth | User registration and sign-in
Storage | Profile image uploads (bucket: avatars)
Postgrest | CRUD on tables: profiles, financial_setups, generated_plans

</body></html># Architectural Design




## 1. Business Questions (BQs)

Below are the business questions defined in Sprint 1 and implemented in this sprint through the analytics system and mobile application.

### BQ1: How much can the user safely spend until the next payday?
Type: Type 2 (Decision-support)

This question gives the user a clear recommendation of how much money they can spend without affecting their financial stability. It is calculated based on their income, expenses, savings goal, and next payday.

---

### BQ2: What weekly spending cap should be recommended until the next payday?
Type: Type 2 (Decision-support)

This question breaks the total available money into a weekly limit. It helps the user manage their spending in a more controlled and practical way over time.

---

### BQ3: What target savings should be recommended for the current cycle?
Type: Type 2 (Decision-support)

This question provides a savings recommendation based on the user’s current financial situation. It helps the user stay aligned with their financial goals.

---

### BQ4: What contextual insight can be generated based on the user’s financial situation and timing?
Type: Smart / Context-aware

---


## 2. Layered Architecture

The project follows a **3-layer Clean Architecture** adapted for Android. The core rule is: **dependencies always point inward** — outer layers know about inner layers, never the other way around.

```mermaid
graph TD
    subgraph PRESENTATION["🖼️ Presentation Layer — feature/"]
        F["Fragment\n(View)"]
        VM["ViewModel\n(State holder)"]
        F -- "observes StateFlow" --> VM
        VM -- "calls methods" --> F
    end

    subgraph DOMAIN["⚙️ Domain Layer — domain/"]
        AS["ApplicationService\n(Business logic)"]
        FAC["Facade\n(Simplified interface)"]
        REPO_I["Repository Interface\n(Port / Contract)"]
        AS --> FAC
        FAC --> REPO_I
    end

    subgraph DATA["💾 Data Layer — data/"]
        ADAPT["SupabaseAdapter\n(implements Repository)"]
        RDS["RemoteDataSource\n(raw Supabase SDK calls)"]
        SC["SupabaseClient\n(Auth + Storage + Postgrest)"]
        ADAPT --> RDS
        RDS --> SC
    end

    subgraph CORE["🔩 Core — core/"]
        DI["AppModule\n(Hilt DI)"]
        MODELS["@Serializable Models\n(Profile, FinancialSetup, GeneratedPlan)"]
        CLIENT_PROV["SupabaseClientProvider"]
    end

    VM -- "calls" --> AS
    REPO_I -- "implemented by" --> ADAPT
    DI -- "wires everything" --> AS
    SC -- "HTTP / REST" --> SUPABASE[("☁️ Supabase Backend")]

    style PRESENTATION fill:#DBEAFE,stroke:#3B82F6
    style DOMAIN fill:#DCFCE7,stroke:#22C55E
    style DATA fill:#FEF3C7,stroke:#F59E0B
    style CORE fill:#EDE9FE,stroke:#8B5CF6
```

> **Rationale:** Layering enforces the Dependency Rule — the Domain layer contains zero Android or Supabase imports. This means all business logic (financial calculations, validation) can be unit-tested without an emulator or network. The Data layer depends only on Repository interfaces defined in `data/`, so the entire Supabase backend can be swapped for any other provider by writing a new Adapter — no Domain or Presentation code changes.

---

## 3. Package Structure

```
com.smartfinance/
├── SmartFinanceApp.kt              ← @HiltAndroidApp entry point
├── MainActivity.kt                 ← Single Activity, hosts Navigation Component
│
├── core/
│   ├── di/AppModule.kt             ← Hilt @Module — wires the full dependency chain
│   ├── model/
│   │   ├── UiState.kt              ← Sealed class: Idle | Loading | Success<T> | Error
│   │   ├── Profile.kt              ← @Serializable — profiles table
│   │   ├── FinancialSetup.kt       ← @Serializable — financial_setups table
│   │   ├── GeneratedPlan.kt        ← @Serializable — generated_plans table
│   │   └── RegisteredUser.kt       ← helper model
│   └── network/SupabaseClientProvider.kt
│
├── data/
│   ├── register/
│   │   ├── RegisterRepository.kt         ← interface (port)
│   │   ├── RegisterRemoteDataSource.kt   ← Supabase SDK calls
│   │   └── SupabaseRegisterAdapter.kt    ← implements RegisterRepository
│   ├── signin/
│   │   ├── SignInRepository.kt
│   │   ├── SignInRemoteDataSource.kt
│   │   └── SupabaseSignInAdapter.kt
│   └── onboarding/
│       ├── OnboardingRepository.kt
│       ├── OnboardingRemoteDataSource.kt
│       └── SupabasePlanAdapter.kt
│
├── domain/
│   ├── register/
│   │   ├── RegisterApplicationService.kt
│   │   ├── RegisterFacade.kt
│   │   ├── RegisterRequestDTO.kt
│   │   ├── RegisterResultVO.kt
│   │   ├── RegisterUserRequest.kt
│   │   └── RegisterValidationResult.kt
│   ├── signin/
│   │   ├── SignInApplicationService.kt
│   │   ├── SignInFacade.kt
│   │   ├── SignInDTO.kt
│   │   └── SignInVO.kt
│   └── onboarding/
│       ├── OnboardingApplicationService.kt
│       ├── OnboardingFacade.kt
│       ├── PlanRequestDTO.kt
│       └── PlanVO.kt
│
└── feature/
    ├── register/
    │   ├── RegisterViewModel.kt
    │   └── RegisterFragment.kt
    ├── signin/
    │   ├── SignInViewModel.kt
    │   └── SignInFragment.kt
    └── onboarding/
        ├── OnboardingViewModel.kt
        └── OnboardingFragment.kt
```

---

## 4. Design Patterns

### 4.1 MVVM (Model-View-ViewModel)

**Where it lives:** `feature/` package — every screen.

MVVM separates the UI rendering (Fragment/View) from state management (ViewModel) and domain data (Model). In SmartFinance, the "Model" is the `UiState<T>` sealed class carrying domain VOs.

```mermaid
graph LR
    subgraph View["View (Fragment)"]
        FRAG["RegisterFragment\nSignInFragment\nOnboardingFragment"]
    end

    subgraph ViewModel["ViewModel"]
        VM_STATE["MutableStateFlow\n_uiState"]
        VM_EXPOSED["StateFlow\nuiState (immutable)"]
        VM_METHOD["fun submitX(dto)"]
        VM_STATE --> VM_EXPOSED
    end

    subgraph Model["Model (UiState)"]
        IDLE["UiState.Idle"]
        LOADING["UiState.Loading"]
        SUCCESS["UiState.Success(data: T)"]
        ERROR["UiState.Error(message)"]
    end

    FRAG -- "calls viewModel.submitX(DTO)" --> VM_METHOD
    VM_METHOD -- "sets" --> VM_STATE
    VM_EXPOSED -- "collected via repeatOnLifecycle" --> FRAG
    VM_STATE --> IDLE
    VM_STATE --> LOADING
    VM_STATE --> SUCCESS
    VM_STATE --> ERROR
```

**State lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Loading : user submits action
    Loading --> Success : service returns result
    Loading --> Error : exception thrown
    Success --> Idle : screen reset
    Error --> Idle : user retries
```

**StateFlows per ViewModel:**

| ViewModel | StateFlow(s) |
|---|---|
| `RegisterViewModel` | `uiState: StateFlow<UiState<RegisterResultVO>>`, `validationState: StateFlow<RegisterValidationResult>` |
| `SignInViewModel` | `uiState: StateFlow<UiState<String>>` |
| `OnboardingViewModel` | `uiState`, `existingPlanState`, `signOutState` — three independent streams |

> **Rationale:** MVVM keeps Fragments as pure render surfaces — they only bind data to views and forward events. No business logic ever lives in a Fragment. The ViewModel survives configuration changes (screen rotation), so loading state is not lost when the device rotates. `StateFlow` is chosen over `LiveData` because it is Kotlin-native, coroutine-friendly, has an explicit initial value, and does not require Android context inside the ViewModel.

---

### 4.2 Application Service

**Where it lives:** `domain/*/XxxApplicationService.kt`

The Application Service is the single class responsible for all business logic and orchestration within a use case. It validates inputs, applies domain rules, and delegates persistence to the Facade. Nothing outside this class contains calculations or validation.

```mermaid
graph TD
    DTO["DTO\n(raw input from UI)"]
    AS["ApplicationService\n① Validate inputs via require()\n② Apply business rules / calculations\n③ Build persistence objects\n④ Call Facade\n⑤ Return VO"]
    FAC["Facade"]
    VO["VO\n(processed result to UI)"]

    DTO --> AS
    AS --> FAC
    AS --> VO
```

**Three Application Services:**

| Service | Responsibility |
|---|---|
| `RegisterApplicationService` | Validates name, email, password rules; orchestrates profile creation + avatar upload |
| `SignInApplicationService` | Validates email/password not blank; orchestrates Supabase Auth sign-in |
| `OnboardingApplicationService` | Calculates `safeToSpendMonthly`, `proratedSafeToSpend`, `weeklyCap`, generates insight message; persists setup + plan |

**OnboardingApplicationService — core calculations:**

```
safeToSpendMonthly   = monthlyIncome - fixedExpenses - savingsGoal
daysUntilPayday      = ChronoUnit.DAYS.between(today, nextPayday)
isProrated           = daysUntilPayday < 30
effectiveDays        = if (isProrated) daysUntilPayday else 30
proratedSafeToSpend  = safeToSpendMonthly × (effectiveDays / 30.0)
weeklyCap            = proratedSafeToSpend / (effectiveDays / 7.0)
```

> **Rationale:** Centralising all logic in the ApplicationService creates a Single Source of Truth for business rules. There is exactly one place to look when a calculation is wrong. Kotlin's `require()` is used for validation — it throws `IllegalArgumentException` which propagates to the ViewModel's `try/catch` and surfaces as `UiState.Error`, keeping error handling uniform across all features.

---

### 4.3 Facade Pattern

**Where it lives:** `domain/*/XxxFacade.kt`

The Facade provides a simplified, stable interface between the ApplicationService and the Repository. The ApplicationService only needs to know the Facade's API — it does not interact with the Repository directly.

```mermaid
graph LR
    AS["ApplicationService"]
    FAC["Facade\n(simplified interface)"]
    REPO["Repository Interface\n(complex subsystem)"]

    AS -- "single, clean API" --> FAC
    FAC -- "delegates calls" --> REPO
```

**Why OnboardingFacade is particularly important:**  
The Onboarding use case requires two separate persistence operations — `saveFinancialSetup` and `saveGeneratedPlan` — and also needs to fetch both on screen entry. The Facade wraps all four operations into one simple object, so the ApplicationService is not coupled to the dual-operation complexity of the Repository.

```
OnboardingFacade exposes:
  ├── saveFinancialSetup(setup)  → String (UUID)
  ├── saveGeneratedPlan(plan)
  ├── fetchFinancialSetup(userId)
  └── fetchGeneratedPlan(userId)
```

> **Rationale:** Without the Facade, the ApplicationService would need to directly import and call the Repository interface — creating tighter coupling. The Facade acts as a stable contract that can absorb future changes (e.g. adding caching, logging, or additional repos) without forcing changes in the ApplicationService. It also follows the principle of least knowledge: the ApplicationService only needs to know one object.

---

### 4.4 Repository + Adapter (Port & Adapter)

**Where it lives:** `data/*/XxxRepository.kt` (interface) + `Supabase*Adapter.kt` (implementation) + `*RemoteDataSource.kt`

This is a Port & Adapter (Hexagonal) pattern. The Repository interface is the **port** — a technology-agnostic contract. The SupabaseAdapter is the **adapter** — the concrete implementation that speaks Supabase.

```mermaid
graph TD
    REPO_I["«interface»\nXxxRepository\n(Port — technology agnostic)"]
    ADAPT["SupabaseXxxAdapter\n(Adapter — implements Repository)"]
    RDS["XxxRemoteDataSource\n(raw Supabase SDK calls)"]
    SC["SupabaseClient\nAuth + Storage + Postgrest"]
    SUPA[("☁️ Supabase")]

    REPO_I -- "implemented by" --> ADAPT
    ADAPT -- "delegates to" --> RDS
    RDS -- "uses" --> SC
    SC -- "HTTPS / REST" --> SUPA
```

**Three Repository / Adapter pairs:**

| Feature | Repository Interface | Adapter | RemoteDataSource |
|---|---|---|---|
| Register | `RegisterRepository` | `SupabaseRegisterAdapter` | `RegisterRemoteDataSource` |
| Sign In | `SignInRepository` | `SupabaseSignInAdapter` | `SignInRemoteDataSource` |
| Onboarding | `OnboardingRepository` | `SupabasePlanAdapter` | `OnboardingRemoteDataSource` |

> **Rationale:** The domain layer depends only on the Repository **interface**, never on `SupabaseClient` or any Supabase type. This means if the backend changes (e.g. Supabase → Firebase, or a local Room database for offline mode), only the Adapter and RemoteDataSource need to be replaced — zero changes to the Domain or Presentation layers. This also makes the domain layer 100% unit-testable by injecting a mock Repository.

---

### 4.5 DTO / VO / Internal Request Objects

Named data containers carry information across architectural boundaries with explicit directional semantics.

```mermaid
graph LR
    UI["Fragment\n(UI Input)"]
    DTO["DTO\nData Transfer Object\n→ carries raw input\ninto Domain"]
    AS["ApplicationService"]
    REQ["Internal Request Object\n→ carries clean data\nfrom Domain into Data"]
    FAC["Facade → Repository"]
    VO["VO\nValue Object\n→ carries processed result\nback to UI"]
    VM["ViewModel → Fragment\n(UI Output)"]

    UI -- "PlanRequestDTO\nRegisterRequestDTO\nSignInDTO" --> DTO
    DTO --> AS
    AS -- "RegisterUserRequest" --> REQ
    REQ --> FAC
    AS -- "PlanVO\nRegisterResultVO\nSignInVO" --> VO
    VO --> VM
```

**Complete object map:**

| Object | Direction | Examples |
|---|---|---|
| **DTO** | UI → Domain | `RegisterRequestDTO`, `SignInDTO`, `PlanRequestDTO` |
| **VO** | Domain → UI | `RegisterResultVO`, `SignInVO`, `PlanVO`, `ExistingPlanVO` |
| **Internal Request** | Domain → Data | `RegisterUserRequest` |
| **DB Model** | Data ↔ Supabase | `Profile`, `FinancialSetup`, `GeneratedPlan` (`@Serializable`) |

> **Rationale:** Using dedicated objects at each boundary prevents layer leakage. The Fragment never sees a `FinancialSetup` database model; the RemoteDataSource never sees a `PlanRequestDTO`. Each boundary crossing is explicit and auditable. The `@Serializable` DB models live in `core/model/` — separate from domain objects — to avoid circular package dependencies, since the Supabase SDK requires kotlinx.serialization annotations that should not contaminate domain classes.

---

### 4.6 Observer Pattern — StateFlow

**Where it lives:** Every `ViewModel` + `Fragment` pair.

The Fragment (observer) subscribes to the ViewModel's `StateFlow` (subject). When state changes, the Fragment is notified automatically. The ViewModel never holds a reference to the Fragment.

```mermaid
sequenceDiagram
    participant F as Fragment (Observer)
    participant VM as ViewModel (Subject)
    participant LC as Lifecycle

    F->>VM: collect { uiState }
    Note over F,VM: repeatOnLifecycle(STARTED)

    LC-->>F: onStart() — collection BEGINS
    VM->>F: emit UiState.Loading
    F->>F: showProgressBar()
    VM->>F: emit UiState.Success(data)
    F->>F: renderData(data)
    LC-->>F: onStop() — collection CANCELS automatically
    LC-->>F: onStart() again — collection RESTARTS
```

> **Rationale:** `repeatOnLifecycle(STARTED)` ensures collection is automatically paused when the screen goes to the background and resumed when it returns — preventing memory leaks and redundant background work. `StateFlow` is preferred over `LiveData` because it is coroutine-native, has no Android context dependency in the ViewModel, always has a defined initial value (`Idle`), and supports multiple simultaneous collectors. The sealed `UiState` class forces exhaustive `when` handling in every Fragment, making unhandled states a compile-time error rather than a runtime bug.

---

## 5. Dependency Injection Chain

All dependencies are wired in `core/di/AppModule.kt` using Hilt `@Module` + `@Provides` + `@Singleton`.

```mermaid
graph TD
    SC["SupabaseClient\n@Singleton"]

    RDS_R["RegisterRemoteDataSource\n@Singleton"]
    RDS_S["SignInRemoteDataSource\n@Singleton"]
    RDS_O["OnboardingRemoteDataSource\n@Singleton"]

    ADAPT_R["SupabaseRegisterAdapter\n@Singleton\n(provides RegisterRepository)"]
    ADAPT_S["SupabaseSignInAdapter\n@Singleton\n(provides SignInRepository)"]
    ADAPT_O["SupabasePlanAdapter\n@Singleton\n(provides OnboardingRepository)"]

    FAC_R["RegisterFacade\n@Singleton"]
    FAC_S["SignInFacade\n@Singleton"]
    FAC_O["OnboardingFacade\n@Singleton"]

    AS_R["RegisterApplicationService\n@Singleton"]
    AS_S["SignInApplicationService\n@Singleton"]
    AS_O["OnboardingApplicationService\n@Singleton"]

    VM_R["RegisterViewModel\n@HiltViewModel"]
    VM_S["SignInViewModel\n@HiltViewModel"]
    VM_O["OnboardingViewModel\n@HiltViewModel"]

    SC --> RDS_R & RDS_S & RDS_O
    RDS_R --> ADAPT_R
    RDS_S --> ADAPT_S
    RDS_O --> ADAPT_O
    ADAPT_R --> FAC_R
    ADAPT_S --> FAC_S
    ADAPT_O --> FAC_O
    FAC_R --> AS_R
    FAC_S --> AS_S
    FAC_O --> AS_O
    AS_R --> VM_R
    AS_S --> VM_S
    AS_O & SC --> VM_O
```

> **Rationale:** All service-layer objects (`ApplicationService`, `Facade`, `Adapter`, `RemoteDataSource`) are stateless and safe to instantiate once as singletons. This avoids the cost of re-creating dependency chains on every Fragment navigation. ViewModels are scoped to their Fragment by Hilt, so they are destroyed when the screen leaves the back stack — the correct lifecycle for UI state. A single `AppModule` makes the entire dependency graph visible in one file, reducing hidden coupling.

---

## 6. Analytics Pipeline

Fluxo's analytics pipeline ingests raw financial data entered by the user (monthly income, fixed expenses, savings goal, and next payday), processes it through a dedicated analytics engine to answer four business questions (BQ1–BQ4), and presents the results as a personalised spending plan inside the app. The pipeline is implemented twice — once for **iOS (SwiftUI / Swift)** and once for **Android (Kotlin / Jetpack)** — sharing the same PostgreSQL backend hosted on Supabase. The two implementations differ primarily in where the analytics engine runs: in iOS the computation is delegated to a **Supabase Edge Function** (`generate-first-plan`) running server-side on Deno; in Android it runs **client-side** inside `OnboardingApplicationService`. Both apps write their results to the same `financial_setups` and `generated_plans` tables on Supabase PostgreSQL.

---

### 6.1 The 5 Layers of the Analytics Stack

#### Layer 1 — Data Source

The raw data that feeds the pipeline originates from two places:

**User-provided form fields (both apps):**

| Field | Type | Description |
|---|---|---|
| `currency` | String | Currency code (e.g. USD, COP, EUR) |
| `monthly_income` | Double / Numeric | Gross monthly income |
| `fixed_monthly_expenses` | Double / Numeric | Fixed recurring expenses per month |
| `monthly_savings_goal` | Double / Numeric | Desired monthly savings |
| `next_payday` | Date (ISO 8601) | Date of next salary payment |

**Supabase Auth (identity data):**
- `user.id` (UUID) — authenticated user identifier
- `user.email` — user email address

**Supabase tables (populated after first plan is generated):**
- `public.financial_setups` — stores the raw financial profile submitted by the user
- `public.generated_plans` — stores the computed plan metrics
- `storage.objects` (bucket `avatars`) — stores the user's profile avatar

**iOS-specific components:** `SetupPlanView` (form), `SetupPlanViewModel` (`@Published` fields `currency`, `monthlyIncome`, `fixedMonthlyExpenses`, `monthlySavingsGoal`, `nextPayday`)

**Android-specific components:** `OnboardingFragment` (form), `PlanRequestDTO` (data object carrying all five fields)

---

#### Layer 2 — Ingestion & Integration

This layer is responsible for reading user input, authenticating the session, and transporting data from the mobile app into Supabase.

**iOS Ingestion Components:**

| Class | File | Responsibility |
|---|---|---|
| `SupabaseHTTPClient` | `Core/Adapters/Supabase/SupabaseHTTPClient.swift` | Low-level HTTP client; injects `apikey` (anon key from `FrontendConfig.plist`) and `Authorization: Bearer <JWT>` into every request |
| `AuthAdapter` | `Core/Adapters/Supabase/AuthAdapter.swift` | Sign-in (`POST /auth/v1/token?grant_type=password`), sign-up (`POST /auth/v1/signup`), session refresh, JWT validation and storage in `UserDefaults` |
| `FunctionsAdapter` | `Core/Adapters/Supabase/FunctionsAdapter.swift` | Calls the Edge Function: `POST /functions/v1/generate-first-plan` with JSON body and Bearer token |
| `PlanAdapter` | `Core/Adapters/Supabase/PlanAdapter.swift` | Reads back persisted data: `GET /rest/v1/financial_setups`, `GET /rest/v1/generated_plans` |
| `ProfileAdapter` | `Core/Adapters/Supabase/ProfileAdapter.swift` | Reads/writes `public.profiles` via `GET/PATCH /rest/v1/profiles` |
| `StorageAdapter` | `Core/Adapters/Supabase/StorageAdapter.swift` | Uploads avatar images to the `avatars` storage bucket |
| `FrontendConfig` | `Core/Config/FrontendConfig.swift` | Loads `SUPABASE_URL` and `SUPABASE_ANON_KEY` from `FrontendConfig.plist` |

**JWT flow (iOS):** `AuthAdapter.signIn()` → stores token in `UserDefaults` via `AuthSessionStore` → `PlanApplicationService.generateFirstPlan()` calls `AuthAdapter.currentAccessToken()` → `FunctionsAdapter` sends `Authorization: Bearer <token>` → Edge Function verifies token with `supabase.auth.getUser(accessToken)`.

**HTTP endpoints called by iOS:**

| Method | Path | Caller |
|---|---|---|
| `POST` | `/auth/v1/token?grant_type=password` | `AuthAdapter.signIn()` |
| `POST` | `/auth/v1/signup` | `AuthAdapter.signUp()` |
| `POST` | `/auth/v1/token?grant_type=refresh_token` | `AuthAdapter.refreshSession()` |
| `POST` | `/auth/v1/logout` | `AuthAdapter.signOut()` |
| `GET` | `/auth/v1/user` | `AuthAdapter.restoreAuthenticatedUser()` |
| `POST` | `/functions/v1/generate-first-plan` | `FunctionsAdapter.generateFirstPlan()` |
| `GET` | `/rest/v1/financial_setups` | `PlanAdapter.fetchLatestFinancialSetup()` |
| `GET` | `/rest/v1/generated_plans` | `PlanAdapter.fetchLatestGeneratedPlan()` |

**Android Ingestion Components:**

| Class | File | Responsibility |
|---|---|---|
| `SupabaseClientProvider` | `core/network/SupabaseClientProvider.kt` | Creates a singleton `SupabaseClient` with `Postgrest`, `Auth`, and `Storage` plugins; loads `SUPABASE_ANON_KEY` from `BuildConfig` |
| `OnboardingRemoteDataSource` | `data/onboarding/OnboardingRemoteDataSource.kt` | Direct Postgrest calls: `supabaseClient.from("financial_setups").insert()`, `.from("generated_plans").insert()`, and `.select()` queries |
| `SupabasePlanAdapter` | `data/onboarding/SupabasePlanAdapter.kt` | Implements `OnboardingRepository`; delegates all Supabase operations to `OnboardingRemoteDataSource` |
| `RegisterRemoteDataSource` | `data/register/RegisterRemoteDataSource.kt` | Supabase Auth sign-up and profile/avatar creation |
| `SupabaseSignInAdapter` | `data/signin/SupabaseSignInAdapter.kt` | Supabase Auth sign-in (email/password) |

**JWT / Auth flow (Android):** The Supabase Kotlin SDK (`io.github.jan.supabase`) manages session tokens internally within the `Auth` plugin. After sign-in, the SDK automatically attaches the JWT to all subsequent Postgrest and Storage requests. `OnboardingViewModel.signOut()` calls `supabase.auth.signOut()`.

---

#### Layer 3 — Storage

The storage layer is backed by **Supabase PostgreSQL** (hosted, managed PostgreSQL). This is appropriate because the data has a well-defined relational schema, requires referential integrity (FK constraints between tables), and benefits from ACID transaction guarantees — all criteria for a relational database as specified in Chapter 9.2 of the course book. Row-Level Security (RLS) enforces per-user data isolation at the database level.

**`public.profiles`**

| Column | Type | Description |
|---|---|---|
| `id` | `uuid` PK | References `auth.users(id)` ON DELETE CASCADE |
| `full_name` | `text` | Display name |
| `avatar_url` | `text` | Path to avatar in `avatars` bucket |
| `created_at` / `updated_at` | `timestamptz` | Auto-managed by trigger `trg_profiles_updated_at` |

**`public.financial_setups`**

| Column | Type | Description |
|---|---|---|
| `id` | `uuid` PK | Auto-generated UUID |
| `user_id` | `uuid` FK | References `auth.users(id)` ON DELETE CASCADE |
| `currency` | `text` | Currency code |
| `monthly_income` | `numeric` | Raw income input |
| `fixed_monthly_expenses` | `numeric` | Raw fixed expenses input |
| `monthly_savings_goal` | `numeric` | Raw savings goal input |
| `next_payday` | `date` | Next payday date |
| `created_at` / `updated_at` | `timestamptz` | Managed by trigger `trg_financial_setups_updated_at` |

**`public.generated_plans`**

| Column | Type | Description |
|---|---|---|
| `id` | `uuid` PK | Auto-generated UUID |
| `user_id` | `uuid` FK | References `auth.users(id)` ON DELETE CASCADE |
| `financial_setup_id` | `uuid` FK | References `financial_setups(id)` ON DELETE CASCADE |
| `safe_to_spend_until_next_payday` | `numeric` | BQ1 result |
| `weekly_cap` | `numeric` | BQ2 result |
| `target_savings` | `numeric` | BQ3 result |
| `contextual_insight_message` | `text` | BQ4 result |
| `generated_at` | `timestamptz` | Timestamp of plan generation |

**RLS Policies:** All three tables have RLS enabled. Every policy enforces `auth.uid() = user_id` (or `auth.uid() = id` for `profiles`). Policies exist for SELECT, INSERT, UPDATE, and DELETE — users can only read and modify their own records.

**Triggers and Stored Functions:**

| Trigger | Table | Function | Effect |
|---|---|---|---|
| `trg_profiles_updated_at` | `profiles` | `set_updated_at()` | Sets `updated_at = now()` on UPDATE |
| `trg_financial_setups_updated_at` | `financial_setups` | `set_updated_at()` | Sets `updated_at = now()` on UPDATE |
| `trg_auth_user_created` | `auth.users` | `create_profile_for_new_user()` | Auto-inserts a profile row for every new signup (SECURITY DEFINER) |

**Storage Bucket:** `avatars` — private bucket. Stores profile photos uploaded during registration. Storage policies restrict access to the file owner. Max file size: 50 MB. Allowed MIME types: `image/jpeg`, `image/png`, `image/webp`.

**Why PostgreSQL (Relational)?** Per Chapter 9.2: the financial data has a fixed, well-defined schema; requires ACID properties to ensure a financial setup is always paired with a generated plan without partial writes; and uses foreign key constraints to maintain referential integrity between `profiles`, `financial_setups`, and `generated_plans`. These characteristics make PostgreSQL the appropriate choice over a NoSQL store.

---

#### Layer 4 — Processing / Computation (Analytics Engine)

This is where the four Business Questions are answered. The analytics engine is implemented differently on each platform.

**iOS — Analytics Engine: Supabase Edge Function**

- **File:** `supabase/functions/generate-first-plan/index.ts`
- **Runtime:** Deno (server-side, Supabase-hosted)
- **Entry point:** `Deno.serve(async (req) => { ... })`

The Edge Function receives the request, validates the JWT, performs all BQ calculations, persists results to both tables, and returns the plan JSON. The iOS `PlanApplicationService.generateFirstPlan()` orchestrates the call; `FunctionsAdapter.generateFirstPlan()` executes the HTTP request.

```
available_after_fixed_and_savings = monthly_income - fixed_monthly_expenses - monthly_savings_goal
discretionary_monthly             = max(0, available_after_fixed_and_savings)
daily_budget                      = discretionary_monthly / 30
days_until_payday                 = max(1, ceil((next_payday - current_date) in days))

BQ1: safe_to_spend_until_next_payday = round2(daily_budget × min(days_until_payday, 30))
BQ2: weekly_cap                      = round2(safe_to_spend / max(1, ceil(days / 7)))
BQ3: target_savings                  = round2(max(0, monthly_savings_goal))
BQ4: contextual_insight_message      = if days ≤ 7  → "Your next payday is close..."
                                       if days ≤ 15 → "Your plan has been adjusted..."
                                       else         → "You still have time in this cycle..."
```

**Android — Analytics Engine: OnboardingApplicationService**

- **File:** `domain/onboarding/OnboardingApplicationService.kt`
- **Runtime:** Android JVM (client-side, runs on device)
- **Entry point:** `suspend fun setupPlan(dto: PlanRequestDTO): PlanVO`

The application service computes all BQ results locally, then delegates persistence to `OnboardingFacade` → `SupabasePlanAdapter` → `OnboardingRemoteDataSource`. `OnboardingViewModel.submitPlan()` triggers the call.

```
safeToSpendMonthly  = monthlyIncome - fixedMonthlyExpenses - monthlySavingsGoal
daysUntilPayday     = ChronoUnit.DAYS.between(LocalDate.now(), dto.nextPayday).toInt()
isProrated          = daysUntilPayday < 30
effectiveDays       = if isProrated then daysUntilPayday else 30

BQ1: proratedSafeToSpend = safeToSpendMonthly × (effectiveDays / 30.0)
BQ2: weeklyCap            = proratedSafeToSpend / (effectiveDays / 7.0)
BQ3: targetSavings        = dto.monthlySavingsGoal
BQ4: contextualInsightMsg = if isProrated → "Your plan has been adjusted to help you stay balanced..."
                            else          → "You have a full pay cycle ahead. Stay within your weekly cap..."
```

**Platform Comparison — Analytics Engine:**

| Aspect | iOS | Android |
|---|---|---|
| Engine location | Server-side (Supabase Edge Function) | Client-side (`OnboardingApplicationService`) |
| Language / Runtime | TypeScript / Deno | Kotlin / JVM |
| Authentication check | JWT validated server-side by Edge Function | JWT managed by Supabase Kotlin SDK |
| Insight levels | 3 (≤7 days, ≤15 days, else) | 2 (isProrated, else) |
| Proration cap | Capped at 30 days (`min(days, 30)`) | Uses raw `effectiveDays` |

---

#### Layer 5 — Presentation

**iOS — `SetupPlanView` + `SetupPlanViewModel`**

The ViewModel is connected to the view via `@StateObject private var viewModel: SetupPlanViewModel`. All state properties are `@Published`. The plan is triggered by `Task { await viewModel.generateFirstPlan() }` from the button tap. On app launch, `.task { await viewModel.loadLatestIfNeeded() }` pre-populates the form from the last saved setup.

| UI Label | DTO field | BQ |
|---|---|---|
| "Safe to spend until next payday" | `plan.safe_to_spend_until_next_payday` | BQ1 |
| "Recommended weekly cap" | `plan.weekly_cap` | BQ2 |
| "Target savings" | `plan.target_savings` | BQ3 |
| "Contextual insight" | `plan.contextual_insight_message` | BQ4 |

**Android — `OnboardingFragment` + `OnboardingViewModel`**

The ViewModel exposes `uiState: StateFlow<UiState<PlanVO>>` and `existingPlanState: StateFlow<UiState<ExistingPlanVO>>`. The Fragment collects both flows inside `repeatOnLifecycle(Lifecycle.State.STARTED)` and calls `showResult(plan)` on success.

| Binding ID | PlanVO field | BQ |
|---|---|---|
| `binding.safeToSpendAmount` | `plan.proratedSafeToSpend` | BQ1 |
| `binding.weeklyCapAmount` | `plan.weeklyCap` | BQ2 |
| `binding.targetSavingsAmount` | `plan.monthlySavingsGoal` | BQ3 |
| `binding.insightMessage` | `plan.contextualInsightMessage` | BQ4 |
| `binding.proratedBanner` | `plan.isProrated` (visible/gone) | BQ4 context |

---

### 6.2 Pipeline Type and Justification

The Fluxo analytics pipeline is **Cloud-native** and **Real-time / triggered**:

> *"Cloud-native: optimized to process cloud-based data, integrated with cloud solutions... attached to the cloud provider since it uses specific tools and resources from the provider."* (Chapter 9.3)

> *"Real-time / Stream: optimized for real-time data processing... to process streams of information."* (Chapter 9.3)

- **Cloud-native:** The entire backend runs on Supabase — a managed cloud platform. The iOS analytics engine is a Supabase Edge Function (serverless Deno). The PostgreSQL database, Auth service, and Storage bucket are all cloud-managed. The Android app uses the official Supabase Kotlin SDK to connect directly to the cloud provider's APIs.
- **Real-time / triggered:** Plan generation fires immediately when the user taps the generate button. The result is returned synchronously within the same HTTP response (iOS) or coroutine call (Android). There is no queuing or deferred processing.
- **Not Batch:** There are no scheduled jobs, ETL scripts, or time-windowed processing steps. Every plan is generated on demand.

---

### 6.3 Relation to VD Map and Business Questions

| BQ | Question | Pipeline Layer | Exact formula | Where displayed in UI |
|---|---|---|---|---|
| **BQ1** | How much can the user safely spend until the next payday? | Processing / Computation | **iOS:** `safe_to_spend = round2(daily_budget × min(days, 30))` **Android:** `proratedSafeToSpend = safeToSpendMonthly × (effectiveDays / 30.0)` | **iOS:** "Safe to spend until next payday" card **Android:** `binding.safeToSpendAmount` |
| **BQ2** | What weekly spending cap should be recommended? | Processing / Computation | **iOS:** `weekly_cap = round2(safe_to_spend / max(1, ceil(days / 7)))` **Android:** `weeklyCap = proratedSafeToSpend / (effectiveDays / 7.0)` | **iOS:** "Recommended weekly cap" card **Android:** `binding.weeklyCapAmount` |
| **BQ3** | What target savings should be recommended for the current cycle? | Processing / Computation | **iOS:** `target_savings = round2(max(0, monthly_savings_goal))` **Android:** `targetSavings = dto.monthlySavingsGoal` | **iOS:** "Target savings" card **Android:** `binding.targetSavingsAmount` |
| **BQ4** | What contextual insight can be generated based on financial situation and timing? | Processing / Computation | **iOS:** 3-level rule (≤7 / ≤15 / else days) **Android:** 2-level rule (isProrated / else) | **iOS:** "Contextual insight" text block **Android:** `binding.insightMessage` + `binding.proratedBanner` |

All four BQs are **Type 2** (Chapter 4.4): they rely on the user's personal financial context, and their answers are presented directly inside the app to guide spending behaviour.

**VD Map node mapping:**
- **Raw Data nodes** → Data Source layer: `financial_setups` raw inputs, Supabase Auth `user.id`
- **Aggregated / Generated Information nodes** → Processing layer: `safe_to_spend_until_next_payday`, `weekly_cap`, `target_savings`, `contextual_insight_message` stored in `generated_plans`
- **Visualization nodes** → Presentation layer: `SetupPlanView` result cards (iOS), `OnboardingFragment` result section (Android)

---

### 6.4 Where the Analytics Engine Lives

**iOS:** The analytics engine lives in `supabase/functions/generate-first-plan/index.ts`, in the `Deno.serve()` handler. It belongs to the **Processing / Computation layer** because, as defined in Chapter 9.1: *"This layer is used for doing aggregation, mix data sources, and pre-calculate data to use it in the next layer for visualization. (Here is where our analytics engine resides.)"* The Edge Function performs all arithmetic transformations and writes computed results to `generated_plans`.

**Android:** The analytics engine lives in `domain/onboarding/OnboardingApplicationService.kt`, in `suspend fun setupPlan(dto: PlanRequestDTO): PlanVO`. It occupies the same **Processing / Computation layer** role: it receives raw inputs from the DTO, performs all financial calculations, and persists the results via the facade to the same Supabase tables.

---

### 6.5 How Results Are Presented

**To the user:**

**iOS (`SetupPlanView`):** After the Edge Function responds, `SetupPlanViewModel.generatedPlan` (`@Published GeneratedPlanDTO?`) is set, triggering SwiftUI to render four result cards: "Safe to spend until next payday", "Recommended weekly cap", "Target savings", and a "Contextual insight" text block.

**Android (`OnboardingFragment`):** After `OnboardingViewModel.uiState` emits `UiState.Success(plan)`, `showResult(plan)` renders `binding.safeToSpendAmount` (BQ1), `binding.weeklyCapAmount` (BQ2), `binding.targetSavingsAmount` (BQ3), `binding.insightMessage` (BQ4), and `binding.proratedBanner` when `isProrated = true`.

**To the dev team:**

All plan results are persisted to `generated_plans` in Supabase PostgreSQL and can be queried directly from the Supabase Dashboard:

```sql
SELECT
  user_id,
  safe_to_spend_until_next_payday,
  weekly_cap,
  target_savings,
  contextual_insight_message,
  generated_at
FROM public.generated_plans
ORDER BY generated_at DESC;
```

This table enables future integration with a BI tool such as **Metabase** for aggregate dashboards tracking plan distributions, savings goal trends, and contextual insight frequency.

---

### 6.6 Pipeline Diagrams

#### Diagram 1 — Full Pipeline

```mermaid
flowchart TB
    subgraph DS["Layer 1 — Data Source"]
        U["User Form Inputs\n(currency, monthly_income,\nfixed_monthly_expenses,\nmonthly_savings_goal,\nnext_payday)"]
        AUTH_SRC["Supabase Auth\n(user.id, email)"]
    end

    subgraph ING_IOS["Layer 2 — Ingestion & Integration (iOS)"]
        FC["FrontendConfig.plist\n(SUPABASE_URL, SUPABASE_ANON_KEY)"]
        HTTP["SupabaseHTTPClient\n(injects apikey + Bearer JWT)"]
        AA["AuthAdapter\nPOST /auth/v1/token"]
        FA["FunctionsAdapter\nPOST /functions/v1/generate-first-plan"]
        PA["PlanAdapter\nGET /rest/v1/financial_setups\nGET /rest/v1/generated_plans"]
    end

    subgraph ING_AND["Layer 2 — Ingestion & Integration (Android)"]
        SCP["SupabaseClientProvider\n(Supabase Kotlin SDK:\nPostgrest + Auth + Storage)"]
        RDS["OnboardingRemoteDataSource\nsupabaseClient.from(financial_setups).insert()\nsupabaseClient.from(generated_plans).insert()"]
        SPA["SupabasePlanAdapter\nimplements OnboardingRepository"]
    end

    subgraph STOR["Layer 3 — Storage (Supabase PostgreSQL)"]
        PRO["profiles\n(id, full_name, avatar_url)"]
        FST["financial_setups\n(user_id, currency, monthly_income,\nfixed_monthly_expenses,\nmonthly_savings_goal, next_payday)"]
        GP["generated_plans\n(safe_to_spend_until_next_payday,\nweekly_cap, target_savings,\ncontextual_insight_message)"]
        BKT["storage.objects\n(bucket: avatars)"]
    end

    subgraph PROC["Layer 4 — Processing / Computation"]
        EF["iOS: generate-first-plan\n(supabase/functions/generate-first-plan/index.ts)\nDeno — server-side\nBQ1-BQ4 calculations"]
        OAS["Android: OnboardingApplicationService.setupPlan()\n(domain/onboarding/OnboardingApplicationService.kt)\nKotlin — client-side\nBQ1-BQ4 calculations"]
    end

    subgraph PRES["Layer 5 — Presentation"]
        IOS_VM["SetupPlanViewModel\nPublished generatedPlan: GeneratedPlanDTO?"]
        IOS_VIEW["SetupPlanView\nResultMetricCard (BQ1, BQ2, BQ3)\nContextual insight text (BQ4)"]
        AND_VM["OnboardingViewModel\nuiState: StateFlow UiState-PlanVO"]
        AND_VIEW["OnboardingFragment.showResult()\nsafeToSpendAmount (BQ1)\nweeklyCapAmount (BQ2)\ntargetSavingsAmount (BQ3)\ninsightMessage + proratedBanner (BQ4)"]
    end

    U -->|form fields| ING_IOS
    U -->|form fields| ING_AND
    AUTH_SRC -->|JWT via AuthAdapter| ING_IOS
    AUTH_SRC -->|JWT via Auth plugin| ING_AND

    FC --> HTTP
    HTTP --> AA
    HTTP --> FA
    HTTP --> PA

    SCP --> RDS
    SPA --> RDS

    FA -->|POST /functions/v1/generate-first-plan| EF
    OAS -->|persists via OnboardingFacade| SPA

    EF -->|INSERT financial_setups| FST
    EF -->|INSERT generated_plans| GP
    RDS -->|INSERT financial_setups| FST
    RDS -->|INSERT generated_plans| GP
    PA -->|SELECT generated_plans| GP

    GP -->|plan row in response body| EF
    EF -->|GenerateFirstPlanResponseDTO| IOS_VM
    OAS -->|PlanVO| AND_VM

    IOS_VM -->|Published generatedPlan| IOS_VIEW
    AND_VM -->|StateFlow Success| AND_VIEW
```

#### Diagram 2 — Simplified

```mermaid
flowchart TD
    A["Layer 1 — Data Source\nUser form inputs · Supabase Auth"]
    B["Layer 2 — Ingestion & Integration\niOS: SupabaseHTTPClient · FunctionsAdapter · PlanAdapter\nAndroid: SupabaseClientProvider · OnboardingRemoteDataSource"]
    C["Layer 3 — Storage\nSupabase PostgreSQL\nfinancial_setups · generated_plans · profiles · avatars bucket"]
    D["Layer 4 — Processing / Computation\niOS: generate-first-plan Edge Function\nAndroid: OnboardingApplicationService.setupPlan()"]
    E["Layer 5 — Presentation\niOS: SetupPlanView + SetupPlanViewModel\nAndroid: OnboardingFragment + OnboardingViewModel"]

    A -->|form data + JWT| B
    B -->|transport to backend| C
    C -->|raw inputs| D
    D -->|BQ1-BQ4 results persisted| C
    D -->|plan returned| E
```

---

### 6.7 Delivery Checklist

- [x] Textual description of each layer with specific project components
- [x] Justification of the pipeline type chosen (batch / real-time / cloud-native)
- [x] Visual Mermaid diagram of the full stack
- [x] Explicit connection between the pipeline and the BQs from the VD Map
- [x] Location of the Analytics Engine (Processing layer)
- [x] How results are presented to the user and/or dev team
- [x] Ready to upload to project Wiki



---

## 7. Navigation Flow

The app uses a Single Activity (`MainActivity`) with the Android Navigation Component. `SignInFragment` is the start destination.

```mermaid
graph LR
    SIGNIN["SignInFragment\n(startDestination)"]
    REGISTER["RegisterFragment"]
    ONBOARDING["OnboardingFragment"]

    SIGNIN -- "user taps Register" --> REGISTER
    REGISTER -- "registration success\n(userId passed as arg)" --> ONBOARDING
    SIGNIN -- "sign-in success\n(userId passed as arg)" --> ONBOARDING
```

> **Rationale:** A Single Activity architecture is the Android-recommended approach for Navigation Component. It allows all fragments to share the same NavController and the same `MainActivity` layout (e.g. a future `BottomNavigationView`). The `userId` obtained from Supabase Auth after login or registration is passed as a Navigation safe-arg to `OnboardingFragment`, ensuring the fragment always has a valid user identity without relying on global state or a shared ViewModel.

---

## 8. Database Schema

```mermaid
erDiagram
    AUTH_USERS {
        uuid id PK
    }

    PROFILES {
        uuid id PK
        text full_name
        text avatar_url
    }

    FINANCIAL_SETUPS {
        uuid id PK
        uuid user_id FK
        text currency
        float8 monthly_income
        float8 fixed_monthly_expenses
        float8 monthly_savings_goal
        text next_payday
    }

    GENERATED_PLANS {
        uuid id PK
        uuid user_id FK
        uuid financial_setup_id FK
        float8 safe_to_spend_until_next_payday
        float8 weekly_cap
        float8 target_savings
        text contextual_insight_message
    }

    AUTH_USERS ||--o| PROFILES : "has"
    AUTH_USERS ||--o{ FINANCIAL_SETUPS : "owns"
    AUTH_USERS ||--o{ GENERATED_PLANS : "owns"
    FINANCIAL_SETUPS ||--o{ GENERATED_PLANS : "generates"
```

> **Rationale:** Each table maps directly to one `@Serializable` data class in `core/model/`. Keeping the DB models in `core/` (not `data/` or `domain/`) avoids circular imports: the Supabase SDK needs `kotlinx.serialization` annotations which must not contaminate domain objects. The `financial_setup_id` FK in `generated_plans` enforces referential integrity — a plan cannot exist without a financial setup — which mirrors the business rule that a plan is always derived from a setup.

---

## 9. Architecture Tactics & Key Decisions

| Tactic / Decision | Rationale |
|---|---|
| **StateFlow over LiveData** | Kotlin-native, coroutine-friendly, no Android context in ViewModel, explicit initial value, supports multiple collectors |
| **Sealed `UiState<T>` class** | Forces exhaustive `when` handling in Fragments — unhandled states become compile-time errors, not silent bugs |
| **Repository as interface (Port)** | Domain never imports Supabase types. Swapping the backend requires only a new Adapter — zero changes to Domain or Presentation |
| **Facade between AppService and Repository** | Simplifies ApplicationService code; absorbs future changes (caching, multi-repo coordination) without touching business logic |
| **`require()` for validation** | Throws `IllegalArgumentException` that propagates uniformly to ViewModel's `try/catch` → `UiState.Error`, keeping error handling consistent |
| **`@Singleton` for service-layer objects** | All Application Services, Facades, Adapters, and RemoteDataSources are stateless — safe to share; avoids recreation cost on navigation |
| **Single Activity + Fragments** | Android best practice for Navigation Component; enables shared NavController and future shared ViewModel scoping |
| **`repeatOnLifecycle(STARTED)`** | Automatically cancels collection when screen is hidden and restarts when visible — prevents memory leaks and unnecessary background work |
| **`@Serializable` models in `core/model/`** | Isolates Supabase SDK annotations from domain objects, preventing circular package dependencies |
| **`ByteArray` for profile images** | Reads from Android MediaStore as raw bytes and uploads directly to Supabase Storage — avoids file path fragmentation across Android versions |
| **`viewModelScope` for coroutines** | Coroutines launched in `viewModelScope` are automatically cancelled when the ViewModel is cleared — no manual cancellation needed |

## 10. Issues and Kanban Board

https://github.com/users/pablogalindo15/projects/3/views/2