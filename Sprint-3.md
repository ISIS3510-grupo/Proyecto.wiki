## 1. Sprint 2 Pending Features and Improvements

### Kotlin

#### Lost and Found Item Database Persistence

During Sprint 3, we improved the registration process for both lost and found items to ensure that reports are correctly saved in Firebase Firestore.

The implementation allows the application to persist the information entered by students, ensuring that lost and found item reports are properly registered in the database and can be retrieved for subsequent operations.

**Justification:**

Correct database persistence is essential for maintaining reliable information about lost and found items. It ensures that reports are available for consultation and can be used by other functionalities, including the Smart Matching system.

#### Dynamic Category and Location Lists

During Sprint 3, we improved the lost and found item forms by displaying category and campus location options retrieved dynamically from Firebase Firestore.

Instead of relying on hardcoded values, the application retrieves the available categories and locations from the database and displays them in dropdown lists.

**Justification:**

Dynamic lists improve data consistency by allowing students to select predefined categories and locations, reducing errors and inconsistent information.

Additionally, managing these options through Firestore makes the application easier to maintain, since categories and locations can be updated without modifying the Android source code.

---
### Flutter

## 2. Eventual Connectivity Strategies

### 2.1. Kotlin


#### Connectivity-Aware Notification Delivery with Automatic Resynchronization

**Strategy:** Network Connectivity Monitoring with Automatic Firestore Resynchronization.

**Rationale:** This strategy allows the application to handle connectivity interruptions and process pending notifications after reconnection, while SharedPreferences prevents duplicate notifications.

**Detailed implementation:** [Alex — Eventual Connectivity](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#4-eventual-connectivity--connectivity-aware-notification-delivery)


### 2.2. Flutter

## 3. Implemented Functionalities and Design Details

### 3.1. Features

#### 3.1.1. Previously Implemented Features — Sprint 2


| App | Implemented feature | Responsible |
|---|---|---|
| Kotlin | Biometric identity verification | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#biometric-identity-verification) |
| Kotlin | Smart Lost–Found Matching | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#smart-lostfound-matching) |
| Kotlin | Report Bottleneck analytics visualization | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#report-bottleneck-analytics-visualization) |
| Kotlin | Drop-off Instructions screen (S12) | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#drop-off-instructions-screen-s12) |
| Kotlin | Directions to the Lost & Found location through Google Maps (External Service) | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#directions-to-the-lost--found-location-through-google-maps-external-service) |
| Kotlin | Average Match-Search Time analytics visualization (Individual BQ) | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#average-match-search-time-analytics-visualization-individual-bq) |
| Flutter | Student sign-in and session access | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Biometric session verification | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Active lost report and possible match display on the Home screen | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Smart Lost–Found Matching | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Possible Match Alert screen (S08) | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Staff access to the Analytics Dashboard | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Report Bottleneck analytics visualization | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Drop-off Instructions screen (S12) | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Directions to the Lost & Found location through Google Maps | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Report Registration Time analytics visualization | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Kotlin | Student authentication with Uniandes email validation | [Alex](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#student-authentication-with-uniandes-email-validation) |
| Kotlin | GPS-based location acquisition for lost-item reporting | [Alex](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#gps-based-location-acquisition-for-lost-item-reporting) |
| Kotlin | Context-aware campus location suggestion | [Alex](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#context-aware-campus-location-suggestion) |
| Backend / External Service / Kotlin | Firebase integration for context-aware campus location suggestions | [Alex](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#context-aware-campus-location-suggestion) |
| Flutter | GPS-based location acquisition for lost-item reporting | [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#feature-gps-location-and-location-aware-reporting) |
| Flutter | Context-aware campus location suggestion | [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#designs-patterns-used-in-features) |
| Flutter | Student authentication with Uniandes email validation | [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#designs-patterns-used-in-features) |
| Flutter | Possible match count per lost report (Type 2 BQ) | [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#designs-patterns-used-in-features) |
| Flutter | Android notification when a new possible match is detected | [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#designs-patterns-used-in-features) |
| Backend / External Service/ Flutter | Email notification infrastructure using Firebase Functions and Resend | [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#designs-patterns-used-in-features) |
| Flutter | Report lost item with optional private verification detail | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#feature-report-lost-item) |
| Flutter | Camera photo of the lost item (Sensor) | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#feature-camera-photo-of-the-lost-item) |
| Flutter | Connectivity-aware submission with offline queue (Context-aware) | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#feature-connectivity-aware-submission-offline-queue) |
| Flutter / Backend | Feature usage events and hourly aggregation (Type 3 BQ) | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#bq-which-app-features-are-used-most-frequently-by-students) |
| Kotlin | Admin authentication with role validation against Firestore | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#admin-authentication-with-role-validation-against-firestore) |
| Kotlin | Photo capture when registering a found item, uploaded to Firebase Storage and saved as photoPath | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#photo-capture-when-registering-a-found-item-sensor) |
| Kotlin | Connectivity-aware registration: found items are saved on the device when offline and sent when the connection returns, without duplicates | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#connectivity-aware-registration-context-aware) |
| Kotlin | Average time from reported to found, grouped by category (Type 2 BQ) | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#average-time-from-reported-to-found-by-category-type-2-bq) |
| Kotlin | Smart claim verification: compares the student's answer with the item's private characteristics | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#smart-claim-verification) |
| Kotlin | Private ownership detail stored separately from the public found item | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#private-ownership-detail-stored-separately) |
| Kotlin | Ownership verification rate with and without private characteristics (individual BQ) | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#how-my-business-question-was-answered-through-the-analytics-pipeline) |
| Backend / External Service / Kotlin | SMS notification with Twilio, sent by a Cloud Function when a possible match is created (trial account, fixed template) | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#sms-notification-with-twilio-external-service) |


#### 3.1.2. New Features — Sprint 3


| App | Implemented feature | Responsible |
|---|---|---|
| Kotlin | Android notification when a new possible match is detected | [Alex](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#1-android-notifications-for-possible-matches) |


### 3.2. Business Questions

**How many possible matches are found for a student's lost-item report?** [Alex – BQ Type 2](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#2-business-question--possible-match-count-per-lost-report)


### 3.3. Eventual Connectivity

The implemented connectivity strategies and their justifications are documented in Section 2.

### 3.4. Local Storage

| Team Member | App | Storage Strategy | Rationale | Implementation |
|---|---|---|---|---|
| [Alex](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#3-local-storage--persistent-notification-deduplication-using-sharedpreferences) | Kotlin | Persistent Notification Deduplication Using SharedPreferences | Prevents students from receiving the same possible match notification repeatedly. SharedPreferences is suitable because only small amounts of key-value data need to be stored locally. It also avoids unnecessary Firestore operations and works without an internet connection. | The application uses `SharedPreferences` in `NotificationsViewModel` to store previously displayed notification IDs. Each notification is recorded using the key `notified_<notificationId>` with a Boolean value. Before displaying a notification, the application checks whether it has already been recorded. After displaying it, the ID is saved locally, allowing the information to persist across app restarts. |
| [Jhostin]() | Flutter | | | |

### 3.5. Multithreading

| Team Member | App | Strategy | Rationale | Implementation |
|---|---|---|---|---|
| [Camilo]() | Kotlin | | | |
| [Sofia]() | Flutter | | | |

### 3.6. Caching

| Team Member | App | Strategy | Rationale | Implementation |
|---|---|---|---|---|
| [Daniel]() | Kotlin | | | |
| [Emilio]() | Flutter | | | |

## 4. Ethics Video
