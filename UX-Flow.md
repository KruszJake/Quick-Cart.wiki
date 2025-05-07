## C. UX Flow

### Purpose
Document how a user moves through **Quick Cart**—from first launch to building a grocery list—so designers, developers, and testers share a common mental model of navigation and interaction.
---

### Wireframes  
*(Add the exported PNGs / SVGs from FlutterFlow or Figma to your repo’s `docs/images` folder and update the links below.)*

| Screen | Wireframe |
|--------|-----------|
| **Home / Landing** | ![homePage](docs/homePage.png) |
| **Sign Up** | ![signUp](docs/signUp.png) |
| **Log In** | ![login](docs/login.png) |
| **Add Meal** | ![addMeal](docs/addMeal.png) |
| **Generate Meal (AI)** | ![aiMeal](docs/aiMeal.png) |
| **Add Item** | ![addItem](docs/addItem.png) |
| **Profile / Settings** | ![profile](docs/profile.png) |


> **Tip:** Wireframes are exported at 1× resolution; keep the filenames lowercase with no spaces for easy markdown referencing.

---

### App Screen Flow
```mermaid
flowchart TD
  A[Landing] --> |Primary CTA| B(Log In)
  A --> |Secondary CTA| C(Sign Up)

  B --> D(Home Tabs)
  C --> D

  subgraph Bottom Nav (Tabs)
    D --> E[+ Add Meal]
    D --> F[👤 Profile]
    D --> G[🏠 Home / Dashboard]
    D --> H[🛒 Grocery List]
  end

  E --> E1(Add Meal Form) --> E2(Meal Library)

  G --> G1(Generate Meal AI) --> |“＋ Add to Library”| E2

  H --> H1(View Saved Lists) --> H2[Add Item] --> H1
  H1 --> |Select List| H3(List Detail)

  F --> P1(Edit Profile) --> P2(Survey Prompt) --> P3(NPS Survey)

  style D fill:#C7F8C2,stroke:#6BBB4E,stroke-width:1px
  classDef tab fill:#C7F8C2,stroke:#6BBB4E,stroke-width:1px;
  class E,F,G,H tab