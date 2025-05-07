# F. API Documentation

*Purpose: Describe every external Web API and Cloud Function used in **Quick Cart**, including request / response formats and authentication.*

---

## 1. External API – Google Gemini (Pro)

|                     |                                                                                               |
|---------------------|------------------------------------------------------------------------------------------------|
| **HTTP Method**     | `POST`                                                                                         |
| **Endpoint**        | `https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent`           |
| **Auth**            | *Query-string* API key &nbsp;`key=${GEMINI_API_KEY}`                                           |
| **Key Management**  | `GEMINI_API_KEY` is **never checked-in**; it is<br>stored in **Google Secret Manager** and exposed to Cloud Functions as an **env var**. |

### Request Body (excerpt)

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [
        { "text": "Suggest a high-protein dinner under 500 calories" }
      ]
    },
    {
      "role": "system",
      "parts": [
        {
          "text": "You are an AI meal generator. Generate a meal suggestion in JSON with keys: name, type, calories, ingredients."
        }
      ]
    }
  ]
}