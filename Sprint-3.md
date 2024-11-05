# Sprint 3 – Deliverable Overview

In this sprint, the focus is on enhancing **Business Questions (BQs)**, implementing **eventual connectivity strategies**, and reinforcing the app's performance and resilience. Key objectives include **concurrency**, **caching**, and **local storage** strategies to ensure the app remains robust across connectivity scenarios.

## Objectives

1. **Complete Pending Features from Sprint 2**  
   Prioritize any pending feature from Sprint 2 to ensure a smooth progression into Sprint 3.

2. **Design and Implement Eventual Connectivity Strategies**  
   Develop solutions to manage **eventual connectivity scenarios**, providing a seamless user experience when connectivity is intermittent, absent, or restored.

## Eventual Connectivity Scenarios

1. **Offline Mode for Food Reservation**
   - **Scenario**: A user browses available food deals but loses connection while adding items to the cart.
   - **App Behavior**: The app saves the cart locally to ensure the items remain available. When reconnecting, the cart syncs with the server to reflect recent changes.

2. **Delayed Sync for User Preferences**
   - **Scenario**: A user updates their preferences (e.g., dietary restrictions) while offline.
   - **App Behavior**: Preferences are saved locally and automatically synchronized with the server once connectivity is restored, ensuring the latest data is available in subsequent sessions.

3. **Interrupted Payment Handling**
   - **Scenario**: A user initiates a payment and loses connection mid-process.
   - **App Behavior**: The app pauses the payment, notifies the user, and offers them the option to resume or retry payment when online.

## Design Choices for Eventual Connectivity

- **Local Storage & Caching**: Using **SQLite** for offline storage, the app retains essential functions (e.g., cart updates) while offline. Local data syncs with the server once a stable connection is available.
- **Concurrency Management**: We use **Kotlin Coroutines** to handle background tasks (data syncing, cache updates), maintaining UI responsiveness while managing essential processes in the background.
- **Push Notifications**: Firebase notifications prompt users to complete pending actions (e.g., payments, reservations) upon connectivity restoration, enhancing flow and engagement.

# Sprint 3 – Functionalities and Design Details

Throughout this sprint, we implemented several key features and strategies to ensure efficient app functionality across online and offline environments.

## a. Delivered Functionalities

- User Authentication (Google and Email Sign-In)
- Address Management with GPS and Google Maps API
- Splash Screen with Loading Time Calculation
- Cart Item Management (Add/Delete Items)
- Scrollable Order History Screen
- Eventual Connectivity for Cart and Preferences Syncing
- Offline Payment Handling Strategy

## b. Business Questions (BQs)

- What is the average app loading time?
- Are there nearby food deals that match the user's preferences?
- Is the user currently far from their saved address?

## c. Eventual Connectivity Strategy

1. **Offline Mode for Reservations**: Using SQLite, cart items are cached locally, allowing the user to continue adding items while offline. Upon reconnection, the app syncs these items with the server.
2. **Deferred Syncing of Preferences**: User preferences are saved locally and synced with the server upon reconnection.

## d. Local Storage Strategy

The app uses **SQLite** to store cart items and user preferences, enabling core functionality offline. This data syncs automatically with the server when back online.

## e. Multi-threading Strategy

Multi-threading is handled using **Kotlin Coroutines**, allowing the app to manage background tasks (e.g., data syncing) without blocking the main UI thread, enhancing user experience.

## f. Caching Strategy

Caching is implemented for cart items, user preferences, and address data. **In-memory caching** helps reduce the frequency of network requests, especially beneficial in low-connectivity scenarios.

---

**Deliverables Message**:  
We, <GroupX> on the platform <platformY>, have sent an APK named <apkName>.


