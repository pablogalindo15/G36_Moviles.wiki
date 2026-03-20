# Sprint 2 – App implementation 

<html><head></head><body><h1>Architectural Design</h1>
<blockquote>
<p><strong>SmartFinance</strong> — ISIS-3510 · Mobile Application Development<br>
This page documents the complete architectural design of the SmartFinance Android application: the layered structure, design patterns, data flow, and the rationale behind every decision.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#1-system-overview">System Overview</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#2-layered-architecture">Layered Architecture</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#3-package-structure">Package Structure</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#4-design-patterns">Design Patterns</a>
<ul>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#41-mvvm-model-view-viewmodel">4.1 MVVM</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#42-application-service">4.2 Application Service</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#43-facade-pattern">4.3 Facade</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#44-repository--adapter-port--adapter">4.4 Repository + Adapter (Port &amp; Adapter)</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#45-dto--vo--internal-request-objects">4.5 DTO / VO / Internal Request Objects</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#46-observer-pattern--stateflow">4.6 Observer (StateFlow)</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#5-dependency-injection-chain">Dependency Injection Chain</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#6-end-to-end-data-flow--onboarding-sequence">End-to-End Data Flow — Onboarding</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#7-navigation-flow">Navigation Flow</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#8-database-schema">Database Schema</a></li>
<li><a href="https://claude.ai/chat/73eb0627-d721-461a-9ab4-9bc5b68c6fae#9-architecture-tactics--key-decisions">Architecture Tactics &amp; Key Decisions</a></li>
</ol>
<hr>
<h2>1. System Overview</h2>
<p>SmartFinance is a native Android application written in Kotlin. It allows users to register, sign in, and receive a dynamically calculated personal spending plan based on their income, expenses, savings goal, and next payday.</p>
<p>The backend is entirely powered by <strong>Supabase</strong>, which provides three services consumed by the app:</p>

Supabase Service | Used For
-- | --
Auth | User registration and sign-in
Storage | Profile image uploads (bucket: avatars)
Postgrest | CRUD on tables: profiles, financial_setups, generated_plans

</body></html># Architectural Design

> **SmartFinance** — ISIS-3510 · Mobile Application Development  
> This page documents the complete architectural design of the SmartFinance Android application: the layered structure, design patterns, data flow, and the rationale behind every decision.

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