# DataBase Schema

## Purpose
Detailed Structure of our Fire Store App. 

## Collections and Documents

### Users
Collection Name: Users

* **Description**: The Users collection stores core profile information for each individual registered in the CheckMate app. Each document is identified by a unique user ID (UID) and contains personal details, financial setup data (such as the monthly budget), and user-specific metadata used for personalization, authentication, and financial tracking across the app.

* **Document Structure**: Each document within the Users collection corresponds to a single user.

* **Document ID** = UID (unique user identifier, matches Firebase Authentication UID).

{
  "Users": {
    "name": "Rhys",
    "email": "ronan@gmail.com",
    "created Time": "Oct 7, 2025, at 6:23 Est",
    "phone Number": "829-392-4843",
    "display Name": "Rhys",
    "monthly Budget": "400.00",
    "UID": "string"
  }
}

### NPS Response
* **Description**: The Surveys collection records user feedback through the Net Promoter Score (NPS) system. Each document captures a user’s satisfaction rating, optional written feedback, and the time the survey was submitted. This data helps the Checkmate team measure customer loyalty, gather insights for improvements, and track satisfaction trends over time.

* **Document Structure**: Each document represents a single survey response from a user.

Document IDs are auto generated or linked to specific user actions.

{
  "Surveys": {
    "score": "integer",
    "feedback": "string",
    "timestamp": "timestamp"
  }
}

### Goals
* **Description**: The Goals collection stores the personal financial goals set by users within the CheckMate app. Each goal represents a specific financial objective that the user wants to achieve, with optional detailed descriptions and target dates. Goals are directly tied to user accounts through document references, ensuring user-specific tracking and progress management.

* **Document Structure**: Each document represents a single financial goal created by a user.

Document IDs are auto-generated unless specified otherwise.
{
  "Goals": {
    "title": "string",
    "details": "string",
    "user": "document reference (Users)",
    "date": "timestamp"
  }
}




## Fields and Data Types

### Users (Collection)
 └── User Document (UID)
      ├── name (String) - The user's full name.
      ├── email (String) - The user's email address used for login and communication.
      ├── created time (Date Time) - The exact date and time when the user account was created.
      ├── phone number (String) - (Optional) The user's phone number for additional contact.
      ├── display name (String) - The name displayed in the app's UI (can differ from name).
      ├── monthly budget (Double) - The user's self-reported monthly financial budget.
      ├── UID(String) - Unique identifier matching the document ID and Firebase UID.

### NPS Response (Collection)
 └── Survey Document
      ├── score (Integer) - A score between 0 and 10 reflecting user satisfaction (NPS scale).
      ├── feedback (String) - (Optional) Open-text user feedback explaining their score or suggestions.
      ├── timestamp (Datetime) - The date and time when the survey response was submitted.

### Goals (Collection)
 └── Goal Document
      ├── title (String) - The name or short description of the financial goal.
      ├── details (String) - A more detailed explanation or plan for achieving the goal.
      ├── user (Document Reference) - (Users)A reference to the related user document in the Users collection.
      ├── date (Timestamp) - The date associated with the goal (target date or creation date). 

### Transactions (Collection)
└── Transactions Document
     ├── transaction id: String
     ├── User: Doc Reference(User)
     ├── Amount: Double
     ├── Description: String
     ├── created time: Date Time
     ├── purchase Name: String
     ├── purchase Amount: Double
     ├── category: String 

