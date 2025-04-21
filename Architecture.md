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

## Backend Architecture
The backend of Check Mate is mostly handled by Firebase and Fire store. These software's handle user authentication, data storage, and user collection of metrics.

### Major Components
* **Firebase**: The core platform for backend services, providing tools to manage user authentication, data storage, and analytics.
* **Fire store**: A NoSQL database that stores user data, app-related information, and various other content related to the app.
* **Firebase Authentication**: Handles user sign-ins, account creation, and identity verification.
* **Fire base analytics**: Provides insights into app usage and user behavior, helping to track key metrics and improve user experience.

### User Authentication and Account Creation
* **Purpose**: 






 




