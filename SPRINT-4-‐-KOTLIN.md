# Sprint 4 — Fluxo 

## 1. Functionalities and design details delivered in this sprint

### Feature 1: 

**My Expenses (Catalina Velez)**

- **Description:** the app displays a list of the user's registered expenses.
- **How the user uses it:** the user can open the `Expenses` tab from the bottom navigation and review recent expenses.
- **Design details:**
  - Search bar to filter expenses by note or category.
  - `Current Month` and `All` filter chips.
  - Category filter chip.
  - Expense cards with icon, category, and amount.
  - Clean card-based layout using rounded containers.
- **Current implementation in Fluxo:** this is shown in the `My Expenses` view.


### Feature 2: 
**Expense Detail (Catalina Velez)**

- **Description:** the app allows the user to open a specific expense and see its details.
- **How the user uses it:** the user taps an expense card from `My Expenses` and navigates to the detail screen.
- **Design details:**
  - Back button to return to `My Expenses`.
  - Read-only mode by default.
  - Edit icon to enable editing.
  - Delete icon to remove the expense.
  - Save and cancel buttons shown only in edit mode.
- **Current implementation in Fluxo:** this is shown in the `Expense Detail` view.


### Feature 3:

**Edit and Delete Expense (Catalina Velez)**

- **Description:** the app allows the user to update or delete an existing expense.
- **How the user uses it:** from the `Expense Detail` view, the user presses the edit icon, modifies the expense, and saves the changes. The user can also delete the expense using the trash icon.
- **Editable fields:**
  - Amount.
  - Category.
  - Description.
  - Date.
- **Validation:**
  - The amount must be greater than zero.
  - The category cannot be empty.
  - The date cannot be in the future.
- **Current implementation in Fluxo:** this is implemented in the `Expense Detail` flow.


### Feature 4

**Spending Insights (Catalina Velez)**

- **Description:** the app displays insight cards based on the user's financial behavior.
- **How the user uses it:** the user opens the `Insights` tab from the bottom navigation.
- **Design details:**
  - Insight card for top spending categories.
  - Categories ordered from highest to lowest spending.
  - Horizontal progress bars to show relative spending.
  - Category icons and total amount per category.
- **Current implementation in Fluxo:** this is shown in the `Insights` view.

---


### Feature — [Name]

- **Description:** [Add description].
- **How the user uses it:** [Add explanation].
- **Design details:** [Add design details].
- **Current implementation in Fluxo:** [Add screen/card/flow].

---


### Feature — [Name]

- **Description:** [Add description].
- **How the user uses it:** [Add explanation].
- **Design details:** [Add design details].
- **Current implementation in Fluxo:** [Add screen/card/flow].

---

## 2. Sprint 4 Business Questions

### Sprint 2 BQs
- How much can the user safely spend until the next payday?
- What weekly spending cap should be recommended until the next payday?
- What target savings should be recommended for the current cycle?
- What contextual insight can be generated based on the user’s financial situation and timing?
---
### Sprint 3 BQs
- How does this user’s weekly spending compare with other users that have a similar income and currency context?
- Is the user on track to reach the savings goal by the next payday according to the current spending rate?
- What are the top spending categories across Fluxo users in the recent period?
---
### Sprint 4 BQs
#### BQ D - Category cycle comparison
- Question: How does the user's spending per category in the current cycle compare with the previous cycle?
- Use in Fluxo: the app shows category-level changes between cycles in the advanced insights experience.
#### BQ E - Category streaks
- Question: Which categories have the longest streak without recent spending?
- Use in Fluxo: the app highlights categories where the user has maintained a spending-free streak.
#### BQ F - Biggest expense of the cycle
- Question: What is the biggest expense in the current cycle and what percentage of the user's budget does it represent?
- Use in Fluxo: the app makes high-impact spending visible in relation to the current cycle budget.
---
## 3. Strategies

### Eventual Connectivity
- Write-Behind (Local-First): All write operations (create, edit, delete) are applied immediately to the local Room database. The UI updates instantly without waiting for a server response.
- Sync Status Flags: Every record has a syncStatus field (e.g., PENDING_INSERT, PENDING_UPDATE, PENDING_DELETE, SYNCED). This tracks the state of the local data relative to the server.
- Background Reconciliation: The app uses WorkManager to trigger a SyncWorker. It is configured with Network Constraints, ensuring synchronization only occurs when internet is available, thus preserving battery.
- Conflict Avoidance: During a fetch, the app checks if a local record is PENDING. If so, it skips overwriting it with server data to prevent losing the user's offline changes.
---
### Local Storage
- Relational Persistence (Room): Structured data like expenses, financial setups, and generated plans are stored in Room.
- Insight Caching: Complex analytical results (e.g., LocalSavingsProjectionCache, LocalTopCategoriesCache) are persisted in dedicated Room tables to avoid redundant heavy computations or API calls.
- Preference Store: Lightweight settings and app states are managed via LocationContextPreferenceStore, likely utilizing Jetpack DataStore.
- File Management: The system handles receiptLocalUri, indicating that receipt images are stored in the device's internal storage before being uploaded to Supabase Storage.
---
### Multi-threading
- Kotlin Coroutines: Used as the primary engine for asynchrony. All DAO and Repository functions are marked as suspend.
- Thread Isolation:
	- Dispatchers.IO is explicitly used (especially in SyncWorker) to ensure network and disk operations do not block the Main Thread.
	- Reactive Streams: Room's Flow support is leveraged to push data updates from the database to the UI automatically.
- Dependency Injection (Hilt): Ensures that heavy components like the SupabaseClient are managed as Singletons, preventing thread-safety issues and memory leaks.
---
### Caching Strategy
- In-Memory Cache: Classes like ComparativeInsightMemoryCache store volatile data for instantaneous access while the app is active.
- Persistent DB Cache: Analytics and insights are saved in Room tables, allowing screens to display the last known data immediately while fetching updates in the background.
- Fallback Cache: In SupabaseExpenseAdapter.kt, the getExpensesByUser method attempts a remote fetch but silently falls back to the local Flow if a network error or Airplane Mode is detected.
---


## 4. Micro-optimization strategies

### Micro-optimization 1 — RecyclerView with ListAdapter and DiffUtil

- **Implemented by:** Catalina Velez.
- **Feature:** My Expenses and Spending Insights.
- **Problem before optimization:** expense and insight lists can grow as the user registers more data. Redrawing the full list every time data changes creates unnecessary UI work.
- **Optimization:** the app uses `RecyclerView`, `ListAdapter`, and `DiffUtil`.
- **How Fluxo uses it:** only changed rows are updated instead of redrawing the full list.

<img width="1856" height="1022" alt="image" src="https://github.com/user-attachments/assets/6b603a6f-f51a-444c-963c-34d3f2eb816c" />



---



### Micro-optimization 3 — [Teammate 1]

- **Implemented by:** [Name].
- **Feature:** [Feature].
- **Problem before optimization:** [Add problem].
- **Optimization:** [Add optimization].
- **Evidence required:** [Add evidence].

---

### Micro-optimization 4 — [Teammate 2]

- **Implemented by:** [Name].
- **Feature:** [Feature].
- **Problem before optimization:** [Add problem].
- **Optimization:** [Add optimization].
- **Evidence required:** [Add evidence].

---



