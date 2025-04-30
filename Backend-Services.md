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

## Metrics/Analysis

* **Metrics 1** – Registration Rate – Tracked using Google Analytics by logging custom events when a user successfully completes the registration process.

* **Metrics 2** – Net Promoter Score (NPS) – Collected through an in-app survey and recorded as custom events in Google Analytics for analysis of user satisfaction and loyalty.

* **Metrics 3** – Daily Active Users (DAU) – Automatically measured using Firebase Analytics, which tracks user engagement and session activity on a daily basis.

* **Metrics 4** – Click Through Rate (CTR) – Monitored through custom event tracking in Firebase to measure how frequently users follow the intended Golden Path (e.g., from feature introduction to engagement).

* **Metrics 5** – Goal Completion Rate – Captured by defining a custom event in Firebase that logs whenever a user completes a financial goal within the app.

* **Metrics 6** – Time from Last Login – Measured using Firebase by calculating the duration between a user's current session and their previous login timestamp.

## A/B Testing 
* Test - we created an A/B test to change the background for users on the sign in page from white to pink. It was nothing much, just a quick simple A/B test. A users will keep the page white while B users while have their screen changed to pink.
