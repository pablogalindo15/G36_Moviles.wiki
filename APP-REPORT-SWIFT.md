## 1) App: Bitwarden Password Manager (iOS)

Bitwarden is a password manager that allows users to store and organize credentials, passkeys, and other sensitive information in an encrypted vault. On iOS, its main use is to access the vault, generate passwords, and autofill credentials in apps and browsers through AutoFill, as well as synchronize everything across devices.

Its revenue model is freemium: it offers a functional free plan and paid plans (Premium, Families, Teams, and Enterprise) that add advanced features and capabilities for organizations.

Apple does not publish an official number of “downloads” on the App Store, so that value cannot be verified directly from the store. As a public proxy, the app shows a high volume of ratings, which indicates a large user base.

The most interesting aspect of Bitwarden is that it is open source and designed around security and transparency: an encrypted vault, cross-platform synchronization, and native integration with iOS for the login flow.

---

## 2) Repo: bitwarden/ios

The main repository is `bitwarden/ios`. The dominant language is Swift, and the repository history shows thousands of commits (more than 2,000). On GitHub, forks, releases, and recent activity are also visible, suggesting a maintained project with an active community.

GitHub does not provide a single lines-of-code count as a standard metric visible on the repository homepage. To report LoC, it must be calculated using a counting tool on a local copy of the repo.

Regarding important components of the repository, there is a clear separation by targets and modules: mobile app(s) (Password Manager and Authenticator), shared modules to reuse logic, iOS extensions for AutoFill and actions/sharing, Apple Watch support, a networking layer, configuration and scripts, build/release automation (for example with fastlane), and folders dedicated to testing and helpers. This structure points to a modular architecture designed to reuse critical logic between the main app and its extensions.

---

## 3) Business Questions (2 type 2, 1 type 4/5)

**BQ (Type 2) 1: Which items are most important for quick access (Favorites)?**  
a) Possible data source: metadata of each vault item (the “favorite” flag), stored locally and synchronized with the backend.  
b) How it is shown in the app: items marked as favorites appear grouped as a “Favorites” section/shortcut in the vault interface.

**BQ (Type 2) 2: Which credentials require immediate attention due to security risk (for example, a compromised password)?**  
a) Possible data source: internal security signals associated with each item (risk flags calculated by the client or provided by the service), in addition to item edit/update events.  
b) How it is shown in the app: when opening an item, the app can display a contextual warning indicating that the credential requires action (for example, a suggestion to change the password).

**BQ (Type 4/5) 3: Which product change most increases AutoFill adoption on iOS without affecting retention (for example, onboarding improvements)?**  
a) Possible data source: product telemetry (AutoFill activation events, attempts and success/failure, time to first autofill), categorized support tickets, and retention/conversion metrics by cohort.  
c) Benefit for the business/app: increased AutoFill usage reduces daily friction, improves the experience, lowers support incidents, and increases the likelihood of retention and conversion to paid plans.
