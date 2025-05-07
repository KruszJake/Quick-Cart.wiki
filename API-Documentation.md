## B. Architecture

### Purpose
Describe how **Quick Cart** is put together—what lives on the device, what runs in the cloud, and how third-party services (Gemini, GitHub) plug in—so new contributors can navigate the codebase and infrastructure with confidence.

### Architecture Diagram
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