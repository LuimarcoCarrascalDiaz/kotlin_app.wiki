# Sprint 3 – Deliverable Overview

In this sprint, I will continue building functionalities and improving **Business Questions (BQs)** in the app and dashboard. Additionally, I will include strategies for **threading/concurrency**, **caching**, **local storage**, and **eventual connectivity**, ensuring the app remains performant and resilient in offline/online scenarios.

## Objectives

1. **Extend functionalities from Sprint 2**  
   If there are unfinished features from Sprint 2, I need to complete them before moving forward.

2. **Design and Implement Eventual Connectivity Strategies**  
   I will manage various **eventual connectivity scenarios** to ensure the app behaves correctly when connectivity is limited or unavailable, and recovers smoothly when restored.

## Eventual Connectivity Scenarios

1. **Offline Mode for Food Reservation**
   - **Scenario**: I’m browsing available deals but lose connection while adding items to the cart.
   - **App Behavior**: The app saves the changes locally (using local storage). Once connectivity is restored, the cart is synchronized with the server.

2. **Background Sync for User Preferences**
   - **Scenario**: The app updates user preferences (like dietary restrictions) while offline.
   - **App Behavior**: Preferences are cached locally and synced automatically once a connection is available.

3. **Handling Interrupted Payment**
   - **Scenario**: The user initiates a payment, but connectivity is lost mid-process.
   - **App Behavior**: The app halts the payment, notifies the user, and prompts them to try again once online.

## Design Choices for Eventual Connectivity

- **Local Storage & Caching**: I will use **SQLite** for offline data storage, ensuring that core app actions (e.g., adding items to the cart) work without immediate internet connectivity. Data will sync with the server once the connection is stable.

- **Concurrency Management**: I will implement **threading** using Kotlin coroutines for background tasks like data syncing and cache management, keeping the UI responsive.

- **Push Notifications**: I will use Firebase to send background notifications when connectivity is restored, prompting users to complete pending actions like payments or reservations.
