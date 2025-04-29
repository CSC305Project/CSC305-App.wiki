# Architecture

## Purpose
This document details the components and backend services of Check Mate and how the application is set up. It includes libraries, Git Hub, firebase, and among other things that get our application to run along with cloud functions and APIs. This document will also go over how the different components go together and interact with each other.

## Diagram
![image](https://github.com/user-attachments/assets/65bec33f-7771-435b-b16a-f59ab59b7db3)


## Frontend Architecture
The bulk of our front-end development is done on a software called Flutter Flow which simplifies UI/UX design without need to set up react js or other web development tools. With this design, it will further team collaboration, scalability, and simple UX flow. 

###  Major Components
* Pages : Pages represent different links of your application which has different functions for each tab. Each page has their own distinct widgets and functions that they can do.

* **Widgets**: Flutter Flow has a wide variety of different widgets can be used to do different things so all pages can feel unique. Key widgets include:

**Button Widget**: Used for user interactions such as submitting forms or navigating between pages.
**Column Widget**: Meant to contain other widgets within a certain parameter. 
**Text Field Widget**:  Allows users to input text, such as for login, registration, or data entry forms.

* **UI Design**: The UI design was done on Figma for our initial page set-up and though we didn't use it to make every page, it helped us get a leg up. After that we imported the Figma to flutter flow which already had the widget formatting done for us making it easier.

###  Libraries and tools
* **Flutter Flow**: The primary tool for developing the frontend, offering a drag-and-drop interface for building pages and widgets.
* **Figma**: The primary tool for setting up the design of our app and making the UI.

###  Interaction with Backend
The frontend of our app communicates with the backend via API calls, firebase authentication, app state variables, and fire store. When user's login to the app, the app will send a google documentation in the backend to store all their data. 

### Custom functions
*addMonthExpenses - Function meant to track expenses when they are added into your transaction
import 'dart:convert';
import 'dart:math' as math;

import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
import 'package:intl/intl.dart';
import 'package:timeago/timeago.dart' as timeago;
import '/flutter_flow/custom_functions.dart';
import '/flutter_flow/lat_lng.dart';
import '/flutter_flow/place.dart';
import '/flutter_flow/uploaded_file.dart';
import '/backend/backend.dart';
import 'package:cloud_firestore/cloud_firestore.dart';
import '/backend/schema/structs/index.dart';
import '/backend/schema/enums/enums.dart';
import '/auth/firebase_auth/auth_util.dart';

double? addMonthExpenses(List<TransactionsRecord> transactions) {
  /// MODIFY CODE ONLY BELOW THIS LINE

  final now = DateTime.now();
  final currentYear = now.year;
  final currentMonth = now.month;
  double total = 0.0;

  // If nothing was passed, return 0.
  if (transactions == null) {
    return 0.0;
  }

  // If the passed parameter is a list of TransactionsRecord, iterate through it.
  for (final transaction in transactions) {
    DateTime? createdDate;
    // Convert createdTime to DateTime if needed.
    if (transaction.createdTime is Timestamp) {
      createdDate = (transaction.createdTime as Timestamp).toDate();
    } else if (transaction.createdTime is DateTime) {
      createdDate = transaction.createdTime as DateTime;
    }
    // Only add the amount if the transaction was created in the current month/year.
    if (createdDate != null &&
        createdDate.year == currentYear &&
        createdDate.month == currentMonth) {
      total += transaction.amount?.toDouble() ?? 0.0;
    }
  }

  return total;

}



## Backend Architecture
The backend of Check Mate is mostly handled by Firebase and Fire store. These software's handle user authentication, data storage, and user collection of metrics.

### Major Components
* **Firebase**: The core platform for backend services, providing tools to manage user authentication, data storage, and analytics.
* **Fire store**: A NoSQL database that stores user data, app-related information, and various other content related to the app.
* **Firebase Authentication**: Handles user sign-ins, account creation, and identity verification.
* **Fire base analytics**: Provides insights into app usage and user behavior, helping to track key metrics and improve user experience.

### User Authentication and Account Creation
* **Purpose**: Enable User's to login to the application
* **Tools**: Firebase and Fire store Authentication
  **Firebase Authentication**: 
   * Verifies User's Identity and Takes Them right to our dashboard where they can see their account balance and transaction history. We Support Email 
    or a google account as login. 

   **Fire Store**
   * Stores all user information and data which includes 
    
<img width="692" alt="image" src="https://github.com/user-attachments/assets/e7a95151-1541-4b7d-8ace-f9cdb69f219d" />

<img width="687" alt="image" src="https://github.com/user-attachments/assets/2aa65845-d149-4223-8972-f920d12668b9" />

<img width="689" alt="image" src="https://github.com/user-attachments/assets/3164a129-3021-40fb-802f-8ac26b61fb91" />

<img width="689" alt="image" src="https://github.com/user-attachments/assets/3efc18bc-4183-44d6-aab1-af7d87506a80" />

### Firebase Authentication
Firebase analytics is the tools that allows us to collect user information and data which in turn allows us to store it in a document held on Firebase itself. It tracks User activity, how many widgets they've interacted with, what their retention in the app, what feature do they take a liking to. 

### Interaction With Backend
Our backend interacts with frontend by authenticating user information, then allowing them to access our application. Fire store stores user data in the backend with a document style format, and fire base analytics collect user information and Tell's us what features and liked and are not. 

## Summary
Checkmate's architecture is designed for scalability, maintainability, and ease of development. The frontend, built using Flutter Flow, offers a modular and visually consistent UI, while the backend, powered by Firebase, handles user authentication, data storage, and analytics. Together, these components deliver a seamless user experience and provide valuable insights into app performance.







 




