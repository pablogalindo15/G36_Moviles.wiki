# Sprint 4 - App Implementation and Definition


---

# 1. Value Proposition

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

The current iOS product collects and processes data that is directly related to the value delivered:
- user identity and session information,
- currency and financial setup values,
- generated plan values,
- expense amount, category, note, currency, and occurred date,
- receipt images attached to expenses,
- business-question insight outputs,
- local drafts, snapshots, cache metadata, and exported expense files needed for the mobile experience.

---

# 2. Micro-Optimization Strategy

## 2.1 Feature selected for profiling

The selected micro-optimization target is the iOS dashboard. This screen is central to the app because it loads the plan, spending summary, and insight sections and is revisited after new expenses are created.

## 2.2 Code before the micro-optimization

Before the UI optimization, dashboard content inside the scroll view used an eager `VStack`:

```swift
ScrollView {
    VStack(alignment: .leading, spacing: 24) {
        planOverviewSection
        spendingSection
        insightsSection
        exportSection
    }
}
```

Before the loading optimization, dashboard sections were refreshed sequentially:

```swift
if let nextPayday = cachedNextPayday {
    dashboardLoadedSuccessfully = await loadExpenseSummary(
        nextPayday: nextPayday,
        currency: currency
    ) && dashboardLoadedSuccessfully
}
dashboardLoadedSuccessfully = await loadComparativeSpending() && dashboardLoadedSuccessfully
dashboardLoadedSuccessfully = await loadTopCategories() && dashboardLoadedSuccessfully
dashboardLoadedSuccessfully = await loadSavingsProjection() && dashboardLoadedSuccessfully
```

## 2.3 Profiling result before the micro-optimization
<img width="1568" height="784" alt="BEFORE_IMG" src="https://github.com/user-attachments/assets/92ed3e94-9e35-40bd-a10e-d3c6cb3227a1" />
The dashboard loaded its sections sequentially. The average task duration was 429.83 ms, with an average waiting time of 728.22 ms and average suspended time of 728.65 ms, reflecting that each section blocked the start of the next one before the concurrent loading optimization was applied.



<img width="1568" height="722" alt="AFTER_IMG" src="https://github.com/user-attachments/assets/ad147f13-1780-4c58-ac9d-815bfc3d8fd1" />
After replacing VStack with LazyVStack and introducing concurrent loading via async let, the average task duration dropped to 144.36 ms (66% reduction). Average waiting time fell to 177.02 ms (76% less) and average suspended time to 240.26 ms (67% less), confirming that dashboard sections now load in parallel without blocking each other.

| Metric | BEFORE | AFTER | Improvement |
|---|---|---|---|
| Avg Task Duration | 429.83 ms | 144.36 ms | 66% reduction |
| Avg Waiting | 728.22 ms | 177.02 ms | 76% reduction |
| Avg Suspended | 728.65 ms | 240.26 ms | 67% reduction |
| Avg Continuation | 1.82 s | 765.49 ms | 58% reduction |


## 2.4 Micro-optimization implementation

The dashboard view now uses `LazyVStack` inside the scroll view:

```swift
ScrollView {
    LazyVStack(alignment: .leading, spacing: 24) {
        planOverviewSection
        spendingSection
        insightsSection
        exportSection
    }
}
```

Dashboard content loading now groups the summary and BQ requests in one concurrent path with Swift Concurrency:

```swift
async let summaryTask: Result<ExpenseSummary, Error>? = {
    guard let nextPayday else { return nil }
    do {
        return .success(
            try await expensesService.fetchExpenseSummary(
                nextPayday: nextPayday,
                currency: currency
            )
        )
    } catch {
        return .failure(error)
    }
}()

async let comparativeTask: Result<ComparativeSpendingResult, Error> = {
    do {
        return .success(try await comparativeService.fetchComparativeSpending())
    } catch {
        return .failure(error)
    }
}()

async let topCategoriesTask: Result<TopCategoriesResult, Error> = {
    do {
        return .success(try await topCategoriesService.fetchTopCategories())
    } catch {
        return .failure(error)
    }
}()

async let savingsProjectionTask: Result<SavingsProjectionResult, Error> = {
    do {
        return .success(try await savingsProjectionService.fetchSavingsProjection())
    } catch {
        return .failure(error)
    }
}()

let summaryResult = await summaryTask
let comparativeResult = await comparativeTask
let topCategoriesResult = await topCategoriesTask
let savingsProjectionResult = await savingsProjectionTask
```

The implementation lives in:
- `ios/FluxoApp/Fluxo/Fluxo/Features/Dashboard/DashboardView.swift`
- `ios/FluxoApp/Fluxo/Fluxo/Features/Dashboard/DashboardViewModel.swift`

## 2.5 Justification

This micro-optimization reduces unnecessary eager view construction in a scrollable dashboard and reduces waiting between independent dashboard data requests during load and refresh.

## 2.6 Profiling result after the micro-optimization

> **TODO Juan Pablo - required before submission**
>
> Add the profiling evidence for the current optimized dashboard.
>
> 1. Run the current Sprint 4 iOS code that contains `LazyVStack` and `loadDashboardContent(...)`.
> 2. Use the same device, Instruments template, user data, and scenario used for the BEFORE measurement.
> 3. Trigger the same dashboard refresh action.
> 4. Take a clear screenshot where the Instruments timeline and relevant result are readable.
> 5. Paste the screenshot below.
> 6. Write 2-4 lines comparing the AFTER result with the BEFORE result using the same observation or metric.

`TODO Juan Pablo: paste AFTER profiling screenshot and the short comparison here.`

---

# 3. Features Delivered

## 3.1 Sprint 2 features

- User sign in
- User account creation
- Profile photo capture/upload during account creation
- Session restoration and sign out
- First financial plan setup
- Generated financial plan with safe-to-spend until next payday
- Recommended weekly cap
- Target savings recommendation
- Contextual plan insight

## 3.2 Sprint 3 features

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

## 3.3 Sprint 4 features

### Feature 1 - Extended expense management
- Expenses list
- Expense detail
- Edit expense
- Delete expense
- Eventual connectivity messaging for update and delete writes

### Feature 2 - Expense receipt photos
- Receipt photo attachment during expense logging
- Receipt upload to Supabase Storage
- Receipt preview in expense detail
- Receipt image memory and disk caching
- Local preservation of receipt upload state for connectivity recovery

### Feature 3 - Advanced insights
- Category cycle comparison
- Category streaks
- Biggest expense of the current cycle
- Concurrent loading of the three Sprint 4 BQs
- Local insight snapshots with TTL-based cache behavior

---

# 4. Views Implemented in Sprint 4

- `ExpensesListView`
- `ExpenseDetailView`
- `InsightsView`
- `EditExpenseView`

---

# 5. Business Questions

## 5.1 Sprint 2 BQs

1. How much can the user safely spend until the next payday?
2. What weekly spending cap should be recommended until the next payday?
3. What target savings should be recommended for the current cycle?
4. What contextual insight can be generated based on the user’s financial situation and timing?

## 5.2 Sprint 3 BQs

1. How does this user’s weekly spending compare with other users that have a similar income and currency context?
2. Is the user on track to reach the savings goal by the next payday according to the current spending rate?
3. What are the top spending categories across Fluxo users in the recent period?

## 5.3 Sprint 4 BQs

### BQ D - Category cycle comparison
- **Question:** How does the user's spending per category in the current cycle compare with the previous cycle?
- **Use in Fluxo:** the app shows category-level changes between cycles in the advanced insights experience.

### BQ E - Category streaks
- **Question:** Which categories have the longest streak without recent spending?
- **Use in Fluxo:** the app highlights categories where the user has maintained a spending-free streak.

### BQ F - Biggest expense of the cycle
- **Question:** What is the biggest expense in the current cycle and what percentage of the user's budget does it represent?
- **Use in Fluxo:** the app makes high-impact spending visible in relation to the current cycle budget.

---

# 6. Eventual Connectivity Strategies

| Functionality | Strategy | iOS behavior |
|---|---|---|
| Session restoration | `Network falling back to cache` + `At launch time` | Restores protected navigation from saved session data when network validation is temporarily unavailable. |
| Dashboard protected content | `Network falling back to cache` + `Pull (on user demand)` | Loads saved plan and expense content when needed and refreshes when the user pulls to refresh. |
| Setup plan form | `Generic fallback` | Keeps the form usable and preserves local draft input. |
| Plan generation | `Network only` + draft preservation | Uses backend plan generation and keeps the local draft available if the request cannot complete. |
| Sign in and account creation | `Network only` | Uses secure online authentication and shows a feature-specific connectivity message when internet is required. |
| Expense logging | `Network only` + draft preservation | Preserves the expense draft when the create request cannot complete. |
| Expense edit and delete | `Network only` | Shows specific connectivity feedback for update and delete write actions. |
| Expense export | `Network falling back to cache` | Exports saved expense data when it is available locally. |
| Receipt upload | `Network only` + local pending state | Preserves receipt state locally so upload recovery can continue when connectivity returns. |
| Receipt read | `Cached on network response` + `Network falling back to cache` | Reuses cached receipt images after a successful load. |
| Advanced insights | `Cache, falling back to network` + `Expiration policy` | Uses local insight snapshots with TTL behavior and refreshes from the network when needed. |

---

# 7. Local Storage Strategies

| Strategy | Use in Fluxo |
|---|---|
| SwiftData | Stores saved plan, expenses, financial setup data, and `InsightSnapshot` records. |
| Keychain | Stores sensitive authentication session data. |
| UserDefaults | Stores lightweight preferences, sync metadata, and draft/pending state used by forms and receipt recovery. |
| FileManager | Stores exported expense JSON files and disk-backed receipt cache files. |

---

# 8. Multi-threading Strategies

| Strategy | Use in Fluxo |
|---|---|
| Swift Concurrency with `async let` | Loads Sprint 4 advanced insights for BQs D, E, and F concurrently. |
| Swift Concurrency with `async let` | Loads independent dashboard summary and insight sections concurrently during the micro-optimization path. |
| GCD background queue | Performs expense JSON export file work away from the main thread. |

---

# 9. Caching Strategies

| Cache strategy | Use in Fluxo |
|---|---|
| `NSCache` | Keeps reusable images and plan snapshot data in memory. |
| Disk cache | Keeps receipt images available across app launches until their expiration policy removes them. |
| Cached on network response | Stores receipt image data and insight snapshots after successful network retrieval. |
| Expiration policy | Uses TTL behavior for insight snapshots and cached receipt images. |
| Manual refresh bypass | Pull-to-refresh requests fresh content when the user explicitly refreshes protected content. |

---

# 10. Real Device Test

> **TODO Juan Pablo - required for the oral exam**
>
> Verify the Sprint 4 iOS app on a real iPhone before the oral exam.
>
> 1. Install and run the current Sprint 4 build on a real iPhone.
> 2. Record the device model and iOS version used for the test.
> 3. Test these Sprint 4 flows on the device: open expense list, open expense detail, edit an expense, delete an expense, log an expense with a receipt, reopen the receipt detail, and open advanced insights.
> 4. Confirm that the app can be presented from that real device during the oral exam.
> 5. Paste one clear photo or screenshot of the app running on the real iPhone below.
> 6. Add one sentence with the tested device and a short note confirming the flows that were tested.

`TODO Juan Pablo: paste real-device evidence and test note here.`

---

# 11. App Sharing Through Firebase App Distribution

> **TODO Juan Pablo - required within the 10-minute window after the deadline described in the statement**
>
> Share the iOS app with the TAs through Firebase App Distribution.
>
> 1. Create the iOS distributable build required by Firebase App Distribution from the Sprint 4 code.
> 2. Upload the build to Firebase App Distribution.
> 3. Name the Firebase invitation using the required pattern: `isis3510-<team number>-iOS-Sprint4`.
> 4. Ask for the TA Gmail addresses in the Teams channel if they have not been provided.
> 5. Send the individual Firebase invitations to the TAs.
> 6. Include all tester information needed by the TAs, such as useful locations in the app, trial users if the team uses them, and any instruction needed to create a completely new user.
> 7. Paste below the release name and a screenshot or evidence that the Firebase invitations were sent.

`TODO Juan Pablo: paste Firebase release name, tester notes, and invitation evidence here.`

---

# 12. Ethics

> **TODO Juan Pablo - required by the Sprint 4 statement and syllabus**
>
> Add the Sprint 4 ethics artifact required by the course.
>
> 1. Confirm with the team which final ethics artifact is being submitted for Sprint 4.
> 2. Upload the artifact or obtain the final accessible link required by the course.
> 3. Paste the link or embedded artifact below.
> 4. Verify that the link opens for graders before the deadline.

`TODO Juan Pablo: paste the Sprint 4 ethics artifact or link here.`

---

# 13. Repository Tools Evidence

> **TODO Juan Pablo - required process evidence**
>
> Add visible evidence that the team used repository tools during Sprint 4.
>
> 1. Add the Sprint 4 Kanban board screenshot or screenshots.
> 2. Add evidence of Sprint 4 issues or tasks being created and updated.
> 3. Add evidence of the milestone used for Sprint 4 if the team created one.
> 4. Add merge request or pull request evidence showing review/approval workflow when available.
> 5. Make sure screenshots are readable and correspond to Sprint 4 work.

## Kanban Board

`TODO Juan Pablo: paste Sprint 4 Kanban board evidence here.`

## Issues, Milestones, and Review Workflow

`TODO Juan Pablo: paste Sprint 4 issues, milestone, and merge request/pull request evidence here.`
