# Sprint 3 – Detailed Deliverable Overview
[Max 15 points] Design solutions with eventual connectivity strategies and argue 
your choices. You must describe which eventual connectivity scenarios are you 
going to manage. Moreover, you should describe your eventual connectivity 
scenarios and show how the app behaves on them (This is evaluated in the Wiki) 

In this sprint, the primary goal is to build upon the core functionalities introduced in previous sprints by adding advanced **Business Questions (BQs)** and ensuring robust **connectivity strategies**. This effort includes a refined approach to **threading/concurrency**, **caching**, **local storage**, and **connectivity management** for both offline and online use cases. The implementation aims to make the app highly responsive, resilient to network fluctuations, and ready to provide a smooth user experience even when offline or dealing with weak network connections.

## Objectives

1. **Complete Remaining Features from Sprint 2**  
   First, I will complete any features that remain from Sprint 2, including key functionalities in the app and dashboard. This ensures the app is ready for the new features that are part of Sprint 3’s goals.

2. **Designing and Implementing Eventual Connectivity Strategies**  
   Developing eventual connectivity strategies is essential in this sprint. The app should gracefully manage various connectivity scenarios, offering offline access to crucial functions and performing necessary synchronizations as soon as a network connection is available.

## Eventual Connectivity Scenarios

### 1. Offline Mode for Cart and Food Reservation
   - **Scenario**: Users browsing available food deals may experience a sudden loss of connection while adding items to their cart.
   - **App Behavior**: When offline, the app saves these cart changes locally, using Room for offline storage. Once connectivity is restored, the cart seamlessly syncs with the server, reflecting any changes made offline.

### 2. Delayed Sync for User Preferences and Settings
   - **Scenario**: Users updating their preferences, like dietary restrictions or specific settings, may do so offline or in low-connectivity environments.
   - **App Behavior**: These preferences are cached locally until the app detects a stable internet connection. Once online, the app automatically syncs these updates with the server, so users’ preferences are reflected across devices and future sessions.

### 3. Handling Interrupted Payment Transactions
   - **Scenario**: Users might initiate payments and lose connectivity in the middle of the transaction process.
   - **App Behavior**: If the payment is interrupted, the app pauses the process and notifies the user of the issue. Once connectivity is reestablished, the user can retry or continue the transaction. This strategy avoids duplicate charges and ensures the user experience is consistent and intuitive.

## Design Choices for Eventual Connectivity

In this sprint, strategic design choices were made to accommodate the above scenarios, ensuring reliable user experience in offline, online, and limited-connectivity conditions.

- **Local Storage & Caching**: Local storage is primarily implemented using **SQLite** and the **Room** library, which provides a robust offline storage solution. Data critical to user experience, like cart items, user preferences, and selected settings, are stored locally and automatically synced with the server when the connection becomes stable. This approach allows the app to retain full functionality offline, significantly enhancing user experience in variable connectivity situations.

- **Concurrency with Coroutines**: The app employs **Kotlin Coroutines** for managing background processes, such as data syncing, data caching, and other resource-intensive tasks. Using coroutines enables efficient, non-blocking operations, ensuring that the main UI thread remains responsive to user actions even as data syncs in the background.

- **Push Notifications for Connectivity-Based Actions**: Using Firebase, the app sends push notifications to alert users about critical updates, such as the need to complete pending actions (e.g., incomplete payments, unsaved reservations) when connectivity is restored. This strategy maintains user engagement and supports a smooth workflow even after connection disruptions.

# Sprint 3 – Functionalities and Design Details

During Sprint 3, the project evolved significantly with a range of feature implementations and strategic design decisions. These developments ensure robust functionality across connectivity states, making the app ready for real-world user scenarios.

### a. Delivered Functionalities

- **User Authentication**: Added Google and Email Sign-In options.
- **Address Management**: Integrated with Google Maps API for easy address selection.
- **Optimized Splash Screen**: Tracks loading time for analytics and performance testing.
- **Cart Functionality**: Allows adding, viewing, and removing items.
- **Scrollable Order History**: Displays past orders and relevant order details.
- **Eventual Connectivity for Key Actions**: Cart and preference sync when offline or online.
- **Enhanced Payment Management**: Handles interrupted payments effectively.

### b. Business Questions (BQs)

The following **Business Questions (BQs)** are assessed to support data-driven insights:

- **App Load Time**: What is the app's average loading time?  
- **Nearby Deals**: Are there food deals near the user's location that align with their preferences?  
- **Location-Based Engagement**: How far is the user from their saved address?  

### c. Eventual Connectivity Strategy

The connectivity strategies implemented in Sprint 3 ensure a smooth user experience across different connectivity levels. These strategies support the following:

1. **Offline Cart and Reservations**: By caching cart data in SQLite, the app allows users to make changes without requiring an immediate network connection. When reconnected, these updates sync to the server, reflecting all changes made offline.
   
2. **Automatic Background Sync for Preferences**: User preferences are stored locally when the connection is poor and later synchronized with the server once connectivity is detected, ensuring seamless data consistency.

### d. Local Storage Strategy

Local storage plays a significant role in the app’s resilience, particularly with SQLite. Core features, including cart items and user preferences, rely on local storage, allowing users to interact with the app seamlessly in offline mode. These data sync with the server whenever a stable connection is available.

### e. Multi-threading Strategy

Using **Kotlin Coroutines**, the app manages complex operations in the background without impacting the main UI thread. This approach ensures the app remains responsive during data-intensive processes, such as data caching, syncing, and fetching large datasets from the server.

### f. Caching Strategy

Caching is applied to cart items, user preferences, and location-based data (addresses). By leveraging **in-memory caching**, the app reduces the frequency of network requests, particularly beneficial for users with inconsistent connectivity. This method minimizes data retrieval times, enhancing the user experience by preloading frequently accessed data.  Implemented using **Coil** for loading and caching images efficiently. Images are stored locally, allowing users to view images offline without needing to reload from the network.

---

**Deliverables Message**:  
We Group 16 on the platform kotlin, have sent an APK named apk.zip to see it go to main branch 
