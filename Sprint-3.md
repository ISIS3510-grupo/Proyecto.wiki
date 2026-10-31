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


#### Smart Matching Improvements — Kotlin

During Sprint 3, based on the Sprint 2 Viva Voce feedback, we improved Smart Matching in the Kotlin application to use possible matches already stored in Firebase instead of generating them again. We also sorted matches by score and standardized categories.

**Justification:**

These changes prevent unnecessary match generation, display the highest-scoring results first, and improve consistency between lost and found item reports in Kotlin.

**Detailed implementation:** [Daniel — Smart Matching Improvements](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#smart-matching-improvements)


---
### Flutter

#### Smart Matching and Active Reports Improvements

During Sprint 3, the Smart Lost–Found Matching functionality was improved so that possible matches are generated and persisted by the backend instead of depending on the student opening the application.

The Home screen was also improved to display up to five active lost reports, their current status, and a report-specific Possible Match action when a persisted match exists.

**Justification:**

Persisting possible matches in the backend makes the matching process independent from the mobile application lifecycle. Displaying multiple active reports also gives students a clearer overview of their ongoing lost-item cases and their associated possible matches.

#### Sign in with the Uniandes Microsoft Account (MSAL)

During Sprint 3, we added institutional Single Sign-On with Microsoft (`@uniandes.edu.co`) in the Flutter student app using native MSAL with broker support (`msal_auth`) and the `exchangeMicrosoftToken` Cloud Function, which validates the Microsoft ID token against the Uniandes Entra tenant and returns a Firebase custom token. On sign-out (and before each sign-in), the MSAL account is cleared so another student can sign in on the same phone.

**Justification:**

Firebase's default browser OAuth flow failed to redirect back to the app on Android phones that have Microsoft Authenticator installed, which is common among Uniandes students. Using native MSAL with custom-token exchange lets students sign in with their institutional Microsoft account on real devices while keeping Firebase Auth and Firestore role rules unchanged.

#### Lost-Item Photo from Gallery and Storage Photo Rendering

During Sprint 3, the lost-item form was updated so students can choose an existing photo from the phone gallery (`PhotoPicker.pickFromGallery`) in addition to taking a new photo with the camera, and Home and Match Alert now render report photos from their Firebase Storage `photoPath` through `StorageImage`.

**Justification:**

A student who lost an item does not have it in front of them to take a picture with the camera, so letting them attach a photo they already had on their phone makes the photo field practical in real cases. Resolving `photoPath` with an in-memory URL cache also fixes the issue where active report cards showed a placeholder instead of the uploaded photo.

### Design DAO Correction

**Justification:**
The DAO (Data Access Object) pattern is conventionally intended for direct, low-level persistence mechanisms on local relational databases, such as direct SQLite queries or Room tables. In our cloud-native mobile architecture, data access is virtualized across network boundaries through Firebase Cloud Firestore, making the DAO abstraction a conceptual architectural anti-pattern. We corrected this by transitioning to Clean Architecture standards with an ItemRemoteDataSource, which explicitly decouples remote cloud communication from our ViewModel layer. This component encapsulates dynamic Firestore queries for campus locations and report persistence, gracefully integrating offline fallbacks while strictly preserving single-responsibility and repository-level abstraction principles. [Sofia - Updated Diagram](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#dao-design-patter-correction)


## 2. Eventual Connectivity Strategies

### 2.1. Kotlin


#### Connectivity-Aware Notification Delivery with Automatic Resynchronization

**Strategy:** Network Connectivity Monitoring with Automatic Firestore Resynchronization.

**Rationale:** This strategy allows the application to handle connectivity interruptions and process pending notifications after reconnection, while SharedPreferences prevents duplicate notifications.

**Detailed implementation:** [Alex — Eventual Connectivity](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#4-eventual-connectivity--connectivity-aware-notification-delivery)

#### Offline Registration of Found Items with Automatic Resynchronization

**Strategy:** Local pending queue with network connectivity monitoring and automatic upload when the connection returns.

**Rationale:** Staff and students often find items in places with a weak or no connection, such as basements or crowded buildings. Instead of blocking the report or losing what the user typed, the application saves the found item on the device and sends it automatically when the connection is back, so the report is never lost and the user does not need to repeat it.

**Implementation:** A `ConnectivityObserver` registers a network callback and exposes whether the device has a validated Internet connection. When the user submits a found item and there is no connection, the application saves the data and the photo on the device in a pending store (`SharedPreferences` for the data and private files for the photo) and tells the user that it will be sent later. When the observer detects that the connection returned, the pending items are uploaded one by one to Firebase (photo to Storage, public data and private characteristics to Firestore) and removed from the local store, so an item is never sent twice. The observer also re-checks the connection a few moments after a change, because the network state can be reported late.

**Detailed implementation:** [Camilo — Connectivity-aware registration](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#connectivity-aware-registration-context-aware)


#### Drop-off Instructions with Automatic Connectivity Refresh

**Strategy:** Network Connectivity Monitoring with Automatic Firestore Refresh.

**Rationale:** When a student loses their Internet connection, they can continue checking the drop-off instructions and the Lost & Found office information. Additionally, when the connection returns, the application automatically updates the data without the need to reopen the screen.

**Implementation:** The application reuses `ConnectivityObserver` to detect changes in the Internet connection. When the connection is lost, `DropOffInstructionsScreen` displays a warning and keeps the information previously saved using `SharedPreferences` available. When the connection returns, the warning disappears and `DropOffInstructionsViewModel` executes `loadOffice()` to retrieve the information from Firebase again and update the office details.

**Detailed implementation:** [Daniel — Eventual Connectivity](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#eventual-connectivity--drop-off-instructions)


### 2.2. Flutter

#### Cached Home Data with Firestore Resynchronization

**Strategy:** Persistent Home Cache with Cache-First Loading and Firestore Refresh.

**Rationale:** The Home screen depends on remote information such as active lost reports and their possible matches. If connectivity is temporarily unavailable, the application keeps showing the latest successfully loaded information instead of leaving the user without useful data.

**Implementation:** When Home is opened, cached active reports and possible matches are displayed immediately while the application attempts to retrieve updated information from Firestore. If the request succeeds, the UI and local cache are updated. If connectivity fails, the cached information remains visible and the application indicates that previously loaded information is being shown. Pull-to-refresh can be used to request fresh data once connectivity is available again.

#### Connectivity-Aware Lost-Item Report Submission with Offline Queue

**Strategy:** Local Offline Queue (`PendingReportStore`) with Idempotent Automatic Resynchronization (`PendingReportSync`).

**Rationale:** Students often report a lost item while walking across campus, where Wi-Fi or mobile data can drop inside buildings or basements. Saving the report and its photo on the phone when there is no connection (or when Firestore takes more than 10 seconds) lets the student finish the submission right away without losing what they typed, and keeping the `reportId` generated on the phone guarantees that retries never create duplicate reports.

**Implementation:** Before sending a report, `LostReportRepositoryImpl` checks `ConnectivityService.isOnline` and sets a 10-second timeout on the Firestore write. If the phone is offline or the write times out, the report and a local copy of its photo are stored in `LocalPendingReportStore` (`SharedPreferences` plus `<appSupportDir>/pending_photos/<reportId>.jpg`) and the screen receives `SubmitStatus.queuedOffline`, telling the student that the report was saved on the device and will be sent when the connection returns. `PendingReportSync`, started in `main.dart`, listens to `connectivity.onlineChanges` and `signedInChanges` and calls `syncPending()` with retries at 5, 15, 30 and 60 seconds, writing the report to Firestore and uploading the photo to Firebase Storage with the original `reportId` before deleting the local entry.

**Detailed implementation:** [Jhostin — Connectivity-aware submission (offline queue)](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#feature-connectivity-aware-submission-offline-queue)

### Offline-First Fallback and Background Reconciliation Architecture


Our implementation relies on an Offline-First Fallback and Asynchronous Reconciliation Strategy, where core application workflows never depend on instantaneous network availability. Specifically, when loading campus locations and submitting item reports, the application attempts to fetch dynamic, up-to-date data from Cloud Firestore; however, if the device is offline or connectivity drops, the system seamlessly degrades to bundled local defaults (defaultUniandesLocations) and queues outgoing reports locally. This strategy was necessary and highly pertinent because university students frequently find or lose belongings in campus dead zones—such as underground labs, parking structures, and elevators—where a strict cloud dependency would result in empty forms, failed submissions, or app crashes. By ensuring that location selection and report filing always succeed locally and synchronize eventually once connectivity is restored, the application guarantees continuous availability, preserves user data integrity, and delivers a resilient user experience regardless of network volatility. [Sofia-Detailed Explanation](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#eventual-connectivity-strategy)


## 3. Implemented Functionalities and Design Details

### 3.1. Features

#### 3.1.1. Previously Implemented Features — Sprint 2


| App | Implemented feature | Responsible |
|---|---|---|
| Kotlin | Biometric identity verification | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#biometric-identity-verification) |
| Kotlin | Smart Lost–Found Matching | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#smart-lostfound-matching) |
| Kotlin | Drop-off Instructions screen (S12) | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#drop-off-instructions-screen-s12) |
| Kotlin | Directions to the Lost & Found location through Google Maps (External Service) | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#directions-to-the-lost--found-location-through-google-maps-external-service) |
| Kotlin | Average Match-Search Time analytics visualization (Individual BQ) | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#average-match-search-time-analytics-visualization-individual-bq) |
| Flutter | Student sign-in and session access | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Biometric session verification | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Active lost report and possible match display on the Home screen | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Smart Lost–Found Matching | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter | Possible Match Alert screen (S08) | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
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
| Flutter | Android notification when a new possible match is detected | [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#designs-patterns-used-in-features) |
| Backend / External Service/ Flutter | Email notification infrastructure using Firebase Functions and Resend | [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#designs-patterns-used-in-features) |
| Flutter | Report lost item with optional private verification detail | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#feature-report-lost-item) |
| Flutter | Camera photo of the lost item (Sensor) | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#feature-camera-photo-of-the-lost-item) |
| Flutter | Connectivity-aware submission with offline queue (Context-aware) | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#feature-connectivity-aware-submission-offline-queue) |
| Flutter / Backend | Feature usage events and hourly aggregation (Type 3 BQ) | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#bq-which-app-features-are-used-most-frequently-by-students) |
| Kotlin | Admin authentication with role validation against Firestore | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#admin-authentication-with-role-validation-against-firestore) |
| Kotlin | Photo capture when registering a found item, uploaded to Firebase Storage and saved as photoPath | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#photo-capture-when-registering-a-found-item-sensor) |
| Kotlin | Connectivity-aware registration: found items are saved on the device when offline and sent when the connection returns, without duplicates | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#connectivity-aware-registration-context-aware) |
| Kotlin | Smart claim verification: compares the student's answer with the item's private characteristics | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#smart-claim-verification) |
| Kotlin | Private ownership detail stored separately from the public found item | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#private-ownership-detail-stored-separately) |
| Backend / External Service / Kotlin | SMS notification with Twilio, sent by a Cloud Function when a possible match is created (trial account, fixed template) | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#sms-notification-with-twilio-external-service) |


#### 3.1.2. New Features — Sprint 3


| App | Implemented feature | Responsible |
|---|---|---|
| Kotlin | Android notification when a new possible match is detected | [Alex](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#1-android-notifications-for-possible-matches) |
| Kotlin | Admin "Mark as found" for lost reports, which records when the item was found | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#admin-mark-as-found-for-lost-reports) |
| Kotlin / Analytics | Average time from reported to found, grouped by category (Type 2 BQ) | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#average-time-from-reported-to-found-by-category-type-2-bq) |
| Kotlin | Student ownership claim submitted after biometric verification, with the private details stored separately | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#student-ownership-claim-after-biometric-verification) |
| Kotlin / Analytics | Ownership verification rate with and without private characteristics (Type 3 BQ) | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#how-my-business-question-was-answered-through-the-analytics-pipeline) |
| Kotlin | Offline registration of found items now saved on a background thread | [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#multithreading-offline-save-on-a-background-thread) |
| Flutter | Persistent Home caching with offline fallback and pull-to-refresh | [Emilio](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio) |
| Flutter / Analytics | Report bottleneck analysis by lifecycle stage (Type 2 BQ) | [Emilio](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio) |
| Flutter | Report Bottleneck analytics visualization | [Emilio Zea](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#feature-student-sign-in-and-session-access) |
| Flutter / Backend / External Service | Sign in with the Uniandes Microsoft account (MSAL and Firebase custom token) | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#feature-sign-in-with-the-uniandes-microsoft-account) |
| Flutter | Pick the lost item photo from the phone gallery | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#feature-pick-the-lost-item-photo-from-the-gallery) |
| Flutter / Backend / Analytics | Feature response times and optimization priority (Type 5 BQ) | [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#bq-which-system-features-have-the-longest-response-times-and-should-be-prioritized-for-optimization) |
| Flutter / Backend / Analytics | Feature response times when an connection eventuality happens while the user is reporting an item | [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#bq-type-1) |
| Kotlin / Backend / Analytics | Uclaimed items by category for student reuse campaigns (Type 4 BQ) | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#business-question-type-4-what-types-of-frequently-found-and-unclaimed-items-at-the-end-of-the-semester-could-be-used-in-reuse-campaigns-carried-out-by-student-organizations) |
| Kotlin | Drop-off office caching with offline access and automatic updates | [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#caching--lost--found-office-information) |


### 3.2. Business Questions

**Dashboard (Looker Studio, public view):** [CampusFind · Business Questions](https://lookerstudio.google.com/reporting/4b7f1def-1c0e-4e9d-8077-2a9400cd4642)

#### **Business Question:** How many possible matches are found for a student's lost-item report?

**Responsible:** Alex Pérez

**Type:** Type 2 – Direct UX Improvement

**Rationale:** This Business Question was created to help students understand whether their lost-item reports have potential matches. Providing this information directly in the application reduces uncertainty and allows students to identify when there are possible items worth reviewing, improving the overall recovery experience.

**Data used:** Possible match records stored in Firestore, specifically the `matches` collection. The application uses the report identifier (`reportId`) and the student's identifier (`ownerUid`) to retrieve the matches associated with a specific lost-item report.

**Computation:** The application queries Firestore for possible matches belonging to the authenticated student and the selected lost-item report. The total number of matches is calculated by counting the retrieved records using `matches.size`.

**Presentation:** The result is displayed in the Lost Report Detail screen, showing the total number of possible matches associated with the selected report.

**Expected use:** Students can quickly identify whether their lost-item report has potential matches without repeatedly searching through all found items. This helps them focus on relevant results and makes the lost-item recovery process more efficient.

---

#### **Business Question:** At which stage do reports get stuck the most? (reported, found, ready for pickup, claimed)

**Responsible:** Emilio Zea

**Type:** Type 2 – Direct UX Improvement

**Rationale:** This Business Question was created to identify the stage of the lost-item lifecycle where reports remain without progressing for the longest time. Detecting these bottlenecks helps understand where the recovery process may be slowing down and can guide future improvements to the user experience and report workflow.

**Data used:** Lost report records stored in Firestore, specifically the report status and the timestamp associated with the last status change.

**Computation:** A report is considered stuck when it has remained in the same stage for more than 7 days. The analysis groups these stuck reports by lifecycle stage: reported, found, ready_for_pickup, and claimed.

**Presentation:** The result is visualized in the analytics dashboard using a scorecard with the total number of stuck reports and a bar chart showing how many stuck reports belong to each lifecycle stage.

**Expected use:** The visualization helps identify which stage accumulates the most delayed reports so that the team can focus future improvements on that part of the recovery process.

---


#### **Business Question:** Which system features have the longest response times and should be prioritized for optimization?

**Responsible:** Jhostin Sánchez

**Type:** Type 5 – Combination of Type 1 (app performance) and Type 3 (feature usage)

**Rationale:** A slow feature that almost nobody uses matters less than a slightly slow one that students open many times a day. This question combines how long each feature takes with how often it is used, so the team can decide which part of the app to optimize first based on the real time students spend waiting.

**Data used:**
- `featureUsageEvents` (Firestore): one event per use of a feature (`uid`, `feature`, `platform`, `occurredAt`). Since Sprint 3 the Flutter app also sends `durationMs`, the time the student waited for that feature (password and biometric login, loading "My report" on Home, opening the report screens, sending a lost report). The rules only accept integer values between 0 and 10 minutes.
- `performanceMetrics` (Firestore): times already measured by the team for match search (Kotlin) and report registration (lost and found).

**Computation:** Both collections are exported to BigQuery with the "Stream Firestore to BigQuery" extension. The view `bq_feature_response_times` joins them and, for each feature and platform, computes the number of uses, the average, p50 and p90 response time in seconds, and an estimated total wait (`uses × average time`). The features are ranked by that total wait.

**Presentation:** The "CampusFind · Business Questions" dashboard in Looker Studio has a section for this question with a bar chart of the average response time per feature and a table with uses, average, p90 and total wait, sorted by total wait.

**Expected use:** With the current data, password login in Flutter is the first candidate to optimize (about 10.9 s on average and the largest total wait), followed by loading "My report" on Home and registering a found item. The team can use the ranking to choose what to improve in the next sprint and then check in the same dashboard whether the times went down.

---

#### **Business Question:** How long does it take for a lost item to be found, by category?

**Responsible:** Camilo Puerto

**Type:** Type 2 – Direct UX Improvement

**Rationale:** Staff need to know which kinds of items take longer to be found, so they can focus the search and set realistic expectations for students. Measuring the time from the report to the moment the item is found, grouped by category, shows where the recovery process is slowest.

**Data used:** Lost report records stored in Firestore (`lostReports`): the category, the `reportedAt` timestamp and the `foundAt` timestamp. `foundAt` is written when an administrator marks a report as found in the app; the same action writes a record in `reportStatusEvents`.

**Computation:** For every report that has a `foundAt` value, the application computes `foundAt` minus `reportedAt`, groups the results by category and calculates the average time in days and the number of reports in each category.

**Presentation:** The "Average time to found" screen of the administrator shows one card per category with the number of reports and the average time in days.

**Expected use:** Staff can see which categories take the longest to be found and prioritize them, and can check whether the times improve over time.

---

#### **Business Question:** How does the successful ownership-verification rate differ between reports that include private identifying characteristics and those that do not?

**Responsible:** Camilo Puerto

**Type:** Type 3 – Feature usage

**Rationale:** Students can add a private verification detail when they report a lost item. This question measures whether that detail really helps to confirm ownership, which tells the team whether it is worth encouraging students to fill it in.

**Data used:** Claims (`claims`), the student's answer stored separately (`claimPrivate.ownershipAnswer`), the private characteristics registered by the administrator for the found item (`foundItemPrivate.privateCharacteristics`) and the lost report's private detail (`lostReportPrivate`), whose existence tells whether the report was created with private characteristics.

**Computation:** For each claim, the application compares the student's answer with the registered characteristics of the found item (a verification is successful when at least 60% of the words registered for the item appear in the answer). Claims are then split into those whose lost report has private characteristics and those whose report does not, and the success rate is calculated for each group, together with the difference in percentage points.

**Presentation:** The "Verification rate" screen of the administrator shows two cards, with and without private characteristics, each with the percentage and the number of verified claims over the total, and the difference between both groups.

**Expected use:** If reports with private characteristics are verified clearly more often, the team can make that field more visible or required in the report form.

---

### **Business Question:**  How does the application's report synchronization time behave after recovering from an offline state?
**Responsable:** Sofia Losada 


**Type:** Type 1 - Technical Trae off


**Rationale:** Campus environments often present network dead zones (basements, elevators, lecture halls). When students report lost or found items offline, those reports are queued locally. The critical operational goal is to measure how quickly and reliably the application flushes this pending backlog once connectivity is restored, ensuring item reports become visible to other students without causing system stalls or degraded user experiences.


**Data Used:** The metric relies on telemetry data tracked by an internal offline sync monitor and recorded in Cloud Firestore under the performance metrics collection. Each record captures the total recovery duration in milliseconds, measured using a monotonic stopwatch that starts the instant reconnection is detected and stops when the final queued report is confirmed by the backend. It also tracks the total number of waiting reports in the queue, the elapsed offline duration before reconnecting, a server timestamp of when the event completed, the user identifier, and the client platform.


**Computation:** To prevent frame drops or UI freezing, statistical aggregations are processed off the main thread inside a dedicated background worker isolate. The computation calculates the sample count, the average recovery duration, and the median to evaluate central tendency without skew from network outliers. It also computes the 95th percentile using the nearest-rank method to capture tail latency under poor network conditions, the average time required per synchronized report, and a linear regression slope over chronological recoveries to indicate whether network recovery performance is improving or degrading over time.


**Presentation:** The metric is presented directly on the Staff Analytics Dashboard through a specialized offline sync time panel. This panel organizes key performance indicators into clear cards that display the average, median, and 95th percentile durations alongside the average milliseconds spent per report. It also includes an active trend indicator badge that alerts staff to performance shifts, accompanied by resilient UI states that gracefully handle loading indicators, empty data scenarios, and network retries.
**Expected use:** Staff and engineering teams use this metric to monitor backend ingestion health and assess how well the mobile client tolerates campus connectivity drops. It provides actionable visibility into queue drainage efficiency, helping developers tune batching and retry intervals to avoid battery drain or server throttling. Ultimately, it validates that the offline-first architecture reliably delivers timely item recovery across the entire university community.

---


#### **Business Question:** What types of frequently found and unclaimed items at the end of the semester could be used in reuse campaigns carried out by student organizations?

**Responsible:** Daniel Rivera

**Type:** Type 4 – Benefits from Data

**Rationale:** This BQ aims to identify, by category, the found items that were not claimed at the end of the semester. With this information, student organizations, whether from Universidad de los Andes or other institutions, can identify which types of items could be used in reuse campaigns at the end of the semester, giving additional value to the data collected.

**Data used:** To generate this information, we used the found item reports stored in Firebase Firestore, specifically the `foundItems` collection. These records are then processed in BigQuery to analyze the categories and the items that remain unclaimed.

**Computation:** Using BigQuery, the unclaimed item records are filtered and grouped by category. Then, the number of items in each category is calculated, and the results are sorted from highest to lowest to identify the most frequent categories.

**Presentation:** The results are presented in the CampusFind dashboard using Looker Studio, through a horizontal bar chart called *Unclaimed items by category*. This chart shows the item categories and the number of unclaimed items in each one. Additionally, the dashboard includes two scorecards: one showing the number of categories with unclaimed items and another showing the highest number of items in a single category.

**Expected use:** The idea is for the staff to use these results to identify the categories with the highest number of unclaimed items and offer them to student organizations for future reuse campaigns, as long as the items are in suitable condition.



### 3.3. Eventual Connectivity

The implemented connectivity strategies and their justifications are documented in Section 2.

### 3.4. Local Storage

| Team Member | App | Storage Strategy | Rationale | Implementation |
|---|---|---|---|---|
| [Alex](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#3-local-storage--persistent-notification-deduplication-using-sharedpreferences) | Kotlin | Persistent Notification Deduplication Using SharedPreferences | Prevents students from receiving the same possible match notification repeatedly. SharedPreferences is suitable because only small amounts of key-value data need to be stored locally. It also avoids unnecessary Firestore operations and works without an internet connection. | The application uses `SharedPreferences` in `NotificationsViewModel` to store previously displayed notification IDs. Each notification is recorded using the key `notified_<notificationId>` with a Boolean value. Before displaying a notification, the application checks whether it has already been recorded. After displaying it, the ID is saved locally, allowing the information to persist across app restarts. |
| [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#local-storage) | Flutter | Offline report queue in SharedPreferences and local photo files in the application support folder | A queued lost report has two kinds of data: small structured fields (`reportId`, title, category, description, location, private detail) and a binary JPEG photo. `SharedPreferences` fits the queue because each pending report is a small JSON record, while copying the photo into `getApplicationSupportDirectory()/pending_photos/` keeps the image safe if the operating system cleans the temporary camera/picker cache before the connection returns, without bloating `SharedPreferences` with base64 image data. | `LocalPendingReportStore` (`pending_report_store.dart`) stores the list of pending reports as JSON strings under `pending_lost_reports` in `SharedPreferences`, keeping the `reportId` generated on the phone so retries never duplicate the report. When a report has a photo, `_keepPhoto` copies it to `<appSupportDir>/pending_photos/<reportId>.jpg` and saves that local path in the draft. On reconnection, `LostReportRepositoryImpl` writes the report to Firestore, uploads the local file to `lostReports/<reportId>.jpg` in Firebase Storage via `ReportPhotoStorage` (`report_photo_storage.dart`), updates `photoPath`, and calls `remove(reportId)` to delete both the local photo file and the `SharedPreferences` entry. |

### 3.5. Multithreading

| Team Member | App | Strategy | Rationale | Implementation |
|---|---|---|---|---|
| [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#multithreading-offline-save-on-a-background-thread) | Kotlin | Kotlin coroutines on `Dispatchers.IO` for the offline save, with the result returned to the main thread using `withContext(Dispatchers.Main)`. | Saving a found item without connection means copying the photo to private storage and writing the pending data to `SharedPreferences`, which is disk work. Doing it on the main thread could freeze the screen while the user is still filling the form, so it runs in the background and only the confirmation message goes back to the main thread, which is the only one allowed to update the interface. | `FoundItemRepository.saveOffline` launches the work in a `CoroutineScope(SupervisorJob() + Dispatchers.IO)`: the photo copy and the write to the pending store happen on an IO thread. When it finishes, `withContext(Dispatchers.Main)` notifies the screen so it can tell the user that the item was saved and will be sent later. `SupervisorJob` keeps one failed save from cancelling the others. This work is part of the eventual connectivity strategy, since it is the step that keeps the report safe on the device until `ConnectivityObserver` detects the connection and the pending items are uploaded. |
| [Sofia]() | Flutter |Our multithreading strategy establishes a strict separation between user interface rendering and computationally heavy background processing. In Flutter's single-threaded event loop architecture, long-running mathematical operations can easily drop frames and trigger Application Not Responding (ANR) events. To prevent this, our approach leaves lightweight reactive state management and asynchronous network I/O on the main thread while offloading batch statistical evaluations, trend regressions, and sorting operations to dedicated background worker threads. | The core motivation for this architectural decision is user experience, battery efficiency, and device responsiveness. When staff members inspect analytics or students sync offline reports, processing historical telemetry involves iterating over hundreds of records to determine averages, median values, nearest-rank 95th percentiles, and least-squares regression slopes. Performing these CPU-bound calculations on the UI isolate would block frame drawing and freeze touch events, which violates professional mobile design principles and degrades overall usability.| In practice, this is implemented using Flutter's native concurrency model through Isolate.run within OfflineSyncStatsService. When the OfflineSyncTimeViewModel receives raw metric snapshots from Cloud Firestore, it delegates the raw dataset to a separate background isolate that performs all calculations concurrently on an independent CPU core. Once the statistics are computed, the isolate transfers only the lightweight resulting immutable summary back to the main thread, allowing the ViewModel to update the UI instantly without any stutter or latency.|

### 3.6. Caching

| Team Member | App | Strategy | Rationale | Implementation |
|---|---|---|---|---|
| [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#caching--lost--found-office-information) | Kotlin | Network Falling Back to Cache + Cached on Network Response (SharedPreferences). | This strategy was implemented so students could access the Lost & Found office information even when they do not have an Internet connection. By storing the data locally, the Kotlin application can continue displaying important information, such as the office name, address, and location, when Firestore is unavailable. This helps prevent connectivity problems from stopping students from checking the drop-off instructions and knowing where to deliver a found item. | The application uses OfficeLocationCache to store the office information using SharedPreferences. When OfficeLocationRepository successfully retrieves the data from Firebase Firestore, the information is saved locally, including the office name, address, coordinates, and status. If the Firebase request fails, the application uses the previously saved data to display the information on DropOffInstructionsScreen. Additionally, ConnectivityObserver detects when the Internet connection returns and makes a new request to Firestore to update the information. |
| Emilio | Flutter | Persistent Home Cache with Cache-First Loading | Improves perceived loading performance and search efficiency by displaying previously loaded active reports and possible matches immediately, reducing unnecessary repeated Firestore reads. It also supports eventual connectivity by keeping useful Home information available during temporary connectivity failures. | The application stores the latest successfully loaded active reports and possible-match information locally. When Home opens, cached data is shown immediately while Firestore is refreshed in the background. This makes report and possible-match retrieval more efficient because recently loaded information can be reused instead of waiting for a full remote query every time. If the request succeeds, both the UI and cache are updated. If connectivity fails, the cached information remains visible with an offline indication. The cache uses a 5-minute freshness period, while older cached data can still be used as an offline fallback. Pull-to-refresh forces a new Firestore request without requiring logout/login. |

### 3.7. Cross-Justification of Platform Strategies

#### Flutter — [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#justification-of-the-strategies-implemented-by-the-other-flutter-team-members)

- **Caching and Eventual Connectivity on Home (Emilio Zea):** Home is the first screen opened after sign-in and is visited repeatedly to check active reports and possible matches. Persisting a per-user `HomeCacheSnapshot` (active reports, `hasPossibleMatch`, and `cachedAt`) in `SharedPreferences` with an in-memory map and a 5-minute TTL (`HomeCacheRepositoryImpl`) avoids repeating Firestore queries on every navigation while keeping the payload small. Because Home is a read screen (unlike report creation, which is a write and uses an offline queue), falling back to the last cached snapshot when offline (`showingOfflineData = true`, with an offline banner and pull-to-refresh) is the right eventual connectivity choice: it keeps previously downloaded report and match status readable without connectivity. For report and match photos, `StorageImage` also caches resolved Firebase Storage download URLs in memory (`_urlCache`) by `photoPath` so rebuilding cards does not repeat `getDownloadURL()` calls.
- **Multithreading, Asynchronous Concurrency, and Context-Aware Reporting (Sofía Losada):** In the Analytics Dashboard, `OfflineSyncStatsService` runs the statistical aggregation over offline-recovery samples (filtering, sorting for median and p95, mean, latency per report, and least-squares trend slope) inside a background isolate (`Isolate.run`), keeping CPU-bound work off the main UI isolate so scrolling stays smooth while leaving Firestore I/O on the main isolate where platform channels run. In location-aware reporting (`ItemViewModel`, `LocationService`, `ItemRemoteDataSource`), chaining `Future` handlers (`.then()` / `.catchError()`) for Firestore building lookup and GPS acquisition (10 s timeout) with a fallback to `defaultUniandesLocations` ensures the building selector still works offline or indoors, while `Completer<void>` bridges callback-based writes with `async`/`await` performance tracking and Firestore `.snapshots()` `Stream` updates notifications in real time.

## 4. Ethics Video

[Ethics Video – Sprint 3](https://youtu.be/pG1DbsKCIIc)
