# Sprint 4 — Fluxo 

## 1. Functionalities and design details implemented in this sprint

### Catalina Velez — Android / Kotlin

#### Functionality 1 — My Expenses

- **Description:** the app displays a list of the user's registered expenses.
- **How the user uses it:** the user can open the `Expenses` tab from the bottom navigation and review recent expenses.
- **Design details:**
  - Search bar to filter expenses by note or category.
  - `Current Month` and `All` filter chips.
  - Category filter chip.
  - Expense cards with icon, category, and amount.
  - Clean card-based layout using rounded containers.
- **Current implementation in Fluxo:** this is shown in the `My Expenses` view.


#### Functionality 2 — Expense Detail

- **Description:** the app allows the user to open a specific expense and see its details.
- **How the user uses it:** the user taps an expense card from `My Expenses` and navigates to the detail screen.
- **Design details:**
  - Back button to return to `My Expenses`.
  - Read-only mode by default.
  - Edit icon to enable editing.
  - Delete icon to remove the expense.
  - Save and cancel buttons shown only in edit mode.
- **Current implementation in Fluxo:** this is shown in the `Expense Detail` view.


#### Functionality 3 — Edit and Delete Expense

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


#### Functionality 4 — Spending Insights

- **Description:** the app displays insight cards based on the user's financial behavior.
- **How the user uses it:** the user opens the `Insights` tab from the bottom navigation.
- **Design details:**
  - Insight card for top spending categories.
  - Categories ordered from highest to lowest spending.
  - Horizontal progress bars to show relative spending.
  - Category icons and total amount per category.
- **Current implementation in Fluxo:** this is shown in the `Insights` view.

---

### [Teammate 1] — 

#### Functionality — [Name]

- **Description:** [Add description].
- **How the user uses it:** [Add explanation].
- **Design details:** [Add design details].
- **Current implementation in Fluxo:** [Add screen/card/flow].

---

### [Teammate 2] — 

#### Functionality — [Name]

- **Description:** [Add description].
- **How the user uses it:** [Add explanation].
- **Design details:** [Add design details].
- **Current implementation in Fluxo:** [Add screen/card/flow].

---

## 2. Sprint 4 Business Questions

### BQ 1 — Top Spending Categories

- **Question:** Which categories represent the highest spending for the user during the current month?
- **Type:** Type 2 — Direct user experience improvement.
- **How Fluxo uses it:** the app shows the categories where the user spends the most money, ordered hierarchically from highest to lowest spending.
- **Current implementation in Fluxo:** this is shown in the `Spending by category` insight card inside the `Insights` view.

---

### BQ 2 — [Teammate 1 BQ]

- **Question:** [Add question].
- **Type:** [Add type].
- **How Fluxo uses it:** [Add explanation].
- **Current implementation in Fluxo:** this is shown in the `[view/card name]`.

---

### BQ 3 — [Teammate 2 BQ]

- **Question:** [Add question].
- **Type:** [Add type].
- **How Fluxo uses it:** [Add explanation].
- **Current implementation in Fluxo:** this is shown in the `[view/card name]`.
- **Data used:** [Add data sources].
- **Implementation:** [Add technical implementation].
- **Visualization:** [Add visualization].

---

## 3. Strategies

### Local storage strategies


---

### Multi-threading strategies

- **Kotlin Coroutines:** used to execute network and database operations outside the main UI thread.
- **How Fluxo uses it:** the app loads expenses, updates expenses, deletes expenses, and consumes Edge Functions asynchronously.
- **Current implementation in Fluxo:** this is used in `MyExpensesViewModel`, `SpendingInsightsViewModel`, and `ExpenseDetailFragment`.
- **Justification:** this prevents blocking the UI thread and keeps the app responsive while data is being loaded or processed.

> Space for teammates:  
> [Add additional multi-threading strategies here.]

---

### Caching strategies

- **Strategy:** [Add caching strategy implemented by the team].
- **How Fluxo uses it:** [Explain what is cached and why].
- **Current implementation in Fluxo:** [Add files/classes].
- **Justification:** [Explain performance or user experience benefit].

> Space for teammates:  
> [Add caching strategy here.]

---

### Eventual connectivity strategies

- **Strategy:** [Add eventual connectivity strategy implemented by the team].
- **How Fluxo uses it:** [Explain what happens when there is no connection].
- **Current implementation in Fluxo:** [Add files/classes].
- **Justification:** [Explain how this improves reliability].

> Space for teammates:  
> [Add eventual connectivity strategy here.]

---

## 4. Micro-optimization strategies

### Micro-optimization 1 — RecyclerView with ListAdapter and DiffUtil

- **Implemented by:** Catalina Velez.
- **Feature:** My Expenses and Spending Insights.
- **Problem before optimization:** expense and insight lists can grow as the user registers more data. Redrawing the full list every time data changes creates unnecessary UI work.
- **Optimization:** the app uses `RecyclerView`, `ListAdapter`, and `DiffUtil`.
- **How Fluxo uses it:** only changed rows are updated instead of redrawing the full list.
- **Current implementation in Fluxo:**
  - `feature/expenses/MyExpensesAdapter.kt`
  - `feature/spending_insights/CategoryInsightsAdapter.kt`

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



