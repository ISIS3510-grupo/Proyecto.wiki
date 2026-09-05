## 1. Problem and Solution Description

### Problem Description

The students at Los Andes University who lose personal belongings on campus often
need to physically visit the Lost and Found office without knowing whether their
item has already been recovered. The process also offers limited ways to report
items, receive updates, and verify ownership securely. This creates unnecessary
trips, uncertainty, and inefficient record keeping.

This problem was confirmed as our final one for the semester based on the
interviews and Journey Map (see [Journey Map](https://github.com/ISIS3510-grupo/Proyecto/wiki/Journey-Map#problem-2)),
which showed repeated visits to the office, no status visibility, and no reliable
way to verify ownership.

### Solution Description

Our solution is a mobile app that lets students report, search, and track lost
and found items on campus, without needing to visit the Lost and Found office
for every step.

The app will let a student:
1. Report a lost item digitally with its type, location, date, and distinguishing
   details, avoiding an initial in-person visit.
2. Browse a catalog of found items registered by the office or by other students,
   to check remotely if their item has turned up.
3. Track the status of their report (reported, found, ready to pick up) instead
   of visiting repeatedly.
4. Receive a notification when a found item matches something they reported
   lost, closing the loop automatically.

To make the process more efficient, the app will include smart features such as
automatic matching of lost and found reports (by location, date, object type,
and description) and, in a later iteration, image recognition to compare
photos. Ownership will be verified through private questions provided by the
student who reports the item, adding security beyond a simple description match.

This solution responds directly to the pain points found in our interviews and
Journey Map: unnecessary trips, uncertainty about an item's status, and no
secure way to verify ownership.

## Revenue Model

### Institutional Subscription Model

Our solution will use an annual institutional subscription model. The university will pay a yearly fee to use the Lost and Found platform, while students and university staff will have access to the application without any individual payment.

The annual subscription would include:

- Access to the student and staff applications.
- Lost and found item registration and management.
- Notifications and item status tracking.
- Ownership verification and claim traceability.
- Analytics and reports for university administrators.
- Maintenance, updates, and technical support.

The subscription could be priced according to factors such as the number of campuses or the size of the university.

An annual model was selected instead of charging users directly because the university is the organization that receives the operational benefits of the platform. It also provides predictable recurring revenue while keeping the service free and accessible for students.



## Value Proposition

Our solution provides universities with a centralized and traceable way to manage lost and found items while giving students an easier way to report, search for, and recover their belongings.

Unlike the current process, where students may need to repeatedly visit the Lost Items Office without knowing whether their item has arrived, the application allows them to report lost items digitally, check possible matches, receive notifications, and track the status of their report.

For university staff, the platform provides a structured inventory of found items, ownership verification, claim records, and analytics that improve the organization and traceability of the process.

#### Value Proposition Statement

A safer and more efficient way for universities to connect lost items with their owners, reducing uncertainty for students and providing staff with a centralized, traceable, and data-driven Lost and Found process.

## 2. PAS x 12

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/emili/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/emili/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl64
	{font-weight:700;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl65
	{vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</head>

<body link="#467886" vlink="#96607D">


Persona | Problem | Alternative | Solution
-- | -- | -- | --
Nicolas Martinez – Student who lost an item | He   does not know if his lost item has already arrived at the Lost Items Office,   so he may waste time going several times. | He   goes physically to the office and asks if the item has arrived. If it is not   there, he returns another day. | Allow   students to check the status of their report and receive a notification when   a possible match is found.
Nicolas Martinez – Student who lost an item | He   has no easy way to report a lost item immediately after noticing that it is   missing. | He   asks friends, retraces his steps, and later explains what happened when he   visits the Lost Items Office. | Allow   students to create a digital lost-item report with the item type,   description, location, date, and time.
Nicolas Martinez – Student who lost an item | He   cannot easily know if one of the objects already found by the University   could be his. | He   visits the office and describes the object so an employee can manually search   for a similar item. | Provide   a catalog of found items with general information so he can check possible   matches before going to the office.
Nicolas Martinez – Student who lost an item | Similar   items can make it difficult to prove that a specific object really belongs to   him. | He   answers questions about the color, brand, model, or location where the object   was lost. | Use   private characteristics and verification questions to help confirm ownership   before the item is returned.
Santiago Ramirez – Student who finds an item | He   may find an item but not know what he should do with it or who should receive   it. | He   asks another student or employee, takes it to security, or leaves it with a   nearby university service. | Provide   a clear found-item reporting process with instructions about what to do and   where the item should be delivered.
Santiago Ramirez – Student who finds an item | Taking   a found object to the correct office may require a detour and interfere with   his classes or other activities. | He   keeps the object until he has time to deliver it or gives it to the first   university employee he finds. | Show   authorized or convenient drop-off locations where he can safely deliver the   found item.
Santiago Ramirez – Student who finds an item | He   may forget useful details about where and when the object was found. | He   explains what he remembers when he eventually gives the object to someone. | Allow   him to immediately register the location, approximate time, description, and   optional photo from his phone.
Santiago Ramirez – Student who finds an item | After   delivering an object, he may not know if it was correctly registered in the   Lost Items system. | He   simply leaves the object with an employee and assumes that the rest of the   process will be completed. | Provide   a confirmation that the found item was successfully registered and received   by the corresponding service.
Maria Gonzalez – Library Assistant | Found   items may arrive with incomplete information, making them more difficult to   identify later. | She   records whatever information the person provides using the current manual   process. | Use   a standardized digital form with required fields such as category, location,   date, time, and description.
Maria Gonzalez – Library Assistant | Searching   for a specific object among many stored items can take time, especially when   several objects look similar. | She   manually checks stored items and existing records based on the description   given by the student. | Provide   a searchable inventory with filters such as item category, date, location,   and characteristics.
Maria Gonzalez – Library Assistant | It   can be difficult to determine whether the person asking for an item is really   its owner. | She   asks the student to describe the object and manually compares the answers   with the available information. | Show   private verification information so she can compare it with the student's   answers before returning the item.
Maria Gonzalez – Library Assistant | There   may be little traceability about what happens to an item after it is   received, transferred, or claimed. | She   depends on manual records or communication with other employees to know what   happened to the item. | Keep   a digital history showing when the item was registered, transferred, matched,   claimed, and who received it.



</body>

</html>

## 3. Context Canvas
<img width="800" height="500" alt="ContectCanvaMS4G431 drawio(1)" src="https://github.com/user-attachments/assets/06cd33e0-53a5-4f48-beec-34d6ce453498" />

## 4. Personas

### 4.1 Prospective Personas 1

* [Student who lost an item](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#persona)
* [Student who found an item](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#student-who-found-an-item)
* [Staff-Library Assistant that finds an item](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#persona)

### 4.2 Analytics Persona

* [Lost and Found Item Coordinator](https://github.com/ISIS3510-grupo/Proyecto/wiki/MS4#2-analytics-persona)

## 5. Empathy Maps

* [Camilo](https://github.com/ISIS3510-grupo/Proyecto/wiki/Camilo-Puerto#emphaty-map)
* [Alex](https://github.com/ISIS3510-grupo/Proyecto/wiki/Alex#emphaty-map)
* [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#empathy-map)
* [Emilio](https://github.com/ISIS3510-grupo/Proyecto/wiki/Emilio#empathy-maps)
* [Daniel](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#empathy-map)
* [Jhostin](https://github.com/ISIS3510-grupo/Proyecto/wiki/Jhostin#empathy-map)
* [Sofia](https://github.com/ISIS3510-grupo/Proyecto/wiki/Sofia#maria---library-assistant)
* [Prospect User](https://github.com/ISIS3510-grupo/Proyecto/wiki/Daniel#prospect-user) This empathy Map was made by the whole team

## 6. Business Questions

### Type 1

- What is the average response time of the app when searching for possible matches between lost and found item reports?
- How long does the application take to register a new lost or found item report?

### Type 2

- How many possible matches are found for a student's lost-item report?
- At which stage of the process (reported, found, ready to pick up, claimed) do reports get stuck the most?
- Based on previous reports, what is the estimated recovery probability for an item with the reported characteristics?
- How long does a report take on average to move from "reported" to "found", and how does this vary by item category?

### Type 3

- Which app features are used most frequently by students?
- What percentage of students review a possible match after receiving a notification?
- How does the successful ownership-verification rate differ between reports that include private identifying characteristics and those that do not?
- How does the item recovery rate change depending on whether students use manual search or the matches suggested by the application?

### Type 4

- What types of unclaimed items at the end of the semester have the potential for donation to external organizations?
- What types of frequently found and unclaimed items at the end of the semester could be used in reuse campaigns carried out by student organizations?


### Type 5 
(Types 2 and 3)
- What information provided by the student generates the most accurate matches and should be prioritized in the report?

(Types 1 and 3)
- Which system features have the longest response times and should be prioritized for optimization?

## 7. VD Map

The map is read outwards from each data source: **data source -> aggregated information -> visualization -> business question**. Cloud colours follow the five question types defined in section 6.

All three data sources are obtainable through the proposed solution. Four aggregations combine more than one source: the notification review rate (App Usage + Matching Engine), the recovery probability and the field completeness analysis (Reports + Matching Engine), and the recovery rate by search method (App Usage + Reports).

<img src="https://raw.githubusercontent.com/wiki/ISIS3510-grupo/Proyecto/Sprint1-VDMap.png" width="1000" />

## 8. Functional Scenarios

### Scenario 1: Report and Track a Lost Item

| Field | Details |
|---|---|
| Scenario name | Report and Track a Lost Item |
| Persona | Nicolas Martinez — Prospective Persona |
| App status and context | Nicolas has just finished a class at Los Andes University and realizes that his black calculator is missing. There is no lost-item report for it in the system. |
| Changes in the context | Given that Nicolas has lost his calculator, he wants to report it by entering its type, location, date, and distinguishing details, so that he can track its recovery without repeatedly visiting the Lost and Found office. |
| System reaction | The app registers the lost-item report, assigns it a "Reported" status, and makes it available for matching with found-item reports. Nicolas can view the report and its status in the app. |

### Scenario 2: Report a Found Item and Help Match It

| Field | Details |
|---|---|
| Scenario name | Report a Found Item and Help Match It |
| Persona | Santiago Ramirez — Prospective Persona |
| App status and context | Santiago finds a black calculator in a university study room. The item has not been registered in the system yet. |
| Changes in the context | Given that Santiago has found a calculator, he wants to report it by entering its type, location, date, description, and photo, so that the possible owner can find it through the app. |
| System reaction | The app registers the item as found and compares its information with existing lost-item reports using characteristics such as location, date, item type, and description. |

### Scenario 3: Manage and Match Lost and Found Reports

| Field | Details |
|---|---|
| Scenario name | Manage and Match Lost and Found Reports |
| Persona | William — Analytic Persona |
| App status and context | William is reviewing several unresolved lost and found reports in the system during the week. |
| Changes in the context | Given that William needs to manage the active reports, he wants to review registered items, inspect possible matches, and update their statuses, so that he can resolve cases more efficiently and maintain accurate records. |
| System reaction | The app displays active reports and possible matches and saves the status changes made by William, keeping the information centralized and updated. |

### Scenario 4: Register and Update Found Items

| Field | Details |
|---|---|
| Scenario name | Register and Update Found Items |
| Persona | María Gonzalez — Prospective Persona |
| App status and context | María finds a laptop in the university library that has not yet been registered in the Lost and Found system. |
| Changes in the context | Given that María has found a high-value item, she wants to register it with its location, date, time, description, and photo, so that the item remains identifiable and traceable during the recovery process. |
| System reaction | The app creates the found-item record and allows María to update its status when the item is transferred to the Lost and Found office. |

### Scenario 5: Browse Found Items

| Field | Details |
|---|---|
| Scenario name | Browse Found Items |
| Persona | Nicolas Martinez — Prospective Persona |
| App status and context | Nicolas has already reported his black calculator as lost and wants to check whether a similar item has been found. |
| Changes in the context | Given that Nicolas is looking for his calculator, he wants to browse and filter the found-item catalog by item type, location, and date, so that he can identify a possible match remotely. |
| System reaction | The app applies the selected filters and displays the found items that meet the criteria, including their available descriptions, locations, dates, and photos. |

### Scenario 6: Receive a Match Notification

| Field | Details |
|---|---|
| Scenario name | Receive a Match Notification |
| Persona | Nicolas Martinez — Prospective Persona |
| App status and context | Nicolas has an active report for his lost black calculator. A similar calculator has just been registered as found. |
| Changes in the context | Given that a possible match exists, Nicolas wants to be informed about it, so that he can review the found item and continue the recovery process without constantly checking the app. |
| System reaction | The system compares the lost and found reports and sends Nicolas a notification when the information indicates a possible match. |

### Scenario 7: Verify Item Ownership

| Field | Details |
|---|---|
| Scenario name | Verify Item Ownership |
| Persona | William — Analytic Persona |
| App status and context | A student has claimed a calculator that the system has identified as a possible match with a lost-item report. |
| Changes in the context | Given that William needs to confirm that the claimant is the rightful owner, he wants to use the private verification information associated with the lost-item report, so that he can validate the claim before releasing the item. |
| System reaction | The app provides the ownership verification process and records the verification result, allowing William to approve or reject the handover based on the provided information. |

### Scenario 8: Track the Handover of a Found Item

| Field | Details |
|---|---|
| Scenario name | Track the Handover of a Found Item |
| Persona | María Gonzalez — Prospective Persona |
| App status and context | María has already registered a laptop found in the library, and the item is waiting to be transferred to the Lost and Found office. |
| Changes in the context | Given that María needs to know whether the item has reached Lost and Found, she wants to track its handover and current custody status, so that she can maintain traceability without repeatedly contacting staff. |
| System reaction | The app displays the item's current custody status and updates it when the transfer to the Lost and Found office is registered. |

### Scenario 9: Analyze the information provided in a report.

| Field | Details |
|---|---|
| Scenario name | Analyze the information provided in a report. |
| Persona | William — Analytics Persona |
| App status and context | William is reviewing the lost and found reports in the system after multiple reports have accumulated with different types of information, such as location, date, item category, description, and photos. |
| Changes in the context | Given that William wants to improve the accuracy of the succesful reports, he wants to identify which information provided by the user contributes most to succesful matching, so that he can determine which fields should be prioritized |
| System reaction | The system compares successful matches with the information included in their reports and displays the success rate associated with each report field, such as location, date, item category, description, and photo. |

### Scenario 10: Check the Lost and Found Office Availability

| Field | Details |
|---|---|
| Scenario name | Check the Lost and Found Office Availability |
| Persona | Santiago Ramirez — Prospective Persona |
| App status and context | Santiago has found an item and wants to deliver it to the Lost and Found Office before going to his next class. |
| Changes in the context | Given that Santiago has limited time between classes, he wants to check the location and opening hours of the Lost and Found Office, so that he can know if he deliver the item before going to class. |
| System reaction | The system displays the location and opening hours of the Lost and Found Office, allowing to determine whether Santiago can go there before his next class. |

### Scenario 11: Sign In with a Uniandes Account

| Field | Details |
|---|---|
| Scenario name | Sign In with a Uniandes Account |
| Persona | Nicolas Martinez — Prospective Persona |
| App status and context | Nicolas is trying to check the status of his lost item report, but he has not authenticated yet and cannot access his personal information. |
| Changes in the context | Given that Nicolas needs to access his Lost and Found information, he wants to sign in using his Uniandes credentials, so that he can securely access the reports and features associated with his university account. |
| System reaction | The system redirects Nicolas to the Uniandes authentication service, validates his credentials, and grants him access to the application. |

### Scenario 12: Display an Interface According to the User Role

| Field | Details |
|---|---|
| Scenario name | Display an Interface According to the User Role |
| Persona | Maria Gonzalez — Prospective Persona |
| App status and context | Maria has successfully signed into the application using her university account to check his lost and found reports. |
| Changes in the context | Given that Maria is authenticated as a staff member, she wants to access the tools associated with her role, so that she can register, review, and manage found items efficiently, without navigating through features intended only for students|
| System reaction | The system identifies Maria as a staff role and displays its interface, including the corresponding inventory, registration, status-management, and traceability features. |

## 9. Quality Scenarios
### Scenario 1: Maintenance reporting without network coverage

| Field | Details |
| :--- | :--- |
| **Scenario name** | Maintenance reporting without network coverage |
| **Quality attributes** | Eventual connectivity, Offline capability, Resilience |
| **App status and context** | A staff member fills out a lost item report inside a campus lab |
| **Changes in the context** | Mobile data and Wi-Fi network connections are completely lost |
| **System reaction** | The app persists the report in local storage (SQLite/Room/CoreData) and auto-syncs to the backend within 5 seconds of regaining connectivity without creating duplicate records |


### Scenario 2: Peak concurrent access at term start

| Field | Details |
| :--- | :--- |
| **Scenario name** | Peak concurrent access at term start |
| **Quality attributes** | Scalability, Load efficiency, Resilience |
| **App status and context** | The University does a public/open event and 5,000 active students and staff members are posting reports and browsing the lost items report wall |
| **Changes in the context** | Traffic spikes sharply during the first hour of the academic semester |
| **System reaction** | The API gateway queues requests; the system processes posts with an error rate below 0.1% and response confirmation under 3 seconds |

### Scenario 3: Primary database failure during post creation

| Field | Details |
| :--- | :--- |
| **Scenario name** | Primary database failure during post creation |
| **Quality attributes** | Availability, Fault tolerance, Reliability |
| **App status and context** | A staff member is drafting a high level importance lost item report|
| **Changes in the context** | Connection to the primary backend database drops unexpectedly |
| **System reaction** | The system triggers a DB replica failover and saves a local draft on the device with zero data loss |

### Scenario 4: Unauthorized access to staff functions

| Field | Details |
| :--- | :--- |
| **Scenario name** | Unauthorized access to staff functions |
| **Quality attributes** | Security, Authorization, Privacy |
| **App status and context** | A student is authenticated in the application and is browsing reported lost and found items |
| **Changes in the context** | The student attempts to access a staff-only function, such as editing an item record or marking an item as returned |
| **System reaction** | The backend validates the user's role, denies the operation, returns an authorization error, and does not expose or modify restricted information |


### Scenario 5: App usage by a user with low vision

| Field | Details |
| :--- | :--- |
| **Scenario name** | App usage by a user with low vision |
| **Quality attributes** | Accessibility, Usability, GUI adaptability |
| **App status and context** | A student with low vision is browsing the found-items catalog using increased system font size and a screen reader |
| **Changes in the context** | The user increases the device text size to 200% and navigates the application using accessibility services |
| **System reaction** | The interface adapts without overlapping or cutting off essential content, interactive elements remain accessible, and relevant buttons, images, and fields provide readable accessibility labels |


### Scenario 6: Memory pressure while browsing the item catalog

| Field | Details |
| :--- | :--- |
| **Scenario name** | Memory pressure while browsing the item catalog |
| **Quality attributes** | Resource efficiency, Performance, GUI responsiveness |
| **App status and context** | A student is scrolling through a large list of found items containing multiple images while several other applications are open on the device |
| **Changes in the context** | The operating system reduces the memory available to the application |
| **System reaction** | The app releases non-essential cached images, loads images progressively, and maintains user interaction without crashing or losing the current search and filter state |



### Scenario 7: Simultaneous claim of the same found item

| Field | Details |
| :--- | :--- |
| **Scenario name** | Simultaneous claim of the same found item |
| **Quality attributes** | Data consistency, Integrity, Concurrency control |
| **App status and context** | Two staff members are reviewing the same found-item record from different devices |
| **Changes in the context** | Both staff members attempt to confirm the item as returned to a claimant almost at the same time |
| **System reaction** | The backend processes only the first valid claim transaction and atomically changes the item's status to returned. The second request is rejected and the other device is updated with the new status, preventing the same item from being assigned twice |

### Scenario 8: Screen reader navigation for directory search

| Field | Details |
| :--- | :--- |
| **Scenario name** | Screen reader navigation for directory search |
| **Quality attributes** | Accessibility, Usability |
| **App status and context** | A visually impaired student opens the campus directory on iOS or Android |
| **Changes in the context** | The user enables to navigate components and search for lost item reported details |
| **System reaction** | UI elements expose full semantic labels conforming to WCAG 2.1 AA standards, enabling navigation and search completion without friction |

### Scenario 9: Background match checking on a low battery device

| Field | Details |
| :--- | :--- |
| **Scenario name** | Background match checking on a low battery device |
| **Quality attributes** | Energy efficiency, Resource management, Battery awareness |
| **App status and context** | A student has an open lost-item report and keeps the app installed while attending classes all day, while the app periodically checks the backend for new candidate matches |
| **Changes in the context** | The device drops below 15% battery and the operating system enters low power mode |
| **System reaction** | The app reduces background match polling to one check per hour, defers image prefetching until the device is charging, and still delivers a push notification when the backend finds a high confidence match. Battery consumption attributable to the app stays under 2% over an 8 hour day |

### Scenario 10: Cold start on an entry level device

| Field | Details |
| :--- | :--- |
| **Scenario name** | Cold start on an entry level device |
| **Quality attributes** | Performance, GUI responsiveness, Startup time |
| **App status and context** | A student using an entry level Android device with 2 GB of RAM opens the app to check whether a lost item was found |
| **Changes in the context** | The app is launched from a cold state, with no cached data and a slow mobile connection |
| **System reaction** | The first meaningful screen renders in under 2.5 seconds using cached placeholders, the found-items list loads progressively, and the interface remains responsive to scrolling while the remaining data arrives in the background |

### Scenario 11: University identity provider unavailable at sign in

| Field | Details |
| :--- | :--- |
| **Scenario name** | University identity provider unavailable at sign in |
| **Quality attributes** | Interoperability, Availability, Graceful degradation |
| **App status and context** | A student opens the app to report a lost item and must authenticate with their Uniandes account |
| **Changes in the context** | The university single sign on service stops responding |
| **System reaction** | Sessions of already authenticated users stay valid for up to 24 hours, reports can still be drafted locally, and the app shows a message explaining that sign in is temporarily unavailable instead of a generic error, retrying automatically in the background |

### Scenario 12: Retention of private ownership verification answers

| Field | Details |
| :--- | :--- |
| **Scenario name** | Retention of private ownership verification answers |
| **Quality attributes** | Privacy, Confidentiality, Data minimization |
| **App status and context** | A student files a lost-item report that includes private characteristics used later to verify ownership |
| **Changes in the context** | The item is returned to its owner and the report is closed |
| **System reaction** | The system deletes the private verification answers within 30 days of closing the report, keeps only anonymised category, location and date fields for the analytics engine, and never exposes verification answers in the public catalog or in any analytics view |
