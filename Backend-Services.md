# Backend Services

## Purpose
The Purpose of this Document is to feature all Backend Services used in Checkmate, what it does, and how it works. These include Fire store, Firebase Authentication, APIS, Google Analysis, and metrics. 

## 🔑 Authentication

### Configuration and Usage
- **Authentication Provider**: Firebase Authentication
- **Methods Used**:
  - **Email/Password** sign-up and sign-in

### Setup Details
- Users create accounts using their email addresses and secure passwords.
- User accounts are securely stored and managed through Firebase Authentication.
- Authentication tokens are used to validate user sessions securely across the app.
- Users' authentication UID is referenced in the database collections (e.g., linking transactions, goals, etc.).

---

## 📁 Firestore Database Services

CheckMate uses a structured Firestore database to manage critical user and app data. All collections are securely linked to authenticated users.

### 1. **Users Collection**
- **Purpose**: Stores personal information for each user.
- **Fields**:
  - `email`: String
  - `display_name`: String
  - `photo_url`: Image Path
  - `uid`: String
  - `created_time`: DateTime
  - `phone_number`: String (optional)
  - `monthlyBudget`: Double

- **Relationships**: UID links user data to transactions, goals, and other collections.

### 2. **Transactions Collection**
- **Purpose**: Stores all financial transactions performed or recorded by the user.
- **Fields**:
  - `transaction_id`: String
  - `user`: Document Reference (Users)
  - `amount`: Double
  - `description`: String
  - `created_time`: DateTime
  - `purchaseName`: String
  - `purchaseAmount`: Double
  - `category`: String

- **Relationships**: Each transaction is linked to a user through a document reference.

### 3. **nps_response Collection**
- **Purpose**: Stores Net Promoter Score (NPS) survey responses from users.
- **Fields**:
  - `score`: Integer
  - `feedback`: String
  - `timeStamp`: DateTime

- **Relationships**: Implicit relationship to user session for feedback tracking (optional UID if tracked).

### 4. **Goals Collection**
- **Purpose**: Tracks user financial goals.
- **Fields**:
  - `title`: String
  - `details`: String
  - `user`: Document Reference (Users)
  - `date`: DateTime

- **Relationships**: Each goal is linked to a specific user.

---
> This backend architecture ensures high security, personalization, and scalability for the Checkmate app, helping users make smarter financial decisions backed by their real data and AI intelligence.

## Database Security
Rules:
* Write/Read Access
* Read Access Control


