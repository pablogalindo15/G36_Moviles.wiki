# Sprint 1 – Solution Context and Design  
**Course:** ISIS-3510 Construcción de Aplicaciones Móviles  
**Sprint:** 1   
**Team Members (6):**
- Pablo Galindo
- Gabriel Padilla
- Catalina Velez
- Mauricio Martinez
- Julian Ferreira
- Juan Pablo Rivera

---

# 1. Problem, Solution, Revenue Model & Value Proposition (5 pts)

## 1.1 Problem Description

University students face persistent difficulties in managing their personal finances due to the accumulation of small daily expenses, irregular income patterns, and the limitations of existing budgeting tools. Micro-expenses such as coffee, snacks, transport, and spontaneous social plans are often perceived as insignificant in isolation, yet they accumulate throughout the week and lead to unexpected financial stress. Additionally, recurring subscriptions and automatic charges frequently go unnoticed, creating “balance surprises” that reinforce a sense of loss of control.

Many students rely on mental estimates instead of structured tracking, mainly because traditional finance applications require manual input, complex setup, or constant categorization. This high cognitive effort discourages consistent use and leads to abandonment after a few days. As a result, students often realize they have overspent only after the fact, which generates anxiety, guilt, and reactive spending behavior (e.g., cutting expenses abruptly). The core problem is not the lack of information, but the lack of actionable, timely, and low-effort financial guidance that supports everyday decisions before overspending occurs.

## 1.2 Proposed Solution


### General solution (high-level)
We propose a **Smart Finance and Spending Habits Tracker** that reduces friction and helps students make fast decisions before overspending happens. Instead of forcing users to manually categorize every purchase or build complex budgets, the solution focuses on three principles:
1) **One clear weekly guardrail**,  
2) **Automatic detection of hidden money leaks**, and  
3) **Simple nudges at the moment of spending**.

### How it would solve the problem (main components)

#### 1) Safe-to-Spend (weekly guardrail)
The app starts with a single number: **“Safe-to-Spend Today/This Week”**.  
This value is calculated from the user’s available money for the week and their spending pace so far. The objective is to eliminate mental math and answer the question students actually have in real life: *“Can I afford this right now and still be okay later this week?”*  
A weekly progress indicator shows whether the user is on track or drifting off track.

#### 2) Micro-Spend Radar (make small expenses visible)
To address the fact that small purchases accumulate unnoticed, the app highlights **micro-expending patterns** (coffee, snacks, impulse buys) and shows how they add up across the week.  
Instead of blaming the user, it surfaces simple insights like “Most micro-spending happens between classes” and offers **small, realistic adjustments** (for example: set a daily snack cap, reduce one coffee per day, or define a weekly micro-spend limit).  
The purpose is habit awareness: turning “I don’t know where my money went” into a visible pattern.

#### 3) Subscription Sentinel (stop recurring leaks)
The solution automatically detects **recurring charges** and flags:
- subscriptions renewing soon,
- subscriptions that increased in price,
- subscriptions the user might have forgotten.

It then reduces friction by making actions quick: **review, pause, or cancel**.  
This prevents the common “balance surprise” moment, where students feel they lost money without noticing.

#### 4) Purchase Check (support the decision moment)
For the exact moment when a student is about to spend (a night out, an online purchase, dinner after class), the app provides a quick “impact check.”  
The user enters an estimated cost, and the app immediately shows how that cost would affect their **Safe-to-Spend** for the week. If the purchase creates risk, the app suggests alternatives (lower-cost options or spending limits) without forcing the student to cancel the plan.  
This keeps flexibility while still maintaining control.

### Expected result
By combining a weekly guardrail (Safe-to-Spend), visibility into micro-expenses (Micro-Spend Radar), and prevention of hidden recurring leaks (Subscription Sentinel), the solution helps students stay aware with minimal effort, reduce surprises, and make better decisions in real time. The key is that the system is designed to be **lightweight, fast, and behavior-oriented**, not a heavy budgeting spreadsheet.


## 1.3 Revenue Model
**Primary Revenue Stream:** Freemium subscription model. The core features (Safe-to-Spend indicator and basic subscription detection) are free, while advanced features such as predictive spending insights, advanced micro-spend analytics, and personalized financial recommendations are available under a monthly or annual premium subscription.

**Secondary Revenue Stream:** The app can be offered as a financial wellness tool for universities, bundled into student orientation programs or mental health initiatives. Institutions would pay a licensing or per-student access fee to provide the platform to their students as part of campus wellbeing services.

**Pricing Model:**

Free tier: access to the core Safe-to-Spend feature and basic subscription detection.
Premium tier: between COP 8,000 – 12,000 per month, or a discounted annual plan (~COP 80,000 – 100,000 per year).

The pricing is intentionally affordable for university students, lowering adoption barriers while creating a sustainable recurring revenue stream. This positioning supports early user growth and encourages long-term retention before introducing higher-tier features in the future.

**Cost Structure:** The main costs of Smart Finance are primarily technological and operational, since it is a fully digital product.

1. Cloud Infrastructure and Hosting
Costs related to servers, databases, storage, and computing power for running analytics and pattern detection. These expenses scale with user growth.

2. Development and Maintenance
Ongoing costs for software development, bug fixes, feature improvements, and performance optimization.

3. Security and Compliance
Investment in data encryption, secure authentication systems, and compliance with financial data protection regulations.

4. API Integrations
Costs associated with integrating banking APIs or third-party financial data providers.

5. Marketing and User Acquisition
Digital marketing campaigns, university partnerships, and promotional efforts to attract and retain users.

Since the product is digital, there are no physical production or distribution costs, making it highly scalable once the core infrastructure is established.

**Scalability Strategy:**

1. Horizontal Technological Scalability
The platform can scale through cloud infrastructure that automatically adjusts computing power and storage as the user base grows. This ensures performance stability while accommodating increased data processing from spending analytics.

2. Geographic Expansion
The app can expand beyond its initial university market by adapting to different currencies, financial regulations, and banking integrations. Localization allows expansion to other cities and countries without redesigning the core system.

3. Segment Expansion
After focusing on university students, the product can expand to young professionals, freelancers with irregular income and families managing shared budgets. Each segment can unlock new premium features.

4. Feature-Based Upscaling
New premium modules can be added without changing the core architecture, increasing average revenue per user.

5. Institutional Partnerships
The app can scale through partnerships with universities and student support programs, offering institutional licenses and increasing adoption without high individual acquisition costs.

Because the product has no physical distribution constraints, scaling mainly depends on infrastructure capacity, data security, and strategic partnerships.

## 1.4 Value Proposition
**Target Customer Segment:** University students and young adults (18–28 years old) with limited or irregular income who struggle with impulsive spending, micro-expenses, and forgotten subscriptions, and who find traditional budgeting apps too complex or time-consuming.

**Core Value Delivered: Immediate financial clarity before overspending happens.**

**Differentiation vs Alternatives:** Smart Finance differentiates itself from traditional budgeting and banking apps by focusing on simplicity, prevention, and real-life decision support rather than complex financial management.

1. Prevention over Retrospection
Most banking and budgeting apps show past transactions. Smart Finance focuses on preventing overspending by providing forward-looking insights and timely alerts before financial stress occurs.

2. Weekly Rhythm vs. Monthly Budgets
Traditional tools rely on rigid monthly budgets. Smart Finance aligns with students’ real spending cycles by focusing on weekly guardrails and short-term clarity.

3. Low Friction Experience
Many financial apps require heavy manual categorization and constant input. Smart Finance minimizes user effort by automating pattern detection and reducing unnecessary steps.

4. Behavioral Design, Not Accounting Tools
Instead of presenting complex charts and financial reports, the app delivers simple, actionable guidance tailored to everyday decisions.

5. Designed for Students, Not General Consumers
While most finance apps target broad audiences, Smart Finance is intentionally built around the financial behavior and constraints of university students and young adults.

**Why Now?** 

Smart Finance is especially relevant today due to shifts in financial behavior and economic pressure among young adults. Students face rising living costs, increasing subscription-based services, and greater financial uncertainty. At the same time, digital payments and micro-transactions have made spending more fragmented and less visible, causing small expenses to accumulate unnoticed. In this context, a lightweight, preventive, and behavior-focused financial clarity tool like Smart Finance responds directly to current market needs.

**How do the Smart Features help generate value?**

The smart features of the application generate value by transforming raw financial data into simple, actionable insights that support real-time decision-making. Features such as the Safe-to-Spend indicator, Micro-Spend Radar, and Subscription Sentinel analyze spending behavior and detect patterns automatically. Instead of requiring users to manually track expenses or interpret complex financial reports, the system provides clear signals about whether their current spending pace is sustainable.

This reduces cognitive effort and financial uncertainty for students, allowing them to make faster and more informed decisions. By anticipating potential overspending and highlighting hidden expense patterns, the smart features shift the experience from reactive tracking to proactive financial awareness. As a result, users gain greater control over their spending habits with minimal effort.

**How do the CAS Features help generate value?**

The CAS (Context-Aware System) features generate value by adapting the app’s behavior and recommendations based on the user’s current context and financial situation. The system evaluates variables such as spending pace, time within the week, and recent transaction patterns to provide personalized feedback.

For example, when a user considers a purchase, the Purchase Check feature immediately shows how that expense would affect their remaining safe-to-spend balance for the week. This context-aware feedback helps users understand the impact of their decisions at the exact moment they are about to spend.

By providing timely and relevant guidance instead of static financial reports, CAS features support better behavioral decisions and reduce impulsive spending. This contextual intelligence makes the app more helpful, personalized, and aligned with real-life financial behavior.

---

# 2. PAS Structure (12 PAS Required – 5 pts)

## Julian Ferreira

### PAS 1

List | Description
-- | --
PROBLEM | A student reaches the end of the week and feels stressed because they don’t know where their money went, even though they “didn’t buy anything big.”
ALTERNATIVES | They check their bank balance and try to remember purchases mentally, but they forget small daily expenses and cannot see clear categories or trends.
SOLUTIONS | A Smart Finance App automatically tracks transactions, categorizes them, and shows a simple weekly breakdown that explains where the money went.

### PAS 2

List | Description
-- | --
PROBLEM | A student thinks they have enough money to go out, but later realizes they are almost at zero and has to cancel plans.
ALTERNATIVES | They refresh their banking app repeatedly and make decisions based only on the current balance, without forecasting the rest of the week.
SOLUTIONS | The app predicts “safe-to-spend” money and warns: “If you spend at this rate, you may run out before Friday.”
---
## Pablo Galindo

### PAS 3

List | Description
-- | --
PROBLEM | A student wants to save, but giving up spending is not the hardest part—the hardest part is tracking and categorizing every purchase manually.
ALTERNATIVES | They try spreadsheets or finance apps for a few days, but stop because logging every snack or coffee feels like extra work.
SOLUTIONS | The app auto-imports transactions (Apple Pay / Google Pay / bank sync) and only asks for manual input when needed (cash), reducing friction.

### PAS 4

List | Description
-- | --
PROBLEM | A student repeatedly overspends on “small things” like snacks and quick meals, and later realizes it affects bigger priorities.
ALTERNATIVES | They keep saying “I’ll be more careful,” but they don’t quantify how much those micro-expenses add up.
SOLUTIONS | The app detects micro-transaction patterns and displays a clear weekly total, plus a gentle alert when spending spikes.
---
## Gabriel Padilla

### PAS 5

List | Description
-- | --
PROBLEM | A student keeps paying for subscriptions they barely use and only notices when the charge appears.
ALTERNATIVES | They ignore the charge or postpone canceling because finding subscriptions across apps and emails is annoying.
SOLUTIONS | The app detects recurring payments, lists them in one place, and sends a soft reminder like: “You paid this 3 months in a row—still using it?”

### PAS 6


List | Description
-- | --
PROBLEM | A student wants to feel in control of money, but their finances feel unpredictable across the month.
ALTERNATIVES | They rely on vague rules like “I’ll spend less,” without a clear monthly plan or spending limits per category.
SOLUTIONS | The app creates a simple student budget template (food, transport, hobbies) and shows progress bars for each category.

---

## Mauricio Martinez

### PAS 7

List | Description
-- | --
PROBLEM | A student receives money (allowance) but doesn’t separate savings early, so it disappears through random spending.
ALTERNATIVES | They try to save “what’s left,” but there is rarely anything left at the end of the month.
SOLUTIONS | The app suggests an automatic “save-first” rule and tracks whether the saving goal is still on track each week.

### PAS 8

List | Description
-- | --
PROBLEM | A student feels guilty after going out with friends because the spending is higher than expected.
ALTERNATIVES | They tell themselves they will “compensate later,” but they do not adjust other spending categories realistically.
SOLUTIONS | The app detects an unusual outing expense and suggests a small adjustment plan for the rest of the week to stay within budget.


---

## Juan Pablo Rivera

### PAS 9

List | Description
-- | --
PROBLEM | A student sometimes uses cash, and this creates blind spots that break their financial tracking.
ALTERNATIVES | They skip registering cash expenses because it is inconvenient, so categories become inaccurate.
SOLUTIONS | The app allows fast cash logging (two taps + category suggestion) so the user can keep tracking without effort.


### PAS 10

List | Description
-- | --
PROBLEM | A student wants financial alerts, but aggressive warnings would feel stressful and annoying.
ALTERNATIVES | They disable notifications entirely, losing the value of reminders and guidance.
SOLUTIONS | The app offers “soft” personalized notifications (with name and tone preference) to keep trust and reduce anxiety.
---

## Catalina Velez

### PAS 11

List | Description
-- | --
PROBLEM | A student wants to trust a finance app, but worries about privacy and security when connecting accounts.
ALTERNATIVES | They avoid finance apps or only use the bank app, even though it lacks insights and habit support.
SOLUTIONS | The app connects through trusted payment platforms, never requests card security codes, and clearly explains what data is used and why.


### PAS 12

List | Description
-- | --
PROBLEM | A student wants to “spend better,” not just “spend less,” but they don’t know which expenses are actually worth it.
ALTERNATIVES | They cut random things temporarily, then return to the same habits because there is no feedback loop.
SOLUTIONS | The app highlights “high-cost / low-value” patterns and suggests smarter alternatives while still allowing intentional spending.

---

# 3. Context Canvas (5 pts)

<!-- Insert the Context Canvas here (image or structured content), following the course slides/book. -->
<img width="2048" height="1112" alt="Variable connectivity and usage on the move (transportcampus) requires partial offline mode and a fast UI with few steps  Smartphone as the primary device; smartwatch for quick alerts; laptop is n" src="https://github.com/user-attachments/assets/1ecb5f6c-016c-44fb-a04e-fe837f5d4a83" />
 />

## 3.1 Users & Stakeholders

- **Primary Users:**
  - University students who struggle to understand and control their personal finances.
  - Students with frequent micro-expenses, irregular income, and weekly spending variability.
  - Smartphone-first users who need quick alerts and low-effort financial tracking.
  - Students with low tolerance for manual expense logging.

- **Secondary Users:**
  - Students using tablets as secondary devices.
  - Students using smartwatches for quick notifications and alerts.
  - Users interested in behavioral insights and spending pattern recommendations.

- **Indirect Stakeholders:**
  - Universities (student wellbeing and financial stability impact).
  - Families supporting students financially.
  - Financial institutions providing payment services.
  - App stores (Google Play / App Store).

- **Strategic Partners:**
  - Apple Pay
  - Google Pay
  - Banking APIs / Financial institutions
  - Backend analytics and data processing infrastructure providers
  - Push notification service providers

---

## 3.2 Environment

- **Physical Context:**
  - Usage in dynamic environments such as campus and public transportation.
  - Mobile-first interaction (on the move).
  - Variable connectivity conditions.
  - Need for offline or low-data mode functionality.

- **Technological Context:**
  - Integration with external financial and payment services (Apple Pay, Google Pay, banking APIs).
  - Use of camera recognition for object and person detection.
  - Microphone input for voice interaction.
  - REST APIs for backend services.
  - Analytics pipelines for behavior analysis.
  - Push notification systems.
  - Multi-device ecosystem (smartphone primary, tablet secondary, smartwatch notifications).

- **Social Context:**
  - Students experience stress, loss of control, and anxiety related to finances.
  - High sensitivity to privacy and trust.
  - Low financial literacy variability.
  - Resistance to apps requiring manual expense input.
  - Need for non-intrusive alerts and recommendations.

- **Economic Context:**
  - Irregular income sources (allowances, part-time jobs).
  - Frequent micro-transactions (transport, food, small purchases).
  - Weekly and monthly spending variability.
  - Cost sensitivity toward subscription-based apps.

- **Legal/Regulatory Context:**
  - Compliance with data protection and privacy regulations.
  - Secure processing of financial transaction metadata.
  - Explicit consent for behavioral data usage.
  - Ethical handling of financial behavior analytics.

---

## 3.3 Constraints

- **Technical Constraints:**
  - Integration with banking APIs may be restricted or unavailable.
  - Accuracy of spending categorization depends on data quality.
  - Real-time analytics requires stable connectivity and processing power.
  - Notification overload may cause app abandonment.
  - Ethical use and secure storage of behavioral financial data must be guaranteed.

- **Business Constraints:**
  - Users may resist connecting bank accounts due to privacy concerns.
  - Trust must be built before enabling transaction analysis.
  - Students abandon apps requiring manual expense input.
  - Revenue model must be aligned with student affordability.

- **Regulatory Constraints:**
  - Data privacy and financial data protection requirements.
  - Secure API communication standards.
  - Explicit user consent for camera, microphone, and financial data access.

- **Resource Constraints:**
  - Smartphone is the primary device.
  - Tablet access is secondary.
  - Smartwatch functionality limited to notifications and quick alerts.
  - Dependency on third-party APIs and external financial systems.

---

## 3.4 Assumptions

- **Assumption 1:**
  Students are willing to grant camera and transaction metadata access if value and privacy transparency are clearly communicated.

- **Assumption 2:**
  Automating expense tracking through recognition and pattern detection reduces friction compared to manual logging.

- **Assumption 3:**
  Personalized, timely, and non-intrusive alerts increase financial awareness and reduce overspending behavior.

---

# 4. Personas (3 Prospective + 1 Analytics) – 5 pts

---

#### P-01: Joaquin
- Persona template image (filled):
<img width="1521" height="1636" alt="PP" src="https://github.com/user-attachments/assets/129b6d30-ac54-431d-a1d1-6363a80f25f4" />
- Short description (2-4 lines): Undergraduate student who manages money week-to-week using a limited allowance and occasional income. She struggles to notice how small daily expenses accumulate and often realizes overspending too late. She wants a simple, automatic way to understand how much she can safely spend and stay in control without tracking everything manually.

#### P-02: Mateo Ramirez
- Persona template image (filled):
<img width="1521" height="1636" alt="PERSONA2" src="https://github.com/user-attachments/assets/5f8b5dd0-c765-4057-801d-b358bc1112ee" />
- Short description (2-4 lines): Mateo is a postgraduate student with irregular income who values financial stability and independence.
Although financially literate and comfortable with digital tools, income variability makes it difficult for art him to feel consistently in control of his spending. He seeks automated, adaptive guidance that reduces mental effort while providing confidence in daily and weekly financial decisions.

#### P-03: Camila Torres
- Persona template image (filled):
<img width="1521" height="1636" alt="PERSONA3" src="https://github.com/user-attachments/assets/b5d8a7e4-8a7c-404c-80bb-ecc6313975f7" />
- Short description (2-4 lines): Camila is a university student with a fixed income who wants to save money while maintaining an active social life. She feels stressed by small, everyday expenses that add up over time and wants a simple, automated way to understand and control her spending without constant manual tracking.

## New persona (Analytic Persona)
- Persona template image (filled):
<img width="1522" height="1636" alt="AnalyticsPersona" src="https://github.com/user-attachments/assets/a288581e-c9a9-430c-bea0-db14ab983275" />
-Short description (2-4 lines): Laura Gómez is a Student Wellbeing Data Coordinator who analyzes aggregated student behavior trends to detect early signals of financial stress. She does not focus on individual transactions, but on patterns that can inform institutional support strategies. She needs privacy-safe, explainable insights to design proactive interventions and justify decisions to university leadership.

---

# 5. Empathy Maps (4 Required – 5 pts)

---

#### EM-03:
- Empathy map image:
  - <img width="500" height="650" alt="image" src="https://github.com/user-attachments/assets/12a3cf5f-79cc-498c-84d1-6cd12e7e31e7" />


#### EM-04:
- Empathy map image:
  - <img width="500" height="650" alt="image" src="https://github.com/user-attachments/assets/995f4c90-0e18-4b5a-958b-aa6f97221639" />


#### EM-05:
- Empathy map image:
  - <img width="500" height="650" alt="image" src="https://github.com/user-attachments/assets/b7ec74d1-73ce-4f38-acb0-bc2260468a0a" />

#### EM-06:
- Empathy map image:
  - <img width="500" height="650" alt="image" src="https://github.com/user-attachments/assets/3c0950b3-53aa-45d2-ad79-d16ff904d7cf" />


---

# 6. Business Questions (14 Total – 10 pts)

> Distribution Required:
> - ≥2 Type 1
> - ≥4 Type 2
> - ≥4 Type 3
> - ≥2 Type 4
> - ≥2 Type 5

---

## Type 1 – App Telemetry (2+)

1. What percentage of the sessions in the last week experienced transaction-sync failures (Apple Pay/Google Pay/bank connection), and on which screens do these failures happen most often?
2. What are the app minimum requirements in terms of cpu and ram?
3. How does app performance vary across different device models, operating systems, and hardware configurations?
4. What is the battery consumption per 10 minutes of active use, segmented by feature.
5. What is the average app loading time (ms) and crash rate (%) per device model and OS version during the last 7 days?

---

## Type 2 – Direct User Experience Improvement (4+)

1. For a given user, how much money has been spent in non-essential categories during the last 5 days compared to their weekly spending threshold?
2. For a user who has already spent more than 80% of their monthly budget and still has 10 days left in the month, what personalized alert should the app show today to help them adjust spending without increasing stress?
3. At which step in the weekly spending overview do users most frequently drop off, and how can we simplify that interaction to reduce friction?
4. Which spending category is the user most likely to overspend in during the next 72 hours, based on their last 4 weeks of patterns?
5. For a specific user, how many days in the last 14 days did their daily micro-spending exceed their defined daily limit?
6. Which are the usual users’ spendings on each spending category specified by the app?

---

## Type 3 – Business Strategy / Growth (4+)

1. Which core app functionalities are used less than 3 times per user per week during the last 30 days?
2. Which notification types have the highest opt-out rate (%) and the lowest open-to-action rate (%)?
3. What is the abandonment rate (%) of users who start but do not complete the weekly budget configuration process?
4. Which budgeting features (e.g., weekly summaries, spending insights, category limits, visual charts) are most frequently accessed but abandoned before completion, indicating friction or low perceived value in the current design?
5. Which feature contributes most to improving user engagement and financial discipline?
6. The users that have the alert notifications option on, stay more in the app, that the ones who don’t?

---

## Type 4 – Predictive / Optimization (2+)

1. What percentage of users categorized as university students cancel at least one recurring subscription within 30 days after receiving a subscription alert, segmented by subscription type?
2. During which hourly ranges does the highest volume of aggregated micro-transactions (under 20,000 COP) occur by geographic area?
3. How can aggregated and anonymized spending pattern insights be used to improve financial recommendations or create strategic partnerships without compromising user privacy?
4. What is the average monthly spend distribution by category for the student segment
5. Which anonymized student spending patterns indicate a high risk of short-term cash flow stress before month-end, and how can this insight inform financial products or partnerships without compromising user privacy?
6. In which months do users cancel their subscriptions, and how can we sell that information to other companies?

---

## Type 5 – Ethical / Social Impact (2+)

1.  What is the net effect of proactive “risk of overspending” messages: reduced overspending vs. increased user annoyance (opt-outs), and does that differ by user segment

2. Which features drive the highest battery drain on a mobile device, and does that drain correlate with lower weekly active users for mobile device users?


---

# 7. VD Map (10 pts)

<img width="3000" height="1000" alt="vdmapfinancial" src="https://github.com/user-attachments/assets/8839d86d-73cb-437b-8440-cd925b027816" />

---

# 8. Functional Scenarios (12 Required – 5 pts)

Format: **User Action – System Response – Execution Context**

These functional scenarios follow the book’s framework: **user action, system response, and execution context**.  
Assumption for realism: the app is **simple**, mainly **manual input**, quick buckets, and a **safe-to-spend** number. No complex integrations.

---

## FS-01. First-time setup to get a “Safe-to-Spend” number (fixed allowance)

**Persona:** Joaquín Isaza  
**Execution context:** First day of the month, on campus, limited time, smartphone, wants a fast setup and hates complexity.

| Step | User action | System response |
|---|---|---|
| 1 | Joaquín opens the app for the first time. | The app shows a 3-step setup: Income, Buckets, Safe-to-Spend. |
| 2 | He selects “Fixed monthly allowance” and chooses COP. | The app shows a single field for monthly allowance and a simple explanation of buckets. |
| 3 | He enters his allowance (example: COP 1,200,000). | The app confirms and moves to bucket setup with default suggestions. |
| 4 | He accepts a simple split: Fixed, Flexible, Social (editable). | The app stores the split and shows the monthly caps for each bucket. |
| 5 | He taps “Finish”. | The app calculates and displays “safe-to-spend today” and “safe-to-spend this week” on the home screen. |

---

## FS-02. Log a micro-expense in under 10 seconds and see the impact

**Persona:** Joaquín Isaza  
**Execution context:** Mid-week, walking between classes, short attention window, may have weak connectivity.

| Step | User action | System response |
|---|---|---|
| 1 | Joaquín taps “Add expense”. | The app opens a minimal form with amount + quick categories (Food, Transport, Social, Other). |
| 2 | He enters COP 9,500 and taps “Food”. | The app saves the expense instantly and updates bucket totals. |
| 3 | He returns to the home screen. | The app updates “safe-to-spend today/this week” immediately and shows a simple progress bar for the week. |
| 4 | If connectivity is missing, he still taps “Save”. | The app saves locally and marks it as stored, with no blocking errors, keeping the updated safe-to-spend visible. |

---

## FS-03. Quick decision check before spending (everyday control)

**Persona:** Camila Torres  
**Execution context:** Friday night, about to go out with friends, wants a quick yes/no without a complex dashboard, smartphone.

| Step | User action | System response |
|---|---|---|
| 1 | Camila opens the app home screen. | The app shows “safe-to-spend today” and “safe-to-spend this week” in a large, glanceable view. |
| 2 | She taps “Social” bucket. | The app shows how much is left for Social this week and what spending would exceed it. |
| 3 | She adds a planned expense (example: COP 45,000) as a quick entry. | The app previews the new safe-to-spend and warns if it crosses the weekly guardrail. |
| 4 | She confirms the expense if she decides to spend. | The app logs it and updates the safe-to-spend numbers. |
| 5 | If she cancels the entry, she taps “Discard”. | The app returns to the home screen without saving and keeps the original safe-to-spend. |

---

## FS-04. Irregular income update and automatic adjustment (stability without manual recalculation)

**Persona:** Mateo Ramirez  
**Execution context:** Mid-month, receives freelance payment, income is unpredictable, wants the app to adjust safely with minimal effort.

| Step | User action | System response |
|---|---|---|
| 1 | Mateo taps “Add income”. | The app opens a simple form: amount, source, date. |
| 2 | He enters a freelance payment (example: COP 400,000). | The app updates the month total income and recalculates safe-to-spend for the rest of the month. |
| 3 | He opens “This month plan”. | The app shows updated caps for Fixed, Flexible, Social, and highlights the change since the last plan. |
| 4 | He taps “Apply recommended caps”. | The app adjusts weekly guardrails automatically so he stays stable despite income variability. |

---

## FS-05. Weekly check-in to understand where money went (minimal effort)

**Persona:** Camila Torres  
**Execution context:** Sunday evening, 5 minutes, wants clarity and a reset for next week without spreadsheets.

| Step | User action | System response |
|---|---|---|
| 1 | Camila taps the weekly notification “Weekly check-in”. | The app opens a 1-screen summary: total spent, safe-to-spend next week, and bucket breakdown. |
| 2 | She taps “Where did it go?”. | The app shows the top 3 categories and highlights “micro-expenses” as count + total (example: 12 small purchases). |
| 3 | She taps “Set next week Social cap”. | The app lets her set one number for Social spending next week. |
| 4 | She confirms the cap. | The app updates next week’s guardrail and shows the new safe-to-spend number for next week. |
| 5 | She closes the app. | The app keeps the home screen simple and ready for quick daily checks. |



---

# 9. Quality Scenarios (12 Required – 5 pts)

Format:
- Scenario Name
- Quality Attribute
- App Status
- Change in Context
- System Reaction

---

## QS1 – Offline Expense Logging
- Quality Attribute: Availability / Eventual Connectivity / Usability
- App Status: User is logged in, mid-week, Safe-to-Spend already calculated. Running on smartphone with unstable campus WiFi.
- Change: Connectivity is lost while the user logs a micro-expense between classes.
- System Reaction: The app stores the expense locally, updates Safe-to-Spend using cached data, shows a subtle “Saved offline” indicator, and syncs automatically when connectivity is restored without data duplication.

---

## QS2 – Low Battery Mode During Usage
- Quality Attribute: Performance / Energy Efficiency / Responsiveness
- App Status: App is open on home screen displaying Safe-to-Spend and weekly breakdown.
- Change: The device enters low battery mode (<15%) while the user navigates through buckets.
- System Reaction: The app reduces background refresh frequency, disables non-critical animations, postpones heavy recalculations, and maintains fast UI responsiveness without blocking core features.

---

## QS3 – High Transaction Volume Sync
- Quality Attribute: Scalability / Performance / Resilience
- App Status: User connects a bank account for the first time with 3 months of historical transactions.
- Change: A large batch of transactions (e.g., 800+) is pushed to the backend for categorization.
- System Reaction: The system processes transactions asynchronously, shows progress feedback, prioritizes recent transactions for immediate Safe-to-Spend calculation, and avoids UI freezing.

---

## QS4 – Incomplete or Corrupted Transaction Data
- Quality Attribute: Data Integrity / Robustness
- App Status: App receives transaction metadata from an external banking API.
- Change: Some transactions arrive without category or with malformed descriptions.
- System Reaction: The app assigns a default “Uncategorized” label, flags the transaction for optional user review, and ensures Safe-to-Spend calculation remains consistent without crashing.

---

## QS5 – Accessibility: Visually Impaired User
- Quality Attribute: Accessibility / Usability
- App Status: App installed on a device using screen reader (VoiceOver / TalkBack).
- Change: A visually impaired user navigates the Safe-to-Spend dashboard.
- System Reaction: All interactive elements include semantic labels, numeric values are read clearly, color indicators are not the sole information carrier, and navigation remains fully functional without visual cues.

---

## QS6 – Notification Overload Risk
- Quality Attribute: Usability / User Experience / Ethical Design
- App Status: User has enabled financial alerts and has high spending variability.
- Change: Multiple spending events trigger risk-of-overspending thresholds within a short period.
- System Reaction: The system throttles notifications, aggregates them into one summary alert, and avoids sending repetitive warnings to reduce anxiety and prevent notification opt-out.

---

## QS7 – Multi-Device Consistency
- Quality Attribute: Consistency / Synchronization / Reliability
- App Status: User logs an expense on smartphone, then opens app on tablet.
- Change: User expects updated Safe-to-Spend on second device.
- System Reaction: Backend synchronization ensures consistent state across devices, resolving conflicts by timestamp and preserving most recent data.

---

## QS8 – Slow Backend Response
- Quality Attribute: Performance / Responsiveness
- App Status: User taps “Purchase Check” before a social event.
- Change: Backend Safe-to-Spend recalculation takes longer than expected due to server load.
- System Reaction: The app shows an immediate provisional calculation using cached data, displays a loading indicator for final confirmation, and avoids blocking interaction.

---

## QS9 – Privacy Concern During Account Linking
- Quality Attribute: Security / Transparency / Trust
- App Status: User is on the “Connect Account” screen.
- Change: User hesitates before granting transaction metadata access.
- System Reaction: The app clearly explains what data is accessed, how it is stored, and what is not collected (e.g., passwords), offers manual mode as alternative, and requires explicit consent before continuing.

---

## QS10 – Sudden App Crash Recovery
- Quality Attribute: Reliability / Fault Tolerance
- App Status: User is entering a new expense.
- Change: The app unexpectedly crashes due to OS interruption.
- System Reaction: Upon restart, the app restores the last input state (draft expense), prevents duplicate entries, and logs crash telemetry for diagnostics.

---

## QS11 – Internationalization / Currency Adaptation
- Quality Attribute: Internationalization / Flexibility
- App Status: App originally configured in COP for Colombian users.
- Change: User travels abroad or changes default currency.
- System Reaction: The app supports currency selection, adapts formatting, recalculates Safe-to-Spend using selected currency, and preserves historical records accurately.

---

## QS12 – Data Growth Over Time
- Quality Attribute: Scalability / Maintainability / Performance
- App Status: User has been using the app for 2+ years with thousands of stored transactions.
- Change: User opens yearly analytics view.
- System Reaction: The app retrieves summarized pre-aggregated data instead of raw transactions, ensures fast loading, and maintains smooth navigation even with large historical datasets.

---

# 10. Ethics (Max 46 pts)

https://github.com/user-attachments/assets/9e77956e-6cab-4e17-b462-cd39bd449041

---

# 11. Collaboration & Repository Evidence - Kanban Board

![Captura de pantalla 2026-02-20 a la(s) 11 33 20 p m](https://github.com/user-attachments/assets/118f6bd2-df4c-42fb-abb4-da558b77c19c)

---

## Pablo Galindo
![Captura de pantalla 2026-02-20 a la(s) 11 34 30 p m](https://github.com/user-attachments/assets/4dfecb93-71b6-45c4-b28f-92b420c0b477)

---

## Julian Mauricio Ferreira
![Captura de pantalla 2026-02-20 a la(s) 11 35 14 p m](https://github.com/user-attachments/assets/2ba3f932-9262-463c-96dd-4050c87bd8e8)

---

## Catalina Velez
![Captura de pantalla 2026-02-20 a la(s) 11 35 43 p m](https://github.com/user-attachments/assets/5de8476e-ce44-43b4-9a7b-93fd8efdc039)

---

## Gabriel Padilla
![Captura de pantalla 2026-02-20 a la(s) 11 36 26 p m](https://github.com/user-attachments/assets/fe853b28-000e-48e0-8009-2125e7198f62)

---

## Mauricio Martinez
![Captura de pantalla 2026-02-20 a la(s) 11 37 01 p m](https://github.com/user-attachments/assets/fd6833cf-4823-441b-a256-4bbee18ce03b)

---

## Juan Pablo Rivera
![Captura de pantalla 2026-02-20 a la(s) 11 37 24 p m](https://github.com/user-attachments/assets/30f64812-9abe-4902-960d-163430115830)


---
