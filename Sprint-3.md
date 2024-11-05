# Sprint 3 – Detailed Deliverable Overview
[Max 15 points] Design solutions with eventual connectivity strategies and argue 
your choices. You must describe which eventual connectivity scenarios are you 
going to manage. Moreover, you should describe your eventual connectivity 
scenarios and show how the app behaves on them (This is evaluated in the Wiki) 

This sprint represents a substantial effort to extend and refine the functionality of our app, incorporating advanced **Business Questions (BQs)**, robust **connectivity strategies**, and efficient data handling through **threading**, **caching**, **local storage**, and **connectivity management**. The goal of this sprint is to make the app more resilient to connectivity interruptions and provide a seamless experience for users in both offline and online modes. In this phase, the app is being developed to handle network fluctuations gracefully, allowing users to interact with critical app features even when offline or in weak connection environments.

## Objectives

### 1. **Complete Remaining Features from Sprint 2**
   - The first objective of Sprint 3 was to finalize any lingering features from Sprint 2. This included key functionalities essential to the app's core experience. Completing these foundational features provided a stable base upon which the more advanced objectives of Sprint 3 could be built. By carrying forward the work from Sprint 2, we ensured that our development stayed in line with the planned milestones and goals for the overall project.
   
   - Specifically, completing Sprint 2 items allowed us to more effectively focus on enhancing data synchronization, concurrency, and caching mechanisms without sacrificing the base-level functionality of the app. The dashboard and core app functionalities were refined and prepared for the expanded features that Sprint 3 introduces.

### 2. **Designing and Implementing Eventual Connectivity Strategies**
   - Designing eventual connectivity strategies was a key focus, aimed at ensuring the app remains functional and synchronized even when network connectivity is unreliable. By managing various connectivity scenarios, the app provides users with offline access to crucial functions and performs synchronizations as soon as a connection is reestablished. This involves creating a framework within the app that automatically detects connection loss and initiates fallback mechanisms, allowing core actions to remain accessible.
   
   - The app’s ability to save state, cache critical data, and sync effectively when reconnected enables a seamless user experience. Users interacting with the app are unlikely to notice network interruptions, as their actions are preserved locally and transparently synchronized with the server when a stable connection becomes available. This design approach ensures that our app remains a reliable tool for users, regardless of their current connectivity.

## Eventual Connectivity Scenarios

The app’s connectivity strategies cater to specific use cases where users might lose connection, ensuring that they can still perform key actions and interact with the app seamlessly. These scenarios include:

### 1. **Offline Mode for Cart and Food Reservation**
   - **Scenario**: Users may be browsing available food deals and wish to add items to their cart. During this process, it’s possible for connectivity to be lost.
   - **App Behavior**: In the event of connection loss, the app saves any changes to the cart locally using **Room** as an offline storage solution. Cart changes are then synchronized with the server once connectivity is restored, ensuring that users don’t lose any progress and that all cart modifications are updated online without user intervention.
   - **Technical Approach**: Room’s persistence library facilitates this offline functionality, acting as a database that caches data locally. Using **SQLite** as the underlying storage system ensures data reliability and speed, allowing users to add, edit, and view their cart items even while offline.

### 2. **Delayed Sync for User Preferences and Settings**
   - **Scenario**: Users may update their preferences, such as dietary restrictions, while offline or in areas of low connectivity.
   - **App Behavior**: These preferences are cached locally until the app detects a stable connection. Once online, the app automatically synchronizes updates with the server, ensuring that users’ settings are consistent across devices and preserved for future sessions. This feature allows the user to have a cohesive experience regardless of connectivity.
   - **Technical Approach**: Changes to preferences are stored in an **in-memory cache** and later persisted using SQLite when the network is unstable. A background process continuously checks for network availability and performs synchronization tasks in the background once a connection is detected.

### 3. **Handling Interrupted Payment Transactions**
   - **Scenario**: Users might initiate a payment but experience connectivity loss midway through the process.
   - **App Behavior**: The app pauses the payment transaction and notifies the user of the interruption. Once connectivity is restored, the user can continue the transaction without the risk of duplicate charges or partial payments. This approach ensures a seamless and consistent payment experience, even in low-connectivity areas.
   - **Technical Approach**: The payment data is saved in a transient state, which is then synced once connectivity is available. This synchronization process avoids data corruption or duplication in the transaction process. The app uses Firebase Cloud Messaging to notify the user if the payment needs to be completed when the connection resumes.

## Design Choices for Eventual Connectivity

The design of connectivity management within the app is integral to providing a reliable and enjoyable user experience across all network conditions. Several strategic decisions were made to ensure that the app operates smoothly whether online, offline, or in limited-connectivity scenarios.

- **Local Storage & Caching**: The primary tools for local storage are **SQLite** and **Room**, offering a robust solution for offline storage. Room enables storing critical data such as cart items, user preferences, and selected settings locally, automatically syncing this information with the server when a connection becomes available. This combination of local storage and caching ensures that the app retains functionality without connectivity, allowing users to interact seamlessly even in unstable conditions.

- **Concurrency with Coroutines**: By using **Kotlin Coroutines**, the app efficiently manages background processes such as data synchronization, caching, and resource-intensive tasks. Coroutines allow the app to perform these tasks in a non-blocking manner, ensuring that the main UI thread remains responsive to user actions. This approach preserves the app’s speed and responsiveness, allowing smooth multitasking and efficient handling of large data processes.

- **Push Notifications for Connectivity-Based Actions**: Firebase Cloud Messaging enables the app to send real-time notifications to users, alerting them about critical actions when connectivity is restored. For example, users receive a notification to complete pending transactions, finalize unsaved reservations, or review changes to their preferences. This notification strategy ensures users are engaged and aware of key actions that require completion post-disconnection.

# Sprint 3 – Functionalities and Design Details

Sprint 3 has introduced significant features and improvements to ensure that the app functions smoothly in real-world scenarios with varying connectivity. Below is a detailed breakdown of the features and design strategies implemented:

### a. Delivered Functionalities

- **User Authentication**: Integrated Google and Email Sign-In options to provide secure, accessible, and flexible login options.
- **Address Management**: Leveraged the Google Maps API to allow users to select and save addresses easily.
- **Optimized Splash Screen**: The splash screen now includes a loading time calculation, helping us gather analytics on app performance and user wait times.
- **Cart Functionality**: Users can add, view, and remove items from their cart, even when offline.
- **Scrollable Order History**: The order history screen displays a scrollable list of past orders, providing users with easy access to previous transactions.
- **Eventual Connectivity for Key Actions**: Cart and preference sync functionality enables smooth transitions between offline and online modes.
- **Enhanced Payment Management**: Handles interrupted payments by allowing users to retry transactions post-disconnection, preventing duplicates and other inconsistencies.

### b. Business Questions (BQs)

**Business Questions** provide insight into app performance and user engagement:

- **App Load Time**: What is the average loading time of the app, and how can we optimize it for users across different network conditions?
- **Nearby Deals**: Are there relevant food deals near the user that match their dietary preferences and restrictions?
- **Location-Based Engagement**: How far is the user from their saved addresses, and how does proximity affect engagement?

### c. Eventual Connectivity Strategy

Connectivity strategies ensure a reliable user experience under various connectivity conditions. The following strategies support consistent data handling and a seamless experience:

1. **Offline Cart and Reservations**: SQLite caching enables users to interact with cart items and reservations while offline, syncing automatically upon reconnection.
   
2. **Automatic Background Sync for Preferences**: When users update preferences offline, changes are cached and synced with the server later, ensuring consistency across devices.

### d. Local Storage Strategy

Our **Local Storage Strategy** is implemented primarily through **SQLite** and the **Room** persistence library, providing a robust solution for offline functionality. This setup enables the storage of cart items, user preferences, and specific settings locally on the device. By utilizing Room, data is organized, easily retrievable, and kept in sync with the app’s structure. When connectivity is restored after an interruption, these locally-stored items are automatically synchronized with the server. This two-way sync between local and remote databases allows for uninterrupted usage, empowering users to add items to their cart, adjust settings, and update preferences even in offline mode. This approach significantly enhances the app's resilience and enables consistent, uninterrupted user engagement across all connectivity scenarios.

### e. Multi-threading Strategy

The **Multi-threading Strategy** leverages **Kotlin Coroutines** to manage data-intensive operations, including data fetching, syncing, and caching tasks, seamlessly in the background. This strategy enables concurrent operations without blocking the main UI thread, which ensures that the app remains responsive to user actions. Coroutines are optimized to handle suspending functions, making them ideal for tasks such as network requests and database operations, which can be time-consuming. By offloading these tasks to coroutines, the app can efficiently perform real-time updates and data syncing in the background. This approach reduces perceived wait times for users, thereby improving app responsiveness, especially during high-demand operations like image caching and background data refreshes.

### f. Caching Strategy

Our **Caching Strategy** is designed to improve performance and accessibility, primarily using **in-memory caching** and **Coil** for image loading and storage. Key features, such as cart items, user preferences, and address data, are stored in memory, enabling fast retrieval without frequent network calls. Coil manages image caching, allowing users to access visual content offline, which significantly improves loading times and optimizes bandwidth usage. Cached data is regularly refreshed when a stable connection is available, maintaining up-to-date information while reducing the load on the server. This approach ensures that the app performs efficiently in low-connectivity scenarios, enhancing user experience by preloading frequently accessed data and supporting offline accessibility seamlessly.


---

**Deliverables Message**:  
We Group 16 on the Kotlin platform have sent an APK named `apk.zip`. To access it, please visit the main branch.

## Ethics Component 
LINK: https://youtu.be/XRIumYfp7FM
