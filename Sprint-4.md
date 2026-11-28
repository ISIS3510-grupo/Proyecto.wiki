## 1. Value Proposition Validation

### 1.1. Original Value Proposition

Our solution provides universities with a centralized and traceable way to manage lost and found items while giving students an easier way to report, search for, and recover their belongings.

Unlike the current process, where students may need to repeatedly visit the Lost Items Office without knowing whether their item has arrived, the application allows them to report lost items digitally, check possible matches, receive notifications, and track the status of their report.

For university staff, the platform provides a structured inventory of found items, ownership verification, claim records, and analytics that improve the organization and traceability of the process. Value Proposition Statement A safer and more efficient way for universities to connect lost items with their owners, reducing uncertainty for students and providing staff with a centralized, traceable, and data-driven Lost and Found process.

If we compare our solution with available alternatives on the market (AirTag Networks, CrowFind, iFoundIt), we propose an integrated system exclusively for Los Andes University. We offer the possibility of having a certain traceability of lost items, since to report or claim a lost item is mandatory to log in with uniandes username so it is possible to authenticate user's identity and contact them during or after the process if it is necessary. Also context information as role (student or staff member), building, date, hour and if it has been delivered to a staff member or directly at lost and found office is mandatory in order to report founding a lost item, so it is possible to track the item is after it has being reported. In our solution users are able to report and search, but not discuss. We made this decision based on the current products that look to solve the same problem. We identified that the uncontrolled participation of users will risk the privacy and security of the community since it will be public the user's information. Also our solution will be available for students with Android and Apple devices, it is not only for a specific OS.

### 1.2. Implemented Features

The features implemented in CampusFind directly support our original value proposition by making the lost-and-found process more accessible, organized, secure, and traceable for students and university staff.

**Simplifying the reporting and recovery process**

Students can report lost items digitally, provide descriptions and photos, and select campus locations. The application also uses GPS and context-aware location suggestions to make reporting easier. Smart Matching helps connect lost-item reports with potentially matching found items, while notifications inform students when a possible match is available. These features reduce the need to repeatedly visit the Lost and Found office to ask whether an item has been found.

**Improving security and traceability**

CampusFind includes institutional authentication, biometric verification, private ownership information, and claim verification mechanisms. These features help protect sensitive information and support a more secure recovery process. Report statuses, ownership claims, and notifications also provide greater visibility into the process of recovering an item.

**Supporting university staff**

The administrative functionalities allow staff members to register found items, manage lost reports, review claims, and update report statuses. In Sprint 4, the Admin Found Inventory view was added, allowing administrators to consult and search registered found items by name or campus location. This contributes to a more centralized and organized inventory management process.

**Improving availability and data-driven decisions**

The application includes connectivity-aware functionalities, offline reporting strategies, local storage, and caching in selected features. These strategies help maintain access to relevant information and support recovery from temporary connection failures.

Additionally, the implemented Business Questions provide information about report processing times, possible matches, ownership verification, feature usage, and unclaimed items. This information can help the university understand how the lost-and-found process works and identify opportunities for improvement.

Overall, the implemented features demonstrate progress toward the original value proposition by connecting students with their lost belongings and providing university staff with digital tools for managing reports and recovery processes. However, the final evaluation of the value proposition must also consider the remaining limitations and functionalities that have not yet been completed or fully validated.

### 1.3. Implemented Business Questions and Collected Data
The Business Questions implemented across Sprints 2, 3, and 4—together with the operational and telemetry data collected in Firebase Firestore, processed in BigQuery, and visualized in the Looker Studio dashboard and in-app analytics views—provide concrete evidence that CampusFind delivers on its value proposition of offering a safer, more efficient, centralized, and data-driven Lost and Found process for Universidad de los Andes. 
* Validating student adoption, efficiency, and reduced uncertainty (Type 2 & Type 3 BQs): By analyzing what percentage of found items are delivered through digital claims versus walk-in handoffs, the team directly measures whether CampusFind is replacing repeated physical office visits with a traceable digital recovery workflow. Complementing this, Sprints 2 and 3 BQs quantify the percentage of students who review a possible match after receiving a notification, the number of possible matches found per lost-item report, the most frequently used app features, the lifecycle stages where reports get stuck the most, and the average time from reported to found by category. Together with the Sprint 4 analysis of which campus locations have the highest number of lost item reports, these metrics show how effectively students engage with digital reporting and matching while pinpointing where recovery friction still occurs.
* Validating security and reliable ownership verification (Type 3 BQ): Comparing the successful ownership verification rate between reports with and without private identifying characteristics demonstrates with real claim records how CampusFind strengthens ownership traceability and reduces the risk of handing items to the wrong person.
* Validating technical reliability and performance (Type 1 & Type 5 BQs): Collected telemetry in performanceMetrics and featureUsageEvents answers match-search response time, report registration time, offline report synchronization time after recovering connectivity, and which features have the longest response times and highest total wait time. These measurements confirm that the platform remains usable across campus connectivity dead zones and guide data driven performance optimization.
* Generating institutional, operational, and community value from aggregated data (Type 4 BQs): The Sprint 4 analyses of which campus locations have the highest number of found items reported, which categories of found items are reported most frequently at Universidad de los Andes, and on which days and at what times found items arrive at the Lost & Found office and students come to claim them to plan staff shifts—alongside the Sprint 2 and 3 analyses of unclaimed items with donation potential and frequently found unclaimed items for student reuse campaigns—transform day-to-day operational records into actionable campus-wide insights. Without exposing personal user data, university administration can allocate staff shifts around peak drop-off and claim hours, prioritize collection points in high-incidence buildings, run targeted awareness campaigns for commonly lost categories, and repurpose unclaimed belongings responsibly. Overall, the implemented Business Questions and collected datasets demonstrate that CampusFind goes beyond digitizing lost-and-found forms: it continuously produces measurable evidence of digital claim adoption, recovery bottlenecks, system performance, peak office demand, and campus-wide loss patterns that support both student recovery and institutional decision-making.

### 1.4. Proposed Revenue Model
The proposed revenue model for CampusFind is based on an annual institutional subscription, where the university pays for access to the platform while students and university employees can use the application free of charge.

This model supports our value proposition by removing financial barriers for students and encouraging participation in the lost-and-found process. At the same time, the university receives a centralized platform that helps staff manage found items, review ownership claims, track reports, and make data-driven decisions through the analytics dashboard.

An annual subscription would also provide a recurring source of revenue to support infrastructure costs, application maintenance, technical support, and future improvements. The implemented functionalities demonstrate the potential value that universities would receive in exchange for the subscription.

Although the subscription and payment mechanisms have not been implemented, the proposed revenue model remains consistent with the final application and its institutional focus.

### 1.5. Original Value Proposition vs. Final Implementation

The final implementation of CampusFind remains aligned with the original value proposition. The initial proposal focused on reducing uncertainty for students, improving the traceability of lost items, and providing university staff with a centralized and secure management system.

| Original objective | Final implementation |
|---|---|
| Simplify lost item reporting | Digital reports with descriptions, photographs, and location information. |
| Reduce uncertainty for students | Automatic matching, notifications, and report status tracking. |
| Centralize inventory management | Administrative views for searching and consulting registered items. |
| Improve security | Institutional authentication, biometric verification, and private ownership information. |
| Improve traceability | Digital reports, claims, lifecycle statuses, and timestamps. |
| Support data-driven decisions | Business Questions connected to an analytics pipeline and dashboard. |
| Improve accessibility and reliability | Flutter and Kotlin applications, eventual connectivity, local storage, caching, and performance optimization strategies. |

The final implementation also incorporates technical improvements that were not explicitly emphasized in the original value proposition, such as caching, multithreading, and offline functionality. These improvements contribute to a more responsive and reliable user experience.

However, further validation in a real university environment is necessary to determine whether CampusFind effectively reduces recovery times, decreases the number of unnecessary visits to the Lost and Found office, and reduces the administrative workload. The commercial implementation of the proposed revenue model also remains pending.

Overall, CampusFind has translated the main objectives of the original proposal into functional software, providing a foundation for a more efficient, secure, traceable, and data-driven lost-and-found process.


## 2. Micro-Optimization Strategies

### 2.1. Team Responsibilities

| Platform | Design | Implement | Justify |
|---|---|---|---|
| Kotlin | Alex | Camilo | Daniel |
| Flutter | Sofía | Jhostin | Emilio |

### 2.2. Kotlin Micro-Optimizations

#### 2.2.1. Design — Alex

**Micro-Optimization:** Search Debouncing (300 ms)

**Affected Feature:** Admin Found Inventory Search

**Affected File:** `AdminFoundInventoryViewModel.kt`

**Performance Point of Failure (PPoF):**

- The search functionality requests a filtering operation whenever the user changes the search text.
- Previous filtering jobs are canceled, but rapid typing may still trigger unnecessary coroutine scheduling and processing.
- This behavior could become more noticeable as the number of found items increases.

**Proposed Optimization:**

- Introduce a 300 ms debounce period for search input.
- Cancel pending searches when the user enters another character.
- Execute filtering after the user stops typing.
- Keep the filtering operation on `Dispatchers.Default` to avoid blocking the main thread.
- Preserve immediate inventory loading and existing search functionality.

**Expected Benefits:**

- Fewer unnecessary filtering operations.
- Reduced coroutine scheduling overhead during rapid typing.
- Lower CPU work when processing consecutive search inputs.
- Search results remain correct and responsive.

**Validation Criteria:**

- Compare filtering execution counts before and after optimization.
- Measure filtering execution time.
- Observe CPU activity using Android Studio Profiler.
- Verify that search results remain correct.

**Note:** Performance improvements must be confirmed through before-and-after measurements.

#### 2.2.2. Implementation — Camilo

[Describe the implemented optimizations and include relevant code snippets.]

#### 2.2.3. Justification — Daniel

---------------------------------------------
**Performance Evaluation**

The selected micro-optimization is Search Debouncing (300 ms), applied to the Admin Found Inventory Search feature in AdminFoundInventoryViewModel.kt.

The goal is to reduce unnecessary filtering operations when the user types quickly. To evaluate performance, we used Android Studio Profiler and Logcat.

### Before Optimization ###

**1. Android Studio Profiler — System Trace**

<img width="1810" height="961" alt="Frame Rendering — Before Optimization" src="https://github.com/user-attachments/assets/f2f22567-c49b-4aa8-950d-c02a594797aa" />

We recorded the application's activity during a search. As the result shows, the recording lasted 20.52 seconds and captured 78 frames. Some frames had high durations, although these results do not directly establish that filtering caused them.

<img width="1201" height="986" alt="Main Thread Activity — Before Optimization" src="https://github.com/user-attachments/assets/a38f9753-f41b-41bc-8d9e-7956fc0fb65e" />

Then, we analyzed the main thread activity. During the recording, the thread spent 8.51% of the time in the Running state and 73.89% in the Sleeping state.

**2. Live Telemetry — CPU and Memory**

We used Live Telemetry to observe resource usage during the searches.

<img width="1821" height="1000" alt="CPU and Memory Activity — Before Optimization" src="https://github.com/user-attachments/assets/03744b7f-1707-41e6-93f2-b1eeaa44c2e2" />

The results showed several CPU activity peaks and a memory usage reading of approximately 178.7 MB. Memory usage remained relatively stable during the recorded interval.

**3. Logcat — Filtering Executions**

To identify how many filtering operations were executed, we examined the AdminInventory logs in Logcat. When typing campus, 6 filtering operations started. We repeated this test three times and obtained the same result.

<img width="1247" height="295" alt="Filtering Executions — Before Optimization" src="https://github.com/user-attachments/assets/0d9a73b0-3ba8-4dc6-bce5-8573de86d08a" />

<img width="1232" height="252" alt="22222" src="https://github.com/user-attachments/assets/37aca765-c8e1-4a80-9159-2d443bceb599" />

<img width="1255" height="260" alt="33333" src="https://github.com/user-attachments/assets/4cc4ec36-1404-40f6-a7c4-371204f4adc9" />

**4. Filtering Execution Time**

We also measured the duration of each filtering operation using System.nanoTime() in AdminFoundInventoryViewModel.

<img width="1312" height="397" alt="111, time" src="https://github.com/user-attachments/assets/f2131720-0e1a-435a-9921-80f3e5a1962f" />

<img width="1302" height="397" alt="2, time" src="https://github.com/user-attachments/assets/678ccc08-f124-4b41-8c86-bebb558b2a54" />

<img width="1462" height="387" alt="3, time" src="https://github.com/user-attachments/assets/1e58080c-a87a-4f04-a5d0-b1512b4034ef" />

| Test | Filtering Executions | Average Time|
|---|---|---|
| 1 | 6 | 12,42 ms |
| 1 | 6 | 4,53 ms |
| 1 | 6 | 4,91 ms |

The results show that each filtering operation requires processing time. Although individual execution times were relatively low, six filtering operations were performed in each test, giving us an average of 7,29 ms

#**Before Optimization**#

### 2.3. Flutter Micro-Optimizations

#### 2.3.1. Design — Sofía

This micro-optimization targets frame rendering efficiency and GPU overdraw in SearchFoundItemsScreen. In the current implementation, a single root ListenableBuilder wraps the entire screen, forcing static UI elements such as the header and search bar to rebuild on every search keystroke or category selection, while redundant Colors.white backgrounds on the TextField, inactive category pills, and item cards paint unnecessary layers over the white Scaffold. To address this, we propose narrowing the ListenableBuilder scope strictly to the category pills and results list, extracting static components as const widgets, using a lightweight ValueListenableBuilder on _searchController solely for the clear icon, removing redundant white fills to eliminate overdraw, and wrapping the ListView.builder in a RepaintBoundary to isolate repaints. Together, these changes are expected to reduce widget rebuild counts per frame, decrease GPU overdraw layers, and keep UI and Raster frame times below the 16.6 ms budget (60 FPS), which will be validated before and after using Flutter DevTools and Android Debug GPU Overdraw.
<img width="850" height="390" alt="micropsprint4" src="https://github.com/user-attachments/assets/25eab41f-5cd3-4b55-ad3f-ab224069c036" />
This diagram illustrates the structural changes in the SearchFoundItemsScreen widget tree before and after applying the micro-optimization. On the left (Before), ListenableBuilder sits directly beneath the Scaffold, causing every notification from SearchFoundItemsViewModel to propagate unnecessary rebuilds through the entire subtree—including the header, TextField, category pills, and item cards—while each of those components also paints an opaque white background over the white Scaffold (overdraw). On the right (After), the static const header and the TextField with a transparent background are moved outside the ListenableBuilder, restricting rebuilds strictly to the dynamic category pills and ListView.builder. Finally, placing a RepaintBoundary around the list and removing redundant white card backgrounds isolates repaints to the results area and prevents unnecessary pixel overdraw during typing and scrolling.

#### 2.3.2. Implementation — Jhostin

**Pull Request:** [CampusFind_Flutter #64](https://github.com/ISIS3510-grupo/CampusFind_Flutter/pull/64) · **Issue:** [#68](https://github.com/ISIS3510-grupo/CampusFind_Flutter/issues/68) · **Before:** commit `09ed83d` · **After:** commit `bc97f64`

**File:** `lib/features/reports/presentation/search_found_items_screen.dart`

The design in 2.3.1 was implemented with five changes:

**1. Only the dynamic part listens to the ViewModel.** Before, a single `ListenableBuilder` wrapped the whole screen, so each keystroke or category tap rebuilt the header, the search field, the pills and the list:

```dart
// Before
body: SafeArea(
  child: ListenableBuilder(
    listenable: _viewModel,
    builder: (context, _) {
      return Column(children: [ /* header, TextField, pills, list */ ]);
```

Now the header and the `TextField` are built once, outside the builder, and only the pills and the results listen:

```dart
// After
child: Column(
  children: [
    _SearchHeader(onBack: ...),          // built once
    Padding(child: TextField(...)),      // built once
    Expanded(
      child: ListenableBuilder(
        listenable: _viewModel,
        builder: (context, _) => Column(children: [
          _CategoryPills(...),
          Expanded(child: _buildResults(context)),
        ]),
      ),
    ),
  ],
),
```

**2. The clear icon listens only to the text controller.** It was the only part of the field that depended on the text:

```dart
suffixIcon: ValueListenableBuilder<TextEditingValue>(
  valueListenable: _searchController,
  builder: (context, value, _) => value.text.isEmpty
      ? const SizedBox.shrink()
      : IconButton(icon: const Icon(Icons.clear, size: 18), onPressed: ...),
),
```

**3. Static parts are extracted as `const` widgets** (`_SearchTitle`, `_MessageState`, `_FoundItemCard`, `_CategoryPills`). Flutter reuses a `const` subtree instead of building it again. Each card is its own widget with a `ValueKey(item.id)`.

**4. The white fills painted over the white `Scaffold` are removed (overdraw).** This applies to the search field (`filled: false`), the inactive pills (`color: null`) and the cards:

```dart
// Before                                  // After
decoration: BoxDecoration(                 decoration: BoxDecoration(
  color: Colors.white,                       borderRadius: BorderRadius.circular(12),
  borderRadius: BorderRadius.circular(12),   border: Border.all(color: border),
  border: Border.all(color: border),       ),
),
```

The grey thumbnail background is now painted only when the item has no photo. Before, it was always painted under the image.

**5. The results list has its own layer**, so scrolling or replacing the results does not repaint the header and the search field:

```dart
return RepaintBoundary(
  child: ListView.builder(
    itemCount: items.length,
    itemBuilder: (context, index) => _FoundItemCard(key: ValueKey(items[index].id), ...),
  ),
);
```

The screen was also connected from Home. Before, the "Search found items" card only recorded the event and the Search tab did nothing, so the screen could not be opened, used or profiled.

#### 2.3.3. Justification — Emilio

**Performance Evaluation**

The micro-optimization implemented in `SearchFoundItemsScreen` aims to improve rendering efficiency by reducing unnecessary widget rebuilds, redundant painting operations, and repaint propagation.

The comparison is based on the following versions:

- **Before:** [Commit 09ed83d](https://github.com/ISIS3510-grupo/CampusFind_Flutter/commit/09ed83d)
- **After:** [Commit bc97f64](https://github.com/ISIS3510-grupo/CampusFind_Flutter/commit/bc97f64)

The evaluation focuses on widget rebuilds, UI frame time, Raster frame time, and GPU overdraw.

**Expected Performance Improvements**

| Metric | Before Optimization | Expected After Optimization |
|---|---|---|
| Widget rebuilds | Entire screen subtree | Dynamic components only |
| UI frame time | Higher processing overhead | Reduced processing overhead |
| Raster frame time | Redundant painting operations | Fewer redundant painting operations |
| Frames exceeding 16.67 ms | Greater potential for slow frames | Reduced potential for slow frames |
| GPU overdraw | Multiple redundant background layers | Fewer background layers |
| Repaint propagation | Broader screen area | Isolated results list |

**Before and After Comparison**

**1. Flutter DevTools — Frame Rendering Performance**

Before optimization:

<img width="1755" height="896" alt="image" src="https://github.com/user-attachments/assets/0d3d4d19-542a-4297-8309-0dd8e73a1f89" />


After optimization:
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/cc72b244-d9b3-4436-a35c-c7aaf95ffd11" />


The optimization is expected to reduce UI and Raster frame processing times by limiting unnecessary widget reconstruction and painting operations. At 60 FPS, the target frame budget is approximately 16.67 ms.

**2. Flutter DevTools — Widget Rebuilds**

Before optimization:

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/08541843-bba4-4493-bf3d-7c58fa06fe08" />


After optimization:

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/598599c3-57fd-40df-afc6-84a241dc8cd5" />


Before the optimization, the root `ListenableBuilder` caused static and dynamic components to rebuild whenever the ViewModel notified its listeners.

After the optimization, only the category filters and results section listen to the ViewModel. The search clear button uses an independent `ValueListenableBuilder`, reducing unnecessary rebuilds of surrounding components.

**3. Android Debug GPU Overdraw**

Before optimization:

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/0818e509-d7de-4b0c-87f4-d38c6da2ed89" />


After optimization:

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/0ddef452-89c8-4fe7-8d06-c5cfdd472cb4" />


Removing redundant white backgrounds from the search field, inactive category pills, and found item cards reduces unnecessary painting operations over the white Scaffold.

Additionally, thumbnail backgrounds are only painted when an item does not have a photograph, avoiding unnecessary overlapping layers.

**Technical Justification**

The implemented micro-optimization addresses two main performance concerns: unnecessary widget reconstruction and redundant rendering operations.

Reducing the scope of the `ListenableBuilder` limits the number of widgets affected by ViewModel notifications. Extracting static components into reusable const widgets also allows Flutter to avoid rebuilding unchanged widget instances where applicable.

The independent `ValueListenableBuilder` provides a more granular approach to updating the search clear button without rebuilding the entire search field in response to text changes.

Furthermore, removing redundant background colors reduces potential GPU overdraw, while the `RepaintBoundary` isolates the results list from surrounding static components. This limits repaint propagation during scrolling and result updates.

These improvements are particularly relevant when users frequently modify their search queries, switch between categories, or scroll through large lists of found items.

**Conclusion**

The implemented micro-optimization addresses the performance problems identified during the design phase without changing the original functionality or visual appearance of the application.

The optimized widget structure is expected to reduce unnecessary CPU and GPU work, contributing to a smoother and more responsive search experience.



## 3. Implemented Functionalities and Design Details

### 3.1. Features

#### 3.1.1. Previously Implemented Features — Sprint 2

| App | Implemented Feature | Responsible |
|---|---|---|
| Kotlin | Biometric identity verification | Daniel |
| Kotlin | Smart Lost–Found Matching | Daniel |
| Kotlin | Drop-off Instructions screen (S12) | Daniel |
| Kotlin | Directions to the Lost & Found location through Google Maps | Daniel |
| Kotlin | Average Match-Search Time analytics visualization | Daniel |
| Kotlin | Student authentication with Uniandes email validation | Alex |
| Kotlin | GPS-based location acquisition for lost-item reporting | Alex |
| Kotlin | Context-aware campus location suggestion | Alex |
| Kotlin / Backend | Firebase integration for context-aware campus location suggestions | Alex |
| Kotlin | Admin authentication with role validation against Firestore | Camilo |
| Kotlin | Found-item photo capture and Firebase Storage upload | Camilo |
| Kotlin | Connectivity-aware found-item registration with offline queue | Camilo |
| Kotlin | Smart claim verification | Camilo |
| Kotlin | Private ownership information | Camilo |
| Kotlin / Backend | SMS notification using Twilio | Camilo |
| Flutter | Student sign-in and session access | Emilio |
| Flutter | Biometric session verification | Emilio |
| Flutter | Active reports and possible matches on Home | Emilio |
| Flutter | Smart Lost–Found Matching | Emilio |
| Flutter | Possible Match Alert screen (S08) | Emilio |
| Flutter | Drop-off Instructions screen (S12) | Emilio |
| Flutter | Google Maps directions to Lost & Found | Emilio |
| Flutter | Report Registration Time analytics | Emilio |
| Flutter | GPS-based location acquisition | Sofía |
| Flutter | Context-aware campus location suggestion | Sofía |
| Flutter | Uniandes email authentication | Sofía |
| Flutter | Android possible-match notifications | Sofía |
| Flutter / Backend | Email notifications using Firebase Functions and Resend | Sofía |
| Flutter | Lost-item reporting with optional private detail | Jhostin |
| Flutter | Camera photo capture | Jhostin |
| Flutter | Connectivity-aware submission with offline queue | Jhostin |
| Flutter / Backend | Feature usage events and hourly aggregation | Jhostin |

#### 3.1.2. Previously Implemented Features — Sprint 3

| App | Implemented Feature | Responsible |
|---|---|---|
| Kotlin | Android notification when a new possible match is detected | Alex |
| Kotlin | Admin Mark as Found for lost reports | Camilo |
| Kotlin / Analytics | Average time from reported to found by category | Camilo |
| Kotlin | Student ownership claim after biometric verification | Camilo |
| Kotlin / Analytics | Ownership verification rate analytics | Camilo |
| Kotlin | Background offline registration of found items | Camilo |
| Kotlin / Analytics | Unclaimed items by category for reuse campaigns | Daniel |
| Kotlin | Drop-off office caching with offline access and automatic updates | Daniel |
| Flutter | Persistent Home local storage with offline fallback using SharedPreferences | Emilio |
| Flutter / Analytics | Report bottleneck analysis by lifecycle stage | Emilio |
| Flutter | Report Bottleneck analytics visualization | Emilio |
| Flutter | Microsoft MSAL authentication | Jhostin |
| Flutter | Lost-item photo selection from gallery | Jhostin |
| Flutter / Analytics | Feature response times and optimization priority | Jhostin |
| Flutter / Analytics | Report synchronization time after offline recovery | Sofía |

#### 3.1.3. New Features — Sprint 4

| App | Implemented Feature | Responsible |
|---|---|---|
| Kotlin | Admin Found Inventory Search | Alex |
| Kotlin | Offline Found Items Search | Alex |
| Kotlin | [Feature] | Camilo |
| Kotlin | [Feature] | Daniel |
| Flutter |Search Found Items with Worker Isolate Multithreading | Sofía |
| Flutter | Register found item at the office (A02) with an offline SQLite outbox and automatic sync | Jhostin |
| Flutter | Admin dashboard (A01): today's metrics, pending claims and office activity BQ | Jhostin |
| Flutter | Found Inventory Detail with in-memory LRU caching | Emilio |
| Flutter | Integration between Admin Search Records  and Found Inventory Detail | Emilio |
| Flutter | Connectivity-aware access to found inventory details with temporary cached data | Emilio |
| Flutter | Claim Review & Physical Handoff, including ownership comparison, claim approval or rejection, physical identity verification, walk-in delivery, and report closure | Emilio |
| Flutter / Backend | Pending-claim filtering, navigation, and transactional claim and report lifecycle updates through administrative Cloud Functions | Emilio |


---

### 3.2. Business Questions

**Dashboard:** [CampusFind · Business Questions (Looker Studio)](https://lookerstudio.google.com/reporting/4b7f1def-1c0e-4e9d-8077-2a9400cd4642)

#### 3.2.1. Previously Documented Business Questions — Sprints 2 and 3

**Sprint 2**

| Business Question | Type | Responsible |
|---|---|---|
| Which app features are used most frequently by students? | Type 3 | Jhostin |
| How does the successful ownership-verification rate differ between reports with and without private identifying characteristics? | Type 3 | Camilo |
| What percentage of students review a possible match after receiving a notification? | Type 3 | Sofía |
| What is the average response time of the app when searching for possible matches between lost and found item reports? | Type 1 | Daniel |
| How long does the application take to register a new lost or found item report? | Type 3 | Emilio |
| What types of unclaimed items at the end of the semester have the potential for donation to external organizations? | Type 4 | Alex |

**Sprint 3**

| Business Question | Type | Responsible |
|---|---|---|
| How many possible matches are found for a student's lost-item report? | Type 2 | Alex |
| At which stage do reports get stuck the most? | Type 2 | Emilio |
| Which system features have the longest response times and should be prioritized for optimization? | Type 5 | Jhostin |
| How long does it take for a lost item to be found, by category? | Type 2 | Camilo |
| How does the successful ownership-verification rate differ between reports with and without private identifying characteristics? | Type 3 | Camilo |
| How does the application's report synchronization time behave after recovering from an offline state? | Type 1 | Sofía |
| What types of frequently found and unclaimed items could be used in student reuse campaigns? | Type 4 | Daniel |

The complete explanations of these Business Questions are available in the [Sprint 2](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sprint-2) and [Sprint 3](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sprint-3) documentation.

#### 3.2.2. New Business Questions — Sprint 4

##### Business Question: Which campus locations have the highest number of found items reported?

**Responsible:** Alex Pérez

**Type:** Type 4 – Benefits from Data

**Rationale:**

CampusFind collects information about found items across Universidad de los Andes. Analyzing this data allows us to identify which campus locations have the highest number of reported found items.

This Business Question focuses on generating value from aggregated data. The university could use these insights to collaborate with administrative departments, building managers, and student organizations to organize targeted awareness campaigns, improve collection points, and support lost-and-found initiatives.

By sharing aggregated statistics rather than personal information, CampusFind could provide useful insights to other university stakeholders while protecting user privacy.

**Data used:**

The data comes from the `foundItems` collection in Firebase Firestore, synchronized with Google BigQuery through the Firestore to BigQuery extension.

The main fields are:

- `document_id`: Unique identifier of each found item.
- `locationName`: Campus location where the item was reported.
- `operation`: Used to exclude deleted records.

The data is processed using the `campusfind_analytics` dataset in BigQuery.

**Computation:**

A SQL view named `bq_found_items_by_location` was created in BigQuery.

The query normalizes different location names to prevent the same building from appearing multiple times under different names.

For example, `ML`, `Mario Laserna`, and `ML Building` are grouped as `Edificio Mario Laserna (ML)`.

The query also excludes invalid or missing locations and counts the number of distinct found items for each campus location.

The results are obtained directly from the synchronized Firestore data, allowing the analysis to reflect new or updated records without manually modifying the SQL view.

**Presentation:**

The results are displayed in Looker Studio using a horizontal bar chart.

The chart shows campus locations on one axis and the total number of found items on the other. Locations are sorted in descending order, making it easier to identify the buildings with the highest reporting activity.

The visualization is integrated into the CampusFind Business Questions dashboard and connected directly to the BigQuery view.

**Expected use:**

The university could use these results to identify locations where additional lost-and-found resources or awareness campaigns may be useful.

Administrative departments and student organizations could also use the aggregated information to plan collection initiatives and improve communication about recovered belongings.

This Business Question demonstrates how CampusFind can transform operational data into useful information for university stakeholders, creating benefits beyond the application's core functionality.
---

##### Business Question: [Camilo's Business Question]

**Responsible:** Camilo

**Type:** [Type]

**Rationale:** [Complete]

**Data used:** [Complete]

**Computation:** [Complete]

**Presentation:** [Complete]

**Expected use:** [Complete]

---

##### Business Question: [Daniel's Business Question]

**Responsible:** Daniel

**Type:** [Type]

**Rationale:** [Complete]

**Data used:** [Complete]

**Computation:** [Complete]

**Presentation:** [Complete]

**Expected use:** [Complete]

---

##### Business Question: What percentage of student search queries yield zero matching items in the found inventory?

**Responsible:** Sofía

**Type:** Type3

**Rationale:** Most metrics in a lost-and-found system focus exclusively on the "supply" side (items that are found and registered). However, this perspective completely overlooks "unfulfilled demand": students who actively search for their misplaced belongings only to receive zero matching records because the lost items have not yet been delivered to the administrative office. Formulating the BQ "What percentage of student search queries yield zero matching items in the found inventory?" allows the university to measure the service effectiveness gap, revealing whether the inventory held by administration genuinely meets community needs or if there is a substantial leak of lost items remaining unattended across campus faculties.

**Data used:** Data is captured unobtrusively and asynchronously every time a student performs a query on the student search interface (SearchFoundItemsScreen). Each recorded sample (SearchQuerySample) captures four core attributes: the search query string entered by the user (query, e.g., "calculator", "charger"), the selected category filter chip (category, electronics, clothing, all), the number of matching records returned by the filtering logic (resultCount), and the exact query timestamp (recordedAt). These granular interaction samples are stored in the searchQueryMetrics Firestore collection for downstream aggregation and analytics processing.

**Computation:** The core mathematical computation calculates the zero-result rate using the formula: (tota queries returning 0 results/total queries evaluated) * 100. In addition, the aggregation logic computes the failure rate broken down by individual category and extracts the top 5 most frequently searched terms that yielded zero matches. From an architectural perspective, this processing is performed through a pure top-level function (computeSearchEffectiveness) executed within a dedicated Worker Isolate (Isolate.run), ensuring that aggregating hundreds of samples never blocks the main UI thread. The consolidated metrics are managed via a Caching (Cache-First) tactic in SearchEffectivenessCache, persisted locally in SharedPreferences with a 10-minute Time-To-Live (TTL. This achieves 0ms UI load latency, minimizes Firestore read costs, and guarantees resilient offline availability during connectivity disruptions.

**Presentation:** The analytics are presented to administrative staff via the SearchEffectivenessPanel widget on the AnalyticsDashboardScreen. The panel highlights the primary KPI with a prominent percentage display (e.g., "28.5% zero matches"), accompanied by a linear progress bar indicating the proportion relative to the total search volume. Below, it presents a structured breakdown of zero-result rates by category (enabling staff to pinpoint areas of high dissatisfaction) and a collection of badge chips featuring the most frequently searched missing items. Furthermore, it incorporates a manual refresh button with an inline loading indicator to trigger recomputation and invalidate stale cache entries on demand.

**Expected use:** This metric empowers the Universidad de los Andes campus security and logistics teams to make proactive, data-driven operational decisions. For instance, if the dashboard identifies an elevated zero-match rate concentrated around terms like "student ID" or "charger" in tech categories, administration can organize targeted sweep operations across computer labs, libraries, and high-traffic hubs (such as the ML or Mario Laserna buildings). Likewise, recurring high failure rates within specific item categories justify deploying localized drop-off boxes or launching campus awareness campaigns encouraging students to promptly turn in found items to designated collection desks.

---

##### Business Question: On which days and at what times do found items arrive at the Lost & Found office, and when do students come to claim them, so the office can plan its staff shifts?

**Responsible:** Jhostin

**Type:** Type 4 – Benefits from data

**Rationale:**

The Lost & Found office works with a small team and does not know when the work arrives: items are handed in, and students come to claim them, at very different times during the week. CampusFind already records both events. Grouping them by day and time tells the university administration when to put more staff at the desk and when to schedule other tasks, which is a benefit for the university beyond the app itself. Only counts are used, never names or item details.

**Data used:**

- `foundItems.createdAt`: when each found item was registered, by staff (A02) or by a student.
- `claims.createdAt`: when each claim was made.

Both come from Firebase Firestore. The window is the last 60 days, which is the current part of the semester.

**Computation:**

The admin dashboard (A01) reads both queries in parallel and sends only the timestamps (epoch milliseconds) to a worker isolate (`Isolate.run`). There, `computeOfficeActivity` (`lib/features/admin/domain/office_activity.dart`) builds a 7 × 5 grid of weekday × office time block (7–10, 10–13, 13–16, 16–19 and other) in local time. It counts found items and claims separately and finds the busiest slot, which is the slot with the most found items plus claims. The result is saved in the local SQLite database, so it is still shown offline. Code: [CampusFind_Flutter #64](https://github.com/ISIS3510-grupo/CampusFind_Flutter/pull/64), issue [#67](https://github.com/ISIS3510-grupo/CampusFind_Flutter/issues/67).

**Presentation:**

The "When is the office busiest?" card in A01 shows three things:

- the busiest slot, for example "Fri 13–16 h · 94 found, 14 claims";
- a heatmap of weekday × time block, where a darker cell means more work;
- bars per weekday that compare found items with claims.

<img src="https://raw.githubusercontent.com/wiki/ISIS3510-grupo/Proyecto/Sprint4-Jhostin-BQ.png" width="300" />

The same question is also on the team dashboard in [Looker Studio](https://lookerstudio.google.com/reporting/4b7f1def-1c0e-4e9d-8077-2a9400cd4642). The BigQuery view `campusfind_analytics.bq_office_activity` reads `found_items_raw_latest`, which the Firestore → BigQuery extension keeps up to date. It uses the same buckets as the app: Bogotá time, the weekday, the office time block and the last 60 days. The data source refreshes every minute. An item registered in A02 shows up in the heatmap about a minute later, without anyone running a job. Claims are not exported to BigQuery, so this panel shows only found items. The app card shows both.

<img src="https://raw.githubusercontent.com/wiki/ISIS3510-grupo/Proyecto/Sprint4-Jhostin-BQ-Looker.png" width="800" />

**Expected use:**

- The office can match its shifts to demand. With the current data, Friday from 10 to 16 h is clearly the peak, and Sunday has no activity.
- Inventory work such as donation reviews can be scheduled in the quiet slots.
- The office can check whether a change, such as new opening hours, moves the peaks.

---

##### Business Question: Which campus locations have the highest number of lost item reports?

**Responsible:** Emilio Zea

**Type:** Type 3 – Improving the Application

**Rationale:**

CampusFind collects information about the campus locations associated with lost item reports. Analyzing these records helps the development team identify the locations most frequently reported by students and prioritize improvements to location suggestions, search filters, and location-based functionalities.

**Data used:**

The data source is the `lostReports` collection in Firebase Firestore, synchronized with Google BigQuery through the Firestore to BigQuery extension. The analysis uses the `campusfind_analytics` dataset and the following fields:

- `document_id`: Unique identifier of each lost item report.
- `locationName`: Campus location associated with the report.
- `operation`: Used to exclude deleted records.

**Computation:**

The analysis groups lost item reports by campus location and counts distinct report IDs. Different names or abbreviations for the same building should be normalized, while missing or invalid locations should be excluded. The results are sorted in descending order by the number of reports.

**Presentation:**

A horizontal bar chart in the CampusFind Looker Studio dashboard is proposed to display campus locations and their corresponding number of lost item reports. The intended data source is the synchronized BigQuery data.

**Expected use:**

The development team can use these results to improve location autocomplete, prioritize frequently reported locations, and refine location-based searches. Unlike the analysis of found items for external stakeholders, this BQ focuses on improving the application itself.

---

### 3.3. Eventual Connectivity Strategies

#### 3.3.1. Kotlin

| Functionality | Strategy | Justification | Responsable |
|---|---|---|---|
| Found Items Search and Inventory | Connectivity monitoring and automatic data synchronization when internet access is restored. | The application uses `ConnectivityObserver` to detect connectivity changes. When offline, users can continue accessing previously loaded information, either from memory or local storage, depending on the feature. Once connectivity is restored, the application retrieves updated information from Firebase Firestore, improving availability and ensuring data consistency. | Alex |
| []| [Strategy] | [Justification] |
| [Functionality] | [Strategy] | [Justification] |

#### 3.3.2. Flutter

| Functionality | Strategy | Justification |Responsable|
|---|---|---|---|
| Campus Location Autocomplete with Eventual Connectivity | Decoupled Local Catalog Fallback (Graceful Degradation) for Offline GPS-Based Prioritization, paired with a Reactive Network Stream Listener. To autocomplete and suggest the closest campus building without requiring an active network connection, the application isolates the location catalog loading process. If offline or if the Firestore fetch is unavailable, an inline indicator ("Offline: using local campus locations") is shown, and a preloaded local dataset of Uniandes campus buildings (defaultUniandesLocations) is used. The on-device GPS service computes relative distances against this local registry and automatically autocompletes the closest building as the default selection. Concurrently, an onlineChanges stream listener watches network state: the moment connection is restored, the ViewModel transparently updates the building list against Firestore, dismisses the offline indicator, and displays visual confirmation ("Connection restored. Campus locations updated.") without clearing the student's selected location. | Decoupled Local Catalog Fallback (Graceful Degradation) for Offline GPS-Based Prioritization, paired with a Reactive Network Stream Listener. To autocomplete and suggest the closest campus building without requiring an active network connection, the application isolates the location catalog loading process. If offline or if the Firestore fetch is unavailable, an inline indicator ("Offline: using local campus locations") is shown, and a preloaded local dataset of Uniandes campus buildings (defaultUniandesLocations) is used. The on-device GPS service computes relative distances against this local registry and automatically autocompletes the closest building as the default selection. Concurrently, an onlineChanges stream listener watches network state: the moment connection is restored, the ViewModel transparently updates the building list against Firestore, dismisses the offline indicator, and displays visual confirmation ("Connection restored. Campus locations updated.") without clearing the student's selected location. | Sofia |
| Found Inventory Detail (A05) | In-memory cache fallback and connectivity-aware functionality restrictions. | When offline, the screen displays previously cached non-sensitive item information if the cache entry remains valid. Private ownership details are retrieved separately and are unavailable offline. Actions requiring server validation are disabled, and the administrator can retry when connectivity returns. | Emilio |
| Claim Review & Physical Handoff (A06) | Online-only validation for sensitive operations and graceful degradation when connectivity is unavailable. | Claim review and physical delivery require current, authorized server data. The ViewModel detects connectivity loss, hides private claim information, disables claim resolution and delivery operations, and displays a retry message. A valid cached item title may still be displayed. Sensitive operations are not queued locally. | Emilio |
| Register found item (A02) and Admin dashboard (A01) | Local outbox with automatic sync, a local snapshot fallback, and a reactive `onlineChanges` listener. | **A02:** when there is no connection, or Firestore does not answer in 10 s, the item is saved in the SQLite outbox with an id generated on the phone. The form shows "Save on this phone" and how many items are waiting. When the connection returns, the outbox is sent in the order the rules require (photo, then public item, then private detail). Each step first checks whether it was already done, so retries never duplicate an item. **A01:** offline, it shows the last dashboard saved for that admin, with the time it was saved and the items waiting to be sent. "Review" stays disabled, because a claim needs current server data. When the connection returns, A01 sends the outbox and refreshes. | Jhostin |

---

**Jhostin – evidence (emulator, staff account):** (1) form filled offline; (2) item saved on the phone with "1 item waiting to be sent"; (3) dashboard offline with "Review" disabled; (4) after reconnecting, the item was sent automatically and "New found" went up.

<img src="https://raw.githubusercontent.com/wiki/ISIS3510-grupo/Proyecto/Sprint4-Jhostin-offline-form.png" width="200" /> <img src="https://raw.githubusercontent.com/wiki/ISIS3510-grupo/Proyecto/Sprint4-Jhostin-offline-saved.png" width="200" /> <img src="https://raw.githubusercontent.com/wiki/ISIS3510-grupo/Proyecto/Sprint4-Jhostin-offline-dashboard.png" width="200" /> <img src="https://raw.githubusercontent.com/wiki/ISIS3510-grupo/Proyecto/Sprint4-Jhostin-synced.png" width="200" />

### 3.4. Local Storage Strategies

#### 3.4.1. Kotlin

| Responsible | Functionality | Strategy | Justification |
|---|---|---|---|
| Camilo | [Functionality] | [Strategy] | [Justification] |
| Alex | Offline Found Items Search | Uses `SharedPreferences` with JSON serialization to persist public found-item information, including title, category, location, description, and date. Data is stored separately for each user and accessed using `Dispatchers.IO`. | Allows students to search, filter, and view previously loaded found items without an internet connection, even after restarting the application. |

#### 3.4.2. Flutter

| Responsible | Functionality | Strategy | Justification |
|---|---|---|---|
| Jhostin | Register found item (A02) and Admin dashboard (A01) | Relational SQLite database (`sqflite`) `campusfind_admin.db` with two tables. `found_item_outbox` holds one row per item waiting to be sent, keyed by the id generated on the phone, with an index on `registered_at`; its photo is copied to `<appSupport>/pending_found_photos/<id>.jpg`. `dashboard_snapshot` holds the last dashboard as JSON, keyed by admin uid. | The outbox is a queue of structured records: it is read in order, counted, updated after each failed attempt (`attempts`, `last_error`) and deleted when it is sent. SQL does each of these in one statement, while `SharedPreferences` would need to load and rewrite a whole JSON list every time. The photo stays on disk instead of inside the database. The snapshot is kept per admin, so another staff member on the same phone never sees someone else's data. |
| Emilio | Student Home — Active Reports and Possible Matches (Sprint 3) | Persistent key-value storage using SharedPreferences and JSON serialization. The latest report and match information is stored under a user-specific key. | Allows students to access previously loaded reports after restarting the application or losing connectivity. Firestore remains the source of truth, and fresh information replaces the locally stored snapshot. |
| Sofia | Allows administrative staff to immediately search and filter campus records(Lost Reports with a strict Claim Available filter) A03 | Local Storage.All records retrieved from Firestore are serialized and locally persisted on the device through the AdminRecordsLocalStorage service.Upon navigating to the screen, the system reads and filters the locally stored records first, displaying them immediately before initiating any network synchronization. | Administrators operate at the physical front desk of the university's Lost & Found office. When a student approaches the counter to claim an item, record verification cannot be delayed by network latency or backend downtime. Using persistent local storage ensures that search and data verification operate with 0 ms latency and complete offline availability, enabling staff to handle in-person claims without interruption even during campus connectivity disruptions. |

---

### 3.5. Multithreading Strategies

#### 3.5.1. Kotlin

| Responsible | Functionality | Strategy | Justification |
|---|---|---|---|
| Alex | Admin Found Inventory Search | Kotlin Coroutines with `viewModelScope`, `Dispatchers.Default`, and job cancellation. | Filtering inventory items by title or campus location can become computationally expensive as the number of records increases. The application uses `withContext(Dispatchers.Default)` to execute filtering outside the main UI thread, preventing the search operation from blocking user interactions. Previous search jobs are canceled when the query changes, reducing unnecessary processing and preventing outdated results from being displayed. |

#### 3.5.2. Flutter

| Responsible | Functionality | Strategy | Justification |
|---|---|---|---|
| Sofía |Search Found Items with Worker Isolate Multithreading] |The feature implements the Worker Isolate tactic (Isolate.run) to offload search and text filtering workloads to a background secondary thread with isolated memory, preventing UI thread blocking and mitigating race conditions through monotonic version control (_filterVersion).| Running this search workload in a dedicated thread with its own isolated memory space ensures zero UI frame drops (jank-free) and eliminates typing latency, even when evaluating large lists of found items. |
| Jhostin | Office activity BQ in the Admin dashboard (A01) | Worker isolate (`Isolate.run`) for the grouping, and `Future.wait` for the parallel Firestore reads (counts, pending claims and the 60-day queries). | The BQ goes through every timestamp of 60 days and converts each one to a local weekday and hour. Doing that on the UI thread could drop frames while the dashboard is drawn. Only a list of integers goes to the isolate, which keeps the message cheap to copy, and the UI thread only receives the finished grid. The Firestore reads do not depend on each other, so they run at the same time and the dashboard waits for the slowest read instead of the sum of all of them. |

---

### 3.6. Caching Strategies

#### 3.6.1. Kotlin

| Responsible | Functionality | Strategy | Justification |
|---|---|---|---|
| Daniel | [Functionality] | [Strategy] | [Justification] |

#### 3.6.2. Flutter

| Responsible | Functionality | Strategy | Justification |
|---|---|---|---|
| Emilio | Found Inventory Detail | In-memory LRU (Least Recently Used) cache with TTL and Cache-Aside, using Dart's `LinkedHashMap`. The cache stores up to 10 found items by ID, with a TTL of 5 minutes. Valid hits return item data without repeating the corresponding Firestore read. Misses retrieve fresh information using `Source.server`. Expired entries are removed, and the least recently used entry is evicted when capacity is exceeded. Manual refresh and successful claim or delivery actions invalidate the relevant entry, while authentication changes clear the cache. | Administrators may reopen the same item while managing the inventory. Reusing temporarily stored data reduces redundant reads and retrieval latency. Bounded capacity and expiration control memory usage and data freshness. Private ownership details are retrieved separately and never stored in the LRU cache. No persistent storage is used by this strategy. |
| Sofia | Search Effectiveness Metric (BQ Type 3) | Computes, aggregates, and visualizes on the administrative analytics dashboard the zero-result query rate, the failure percentage breakdown per item category, and the ranking of the most frequently searched missing items that are not yet in custody, answering the business question regarding the campus community's unfulfilled demand. | Caching (Local client cache with Time-To-Live / TTL expiration and Offline Fallback support). The SearchEffectivenessCache service stores the consolidated aggregated metric in client storage, binding it to a timestamp with a 10-minute validity window (TTL). During this interval, dashboard visits read directly from the local cache without issuing remote Firestore queries, recomputing metrics only when the TTL expires or when the administrator manually taps the refresh button. |

## 4. New Views — Sprint 4

| Platform | New View | Responsible | Description |
|---|---|---|---|
| Kotlin | Admin Found Inventory | Alex | Administrator view that displays found items stored in Firebase Firestore. It allows searching by item name or campus location, displays loading and connectivity states, and refreshes the inventory when the internet connection is restored. |
| Kotlin | Search Found Items (S03) | Alex | Student view that allows searching and filtering available found items by keyword and category. It supports offline access through Local Storage, automatically refreshes data when connectivity returns, and displays public item details in a popup window. |
| Kotlin | [View] | Camilo | [Description] |
| Kotlin | [View] | Daniel | [Description] |
| Flutter | Search Found Items with Worker Isolate Multithreading | Sofía | The Search Found Items screen provides students with a dedicated interface to explore, search, and filter all items currently found and available across campus before traveling to the physical lost-and-found office.|
| Flutter | Administration Search Records (Filter)| Sofia | Provides administrative staff with a centralized, real-time interface to search and inspect campus belongings. It features an interactive toggle between Found Inventory and Lost Reports (strictly filtered to display only reports marked with an available claim, such as found or ready for pickup). Designed with a clean search bar, photo thumbnails, metadata subtitles, and an interactive detail modal sheet, the screen leverages Local Storage (SharedPreferences) for instant cache-first loading and resilient offline availability at the Lost & Found front desk.|
| Flutter | Admin dashboard (A01) | Jhostin | First screen after Staff access, built from the A01 Figma design. It shows today's new found items, matches and pending claims, the quick actions "Register found item" and "Search lost & found records", and the newest pending claims with a "Review" button that opens the claim review screen. It also includes the office activity BQ and the Dashboard / Search / Register / Claims bottom navigation. It works offline with the last saved data. |
| Flutter | Register found item (A02) | Jhostin | Staff form from the A02 Figma design that mirrors `ReportFoundItemScreen` in Kotlin. It asks for the category, description, found location, the date and time of the record, a photo (camera or gallery), and the private ownership detail used later to verify the owner. Without a connection it saves the item on the phone and sends it later. |
| Flutter | Found Inventory Detail | Emilio | Administrative screen accessible from the Found Inventory tab. It displays the item photograph, title, availability status, location, date, and private ownership details. |
| Flutter | Claim Review & Physical Handoff | Emilio | Administrative screen accessible from eligible Lost Reports. It allows staff to select claims, compare ownership answers with private item characteristics, approve or reject claims, confirm physical identity, register physical or walk-in deliveries, and close delivered reports. Sensitive operations use authorized transactional Cloud Functions. Successful changes invalidate the corresponding cache entry and allow the other screen to refresh. |

**Jhostin – A01 Admin dashboard and A02 Register found item (Flutter, real app):**

<img src="https://raw.githubusercontent.com/wiki/ISIS3510-grupo/Proyecto/Sprint4-Jhostin-A01.png" width="280" /> <img src="https://raw.githubusercontent.com/wiki/ISIS3510-grupo/Proyecto/Sprint4-Jhostin-A02.png" width="280" />

---

## 5. Ethics Video

[Ethics Video – Sprint 4](https://youtu.be/rPMv9N9OrP0)
