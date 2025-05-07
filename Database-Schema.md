## D. Database Schema

### Purpose
Explain how data is organised in **Cloud Firestore** so new developers can query, extend, and secure it without guess-work.

---

### 1. Database Diagram

```mermaid
erDiagram
    USERS {
        string  uid PK
        string  display_name
        string  email
        string  bio
        string  gender
        string  location
        number  npc_rating
        string  feedback
        string  photo_url
        datetime created_time
    }

    MEALS {
        string   id PK
        string   userId  FK  "→ USERS.uid"
        string   mealName
        number   calories
        string   mealType
        string   ingredients
        datetime createTime
    }

    GROCERY_LIST {
        string   id PK
        string   userId  FK  "→ USERS.uid"
        string   mealName
        string   ingredients
        datetime createTime
    }

    USERS ||--o{ MEALS        : owns
    USERS ||--o{ GROCERY_LIST : owns
### 2. Collections & Documents

| Collection       | Doc-ID              | Description                                                     | Relationships                                   |
|------------------|---------------------|-----------------------------------------------------------------|-------------------------------------------------|
| **`users`**      | `uid` (Auth UID)    | Profile + feedback for each registered user                    | `uid` is referenced by `userId` in `meals` and `groceryList` |
| **`meals`**      | Auto-ID             | User-created or AI-generated recipes                            | `userId` → `users/uid` (owner)                  |
| **`groceryList`**| Auto-ID             | Saved grocery lists derived from a meal or manual entry        | `userId` → `users/uid` (owner)                  |

> *Note – A grocery list currently stores a **single** meal reference (`mealName`, `ingredients`).  
> To support multi-meal lists, consider adding a sub-collection `items` or an array field.*

---

### 3. Fields & Data Types

#### `users` documents

| Field          | Type       | Notes                              |
|----------------|------------|------------------------------------|
| `uid`          | `string`   | Auth UID **(primary key)**         |
| `display_name` | `string`   | Full name shown in profile         |
| `email`        | `string`   | Unique                             |
| `bio`          | `string`   | Short user bio                     |
| `gender`       | `string`   | Free-text                          |
| `location`     | `string`   | City / state                       |
| `npc_rating`   | `number`   | 1–5 feedback score                 |
| `feedback`     | `string`   | Free-form comments                 |
| `photo_url`    | `string`   | Firebase Storage download URL      |
| `created_time` | `timestamp`| Server timestamp                   |

#### `meals` documents

| Field         | Type       | Notes                                           |
|---------------|------------|-------------------------------------------------|
| `userId`      | `string`   | Owner UID                                       |
| `mealName`    | `string`   | Recipe title                                    |
| `calories`    | `number`   | kcal                                            |
| `mealType`    | `string`   | Breakfast / Lunch / Dinner / Snack              |
| `ingredients` | `string`   | CSV list (consider `array<string>` in v2)       |
| `createTime`  | `timestamp`| Server timestamp                                |

#### `groceryList` documents

| Field         | Type       | Notes                            |
|---------------|------------|----------------------------------|
| `userId`      | `string`   | Owner UID                        |
| `mealName`    | `string`   | Source meal title                |
| `ingredients` | `string`   | CSV list of needed items         |
| `createTime`  | `timestamp`| When the list was created        |

---

### 4. JSON Schemas (305Soft standard)

<details>
<summary><strong>users.schema.json</strong></summary>

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "users",
  "type": "object",
  "required": ["uid", "display_name", "email", "created_time"],
  "properties": {
    "uid":          { "type": "string" },
    "display_name": { "type": "string" },
    "email":        { "type": "string", "format": "email" },
    "bio":          { "type": "string" },
    "gender":       { "type": "string" },
    "location":     { "type": "string" },
    "npc_rating":   { "type": "number" },
    "feedback":     { "type": "string" },
    "photo_url":    { "type": "string", "format": "uri" },
    "created_time": { "type": "string", "format": "date-time" }
  }
}

{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "meals",
  "type": "object",
  "required": ["userId", "mealName", "createTime"],
  "properties": {
    "userId":      { "type": "string" },
    "mealName":    { "type": "string" },
    "calories":    { "type": "number" },
    "mealType":    { "type": "string" },
    "ingredients": { "type": "string" },
    "createTime":  { "type": "string", "format": "date-time" }
  }
}
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "groceryList",
  "type": "object",
  "required": ["userId", "mealName", "createTime"],
  "properties": {
    "userId":      { "type": "string" },
    "mealName":    { "type": "string" },
    "ingredients": { "type": "string" },
    "createTime":  { "type": "string", "format": "date-time" }
  }
}