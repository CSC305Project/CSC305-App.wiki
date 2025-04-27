# Database Schema

## Purpose
Detailed Structure of our Fire Store App. 

## Database Diagram
![image](https://github.com/user-attachments/assets/62692d11-52a3-4365-afa0-e655cf095078)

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
* **Description**: The Goals collection stores the personal financial goals set by users within the Checkmate app. Each goal represents a specific financial objective that the user wants to achieve, with optional detailed descriptions and target dates. Goals are directly tied to user accounts through document references, ensuring user-specific tracking and progress management.

* **Document Structure**: Each document represents a single financial goal created by a user.

Document IDs are auto generated unless specified otherwise.

{
  "Goals": {
    "title": "string",
    "details": "string",
    "user": "document reference (Users)",
    "date": "timestamp"
  }
}


### Transactions
* **Description**: The Transactions collection records all financial transactions made by users within the CheckMate app. Each transaction document tracks detailed information about a specific purchase, including amounts, purchase names, categories, timestamps, and the user associated with the transaction. This data allows Checkmate to provide spending insights, budget tracking, and AI financial advice tailored to the user's activities.

* **document Structure**: Each document represents a single user transaction.

Document IDs are typically auto generated or mapped from a unique transaction identifier.

{
  "transactions": {
    "transaction id": "string",
    "user": "document reference (Users)",
    "amount": "double",
    "description": "string",
    "created time": "timestamp",
    "purchase Name": "string",
    "purchase Amount": "double",
    "category": "string"
  }
}


## Fields and Data Types

### Users (Collection)
*  User Document (UID)
      *  name (String) - The user's full name.
      *  email (String) - The user's email address used for login and communication.
      *  created time (Date Time) - The exact date and time when the user account was created.
      *  phone number (String) - (Optional) The user's phone number for additional contact.
*        display name (String) - The name displayed in the app's UI (can differ from name).
*        monthly budget (Double) - The user's self-reported monthly financial budget.
*        UID(String) - Unique identifier matching the document ID and Firebase UID.

### NPS Response (Collection)
*   Survey Document
*        score (Integer) - A score between 0 and 10 reflecting user satisfaction (NPS scale).
*        feedback (String) - (Optional) Open-text user feedback explaining their score or suggestions.
*        timestamp (Datetime) - The date and time when the survey response was submitted.

### Goals (Collection)
 *  Goal Document
*        title (String) - The name or short description of the financial goal.
*        details (String) - A more detailed explanation or plan for achieving the goal.
*        user (Document Reference) - (Users)A reference to the related user document in the Users collection.
*        date (Timestamp) - The date associated with the goal (target date or creation date). 

### Transactions (Collection)
*  Transactions Document
*       transaction id(String) - Unique identifier for the transaction.
*       User(Doc Reference) - (User)Reference to the related user document in the Users collection.
*       Amount(Double) - The total monetary amount associated with the transaction.
*       Description(String) - Text description or notes about the transaction.
*       created time(Date Time) - The date and time when the transaction was recorded.
*       purchase Name(String) - The name/title of the purchased item or service.
*       purchase Amount(Double) - The specific cost associated with the purchase item (if different from amount).
*       category(String) - The category or type of purchase (e.g., Food, Transportation). 

## Relationship between each collections
* Each transaction document has a user field that is a Document Reference linking back to the corresponding user in the Users collection.
* **Purpose**: This connects every purchase record to the individual user who made it, allowing personalized financial tracking.
* Each goal document includes a user field as a Document Reference pointing to a user document.
* **Purpose**: This links every financial goal to the user who created it, supporting personal goal tracking and reminders.
* Although not directly referenced with a Document Reference field, each NPS response is implicitly associated with a user session (if needed for analytics) through context (e.g., UID passed during submission).
* **Purpose**: This allows the app to gather satisfaction data anonymously or with user correlation if needed, helping improve service quality.
* Transactions have both a purchase Name and a purchase Amount field, but they belong to the same transaction record (no external document link between purchases and another collection).
* **Purpose**: This helps separate overall transaction totals (if bundled purchases exist) and individual item details for better financial analysis.

## JSON Schema
### Users

![image](https://github.com/user-attachments/assets/05abda5e-a12e-4057-af08-a8dd335af088)

### Transactions

![image](https://github.com/user-attachments/assets/e78eac76-a228-4d2f-9cfa-1f78bfdc2cd7)

### Goals

![image](https://github.com/user-attachments/assets/a55d81d3-450c-4ce2-945e-4776f7da553b)

### NPS Response

![image](https://github.com/user-attachments/assets/11ccc2e4-c8ff-48d4-8f8e-12a6c4a947da)


