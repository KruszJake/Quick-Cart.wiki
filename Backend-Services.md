# G. Backend Services

This page explains every Firebase (and related) backend service that powers **Quick Cart**, including configuration details and where the code lives.

---

## 1. Authentication

| Setting | Value |
|---------|-------|
| **Provider(s)** | **Email / Password** (prod) · **Google Sign-In** (beta testers) |
| **Multi-Factor** | Off |
| **Anonymous** | Disabled |
| **Password policy** | Min 8 chars · lowercase / uppercase / number |
| **After-sign-up flow** | User routed to **`/editProfile`** screen to complete profile fields |

**Security rules**  
```js
// firestore.rules
match /users/{uid} {
  allow read, write: if request.auth != null && request.auth.uid == uid;
}

## 2. Database Security

Quick Cart uses **Firestore Security Rules** (and Storage Rules) to ensure every user can access **only** their own data.  
All rules are version-controlled in the repo at **`/firebase/firestore.rules`** and validated in CI with the Firebase Emulator Suite.

### 2.1 Firestore Rules (excerpt)

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // ──────────────────────────
    // USERS
    // ──────────────────────────
    match /users/{uid} {
      allow read, write: if
        request.auth != null &&
        request.auth.uid == uid;
    }

    // ──────────────────────────
    // MEALS
    // ──────────────────────────
    match /meals/{mealId} {
      allow read, write: if
        request.auth != null &&
        request.auth.uid == resource.data.userId;
    }

    // ──────────────────────────
    // GROCERY LISTS
    // ──────────────────────────
    match /groceryList/{listId} {
      allow read, write: if
        request.auth != null &&
        request.auth.uid == resource.data.userId;
    }
  }
}

## 3. Metrics / Analytics

Quick Cart relies on **Firebase Analytics**, **Crashlytics**, and **Performance Monitoring** to track the HEART metrics defined in the dedicated *Metrics* section.

| Layer | Tool | What We Capture | Where It Goes |
|-------|------|-----------------|---------------|
| **App events** | Firebase Analytics (`analytics.dart`) | see `metrics_events.dart`<br>`signup_complete`, `list_created`, `meal_generated`, `list_checked_out`, `nps_submitted`, `app_open` | **BigQuery export** → Looker Studio dashboard **“Quick-Cart Metrics”** |
| **Crashes** | Crashlytics | fatal + non-fatal, breadcrumb logs | Slack webhook (#alerts) |
| **HTTP traces** | Performance Monitoring | latency / payload size for Gemini calls, Firestore reads | Looker “Perf” tab |
| **Error logs** | Cloud Functions logs (`console.error`) | Gemini failures, rules denials | Cloud Logging → Error Reporting |

**Data flow diagram**

```mermaid
graph LR
  App -->|logEvent()| FA[Firebase Analytics]
  App -->|Crash| CR[Crashlytics]
  App -->|Trace| PM[Perf Monitoring]
  subgraph Firebase
    FA --> BQ[BigQuery Export]
    CR
    PM
  end
  BQ --> LS[Looker Studio Dashboard]

## 4. A/B Testing

Quick Cart uses **Firebase A/B Testing** (Remote Config + Analytics) to validate UI tweaks and behavioral changes.

| Experiment ID | Variants | Target Segment | Primary Metric | Status |
|---------------|----------|----------------|----------------|--------|
| **`AI_BTN_COLOR`** | **Control** = Green<br>**Variant** = Orange | 20 % of Weekly Active Users | `meal_generated / WAU` | 🟢 *Running* |
| **`REMINDER_FREQ`** | 24 h vs 48 h push-reminder cadence | All returning users | 30-day retention | 🟠 *Analyzing* |

### Workflow

1. **Define** experiment in `ab_tests.yaml` and update Remote Config keys.  
2. **Push PR** → GitHub Actions deploys new RC template via `firebase remoteconfig:versions:publish`.  
3. **Monitor** results in Firebase console under *A/B Testing*.  
4. **Auto-stop** when confidence ≥ 95 %.  
5. **Promote** winning variant automatically (or manually if “Auto-push” is disabled).

### Best-Practice Notes

* **Max users per experiment:** 50 % to avoid global metric skew.  
* **Runtime guard:** if `experimentId` header detected in Crashlytics burst, rollback via RC.  
* **Documentation:** All active / finished tests are logged in `/docs/experiments/README.md`.


