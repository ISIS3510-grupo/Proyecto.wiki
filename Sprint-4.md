## 1. Value Proposition Validation

### 1.1. Original Value Proposition

[Describe the original value proposition defined in previous sprints.]

### 1.2. Implemented Features

[Explain how the implemented features deliver the value proposition.]

### 1.3. Implemented Business Questions and Collected Data

[Explain how the BQs and collected data support the value proposition.]

### 1.4. Proposed Revenue Model

[Explain how the proposed revenue model supports the value proposition.]

### 1.5. Original Value Proposition vs. Final Implementation

[Compare the initial proposal with the final implementation, identifying what was achieved and what remains pending.]


## 2. Micro-Optimization Strategies

### 2.1. Team Responsibilities

| Platform | Design | Implement | Justify |
|---|---|---|---|
| Kotlin | Alex | Camilo | Daniel |
| Flutter | Sofía | Jhostin | Emilio |

### 2.2. Kotlin Micro-Optimizations

#### 2.2.1. Design — Alex

[Identify performance problems, propose micro-optimization strategies, and explain their expected benefits.]

#### 2.2.2. Implementation — Camilo

[Describe the implemented optimizations and include relevant code snippets.]

#### 2.2.3. Justification — Daniel

[Include before-and-after performance measurements, profiling logs or screenshots, and an analysis of the results.]

### 2.3. Flutter Micro-Optimizations

#### 2.3.1. Design — Sofía

[Identify performance problems, propose micro-optimization strategies, and explain their expected benefits.]

#### 2.3.2. Implementation — Jhostin

[Describe the implemented optimizations and include relevant code snippets.]

#### 2.3.3. Justification — Emilio

[Include before-and-after performance measurements, profiling logs or screenshots, and an analysis of the results.]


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
| Flutter | Persistent Home caching with offline fallback | Emilio |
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
| Kotlin | [Feature] | Camilo |
| Kotlin | [Feature] | Daniel |
| Flutter | [Feature] | Sofía |
| Flutter | [Feature] | Jhostin |
| Flutter | [Feature] | Emilio |

---

### 3.2. Business Questions

**Dashboard:** [Looker Studio Dashboard Link]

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

**Type:** Type 4 – Benefits from Data (pending justification)

**Rationale:** [Complete]

**Data used:** [Complete]

**Computation:** [Complete]

**Presentation:** [Complete]

**Expected use:** [Complete]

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

##### Business Question: [Sofía's Business Question]

**Responsible:** Sofía

**Type:** [Type]

**Rationale:** [Complete]

**Data used:** [Complete]

**Computation:** [Complete]

**Presentation:** [Complete]

**Expected use:** [Complete]

---

##### Business Question: [Jhostin's Business Question]

**Responsible:** Jhostin

**Type:** [Type]

**Rationale:** [Complete]

**Data used:** [Complete]

**Computation:** [Complete]

**Presentation:** [Complete]

**Expected use:** [Complete]

---

##### Business Question: [Emilio's Business Question]

**Responsible:** Emilio

**Type:** [Type]

**Rationale:** [Complete]

**Data used:** [Complete]

**Computation:** [Complete]

**Presentation:** [Complete]

**Expected use:** [Complete]

---

### 3.3. Eventual Connectivity Strategies

#### 3.3.1. Kotlin

| Functionality | Strategy | Justification |
|---|---|---|
| Admin Found Inventory | [Strategy] | [Why it was needed] |
| [Functionality] | [Strategy] | [Justification] |
| [Functionality] | [Strategy] | [Justification] |

#### 3.3.2. Flutter

| Functionality | Strategy | Justification |
|---|---|---|
| [Functionality] | [Strategy] | [Justification] |
| [Functionality] | [Strategy] | [Justification] |

---

### 3.4. Local Storage Strategies

#### 3.4.1. Kotlin

| Functionality | Strategy | Justification |
|---|---|---|
| [Functionality] | [Strategy] | [Why it was needed] |
| [Functionality] | [Strategy] | [Justification] |

#### 3.4.2. Flutter

| Functionality | Strategy | Justification |
|---|---|---|
| [Functionality] | [Strategy] | [Why it was needed] |
| [Functionality] | [Strategy] | [Justification] |

---

### 3.5. Multithreading Strategies

#### 3.5.1. Kotlin

| Functionality | Strategy | Justification |
|---|---|---|
| Admin Found Inventory Search | Kotlin Coroutines / Dispatchers.Default | [Justification] |
| [Functionality] | [Strategy] | [Justification] |

#### 3.5.2. Flutter

| Functionality | Strategy | Justification |
|---|---|---|
| [Functionality] | [Strategy] | [Why it was needed] |
| [Functionality] | [Strategy] | [Justification] |

---

### 3.6. Caching Strategies

#### 3.6.1. Kotlin

| Functionality | Strategy | Justification |
|---|---|---|
| [Functionality] | [Strategy] | [Why it was needed] |
| [Functionality] | [Strategy] | [Justification] |

#### 3.6.2. Flutter

| Functionality | Strategy | Justification |
|---|---|---|
| [Functionality] | [Strategy] | [Why it was needed] |
| [Functionality] | [Strategy] | [Justification] |


## 4. New Views — Sprint 4

| Platform | New View | Responsible | Description |
|---|---|---|---|
| Kotlin | Admin Found Inventory | Alex | [Description] |
| Kotlin | [View] | Camilo | [Description] |
| Kotlin | [View] | Daniel | [Description] |
| Flutter | [View] | Sofía | [Description] |
| Flutter | [View] | Jhostin | [Description] |
| Flutter | [View] | Emilio | [Description] |

