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


# Security rules

```js
// firestore.rules
match /users/{uid} {
  allow read, write: if request.auth != null && request.auth.uid == uid;
}
2. Database Security
Quick Cart uses Firestore Security Rules (and Storage Rules) to ensure every user can access only their own data.
All rules are version-controlled in the repo at /firebase/firestore.rules and validated in CI with the Firebase Emulator Suite.

2.1 Firestore Rules (excerpt)
js
Copy
Edit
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
3. Metrics / Analytics
Quick Cart relies on Firebase Analytics, Crashlytics, and Performance Monitoring to track the HEART metrics defined in the dedicated Metrics section.

Layer	Tool	What We Capture	Where It Goes
App events	Firebase Analytics (analytics.dart)	see metrics_events.dart
signup_complete, list_created, meal_generated, list_checked_out, nps_submitted, app_open	BigQuery export → Looker Studio dashboard “Quick-Cart Metrics”
Crashes	Crashlytics	Fatal + non-fatal, breadcrumb logs	Slack webhook (#alerts)
HTTP traces	Performance Monitoring	Latency / payload size for Gemini calls, Firestore reads	Looker Perf tab
Error logs	Cloud Functions (console.error)	Gemini failures, rules denials	Cloud Logging → Error Reporting

Data-flow diagram
mermaid
Copy
Edit
graph LR
  App -->|logEvent()| FA[Firebase Analytics]
  App -->|Crash| CR[Crashlytics]
  App -->|Trace| PM[Performance Monitoring]
  subgraph Firebase
    FA --> BQ[BigQuery Export]
    CR
    PM
  end
  BQ --> LS[Looker Studio]
4. A/B Testing
Quick Cart uses Firebase A/B Testing (Remote Config + Analytics) to validate UI tweaks and behavioural changes.

Experiment ID	Variants	Target Segment	Primary Metric	Status
AI_BTN_COLOR	Control = Green
Variant = Orange	20 % of Weekly Active Users	meal_generated / WAU	🟢 Running
REMINDER_FREQ	24 h vs 48 h push-reminder cadence	All returning users	30-day retention	🟠 Analyzing

Workflow
Define experiment in ab_tests.yaml and update Remote Config keys.

Push PR → GitHub Actions deploys new RC template via firebase remoteconfig:versions:publish.

Monitor results in Firebase console under A/B Testing.

Auto-stop when confidence ≥ 95 %.

Promote winning variant automatically (or manually if “Auto-push” is disabled).

Best-practice notes
Max users per experiment: 50 % to avoid global metric skew.

Runtime guard: if an experimentId spike appears in Crashlytics, roll back via Remote Config.

Documentation: All active/finished tests are logged in /docs/experiments/README.md.

5. Remote Configuration
Key	Default	Purpose / Notes
feature_ai_meals	true	Master flag for Gemini generator; hot-toggle if latency spikes
ai_btn_color	#8BC34A	Overridden by AI_BTN_COLOR experiment
reminder_hours	48	Consumed by reminderCron Cloud Function
nps_enabled	true	Shows in-app NPS survey banner
min_supported_build	29	Prompts update for very old Android builds

Fetch interval: 12 h (release); 0 s for debug builds.

Rollback plan: Toggle feature_ai_meals = false to disable Gemini across the app.

Environment separation: Each Firebase project (dev, staging, prod) has its own RC template; promotion is handled via CLI.

