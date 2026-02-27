# MS6 Optional Deliverable: Value Proposition + UI/UX Foundations

This page covers the two requested parts of MS6: (1) value proposition and differentiation, and (2) key UI/UX decisions including colour palette, fonts, icons and images, UI prototype, and navigational patterns. :contentReference[oaicite:0]{index=0}

---

## 1) Value proposition

At this stage we focus on a single solution idea and go deeper into what makes it valuable and different. :contentReference[oaicite:1]{index=1}

### Problem we solve
People who want to manage their personal finances often face two practical frictions:
1) They do not know how much is truly safe to spend today without breaking the month’s budget.
2) Saving goals exist, but they are not integrated into day to day spending decisions, so goals get postponed.

### Our solution in one sentence
**Master Your Money** is a lightweight budgeting and goals app that turns a monthly budget into an always up to date “safe to spend” number, tracks category limits with clear progress, and keeps savings goals visible and actionable.

### Target users
Individuals who want a simple, low friction way to:
- track spending by categories
- know if they are on track
- progress toward savings goals (e.g., laptop, emergency fund, trip)

### What makes it different from existing solutions
Most finance apps either focus on detailed accounting or on passive dashboards. Our approach is different in three ways:
1) **Safe to spend first:** the main screen prioritizes a single decision friendly metric (remaining to spend) with a clear time context (days left in month).
2) **Progress driven UI:** budgets and goals are shown as progress bars with simple status states (on track, behind, overspent), reducing cognitive load.
3) **Goals and budgeting together:** goals are not buried, they are one tap away and shown with the same progress language, so users connect spending choices with long term outcomes.

---

## 2) UI/UX design foundations

The deliverable requires defining: colour palette and rationale, fonts, icons and images, UI prototype, and navigational patterns. :contentReference[oaicite:2]{index=2}  
All images included in the wiki should be clear and readable. :contentReference[oaicite:3]{index=3}

### 2.1 Colour palette and rationale

The visual identity uses a calm, growth oriented theme where green communicates progress and financial health. Neutral backgrounds keep attention on numbers and progress bars, and semantic colours communicate status quickly.

| Token | Hex | Usage | Rationale |
|---|---:|---|---|
| Primary Green | #22C55E | Primary actions, progress, “On Track” | Green is strongly associated with growth, savings, and positive status |
| Primary Green Dark | #16A34A | Pressed states, emphasis | Improves contrast and clarity for interactive states |
| Background | #F7F8FA | App background | Clean financial feel, reduces visual noise |
| Surface | #FFFFFF | Cards, sheets, containers | Keeps content readable and structured |
| Text Primary | #0F172A | Titles, key numbers | High contrast for primary information |
| Text Secondary | #64748B | Labels, helper text | Visual hierarchy without losing readability |
| Success | #22C55E | On track, good trend | Consistent with primary brand message |
| Warning | #F59E0B | Near limit, attention needed | Caution without alarm |
| Error | #EF4444 | Overspent, negative trend | Immediate recognition for problems |
| Info | #3B82F6 | Neutral highlights (optional) | Used sparingly for informative states |

Accessibility note: key text and important numbers always use high contrast (dark text on light surfaces). Semantic colours are not the only signal; we pair them with labels such as “On Track”, “Behind”, or category names.

---

### 2.2 Fonts

We use platform native fonts for maximum readability and a familiar feel:
- iOS: **SF Pro**
- Android: **Roboto**

Typography scale (applied consistently across screens):
- Large number (Remaining to spend): 32 to 36, bold
- Screen title: 20 to 24, semibold
- Section headers: 16 to 18, semibold
- Body: 14 to 16, regular
- Caption/metadata: 12 to 13, regular

This keeps the interface simple and consistent across platforms while aligning with native design systems.

---

### 2.3 Icons and images

**Icons**
- Style: simple line icons with consistent stroke weight, rounded corners
- Sources: Material Symbols for Android equivalents and SF Symbols style for iOS equivalents
- Usage: categories (housing, groceries, transport, entertainment, shopping), goals (piggy bank, laptop), and navigation icons

**Images**
- Purpose: support the “growth and control” metaphor (e.g., plant and savings imagery on onboarding)
- Rule: images are used sparingly to avoid distracting from numeric information
- Treatment: rounded corners, no heavy filters, consistent lighting

---

### 2.4 UI prototype

The solution already has a proposed UI prototype. :contentReference[oaicite:4]{index=4}  
Below we include the main screens shown in the Figma prototype screenshot.

#### Screens included
1) **Onboarding / Intro**
   - Communicates the promise: track spending, manage cash flow, reach goals
2) **Home / Summary**
   - Shows “Remaining to spend” and quick access to goals and recent transactions
3) **Budget overview**
   - Category list with progress bars and remaining amounts
4) **Plan**
   - Budget and cash flow summary cards, plus monthly expenses breakdown
5) **Goals**
   - Total saved and active goals with progress and target dates
6) **Insights**
   - Balance, spending trend chart, and top categories breakdown

#### Prototype images (embed your uploaded wiki images here)
- ![Prototype overview](./images/ms6-prototype-overview.png)
- ![Home summary](./images/ms6-home-summary.png)
- ![Budget categories](./images/ms6-budget-categories.png)
- ![Goals](./images/ms6-goals.png)
- ![Insights](./images/ms6-insights.png)

(Images must be uploaded into the GitHub Wiki repository so the wiki remains self contained. :contentReference[oaicite:5]{index=5})

---

### 2.5 Navigational patterns

Navigation is designed for fast switching between primary sections and a clear hierarchy inside each section.

**Primary navigation**
- Bottom tab navigation with 3 to 5 main destinations:
  - Home
  - Plan or Budget
  - Goals
  - Insights or Profile

**Secondary navigation**
- Within each tab, deeper screens open using standard stacked navigation (push):
  - Category detail from Budget list
  - Goal detail from Goals list
  - Transaction detail from recent activity

**Primary actions**
- A prominent “+” action (floating button or top right action) to add:
  - transaction
  - category
  - goal contribution or new goal

**Feedback and states**
- Progress indicators are used when loading or syncing
- Alerts are used for confirmations and important warnings (e.g., delete, overspent notifications)
- Date pickers are used for target dates and filtering time ranges in insights

---

## Notes for consistency and quality
- Keep the same format and structure across all sections. :contentReference[oaicite:6]{index=6}
- Do not upload pixelated screenshots. :contentReference[oaicite:7]{index=7}
- This MS6 page is meant to get feedback for MS7 and the GUI of the full app. :contentReference[oaicite:8]{index=8}