# Sprint 3

## 1. Features Delivered in This Sprint

### Feature 1
- **User sign in**
- Registered users can sign in with email and password to access their financial information.

### Feature 2
- **User account creation**
- New users can create an account by entering their full name, email, password, and accepting terms and privacy.

### Feature 3
- **Profile photo capture/upload during account creation**
- Users can capture or select a profile photo as part of the registration flow.

### Feature 4
- **Session restoration and sign out**
- The app restores a previously authenticated session and allows the user to sign out from protected views.

### Feature 5
- **First financial plan setup**
- Users can register their currency, monthly income, fixed monthly expenses, monthly savings goal, and next payday in order to generate their first plan.

### Feature 6
- **Automatic local context detection with manual fallback**
- The app attempts to detect the user’s local context and currency, while still allowing manual currency entry if automatic detection is not available.

### Feature 7
- **Generated financial plan dashboard**
- The dashboard shows the user’s initial budget until next payday, remaining budget, recommended weekly cap, target savings, and contextual insight.

### Feature 8
- **Spending snapshot**
- The dashboard shows how much the user has spent this week and how much has been spent since the last paycheck.

### Feature 9
- **Expense logging**
- Users can register a new expense by entering amount, category, optional note, and date.

### Feature 10
- **Expense export**
- Users can export their expenses in JSON format from the dashboard.

### Feature 11
- **Business Question: Comparative spending**
- The app shows how the user’s weekly spending compares with a cohort of users with similar income and currency context.

### Feature 12
- **Business Question: Savings projection**
- The app estimates whether the user is on track to reach the savings goal by the next payday.

### Feature 13
- **Business Question: Top categories**
- The app shows the most frequent expense categories across the aggregated dataset.

### Feature 14
- **Protected dashboard with saved offline data**
- When previously saved data exists, the dashboard can still show the user’s plan and spending information under unstable connectivity.

### Feature 15
- **Draft recovery for setup plan and expense logging**
- The app preserves user-entered drafts for the setup form and expense form, allowing the user to recover them if the process is interrupted.


---

## 2. Design solutions with eventual connectivity strategies

## Eventual Connectivity Design

### Design rationale

Our eventual connectivity design follows the strategies presented in class. We did not use one single strategy for the whole app, because Fluxo has different kinds of functionalities: protected views that must remain usable under unstable connectivity, backend-dependent actions that cannot be executed locally, and forms where preserving user input is essential.

For this reason, we combined the following lecture strategies:
- `Network falling back to cache`
- `Network only`
- `Generic fallback`
- `At launch time`
- `Pull (on user demand)`

We did **not** design the app as `Always online`, because that would make the protected experience unusable when connectivity is lost. We also did **not** design it as `Always offline`, because several features depend on backend services and analytical processing.

The design goal was to avoid the anti-patterns discussed in class:
- blocked app
- stuck progress notification
- non-informative message
- lost content
- non-existent result notification
- redirection to an unusable protected view

### Managed eventual connectivity scenarios

#### 1. User opens the app with a previously stored session but no internet
**Strategy:** `Network falling back to cache` + `At launch time`  
**App behavior:** at launch, the app first tries to validate the session with the backend. If the device has no connectivity, the app restores the authenticated user from the locally stored session token and keeps the protected navigation available.  
**Why we chose it:** the app should not block the user or force a new login when the device is temporarily offline. This avoids the **blocked app** anti-pattern and preserves access to protected views.

#### 2. User reaches the dashboard while offline and there is previously saved data
**Strategy:** `Network falling back to cache` + `At launch time`  
**App behavior:** the app first tries to retrieve the latest plan and expenses from the backend. If that fails because of connectivity, it loads the saved local version of the plan and the expense data already stored on the device. The dashboard remains usable, and the user sees a message indicating that saved data is being shown offline.  
**Why we chose it:** the dashboard is a protected view and must remain useful even without connectivity. This avoids **lost content** and **redirection without connectivity check**.

#### 3. User performs pull-to-refresh on the dashboard
**Strategy:** `Pull (on user demand)`  
**App behavior:** when the user pulls to refresh, the app tries to fetch the newest plan and insight data from the backend. If the full refresh succeeds, the dashboard updates and the `Last synced` label is updated. If some elements fail to refresh, the app preserves the previous visible content whenever possible instead of replacing everything with an error state.  
**Why we chose it:** this gives the user explicit control over data retrieval and is the simplest fetching strategy for a student project. It also prevents the **stuck progress notification** and **unclear behavior** anti-patterns.

#### 4. User opens the setup plan flow without connectivity
**Strategy:** `Generic fallback` + `At launch time`  
**App behavior:** the app tries to retrieve the latest plan snapshot and detect the user’s local context at launch time. If the context detection cannot be completed, the screen still opens and the user can manually enter the currency and financial values.  
**Why we chose it:** setup is a protected view, so the user must still be able to continue using it even if connectivity is not available. This avoids the app becoming unusable due to one failed network dependency.

#### 5. User is filling the setup form and connectivity is lost before generating the plan
**Strategy:** `Network only` for plan generation + `Generic fallback` for the failure case  
**App behavior:** generating the first plan still requires the backend, so the action itself is not executed offline. However, when connectivity is lost, the app preserves the draft locally and shows a message explaining that the plan could not be generated but the form data is still saved on the device. When the user comes back to the screen, the draft is restored.  
**Why we chose it:** the plan generation request depends on backend logic, but the user input must not be lost. This directly avoids the **lost content** anti-pattern from the class examples.

#### 6. User tries to sign in while offline
**Strategy:** `Network only`  
**App behavior:** sign in is not executed locally. If the user tries to sign in without connectivity, the app shows a specific message indicating that sign in requires internet connection.  
**Why we chose it:** authentication is a backend-dependent action and should not be simulated locally. The important part is to provide a clear result notification instead of a generic error.

#### 7. User tries to create an account while offline
**Strategy:** `Network only`  
**App behavior:** create account is not executed locally. If there is no connectivity, the app shows a feature-specific message indicating that account creation requires internet connection.  
**Why we chose it:** account creation is a server-side operation and should not be executed from local cache. The design choice here is not offline execution, but clear and predictable feedback.

#### 8. User creates an account, but the optional profile synchronization cannot finish
**Strategy:** `Generic fallback`  
**App behavior:** once the authentication account is successfully created, the app allows the user to continue even if the optional profile synchronization or avatar upload cannot be completed. A pending notice is shown later to explain that the account exists, but the profile sync should be retried later.  
**Why we chose it:** this prevents the user from being blocked in a partial-success state and avoids **unclear behavior**.

#### 9. User fills the log expense form and connectivity is lost before saving
**Strategy:** `Network only` for expense creation + `Generic fallback` for the failure case  
**App behavior:** saving the expense still requires the backend, so the write operation itself is not executed offline. If connectivity is lost, the app preserves the expense draft locally, shows a message that the draft is still saved on the device, and allows the user to retry later. When reopening the form, the draft is restored.  
**Why we chose it:** expense creation is a write action, but the user input must not disappear. This avoids the **lost content** and **non-existent result notification** anti-patterns.

#### 10. User exports expenses while offline
**Strategy:** `Network falling back to cache`  
**App behavior:** the app first tries to fetch the newest expenses. If connectivity is unavailable but there are locally saved expenses, the export can still be created from that saved data. If there is no saved copy, the app shows a clear message instead of exporting an empty result silently.  
**Why we chose it:** export is more useful if it can still work from previously saved content. This makes the feature usable in offline scenarios without requiring additional backend interaction.

### Protected view argument

A key design decision in our app is that eventual connectivity is not handled with a single default offline screen. Instead, we explicitly support useful behavior in protected views:

- `Setup Plan` remains navigable and editable even when connectivity is unstable
- `Dashboard` remains accessible with saved plan and expense data

This is important because the rubric requires offline navigation and offline features inside protected views. Our design satisfies that requirement by preserving access to the user’s financial workflow even when backend communication is temporarily unavailable.

### Final argument for our design choices

Our choices are appropriate for Fluxo because the app mixes:
- critical protected content that should remain visible (`Dashboard`, `Setup Plan`)
- backend-only operations (`Sign in`, `Create account`, `Generate plan`, `Save expense`)
- user-entered forms where preserving content is essential

Therefore:
- we used `Network falling back to cache` for protected content that should remain available
- we used `Network only` for backend-dependent actions
- we used `Generic fallback` whenever a meaningful local alternative was needed
- we used `At launch time` for session/bootstrap behavior
- we used `Pull (on user demand)` for explicit refresh of protected content

This design keeps the app predictable, avoids the anti-patterns discussed in class, and provides an offline experience that is simple, intentional, and aligned with the project scope.

---

## 3. Business Questions (BQs) for this sprint

### BQ 1
- **Question:** How does this user’s weekly spending compare with other users that have a similar income and currency context?
- **Type:** `Type 2 - Direct user experience improvement`
- **How Fluxo uses it:** the app displays the user’s weekly spending against a similar-user cohort average and percentile position.
- **Current implementation in Fluxo:** this is shown in the `How you compare` insight card.

### BQ 2
- **Question:** Is the user on track to reach the savings goal by the next payday according to the current spending rate?
- **Type:** `Type 2 - Direct user experience improvement`
- **How Fluxo uses it:** the app estimates projected savings, compares them with the savings goal, and tells the user whether they are on track or off track.
- **Current implementation in Fluxo:** this is shown in the `Savings projection` insight card.

### BQ 3
- **Question:** What are the top spending categories across Fluxo users in the recent period?
- **Type:** `Type*`
- **How Fluxo uses it:** the app shows the most frequent spending categories and their percentages across the aggregated expense dataset.
- **Current implementation in Fluxo:** this is shown in the `Top categories` insight card.

---
## 4. Strategies


### Local storage strategies
- **SwiftData**
  - We use SwiftData as the main persistent local storage for `LocalPlan`, `LocalExpense`, and `LocalFinancialSetup`.
  - It stores the user’s saved plan, expenses, and setup data on the device.
  - This is the main local storage used to support protected views and offline recovery.

- **Keychain**
  - We use Keychain to store sensitive session data such as the access token and refresh token.
  - This allows the app to restore a previous session securely.

- **UserDefaults**
  - We use UserDefaults for lightweight local preferences and drafts.
  - Examples: `lastSeenCurrency`, `lastSyncAt`, setup draft, expense draft, and pending notices.

- **FileManager**
  - We use FileManager to export expenses as a local JSON file in the app’s Documents directory.
  - This supports the `Export expenses (JSON)` feature.

### Multi-threading strategies

- **Grand Central Dispatch (GCD) for file export**

  - The JSON encoding and disk write in `exportExpensesToFile()` are dispatched to a background thread using `DispatchQueue.global(qos: .background).async`, keeping the main thread free. Once the write completes, UI state is updated back on the main thread via `DispatchQueue.main.async`. This supports the Export expenses (JSON) feature.


### Caching strategies
- **In-memory cache with `NSCache`**
  - We use `NSCache` to temporarily cache the latest `PlanSnapshot` in memory.
  - This improves performance when the user accesses the dashboard again during the same app session.

- **Cached on network response**
  - When the app successfully retrieves the latest plan snapshot from the network, it stores that result in the memory cache.
  - This means the cache is updated after a successful network response.

- **Manual refresh bypass**
  - When the user performs `pull to refresh`, the app bypasses the memory cache and requests fresh data from the backend.
  - This keeps the cache useful, but still allows the user to explicitly request the newest content.

---
## 5. Kanban Board
- Gabriel Padilla
<div align="left" style="width: 100%;">
<img width="2010" height="1122" alt="Captura de pantalla 2026-04-24 a la(s) 8 05 19 p m" src="https://github.com/user-attachments/assets/651adb0a-4a86-4892-a622-a5f596b5d455" />
</div>
- Pablo Galindo
<div align="left" style="width: 100%;">
<img width="2126" height="1106" alt="Captura de pantalla 2026-04-24 a la(s) 8 05 41 p m" src="https://github.com/user-attachments/assets/10dfba33-a6d9-4bb9-9b28-b528203afe82" />
</div>

- Juan Pablo Rivera
<div align="left" style="width: 100%;">
<img width="2146" height="960" alt="Captura de pantalla 2026-04-24 a la(s) 8 06 06 p m" src="https://github.com/user-attachments/assets/d9b82f2c-946f-4ac6-864d-c00f7aafa398" />
</div>


## 6. Ethics


https://github.com/user-attachments/assets/747a0a0d-f7bb-40bc-a3f1-941cb4159aa3



