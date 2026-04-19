# App Report 3 — Bitwarden iOS

**Repository:** https://github.com/bitwarden/ios
- Juan Pablo Rivera
- Gabriel Padilla
- Pablo Galindo

---

## 1. Eventual Connectivity — ECn (20 pts)

### Good Pattern — Retry on 401

**File:** `Networking/Sources/Networking/HTTPService.swift` — Lines 152–161

```swift
if let tokenProvider, httpResponse.statusCode == 401, shouldRetryIfUnauthorized {
    _ = try await tokenProvider.refreshToken()
    return try await send(
        httpRequest,
        validate: validate,
        shouldRetryIfUnauthorized: false,
    )
}
```

When a request fails with 401 (expired token), the app refreshes the token and retries automatically. `shouldRetryIfUnauthorized: false` prevents an infinite loop. The user never has to manually re-authenticate.

---

### Good Pattern — Skip Sync Gracefully if No Internet

**File:** `BitwardenShared/Core/Vault/Services/SyncService.swift` — Lines 326–343

```swift
do {
    guard let accountRevisionDate = try await accountAPIService.accountRevisionDate()
    else { return true }

    if lastSyncTime < accountRevisionDate {
        return true
    } else {
        return false
    }
} catch {
    return false // network failed → skip sync silently
}
```

If the network call fails, the `catch` block returns `false` and sync is skipped. The app keeps working with locally cached data. No crash, no error popup.

---

### Anti-Pattern — No Offline Detection or Queue

**Description:** The app has no `NWPathMonitor` or `Reachability` check anywhere. It tries the network and shows an error if it fails, but does not queue failed operations for retry.

**How to reproduce:**
1. Open Bitwarden.
2. Enable Airplane Mode.
3. Try to sync the vault manually (Settings → Sync Now).
4. Observe: the sync fails with an error. When Airplane Mode is disabled, the sync is NOT automatically retried.

**Why it is bad:** If the user creates or edits a password while offline, the operation fails and the change is lost. A proper ECn implementation would store pending changes locally and replay them when connectivity returns.

**How to fix:** Use `NWPathMonitor` to detect connectivity state. When offline, save operations to a local pending queue. When connection is restored, drain the queue.

---

## 2. Caching Strategies (10 pts)

### Cache 1 — NSCache for Images

**File:** `BitwardenWatchApp/Controls/ImageView.swift` — Lines 39–108

```swift
class ImageCache {
    var cache = NSCache<NSString, UIImage>()

    func get(forKey: String) -> UIImage? {
        cache.object(forKey: NSString(string: forKey))
    }

    func set(forKey: String, image: UIImage) {
        cache.setObject(image, forKey: NSString(string: forKey))
    }
}
```

```swift
func loadImage() {
    if loadImageFromCache() { return } // cache hit → no network call
    loadImageFromUrl()
}
```

**Why used:** Avoids re-downloading the same vault item icon on every render. `NSCache` automatically evicts entries when memory is low — no manual cleanup needed.

**Average storage:** No explicit limit set. Grows with the number of icons loaded per session; cleared when memory pressure occurs.

---

### Cache 2 — CoreData for Vault Data

**File:** `BitwardenShared/Core/Vault/Services/Stores/CipherDataStore.swift` — Lines 118–124

```swift
func fetchCipher(withId id: String, userId: String) async throws -> Cipher? {
    try await backgroundContext.perform {
        try self.backgroundContext.fetch(CipherData.fetchByIdRequest(id: id, userId: userId))
            .compactMap(Cipher.init)
            .first
    }
}
```

**Why used:** All passwords, cards, and identities are stored in CoreData after each sync. On the next app launch, the vault loads instantly from local storage — no network call needed.

**Average storage:** ~0.5–2 MB for a typical user (~200 items). Large organizations may reach 10–50 MB.

---

### Cache 3 — UserDefaults for Settings

**File:** `BitwardenShared/Core/Platform/Services/Stores/AppSettingsStore.swift`

```swift
protocol AppSettingsStore: AnyObject {
    var appTheme: String? { get set }
    var appLocale: String? { get set }
    var cachedActiveUserId: String? { get }
    func accessTokenExpirationDate(userId: String) -> Date?
}
```

**Why used:** Small non-sensitive values (theme, locale, token expiry) are cached in UserDefaults because reads are fast and frequent. Using Keychain for these would add unnecessary overhead.

**Average storage:** Under 100 KB.

---

## 3. Memory Management (30 pts)

### Mechanism 1 — `weak var` for Delegates

**File:** `BitwardenShared/UI/Vault/Vault/VaultCoordinator.swift`

```swift
private weak var delegate: VaultCoordinatorDelegate?
private weak var appExtensionDelegate: AppExtensionDelegate?
```

**Functionality:** Navigation between screens. Coordinators notify their parent via delegate.

**Why weak:** Without `weak`, the child coordinator retains the parent and the parent retains the child — a retain cycle that prevents both from being deallocated when the screen closes.

**Persistent or transient?** Transient — only alive while the screen is active.  
**Private or public?** Private — internal navigation detail.

---

### Mechanism 2 — `[weak self]` in Closures

**File:** `BitwardenShared/UI/Platform/Application/AppProcessor.swift` — Lines 572–574

```swift
Timer.scheduledTimer(withTimeInterval: 5 * 60, repeats: true) { _ in
    Task { [weak self] in
        await self?.uploadEvents()
    }
}
```

**Functionality:** Periodic upload of organization audit events every 5 minutes.

**Why weak:** The timer outlives the `AppProcessor`. Without `[weak self]`, the closure holds a strong reference keeping the processor in memory even after it should be released.

**Persistent or transient?** Transient — tasks are created and discarded each timer tick.  
**Private or public?** Private — internal background work.

---

### Mechanism 3 — `deinit` to Cancel Background Tasks

**File:** `BitwardenShared/UI/Vault/Utilities/SearchProcessorMediator.swift` — Lines 63–67

```swift
deinit {
    vaultSearchListSubscriptionTask?.cancel()
    vaultSearchListSubscriptionTask = nil
}
```

**Functionality:** Vault search — observes live search results as the user types.

**Why deinit cancel:** When the user leaves the search screen, the Task is cancelled immediately. Without this, the Task would keep running in the background, wasting CPU and holding references.

**Persistent or transient?** Transient — search context is only valid while the screen is visible.  
**Private or public?** Private — internal to the search mediator.

---

### Anti-Pattern — Strong Capture + Force-Unwrap

**File:** `BitwardenWatchApp/Controls/ImageView.swift` — Lines 88–94

```swift
DispatchQueue.main.async {
    guard let loadedImage = UIImage(data: data) else { return }
    self.imageCache.set(forKey: self.urlString!, image: loadedImage) // strong self + crash risk
    self.image = loadedImage
}
```

`self` is captured strongly — if `ImageLoader` is deallocated before the network response arrives, it is kept alive until the closure runs. `self.urlString!` crashes if `urlString` is nil.

**Fix:** `[weak self]` + `guard let self` + `guard let urlString = self.urlString`.

---

## 4. Threading / Concurrency (15 pts)

### Strategy 1 — `async/await` + Background Context for DB

**File:** `BitwardenShared/Core/Vault/Services/Stores/CipherDataStore.swift` — Lines 118–124

```swift
func fetchCipher(withId id: String, userId: String) async throws -> Cipher? {
    try await backgroundContext.perform {
        try self.backgroundContext.fetch(CipherData.fetchByIdRequest(id: id, userId: userId))
            .compactMap(Cipher.init)
            .first
    }
}
```

**Functionality:** Fetching vault items from CoreData.

`backgroundContext.perform` runs on a private background queue. `try await` suspends the caller without blocking the main thread, keeping the UI responsive during database reads.

---

### Strategy 2 — `DispatchQueue` with QoS for Camera

**File:** `BitwardenShared/Core/Platform/Services/CameraService.swift` — Lines 150–157

```swift
metadataOutput.setMetadataObjectsDelegate(self, queue: DispatchQueue.main)

DispatchQueue.global(qos: .userInitiated).async {
    avCaptureSession.startRunning()
}
```

**Functionality:** QR code scanning for TOTP seed import.

- `DispatchQueue.main` for scan results — required by AVFoundation for UI updates.
- `DispatchQueue.global(qos: .userInitiated)` for starting the camera — heavy I/O that must not block the main thread.

---

### Strategy 3 — `Task` Cancellation for Search

**File:** `BitwardenShared/UI/Vault/Utilities/SearchProcessorMediator.swift` — Lines 71–89

```swift
func startSearching(...) {
    vaultSearchListSubscriptionTask?.cancel()
    vaultSearchListSubscriptionTask = Task { [weak self] in
        for try await vaultListData in publisher {
            guard !Task.isCancelled else { break }
            await onNewSearchResults(vaultListData)
        }
    }
}
```

**Functionality:** Live vault search while the user types.

Each keystroke cancels the previous search Task and starts a new one, preventing stale results from overwriting current ones. `Task.isCancelled` allows the task to stop cooperatively.

---

### Anti-Pattern — Image Decoding on Main Thread

**File:** `BitwardenWatchApp/Controls/ImageView.swift` — Lines 88–95

```swift
DispatchQueue.main.async {
    guard let loadedImage = UIImage(data: data) else { return }
    // UIImage(data:) is CPU-heavy and runs here on the main thread
    self.image = loadedImage
}
```

**Functionality:** Displaying vault item icons in the watchOS list.

`UIImage(data:)` decodes raw bytes into a bitmap — a slow CPU operation. Doing it on the main thread blocks the UI and causes frame drops when scrolling.

**Fix:**

```swift
DispatchQueue.global(qos: .userInitiated).async {
    guard let loadedImage = UIImage(data: data) else { return }
    DispatchQueue.main.async { [weak self] in
        self?.image = loadedImage
    }
}
```

---

