## Architecture – Quick Cart

### High-Level Overview
* **Client (FlutterFlow / Flutter)**
  * UI rendered with Flutter widgets, themed via `FlutterFlowTheme`
  * State handled by Riverpod / Provider
  * Caches Firestore data offline; falls back to local drafts for Gemini prompts
  * Firebase SDKs for Auth, Firestore, Storage, Analytics, Crashlytics

* **Backend (Firebase)**
  * **Authentication** – Email & Google sign-in; issues UID token
  * **Cloud Firestore** – `users`, `meals`, `lists`, `items` collections
  * **Cloud Functions**
    * `meals-ai` (callable) → sends prompt to Gemini and returns recipe JSON  
    * `reminderCron` (scheduled) → pushes FCM “don’t forget your list” alerts  
    * `analyticsHooks` (triggers) → streams summary events
  * **Storage** – Optional meal photos at `meal_photos/{uid}/{mealId}.jpg`
  * **Firebase Cloud Messaging** – Push notifications

* **AI Service (Google Gemini)**
  * Invoked from Cloud Functions with server-side API key
  * Dev builds may call Gemini directly from the client

* **DevOps**
  * Source on **GitHub**  
  * GitHub Actions: lint → unit tests → build AAB → Test Lab → deploy to Play Store (internal track)

---

### Mermaid Diagram
```mermaid
graph LR
  subgraph Client
    A[FlutterFlow\nMobile App] -- REST / gRPC --> C1(Firebase\nAuth)
    A -- Stream --> C2(Firestore)
    A -- HTTPS --> C3(Cloud\nFunctions)
    A -- HTTPS --> G[Gemini API]
    A -- SDK --> S(Firebase\nStorage)
  end

  subgraph Firebase Backend
    C1 -- UID token --> C2
    C2 -- Trigger --> C3
    C3 -- Secret call --> G
    C2 -- Export --> AN(Firebase\nAnalytics)
    C3 -- FCM --> P[Push Notifications]
  end

  subgraph DevOps
    GH[GitHub Repo] -- Actions CI/CD --> STORE(Google Play / TestLab)
  end