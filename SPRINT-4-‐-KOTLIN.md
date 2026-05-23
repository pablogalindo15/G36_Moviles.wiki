# Sprint 4 - Kotlin

## 1. Value Proposition

## 1.1 Proposed value proposition

Fluxo helps university students make better day-to-day spending decisions by combining a personal financial plan, low-friction expense tracking, receipt support, and actionable spending insights in a mobile experience that remains useful under variable connectivity.

> **Fluxo gives students immediate clarity about how much they can spend before the next payday, helps them record real expenses quickly, and transforms their spending history into understandable insights that support better financial habits.**

## 1.2 Justification based on implemented features

The value proposition is supported by the features already implemented in the iOS app:
- account creation, sign in, session restoration, and protected navigation,
- first financial plan setup with safe-to-spend, weekly cap, target savings, and contextual insight,
- dashboard with plan status, spending snapshot, and expense export,
- expense logging with draft recovery,
- expense list, detail, edit, and delete flows,
- receipt photos for expenses with upload, preview, caching, and offline-aware behavior,
- business-question insight cards for comparative spending, savings projection, top categories, category cycle comparison, category streaks, and biggest expense of the cycle,
- local persistence, caching, concurrency, and eventual connectivity strategies.

## 1.3 Justification based on implemented business questions

Fluxo answers business questions that convert raw financial activity into user-facing guidance:
- Sprint 2 BQs generate the first plan and explain how much the user can safely spend.
- Sprint 3 BQs compare spending, project savings progress, and summarize spending categories.
- Sprint 4 BQs add category cycle comparison, category streaks, and biggest-expense impact for the current cycle.

These BQs reinforce the value proposition because the app does not only store expenses: it turns them into explanations and signals that students can use while making spending decisions.

## 1.4 Proposed revenue model

Fluxo follows a freemium model aligned with the implemented product.

### Free tier
- Account creation and sign in
- First financial plan setup
- Safe-to-spend dashboard
- Expense logging and expense history
- Core plan and spending insights

### Premium tier
- Advanced behavior insights and category-level analysis
- Deeper historical comparisons
- Enhanced receipt-assisted expense organization
- Extended exports and reporting

### Institutional offering
- Privacy-safe aggregated financial wellbeing insights for universities
- Partnerships with student wellbeing programs
- Aggregate and anonymized patterns for institutional analysis

## 1.5 Collected data that supports the value proposition

The current Android product collects and processes data that is directly related to the value delivered:
- user identity and session information,
- currency and financial setup values,
- generated plan values,
- expense amount, category, note, currency, and occurred date,
- receipt images attached to expenses,
- business-question insight outputs,
- local drafts, snapshots, cache metadata, and exported expense files needed for the mobile experience.

## 2. Features
### 2.1 Sprint 2 features

- User sign in
- User account creation
- Profile photo capture/upload during account creation
- Session restoration and sign out
- First financial plan setup
- Generated financial plan with safe-to-spend until next payday
- Recommended weekly cap
- Target savings recommendation
- Contextual plan insight
---

### 2.2 Sprint 3 features

- Automatic local context detection with manual fallback
- Protected dashboard with saved offline data
- Spending snapshot
- Expense logging
- Expense export
- Comparative spending insight
- Savings projection insight
- Top categories insight
- Draft recovery for setup plan
- Draft recovery for expense logging
---

### 2.3 Sprint 4 features
#### Feature 1 - Extended expense management
- Expenses list
- Expense detail
- Edit expense
- Delete expense
- Eventual connectivity messaging for update and delete writes
---

#### Feature 2 - Expense receipt photos
- Receipt photo attachment during expense logging
- Receipt upload to Supabase Storage
- Receipt preview in expense detail
- Receipt image memory and disk caching
- Local preservation of receipt upload state for connectivity recovery
---
#### Feature 3 - Advanced insights
- Category cycle comparison
- Category streaks
- Biggest expense of the current cycle
- Concurrent loading of the three Sprint 4 BQs
- Local insight snapshots with TTL-based cache behavior
---

## 3. Business Questions

### 3.1 Sprint 2 BQs
- How much can the user safely spend until the next payday?
- What weekly spending cap should be recommended until the next payday?
- What target savings should be recommended for the current cycle?
- What contextual insight can be generated based on the user’s financial situation and timing?
---
### 3.2 Sprint 3 BQs
- How does this user’s weekly spending compare with other users that have a similar income and currency context?
- Is the user on track to reach the savings goal by the next payday according to the current spending rate?
- What are the top spending categories across Fluxo users in the recent period?
---
### 3.3 Sprint 4 BQs
---
#### BQ D - Category cycle comparison
- Question: How does the user's spending per category in the current cycle compare with the previous cycle?
- Use in Fluxo: the app shows category-level changes between cycles in the advanced insights experience.
---
#### BQ E - Category streaks
- Question: Which categories have the longest streak without recent spending?
- Use in Fluxo: the app highlights categories where the user has maintained a spending-free streak.
---
#### BQ F - Biggest expense of the cycle
- Question: What is the biggest expense in the current cycle and what percentage of the user's budget does it represent?
- Use in Fluxo: the app makes high-impact spending visible in relation to the current cycle budget.
---

## 4. Strategies

### 4.1 Eventual Connectivity
- Write-Behind (Local-First): All write operations (create, edit, delete) are applied immediately to the local Room database. The UI updates instantly without waiting for a server response.
- Sync Status Flags: Every record has a syncStatus field (e.g., PENDING_INSERT, PENDING_UPDATE, PENDING_DELETE, SYNCED). This tracks the state of the local data relative to the server.
- Background Reconciliation: The app uses WorkManager to trigger a SyncWorker. It is configured with Network Constraints, ensuring synchronization only occurs when internet is available, thus preserving battery.
- Conflict Avoidance: During a fetch, the app checks if a local record is PENDING. If so, it skips overwriting it with server data to prevent losing the user's offline changes.
---

### 4.2 Local Storage
- Relational Persistence (Room): Structured data like expenses, financial setups, and generated plans are stored in Room.
- Insight Caching: Complex analytical results (e.g., LocalSavingsProjectionCache, LocalTopCategoriesCache) are persisted in dedicated Room tables to avoid redundant heavy computations or API calls.
- Preference Store: Lightweight settings and app states are managed via LocationContextPreferenceStore, likely utilizing Jetpack DataStore.
- File Management: The system handles receiptLocalUri, indicating that receipt images are stored in the device's internal storage before being uploaded to Supabase Storage.
---

### 4.3 Multi-threading
- Kotlin Coroutines: Used as the primary engine for asynchrony. All DAO and Repository functions are marked as suspend.
- Thread Isolation:
	- Dispatchers.IO is explicitly used (especially in SyncWorker) to ensure network and disk operations do not block the Main Thread.
	- Reactive Streams: Room's Flow support is leveraged to push data updates from the database to the UI automatically.
- Dependency Injection (Hilt): Ensures that heavy components like the SupabaseClient are managed as Singletons, preventing thread-safety issues and memory leaks.
---

### 4.4 Caching Strategy
- In-Memory Cache: Classes like ComparativeInsightMemoryCache store volatile data for instantaneous access while the app is active.
- Persistent DB Cache: Analytics and insights are saved in Room tables, allowing screens to display the last known data immediately while fetching updates in the background.
- Fallback Cache: In SupabaseExpenseAdapter.kt, the getExpensesByUser method attempts a remote fetch but silently falls back to the local Flow if a network error or Airplane Mode is detected.
---

## 5. Micro-optimization strategies

### RecyclerView with ListAdapter and DiffUtil

- **Feature:** My Expenses and Spending Insights.
- **Problem before optimization:** expense and insight lists can grow as the user registers more data. Redrawing the full list every time data changes creates unnecessary UI work.
- **Optimization:** the app uses `RecyclerView`, `ListAdapter`, and `DiffUtil`.
- **How Fluxo uses it:** only changed rows are updated instead of redrawing the full list.

<img width="1856" height="1022" alt="image" src="https://github.com/user-attachments/assets/6b603a6f-f51a-444c-963c-34d3f2eb816c" />


## 6. App Distribution - Firebase

- Link Invitation: https://appdistribution.firebase.dev/i/839b63edd416e126
- Release Link: https://appdistribution.firebase.google.com/testerapps/1:260181783414:android:086437d054af8b32050057/releases/0guajna33ggo0?utm_source=firebase-console

## 7. Kanban Board

### Mauricio Martinez
<img width="1260" height="521" alt="image" src="https://github.com/user-attachments/assets/09d77234-2d01-43e1-8196-38bde1c04bd9" />


### Julian Ferreira
<img width="1279" height="466" alt="image" src="https://github.com/user-attachments/assets/7962885f-e822-4d52-bbba-771a831e7276" />


### Catalina Velez

<img width="1256" height="498" alt="image" src="https://github.com/user-attachments/assets/f0eb9383-97cd-490c-9285-97d2f9bf9909" />


