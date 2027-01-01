# Moodbite

Moodbite is a mood-based food recommendation app: tell it how you feel, and it suggests dishes that match your mood. Built with **React** on the frontend and **Express** on the backend.

## Download / project archive

The complete project is included in this repository as `moodbite_completed.zip`.

```bash
unzip moodbite_completed.zip
cd moodbite_completed   # or the extracted project folder
npm install
```

Then start the backend and frontend as described in the extracted project's own instructions (typically `npm start` / `npm run dev` in each part).

## How it works

1. The user picks or describes their current mood in the React UI.
2. The frontend sends the mood (and preferences) to the Express API.
3. The API maps the mood to matching dishes / food categories and returns recommendations.
4. The UI shows the recommended dishes; the user can refine by mood, cuisine, or preference.

## Demo diagrams

### System architecture

```mermaid
flowchart LR
    User["User"] --> UI["React frontend<br/>mood picker + recommendations"]
    UI --> API["Express API<br/>mood → dish matching"]
    API --> Data[("Dishes / menu data")]
    API --> Logic["Recommendation logic<br/>mood, cuisine, preferences"]
    Logic --> Data
    API -- "JSON recommendations" --> UI
```

### Recommendation flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React frontend
    participant API as Express API
    participant Data as Dishes data
    User->>UI: Select mood (e.g. happy, stressed, tired)
    UI->>API: GET recommendations for mood
    API->>Data: Find dishes matching mood tags
    Data-->>API: Matching dishes
    API-->>UI: Ranked recommendations (JSON)
    UI-->>User: Show dish cards
    User->>UI: Refine cuisine / preference
    UI->>API: Request filtered recommendations
    API-->>UI: Updated recommendations
```

### Core data model

```mermaid
erDiagram
    MOOD ||--o{ DISH : recommends
    USER ||--o{ PREFERENCE : sets
    USER ||--o{ RECOMMENDATION : receives
    DISH ||--o{ RECOMMENDATION : included_in
    MOOD {
        string name "happy / stressed / tired / celebratory"
        string description
    }
    DISH {
        string name
        string cuisine
        string mood_tags
        float price
    }
    USER {
        string name
        string preferences
    }
    RECOMMENDATION {
        string mood
        string created_at
    }
```
