# E. Metrics

The **Quick Cart** analytics plan follows the **HEART framework** and a lightweight event spec (replacing the old `METRICS.md`).  
Everything below can be copied directly into this wiki page.

---

## 1 · HEART Framework

| Pillar | Goals | Signals | Metrics |
|--------|-------|---------|---------|
| **Happiness** | Users are satisfied with the app and find it helpful. | * Responding to surveys  <br>* Positive written feedback  <br>* Returning users | * **Net Promoter Score**  <br>* Customer‑satisfaction rating |
| **Engagement** | Users enjoy the app and keep spending time in it. | * Longer session duration  <br>* Frequent return visits | * **Average session length**  <br>* Session frequency (opens/WAU)  <br>* # of meals added  <br>* # of Gemini API calls |
| **Adoption** | New users immediately see value. | * Downloads / installs  <br>* First‑launch events  <br>* Account creations  <br>* Use of “new feature” CTA | * **Download rate**  <br>* Account‑creation rate |
| **Retention** | Users keep coming back and completing key actions. | * Days active in rolling 30‑day window  <br>* Adding meals regularly | * **Churn rate**  <br>* Meals‑addition rate |
| **Task Success** | Users finish grocery‑list tasks quickly and easily. | * Successful meal‑add flow  <br>* Smooth ingredient generation  <br>* Low friction when opening saved meals | * **Search‑exit rate**  <br>* Crash rate during core flows |

---

## 2 · Metrics Collection Spec

| Event Name | Trigger | Key Params | HEART Link |
|------------|---------|------------|------------|
| `signup_complete` | User completes onboarding | `method` | Adoption |
| `list_created` | “Create List” tapped | `items` (int) | Engagement / Adoption |
| `meal_generated` | Gemini response saved | `source=ai` | Engagement / Task Success |
| `meal_added_manual` | Manual recipe saved | — | Engagement |
| `list_checked_out` | All list items marked bought | `duration_ms` | Task Success |
| `app_open` | App foregrounded | — | Engagement / Retention |
| `nps_submitted` | NPS survey sent | `score` | Happiness |

*All events are logged with `FirebaseAnalytics.logEvent`.*  
Crash events are automatically collected via **Crashlytics**; daily exports go to **BigQuery** and feed the Looker Studio dashboard **“Quick‑Cart Metrics”**.

---

## 3 · Reporting Cadence

| Cadence | Output | Audience |
|---------|--------|----------|
| **Daily** | Slack digest – crash‑free % & new bugs | Devs |
| **Weekly** | HEART scorecard vs targets | Product & Design |
| **Monthly** | Retention + feature‑adoption deep dive | Exec & Stakeholders |

---

### How to Update

1. **Add / modify an event** → Update this wiki page in the same PR.  
2. **Change a target** → Note the rationale in the PR description.  
3. **Deprecate an event** → Remove from table and tag the Looker dashboard.

> ℹ️  The legacy `METRICS.md` is now deprecated; this page is the single source of truth.