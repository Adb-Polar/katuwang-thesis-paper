# **CHAPTER IV**  **RESULTS AND DISCUSSION**

 	This chapter presents the results of the design, development, testing, and evaluation of Katuwang, a web-based peer tutoring management platform developed for Taysan Resettlement Integrated School (TRIS). In alignment with the specific objectives stated in Section 1.2, the findings are organized into five major sections. Section 4.1 details the platform's requirements, traceability, system architecture, process and data models, database design, core operational modules, security controls, and business rules developed to satisfy Objective 1\. Section 4.2 presents the weighted tutor matching module built to satisfy Objective 2\. Section 4.3 describes the rule-based chatbot assistant implemented to satisfy Objective 3\. Section 4.4 covers the descriptive analytics dashboard created to satisfy Objective 4\. Finally, Section 4.5 reports the testing results, the ISO/IEC 25010:2023 stakeholder evaluation, and the deployment environment established to satisfy Objective 5\.

## **4.1 Katuwang: The Developed Web-Based Peer Tutoring Management Platform**

In response to Objective 1, the researchers developed Katuwang as a unified web-based platform serving three user groups: administrators, Student Tutors, and Student Learners. The administrator group has two roles: the Administrator, who handles day-to-day moderation, and the Super Administrator, who additionally manages administrator accounts and is the only role that can view the moderation audit log. Consistent with the scope and delimitations in Section 1.4, the platform operates free of charge, requires no client-side installation, and functions across modern desktop and mobile web browsers. Whereas the proposal in Capstone Project 1 envisioned a separate Teacher Moderator role, that role was consolidated into the Administrator role during implementation. All moderation duties, including reviewing abuse reports, approving accounts, and managing classes, remain fully supported under the Administrator portal. This architectural refinement simplified access control for a single-school deployment with limited technical support staff without reducing administrative oversight.

The requirements of Katuwang were derived from a needs assessment conducted at TRIS from May 11 to May 15, 2026, through two online questionnaires answered by 16 Junior and Senior High School learners and two teachers handling the school's ARAL Program. Although 14 of the 16 learners (87.50%) had already asked a classmate for help, more than half cited shyness or lack of confidence (56.25%) and fear of being judged (43.75%) as reasons for not seeking academic help, a concern that both teachers shared. Mathematics (56.25%) and Science (43.75%) were the subjects learners found most difficult, and most learners preferred sessions held on weekends (62.50%) or after school (50.00%). Both teachers monitored learner progress through manual or paper-based records and assessment results, and they rated the usefulness of summarized reports and charts at a weighted mean of 4.50, interpreted as Strongly Agree. The complete respondent profile and response summaries are presented in Table 8\.

*Table 8: Profile of the learner respondents (n \= 16\)*

| Profile                          | Response Option             | Frequency | Percentage% |
| -------------------------------- | --------------------------- | --------- | ----------- |
| Grade level                      | Grade 9                     | 1         | 6.25        |
|                                  | Grade 11                    | 8         | 50.00       |
|                                  | Grade 12                    | 7         | 43.75       |
| Device access                    | Own internet-capable device | 16        | 100.00      |
| Difficulty understanding lessons | Sometimes                   | 16        | 100.00      |
| Has asked a peer for help        | Yes                         | 14        | 87.50       |
|                                  | No                          | 2         | 12.50       |

As shown in Table 8, half of the learner respondents (50.00%) were in Grade 11 and 43.75% were in Grade 12, and all 16 owned an internet-capable device, which supported delivering Katuwang as a browser-based platform that needs no installation. All 16 learners sometimes had difficulty understanding lessons, and 14 of them (87.50%) had already asked a peer for help, which shows that informal peer tutoring was already happening without a system to organize it. Table 9 summarizes the rated items of both questionnaires, interpreted using the five-point scale in Table 22\.

***Table 9:** Summary Of Rated Needs Assessments Items*

| Item                                                         | SA (5) | A (4) | N (3) | D (2) | SD (1) | WM   | Interpretation |
| ------------------------------------------------------------ | ------ | ----- | ----- | ----- | ------ | ---- | -------------- |
| **Learners (n \= 16\)**                                      |        |       |       |       |        |      |                |
| Comfort using websites or apps for school                    | 5      | 7     | 4     | 0     | 0      | 4.06 | Agree          |
| Support for an online peer tutoring platform                 | 4      | 8     | 4     | 0     | 0      | 4.00 | Agree          |
| Importance of scheduling and managing sessions in the platform | 5      | 6     | 3     | 2     | 0      | 3.88 | Agree          |
| **Learners who had asked a peer for help (n \= 14\)**        |        |       |       |       |        |      |                |
| Helpfulness of past peer help                                | 2      | 6     | 6     | 0     | 0      | 3.71 | Agree          |
| **Teachers (n \= 2\)**                                       |        |       |       |       |        |      |                |
| Importance of informing teachers of scheduled sessions       | 2      | 0     | 0     | 0     | 0      | 5.00 | Strongly Agree |
| Importance of session reminders                              | 2      | 0     | 0     | 0     | 0      | 5.00 | Strongly Agree |
| A browser-based platform can organize tutoring               | 1      | 1     | 0     | 0     | 0      | 4.50 | Strongly Agree |
| A single system for all tutoring activities is useful        | 1      | 1     | 0     | 0     | 0      | 4.50 | Strongly Agree |
| Usefulness of reports and charts                             | 1      | 1     | 0     | 0     | 0      | 4.50 | Strongly Agree |
| Comfort using websites or apps for school                    | 1      | 0     | 1     | 0     | 0      | 4.00 | Agree          |

*Note: SA \= Strongly Agree, A \= Agree, N \= Neutral, D \= Disagree, SD \= Strongly Disagree. Columns 5 to 1 give the number of respondents who chose each rating. WM \= Σ(f × w) / n, interpreted using the scale in Table 22\. Items are ranked by WM within each group.*

As reported in Table 9, the learners agreed that they were comfortable using websites or apps for school (4.06) and that they supported an online peer tutoring platform (4.00). Both teachers strongly agreed that teachers should be informed of tutoring schedules and that session reminders are important (5.00 each), and that summarized reports and charts are useful (4.50), which supports the analytics dashboard developed for Objective 4\. Table 10 presents the learners' answers to the multiple-choice items.

***Table 10:** Summary of choice items, learners (n \= 16\)*

| Item                        | Response                      | Frequency | Percentage |
| --------------------------- | ----------------------------- | --------- | ---------- |
| Most difficult subjects     | Mathematics                   | 9         | 56.25      |
|                             | Science                       | 7         | 43.75      |
|                             | Reading/English               | 2         | 12.50      |
|                             | Filipino                      | 1         | 6.25       |
| Barriers to asking for help | Shyness or lack of confidence | 9         | 56.25      |
|                             | Fear of being judged          | 7         | 43.75      |
|                             | Do not know who to ask        | 3         | 18.75      |
|                             | Prefer to study alone         | 3         | 18.75      |
|                             | No time                       | 3         | 18.75      |
|                             | Not comfortable asking        | 2         | 12.50      |
|                             | No available tutor            | 2         | 12.50      |
|                             | Tutoring is expensive         | 2         | 12.50      |
| Preferred session time      | Weekends                      | 10        | 62.50      |
|                             | After school                  | 8         | 50.00      |
|                             | Afternoon after morning class | 2         | 12.50      |
|                             | Lunch break                   | 1         | 6.25       |
| Preferred format            | Small group (2–5 learners)    | 7         | 43.75      |
|                             | Either format                 | 7         | 43.75      |
|                             | One-on-one                    | 2         | 12.50      |
| Sessions needed per topic   | 2–3 sessions                  | 15        | 93.75      |
|                             | 4 or more sessions            | 1         | 6.25       |
| Pairing preference          | Matched automatically         | 8         | 50.00      |
|                             | Both are fine                 | 5         | 31.25      |
|                             | Choose own tutor              | 4         | 25.00      |
| Matching factors            | Topic                         | 12        | 75.00      |
|                             | Subject                       | 9         | 56.25      |
|                             | Schedule                      | 7         | 43.75      |
|                             | Grade level                   | 6         | 37.50      |
| Willing to tutor others     | Yes                           | 11        | 68.75      |
|                             | Maybe                         | 5         | 31.25      |

*Note: Items that allow more than one answer may total more than 100%.*

As shown in Table 10, Mathematics (56.25%) and Science (43.75%) were the subjects learners found most difficult. Shyness or lack of confidence (56.25%) and fear of being judged (43.75%) were the most common barriers to asking for help, which supports the double-blind anonymous IDs adopted in the design. Half of the learners (50.00%) preferred to be matched automatically, and topic (75.00%) and subject (56.25%) were the factors they most wanted the matching to consider, which informed the weighted criteria of the tutor matching module in Section 4.2. Eleven learners (68.75%) were willing to tutor others, which indicates a ready pool of Student Tutors. Table 11 presents the themes drawn from the teachers' open-ended responses.

***Table 11:** Themes from the teachers' open-ended responses* 

| Theme                             | Teachers | Representative statement                                     |
| --------------------------------- | -------- | ------------------------------------------------------------ |
| Learner reluctance and attitude   | 2 of 2   | “attitude, lack of focus” (TR-02)                            |
| Challenges in ARAL Program        | 1 of 2   | “Enough time to prepare the materials and the time to implement it since the school adapts the shifting of classes in other grade levels” (TR-01) |
| Support for a digital system      | 2 of 2   | “It is a good platform to have a system in implementing the ARAL program in our school.” (TR-01) |
| Access and adoption challenges    | 2 of 2   | “Innovation always comes with many challenges, such as resistance, and we expect these  as part of the process” (TR-02) |
| Need for orientation and guidance | 2 of 2   | “Orientation, guide, monitoring” (TR-02)                     |

*Note: TR-01 and TR-02 are codes assigned to the two teacher respondents, in order of response, to keep their identities confidential.*

As presented in Table 11, both teachers supported a digital system for organizing tutoring, while pointing to learner reluctance, limited internet access and device availability, and the need for orientation and monitoring. These themes match the barriers the learners reported in Table 10 and the requirement for a lightweight, browser-based platform.

To ensure that every module directly addresses an operational gap identified at Taysan Resettlement Integrated School during the needs assessment, Table 12  maps the baseline problems to the derived system requirements and the corresponding Katuwang modules.

***Table 12\.** Traceability of identified needs to system requirements and Katuwang modules*

| Problem code | Identified baseline need                                     | Evidence from the needs assessment                           | Requirement code | Derived system requirement                                   | Implemented module                             |
| ------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ---------------- | ------------------------------------------------------------ | ---------------------------------------------- |
| P1           | Informal peer tutoring lacked structured scheduling, roster tracking, and session status tracking. | 14 of 16 learners (87.50%) sought help informally from classmates; both teachers tracked progress through manual or paper-based records; teachers rated being informed of scheduled sessions at WM 5.00. | FR-01            | The system shall allow tutors to create classes with defined capacities and schedules and allow learners to enroll. | Session Management Module                      |
| P2           | Learners had difficulty identifying qualified peer tutors available for specific subjects and topics. | 3 of 16 learners did not know whom to ask and 2 reported no available tutor; 8 of 16 (50.00%) preferred automatic matching, citing topic (75.00%), subject (56.25%), and schedule (43.75%) as matching factors. | FR-02            | The system shall rank available classes and tutors using weighted subject, topic, certification, schedule, and grade criteria. | Tutor Matching Module                          |
| P3           | Unverified peer tutors could teach topics without prior competency screening. | One teacher listed subject knowledge and specific topic expertise as factors in pairing a learner with a tutor. | FR-03            | The system shall administer automated topic-certification quizzes before enabling tutors to offer certified sessions. | Assessment Module                              |
| P4           | Teacher Administrators lacked diagnostic visibility into pre- and post-session learning gains. | Both teachers monitored progress through manual records and assessment results, both wanted to see learner progress or improvement, and they rated reports and charts at WM 4.50. | FR-04            | The system shall administer identical pre-tests and post-tests per session and compute learner score gains. | Assessment and Analytics Modules               |
| P5           | Students experienced hesitation seeking peer help due to social stigma and lacked instant platform guidance. | Shyness or lack of confidence, 9 of 16 learners (56.25%); fear of being judged, 7 of 16 (43.75%); both teachers cited the same reasons and asked for a step-by-step guide or orientation. | FR-05 / NFR-01   | The system shall enforce double-blind anonymous identifiers under RA 10173 and provide an automated FAQ/navigation assistant. | User Management, Security, and Chatbot Modules |

As shown in Table 12, every core feature in Katuwang traces directly to an observed coordination, verification, or privacy need at the host school. This alignment confirms that the developed platform addresses the operational constraints established in Chapter 1 rather than introducing ungrounded functionality.

### **4.1.1 System Architecture**

Figure 3 presents the overall system architecture of Katuwang, illustrating how client requests traverse the security checkpoint, presentation interface, application logic, and relational data store.

***Figure 3\.** System architecture diagram of Katuwang*

*![][image1]*

As illustrated in Figure 3, Katuwang implements a modular monolith architecture built on Next.js 16\. Every incoming request from an Administrator, Student Tutor, or Student Learner first passes through an edge middleware checkpoint that inspects the JSON Web Token (JWT) session issued by NextAuth.js and redirects unauthorized role requests before application handlers execute. Validated requests proceed to the presentation layer, which combines server-rendered pages and interactive client components separated into distinct role portals (/admin, /tutor, and /learner). Business logic resides in the application layer as RESTful API route handlers organized by domain (authentication, learner, tutor, admin, assessment, notifications, and analytics). The data layer consists of a MySQL/MariaDB relational database accessed exclusively through the Prisma 7 Object-Relational Mapper (ORM), which enforces schema types and referential integrity.

 	A modular monolith was retained over a distributed microservices architecture because Katuwang serves a single school with a bounded number of concurrent users and is maintained by a small student development team. Deploying a single cohesive application eliminates inter-service network latency, service discovery overhead, and distributed transaction complexity while preserving strict internal module boundaries for independent testing.

### **4.1.2 Process and Data Models**

To represent how information enters, moves through, and exits the platform across user roles, the researchers modeled Katuwang using structured process and behavioral diagrams. Figure 4 presents the context diagram defining the external entities that interact with the Katuwang system boundary.

***Figure 4\.** Context diagram of Katuwang*

 	As shown in Figure 4, Katuwang exchanges distinct data flows with its three external entities: Student Learners submit registration details, match requests, enrollments, assessment responses, and abuse reports while receiving ranked class recommendations and diagnostic scores; Student Tutors submit class schedules, certification attempts, and session tests while receiving roster updates and certification outcomes; and Administrators supply subject catalogues, question banks, and moderation decisions while receiving audit logs and platform analytics. Figure 5 decomposes these interactions into the major internal processes and data stores of the Level 1 Data Flow Diagram.

***Figure 5\.** Level 1 data flow diagram of Katuwang* 

Tracing a complete primary transaction in Figure 5 demonstrates how the processes interact: when a Student Learner submits a tutoring match request to Process 3.0 (Tutor Matching), the process retrieves active classes and tutor certification records from the Classes and Certifications data stores, computes weighted compatibility scores, and returns ranked matches to the learner. Once the learner confirms enrollment in Process 2.0 (Session Management), the enrollment record is written to the Enrollments store, which subsequently feeds Process 4.0 (Assessment Processing) upon session completion and Process 6.0 (Analytics Aggregation) for administrative reporting. Figure 6 complements this data-centric view by illustrating the functional permissions available to each actor in the system use case diagram.

***Figure 6\.** Use case diagram of Katuwang*

***![][image2]***

 	Figure 6 confirms the strict separation of actor responsibilities across the platform. Administrative use cases such as catalogue management, question-bank authoring, account approval, and audit log inspection remain isolated from student-facing use cases, ensuring that operational governance and peer tutoring workflows do not overlap. 

### **4.1.3 Database Design**

 	The Katuwang relational database comprises 39 entities normalized to the third normal form (3NF). Repeating groups were eliminated through dedicated junction and child tables such as storing selected class topics as atomic rows in a class topics table and abuse-report violation selections in a report violations table preventing insertion, update, and deletion anomalies. Figure 7 illustrates the entity-relationship diagram (ERD) of the implemented database in Crow's Foot notation.

***Figure 7\.** Entity-relationship diagram of Katuwang in Crow's Foot notation*

*![][image3]*

 	As depicted in Figure 7, the users entity serves as the central identity table, linked through one-to-many and many-to-many relationships to classes, enrollments, session assessments, topic certifications, chatbot logs, and moderation audit logs. Table 13 presents an extract of the data dictionary for the core tables referenced in this chapter, namely users, tutor\_classes, class\_sessions, and class\_enrollments, showing the data type and length, constraints, and a sample value of their primary fields. 

***Table 13\.** Data dictionary extract of core entities* 

| Table name         | Field name  | Data type and length | Constraints                         | Sample value            |
| ------------------ | ----------- | -------------------- | ----------------------------------- | ----------------------- |
| users              | anonymousId | VARCHAR(191)         | UNIQUE, NOT NULL                    | STU-0114                |
| users              | role        | ENUM                 | NOT NULL                            | STUDENT\_LEARNER        |
| users              | password    | VARCHAR(191)         | NOT NULL (60-character bcrypt hash) | \$2b\$12\$K3f...        |
| users              | gradeLevel  | ENUM                 | NOT NULL                            | GRADE\_9                |
| users              | status      | ENUM                 | NOT NULL, DEFAULT 'ACTIVE'          | ACTIVE                  |
| tutor\_classes     | code        | VARCHAR(191)         | UNIQUE, NOT NULL                    | C-0027                  |
| tutor\_classes     | subject     | VARCHAR(191)         | NOT NULL (subject slug)             | MATH                    |
| tutor\_classes     | maxStudents | INT                  | NOT NULL, DEFAULT 1                 | 1                       |
| class\_sessions    | scheduledAt | DATETIME(3)          | NOT NULL                            | 2026-10-05 15:30:00.000 |
| class\_sessions    | status      | ENUM                 | NOT NULL, DEFAULT 'SCHEDULED'       | SCHEDULED               |
| class\_enrollments | id          | VARCHAR(191)         | PRIMARY KEY                         | clx9a2a...              |
| class\_enrollments | classId     | VARCHAR(191)         | NOT NULL, FK, UNIQUE with learnerId | clx9a2b...              |
| class\_enrollments | learnerId   | VARCHAR(191)         | NOT NULL, FK, UNIQUE with classId   | clx9a2c...              |

As documented in Table 13, no peer-accessible table exposes a learner's or tutor's real name or personal contact information. Upon registration, the database assigns each account a sequential anonymous identifier (STU-XXXX for learners and TUT-XXXX for tutors) backed by an atomically incremented counter table that prevents race-condition collisions during concurrent sign-ups. Peer-facing API queries select only the internal primary key and anonymous identifier, operationalizing the double-blind privacy requirement under Republic Act No. 10173 (Data Privacy Act of 2012).

### **4.1.4 User Management Module**

 	The User Management module governs account registration, authentication, profile updates, and account moderation across all three roles. Figure 8 presents the learner registration interface of the User Management module.

***Figure 8\.** Learner registration form with privacy policy consent*

|      |
| :--- |

 

|      |
| :--- |

 	To create an account in Figure 8, a prospective learner or tutor selects their role and enters their legal name, email address, grade level, section, password, and an optional recovery email, then checks the mandatory Data Privacy Policy consent box. Upon submission, the system validates input completeness, hashes the password using bcrypt with a cost factor of 12, generates the sequential anonymous identifier, and creates the user record in either ACTIVE or PENDING status depending on the administrator's approval policy. Figure 9 illustrates the authentication screen and subsequent role-based portal redirection.

***Figure 9\.** Login interface and role-based portal redirection*

| Successful Login Auth![][image4] Learner Portal ![][image5] Tutor Portal![][image6] Admin Portal ![][image7] |
| :----------------------------------------------------------- |

In Figure 9, a registered user submits their email address and password to authenticate. NextAuth.js verifies the credentials against the stored bcrypt hash and issues a signed JWT session containing the user's role and account status, after which the edge middleware automatically routes the user to the Administrator, Student Tutor, or Student Learner dashboard. Authenticated students may update their own grade level and section in their profile settings, whereas changes to legal names or email addresses require administrator intervention so the assigned anonymous identifier remains a permanent, tamper-resistant reference. Users who forget their credentials can request a password reset link backed by a single-use, time-expiring SHA-256 token.

### **4.1.5 Session Management Module**

 	The Session Management module enables Student Tutors to organize tutoring classes and schedules while allowing Student Learners to browse and enroll in open sessions. Figure 10 displays the tutor class creation and session scheduling interface.

***Figure 10\.** Tutor class creation and session scheduling interface*

| ![][image8] |
| :---------- |

 

| ![][image9]![][image10] |
| :---------------------- |

 	As shown in Figure 10, a Student Tutor initiates a class by specifying the academic subject, optional target grade level, one or more covered topics, maximum learner capacity, and at least one future meeting date, start time, and duration. Setting the capacity to one configures a one-on-one tutoring class, whereas a capacity greater than one establishes a small-group class, fulfilling both tutoring modalities defined in Section 1.4. Once saved, the system assigns a unique class code (such as C-0027) and publishes the class to eligible learners. Figure 11 presents the learner-facing class browsing and enrollment screen.

***Figure 11\.** Learner class browsing and enrollment confirmation interface*

| ![][image11]![][image12] |
| :----------------------- |

 	In Figure 11, a Student Learner filters published classes by subject or topic and selects an open class to enroll. Before confirming the enrollment, the system verifies that the learner is not already enrolled and that current enrollment remains below maximum capacity, recording a timestamped enrollment entry and decrementing available seats. Each scheduled meeting progresses through SCHEDULED, COMPLETED, or CANCELLED states; marking a session COMPLETED automatically unlocks the session post-test for enrolled learners. Administrators retain the authority to suspend classes that violate school guidelines, with a built-in appeal workflow for tutor review.

### **4.1.6 Assessment Module**

 	The Assessment module supports two distinct evaluation mechanisms: topic-certification quizzes that verify tutor readiness and paired session pre-tests and post-tests that measure learner progress. Figure 12 shows the tutor topic-certification quiz interface and automated scoring result.

***Figure 12\.** Tutor topic-certification assessment and outcome screen*

| ![][image13]![][image14] |
| :----------------------- |

 	As depicted in Figure 12, a Student Tutor selects a subject and topic to take a multiple-choice qualification quiz, timed only when the administrator sets a time limit,  drawn from the administrator-curated question bank. Upon submission, the system automatically grades the responses against the active passing threshold and records the status as CERTIFIED or FAILED. When the administrator enables mandatory certification enforcement, only tutors holding a CERTIFIED status for a given topic may publish classes covering that topic. Figure 13 illustrates the paired pre-test and post-test interface used by learners around individual tutoring sessions.

***Figure 13\.** Learner session pre-test and post-test score-gain view from admin*

| ![][image15] |
| :----------- |

 	In Figure 13, an enrolled Student Learner completes the tutor-authored diagnostic assessment prior to the scheduled session (pre-test) and completes the identical question set after the tutor marks the session COMPLETED (post-test). By comparing both attempts on the same instrument, Katuwang calculates the individual and per-question score gain, providing learners, tutors, and administrators with objective feedback on instructional effectiveness. Consistent with Section 1.4, these diagnostics are formative and do not issue formal academic grades.

### **4.1.7 Security and Access Control**

 	Platform security is enforced through Role-Based Access Control (RBAC) across two defensive layers: edge middleware route interception and server-side session and role verification inside every API route handler. Table 14 summarizes the permissions granted to each role across Katuwang's core functions.

***Table 14\.** Role and privilege matrix of the developed system* 

| System function                                | Super Administrator | Administrator                         | Student Tutor           | Student Learner                |
| ---------------------------------------------- | ------------------- | ------------------------------------- | ----------------------- | ------------------------------ |
| Self-register an account                       | No (seeded)         | No (created by a Super Administrator) | Yes                     | Yes                            |
| Browse and enroll in classes                   | No                  | No                                    | No                      | Yes                            |
| Create and manage own classes and sessions     | No                  | No                                    | Yes                     | No                             |
| Take topic-certification quizzes               | No                  | No                                    | Yes                     | No                             |
| Build session pre-test and post-test questions | No                  | No                                    | Yes                     | No                             |
| Take session pre-tests and post-tests          | No                  | No                                    | No                      | Yes                            |
| Use the chatbot assistant                      | No                  | No                                    | Yes                     | Yes                            |
| File an abuse report                           | No                  | No                                    | Yes (against a learner) | Yes (against a tutor or class) |
| Review and resolve abuse reports               | Yes                 | Yes                                   | No                      | No                             |
| Approve or decline new registrations           | Yes                 | Yes                                   | No                      | No                             |
| Suspend or ban an account or class             | Yes                 | Yes                                   | No                      | No                             |
| Manage subject and topic catalog               | Yes                 | Yes                                   | No                      | No                             |
| Author subject-wide question-bank items        | Yes                 | Yes                                   | No                      | No                             |
| View platform-wide analytics dashboard         | Yes                 | Yes                                   | No                      | No                             |
| Manage administrator accounts                  | Yes                 | No                                    | No                      | No                             |
| View moderation audit log                      | Yes                 | No                                    | No                      | No                             |

 	As detailed in Table 14, privileges follow the principle of least privilege so that no user role can invoke administrative or cross-portal actions. Credential protection relies on bcrypt adaptive hashing with a cost factor of 12 and per-user salts across registration, password updates, and password resets, mitigating precomputed rainbow-table and brute-force attacks (Grassi et al., 2017). Login attempts against non-existent email addresses execute a constant-time comparison against a dummy hash so response latency cannot be exploited for account enumeration (Hu et al., 2018; Servos & Osborn, 2017). Furthermore, every administrative moderation action is recorded in an immutable audit log capturing the actor, action type, target entity, and timestamp, while data collection is strictly restricted to essential academic fields, and the only file upload is a profile picture handled by UploadThing, aligning with data-minimization standards for minor learners under Republic Act No. 10173 (Garcia et al., 2025).

### **4.1.8 Business Rules**

 	Beyond standard record management, Katuwang enforces domain-specific validation and state-transition rules at the application layer to maintain data integrity across tutoring workflows. Table 15 documents the core business rules implemented in the system alongside concrete operational examples.

***Table 15\.** Selected business rules of the developed system*

| Rule name                       | Operational rule definition                                  | Worked operational example                                   |
| ------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Anonymous ID assignment         | Each newly registered account receives a sequential, atomically incremented identifier formatted as PREFIX-XXXX (zero-padded to four digits). | The 114th registered learner is automatically assigned STU-0114. |
| Session-topic consistency       | Every scheduled session topic must belong to the subset of topics declared in its parent class. | A class configured for Linear Equations and Quadratic Equations rejects a session scheduled on Word Problems. |
| Certification gate enforcement  | When certification enforcement is active, a tutor may only schedule sessions on topics for which they hold a CERTIFIED record. | A tutor certified solely in Linear Equations is blocked from creating a Quadratic Equations session while the gate is enabled. |
| Future-dated session validation | All newly created session timestamps must occur strictly after the server timestamp at submission. | A class creation request containing a past date and time is rejected prior to database persistence. |
| Enrollment capacity ceiling     | A class automatically closes to new enrollments once active enrollments equal its declared student capacity. | A one-on-one class (capacity of 1\) blocks subsequent enrollment requests immediately after its first learner enrolls. |
| Pre-test and post-test pairing  | Each session uses one diagnostic test; a learner may submit at most one pre-test and one post-test, and the post-test opens only when the tutor posts it, which also closes the pre-test. | A learner attempting to open a post-test before the tutor has posted it is denied access. |

 	As summarized in Table 15, enforcing these rules in server-side route handlers ensures that invalid states such as overbooked classes, uncertified instruction, or premature post-test submissions cannot occur even if client-side controls are bypassed.

## **4.2 Tutor Matching Module**

 	In response to Objective 2, the researchers implemented tutor matching using a deterministic weighted scoring algorithm rather than machine-learning or collaborative-filtering models. Because a newly deployed single-school platform lacks historical interaction datasets for model training and requires transparent ranking criteria that school administrators can audit, a rule-weighted approach provides predictable and explainable recommendations.
 	
 	When a Student Learner submits a match request specifying a subject, one or more topics, and optional preferences for grade level, day-and-time availability, and one-on-one or group format, Katuwang first applies hard eligibility filters. Candidate classes must belong to the requested subject, be published and in SCHEDULED status, retain at least one open seat, include at least one upcoming meeting, match the requested class format, and cover at least one requested topic. Surviving candidate classes are then scored using the criteria in Table 16\. 

***Table 16\.** Weighted scoring criteria of the tutor matching algorithm*

| Criterion             | Point weight              | Scoring basis                                                |
| --------------------- | ------------------------- | ------------------------------------------------------------ |
| Topic match           | 10.00 points per topic    | Awarded for each requested topic covered by the candidate class. |
| Certified topic bonus | 5.00 points per topic     | Awarded for each matched topic in which the tutor holds a CERTIFIED status. |
| Schedule fit          | 0.00 to 6.00 points       | 6.00 points multiplied by the share of the class's upcoming sessions that fall within the learner's preferred day and time slots. |
| Grade-level fit       | 6.00 / 3.00 / 2.00 / 0.00 | 6.00 for an exact grade match, 3.00 for one grade level apart, 2.00 for classes open to all grades, and 0.00 otherwise. |
| Soonness tiebreaker   | 0.00 to 2.00 points       | 2.00 points if the next session occurs today, decaying linearly to 0.00 over a 14-day window. |

 	The total compatibility score S for a candidate class is computed as S \= (10 × T\_m) \+ (5 × T\_c) \+ (6 × F\_s / U) \+ G \+ R, where T\_m denotes the count of matched topics, T\_c denotes the count of certified matched topics, F\_s denotes the count of the class's upcoming sessions that fall within the learner's preferred schedule slots, U denotes the total count of the class's upcoming sessions, G denotes the grade-level alignment points, and R denotes the soonness tiebreaker computed as R \= 2 × (1 − d / 14\) for d days until the next session (0 ≤ d ≤ 14, and 0 otherwise). Candidate classes are ranked in descending order of S, with ties resolved in favor of the earlier upcoming session. Table 17 illustrates a complete worked computation for a Grade 9 learner requesting Mathematics tutoring on Linear Equations and Quadratic Equations for Tuesday from 3:00 p.m. to 4:00 p.m., evaluated against a Grade 9 tutor certified in Linear Equations whose next session occurs on Tuesday at 3:30 p.m., three days after the request, and whose second upcoming session falls outside the learner's preferred slot. 

***Table 17\.** Worked computation of a tutor matching score*

| Score component       | Calculation expression                                      | Points earned |
| --------------------- | ----------------------------------------------------------- | ------------- |
| Topic match           | 2 matched topics × 10.00                                    | 20.00         |
| Certified topic bonus | 1 certified matched topic × 5.00                            | 5.00          |
| Schedule fit          | 6.00 × (1 of 2 upcoming sessions within the preferred slot) | 3.00          |
| Grade-level fit       | Exact grade match (Grade 9 \= Grade 9\)                     | 6.00          |
| Soonness tiebreaker   | 2 × (1 − 3 / 14\)                                           | 1.57          |
| **Total match score** | **20.00 \+ 5.00 \+ 3.00 \+ 6.00 \+ 1.57**                   | **35.57**     |

 	As verified in Table 17, the candidate class achieves a total compatibility score of 35.57 points. Figure 14 presents the resulting ranked match interface displayed to the learner.

**Figure 14\.** Ranked tutor and class match results returned to a learner

| ![][image16] |
| :----------- |

 	In Figure 14, the learner inspects the ranked class cards alongside explicit match indicators (such as matched topics, tutor certification badges, and schedule alignment) and enrolls directly in their preferred option. When no existing class satisfies the learner's criteria, the learner can submit an open or tutor-directed topic request specifying their subject, topics, grade level, and preferred format; once a qualified tutor accepts the request, Katuwang automatically provisions the class and enrolls the learner. This dual mechanism resolves the peer-tutor discovery bottleneck noted by Shan (2024) while preventing unfulfilled learner requests.

## **4.3 Chatbot Assistant Module**

 	In response to Objective 3, the researchers developed an embedded chatbot assistant powered by a deterministic, rule-based intent classifier rather than a generative large language model, adhering to the delimitation in Section 1.4 against open-ended conversational generation. Incoming user messages are normalized, tokenized, and evaluated against 35 role-aware navigation intents and a 26-entry frequently asked questions (FAQ) knowledge base using keyword, synonym, and regular-expression pattern matching with typo tolerance and a length-normalized confidence threshold. Figure 15 illustrates the chatbot widget answering a platform privacy and navigation inquiry.

***Figure 15\.** Chatbot assistant widget answering a navigation and privacy inquiry*

| ![][image17]![][image18] |
| :----------------------- |

 	As shown in Figure 15, when a user submits a platform question such as asking why tutors' real names are hidden, the keyword classifier matches the query to the privacy entry of the FAQ knowledge base and returns an immediate predefined answer explaining Katuwang's double-blind anonymity policy under Republic Act No. 10173, under which peers see only each other's anonymous IDs (STU-\#\#\#\# or TUT-\#\#\#\#). Navigation questions, by contrast, are answered with role-specific deep links to the relevant portal page. In addition to static guidance, the assistant supports interactive class discovery for learners, as shown in Figure 16\.

***Figure 16\.** Chatbot assistant recommending live tutoring classes*

| ![][image19] |
| :----------- |

 	In Figure 16, when a Student Learner asks for tutoring help on a specific subject or topic inside the chat widget, the intent classifier extracts the academic entities and invokes the same weighted matching engine described in Section 4.2 to surface live, open classes directly inside the conversation thread. Queries falling below the confidence threshold trigger a safe fallback message rather than an inaccurate guess and are logged with normalized wording so administrators can expand the FAQ knowledge base based on actual user demand.

## **4.4 Analytics Dashboard Module**

 	In response to Objective 4, the researchers implemented a descriptive analytics dashboard accessible exclusively to the Administrator role. Consistent with Section 1.4, the module reports aggregated operational metrics without predictive modeling or automated data mining. Figure 17 presents the administrator analytics dashboard interface.

***Figure 17\.** Administrator analytics dashboard displaying operational metrics*

| ![][image20] ![][image21]![][image22] |
| :------------------------------------ |

 	As illustrated in Figure 17, the dashboard consolidates platform activity into seven charts: registered users by role, by grade level, and by account status; tutoring classes by academic subject and by lifecycle status; tutor topic certifications by status; and a daily enrollment trend that covers the last 30 days by default and is zero-filled for inactive dates to preserve chronological continuity. Each chart can be filtered by period, and where applicable by role, grade level, or subject. These visualizations enable TRIS administrators to monitor subject demand, verify tutor readiness pipelines, and track student participation trends over time.

## **4.5 Evaluation of the Developed System**

 	In response to Objective 5, Katuwang was verified through multi-level software testing and structured for stakeholder quality evaluation using the ISO/IEC 25010:2023 product quality model declared in Section 3.3.

### **4.5.1 Testing Results**

 	To verify functional correctness and input validation prior to school deployment, the development team executed an automated test suite built with Vitest covering Katuwang's core library engines (the weighted matching algorithm, sequential anonymous ID generator, chatbot intent classifier, and schema validators) as well as all API route handlers across the six functional modules. Each route suite tested normal execution paths, malformed input rejections, authentication checks, role-authorization boundaries, and business-rule constraints. Table 18 summarizes the automated unit and API-integration test results by module area.

***Table 18\.** Automated unit and API-integration test suite results by module area*

| Module area                                                 | Test files | Test cases | Passed    | Failed | Skipped | Pass rate   |
| :---------------------------------------------------------- | :--------- | :--------- | :-------- | :----- | :------ | :---------- |
| Core library functions (matching, IDs, chatbot, validation) | 98         | 892        | 892       | 0      | 0       | 100.00%     |
| Administrator API routes                                    | 38         | 343        | 343       | 0      | 0       | 100.00%     |
| Student Tutor API routes                                    | 26         | 281        | 281       | 0      | 0       | 100.00%     |
| Student Learner API routes                                  | 13         | 116        | 116       | 0      | 0       | 100.00%     |
| Shared and general API routes                               | 16         | 152        | 152       | 0      | 0       | 100.00%     |
| Authentication and registration API routes                  | 7          | 91         | 91        | 0      | 0       | 100.00%     |
| User interface components and pages                         | 30         | 145        | 145       | 0      | 0       | 100.00%     |
| Data-seeding and question-bank scripts                      | 10         | 48         | 48        | 0      | 0       | 100.00%     |
| **Total**                                                   | **238**    | **2,068**  | **2,068** | **0**  | **0**   | **100.00%** |

As reported in Table 18, all 2,068 test cases across 238 test files passed with zero failures, a 100.00 percent pass rate that exceeds the 90.00 percent course testing benchmark. This includes the 107 integration tests that execute against a live MariaDB database. These were run one file at a time on empty, dedicated test databases, because several of them share catalog data and fail unpredictably when run in parallel on one database.

***Table 19\.** Summary of test execution across all four testing levels*

| Testing level                                                | Cases executed | Passed    | Failed | Pass rate  |
| :----------------------------------------------------------- | :------------- | :-------- | :----- | :--------- |
| Unit testing (core libraries, interface components, and scripts) | 978            | 978       | 0      | 100.00%    |
| Integration testing: API route handlers (database mocked)    | 983            | 983       | 0      | 100.00%    |
| Integration testing: live MariaDB database                   | 107            | 107       | 0      | 100.00%    |
| System testing (end-to-end workflows)                        | 37             | 37        | 0      | 100.00%    |
| User acceptance testing (35 TRIS end users)                  | 12             | 11        | 1      | 91.67%     |
| **Total**                                                    | **2,117**      | **2,116** | **1**  | **99.95%** |

Unit and integration counts are from the Vitest run of December 8, 2026 on the fix/bug-batch-2026-12-07 branch: 978 unit cases, 983 API-route integration cases, and 107 integration cases run against a live MariaDB database, for 2,068 cases in total. The live-database cases were run one file at a time on empty, dedicated test databases. System testing ran 37 end-to-end browser cases on the same commit. UAT counts are taken from the UAT sign-off form of the session at the TRIS computer laboratory: 11 of 12 scenarios passed on the first run (91.67%), and the one failed scenario (UAT-01, concurrent registrations from the school's single public IP address triggering the registration rate limiter) passed on retest after the limit was recalibrated (12 of 12, 100.00%).

***Table 20\.** Summary of defects by severity and disposition*

| Severity level | Found | Resolved | Deferred | Disposition of deferred items                                |
| -------------- | ----- | -------- | -------- | ------------------------------------------------------------ |
| Critical       | 0     | 0        | 0        | None                                                         |
| Major          | 1     | 1        | 0        | None (UAT-01, the registration rate limit, was resolved and retested before UAT sign-off) |
| Minor          | 0     | 0        | 0        | None                                                         |
| Total          | 1     | 1        | 0        | Complete test case logs and revision records appear in the Appendices. |

As documented in Tables 19 and 20, separating defect disposition by severity confirms that no critical or major functional defects remained unresolved following verification testing.

### **4.5.2 Evaluation Results**

 	Following hands-on system walkthroughs, evaluators external to the development team assessed Katuwang using two questionnaires anchored on the ISO/IEC 25010:2023 product quality model declared in Section 3.3: a 30-item evaluation form answered by information technology practitioners, and a 26-item end-user evaluation form written in plain language for Student Learners, Student Tutors, and administrators or teachers-in-charge. Consistent with the study's scope boundaries, both instruments covered six quality characteristics: Functional Suitability, Performance Efficiency, Interaction Capability, Reliability, Flexibility, and Security. The remaining three characteristics defined in ISO/IEC 25010:2023, namely Compatibility, Maintainability, and Safety, were excluded because Katuwang operates as a standalone web platform without third-party data exchange, is evaluated at the operational level rather than through source-code maintenance audits, and controls no physical or safety-critical hardware. Table 21 presents the distribution of the evaluators.

 ***Table 21\.** Distribution of external system evaluators*

| Instrument               | Evaluator group                             | Frequency (n) | Percentage |
| ------------------------ | ------------------------------------------- | ------------- | ---------- |
| Evaluation form          | Junior programmers                          | 4             | 57.14%     |
|                          | ICTO programmers                            | 2             | 28.57%     |
|                          | Programmer                                  | 1             | 14.29%     |
|                          | Subtotal                                    | 7             | 100.00%    |
| End-user evaluation form | Student Learners (TRIS)                     | 15            | 42.86%     |
|                          | Student Tutors (TRIS)                       | 15            | 42.86%     |
|                          | Administrators or teachers-in-charge (TRIS) | 5             | 14.29%     |
|                          | Subtotal                                    | 35            | 100.00%    |

 	As shown in Table 21, seven information technology practitioners answered the evaluation form on November 16 and November 24, 2026, and 35 end users answered the end-user evaluation form on December 4 and 5, 2026\. The practitioners were included to judge all six quality characteristics, including Performance Efficiency, Reliability, Security, and Flexibility, which end users cannot fully observe, while the Student Learners, Student Tutors, and administrators or teachers-in-charge were included as the primary users of the learner, tutor, and administrator portals. Responses to both instruments were weighted from 5 (Strongly Agree) to 1 (Strongly Disagree) and interpreted using the five-point scale declared in Section 3.3 and reproduced in Table 22\.

 ***Table 22\.** Five-point evaluation scale, range of means, and verbal interpretation*

| Scale weight | Range of weighted means | Verbal interpretation      | Operational meaning in this study                            |
| :----------- | :---------------------- | :------------------------- | :----------------------------------------------------------- |
| 5            | 4.50 – 5.00             | Strongly Agree (Excellent) | The quality characteristic is fully satisfied with no observed deficiency. |
| 4            | 3.50 – 4.49             | Agree (Very Satisfactory)  | The quality characteristic is satisfied with minor room for improvement. |
| 3            | 2.50 – 3.49             | Neutral (Satisfactory)     | The quality characteristic is met at an acceptable baseline level. |
| 2            | 1.50 – 2.49             | Disagree (Fair)            | The quality characteristic is partially met and requires revision. |
| 1            | 1.00 – 1.49             | Strongly Disagree (Poor)   | The quality characteristic is not met.                       |

 	The weighted mean (WM) for each quality characteristic was calculated using the formula WM \= Σ(f × w) / n, where f denotes the frequency of responses per rating level, w denotes the corresponding scale weight from Table 22, and n denotes the total number of responses to the characteristic's indicators. Table 23 demonstrates the computation for Functional Suitability on the evaluation form, whose five indicators rated by seven evaluators produced 35 responses. 

***Table 23\.** Worked weighted-mean computation format for one quality characteristic*

| Rating level      | Weight (w) | Frequency (f) | Product (f × w) |
| ----------------- | ---------- | ------------- | --------------- |
| Strongly Agree    | 5          | 10            | 50              |
| Agree             | 4          | 24            | 96              |
| Neutral           | 3          | 1             | 3               |
| Disagree          | 2          | 0             | 0               |
| Strongly Disagree | 1          | 0             | 0               |
| Total             | —          | 35            | 149             |

 	Applying the computation procedure in Table 23 to every characteristic of both instruments yields the quality profile summarized in Table 24\.

***Table 24\.** Summary of ISO/IEC 25010:2023 evaluation results by quality characteristic*

| Quality characteristic | Evaluation form WM (n \= 7\) | Interpretation            | End-user form WM (n \= 35\) | Interpretation            |
| ---------------------- | ---------------------------- | ------------------------- | --------------------------- | ------------------------- |
| Functional Suitability | 4.26                         | Agree (Very Satisfactory) | 3.79                        | Agree (Very Satisfactory) |
| Performance Efficiency | 4.20                         | Agree (Very Satisfactory) | 3.76                        | Agree (Very Satisfactory) |
| Interaction Capability | 3.54                         | Agree (Very Satisfactory) | 3.81                        | Agree (Very Satisfactory) |
| Reliability            | 3.77                         | Agree (Very Satisfactory) | 3.71                        | Agree (Very Satisfactory) |
| Flexibility            | 4.00                         | Agree (Very Satisfactory) | 3.86                        | Agree (Very Satisfactory) |
| Security               | 3.86                         | Agree (Very Satisfactory) | 3.77                        | Agree (Very Satisfactory) |
| Overall weighted mean  | 3.94                         | Agree (Very Satisfactory) | 3.78                        | Agree (Very Satisfactory) |

 	As summarized in Table 24, Katuwang achieved an overall weighted mean of 3.94 on the evaluation form and 3.78 on the end-user evaluation form, both interpreted as Agree (Very Satisfactory). On the evaluation form, the information technology practitioners rated Functional Suitability highest (4.26), followed by Performance Efficiency (4.20) and Flexibility (4.00). On the end-user form, Flexibility ranked highest (3.86), followed by Interaction Capability (3.81), which indicates that end users could use the platform on the phones, school computers, and laptops they had.

The two instruments differed on their lowest characteristic. The practitioners rated Interaction Capability lowest (3.54), mainly because of validation messages (3.14) and action feedback (3.43), whereas end users rated it second highest. Reliability ranked lowest on the end-user form (3.71) and second lowest on the evaluation form (3.77). Its lowest items concerned error-free operation and interruptions: working without errors, blank pages, or crashes (3.60, end-user form), avoiding duplicate records when a submission is retried (3.57, evaluation form), and finding saved records intact when returning to them (3.71, end-user form). These findings are carried into the recommendations in Section 5.3. Among the end-user groups, the administrators and teachers-in-charge gave the highest overall mean (4.19), compared with 3.72 for the Student Tutors and 3.71 for the Student Learners. Because every characteristic reached the Agree (Very Satisfactory) level on both instruments, the results indicate that Katuwang is acceptable for deployment at Taysan Resettlement Integrated School.	Table 25 presents the weighted mean of each indicator in the evaluation form.

***Table 25\. Indicator-level** results of the evaluation form (n \= 7\)*

| Characteristic         | Indicator                                                    | WM   | Interpretation |
| ---------------------- | ------------------------------------------------------------ | ---- | -------------- |
| Functional Suitability | A1. The implemented modules cover the approved peer tutoring workflow from registration to session completion. | 4.14 | Agree          |
|                        | A2. Tutor matching ranks eligible tutors according to the documented subject, topic, grade-level, and availability rules. | 4.29 | Agree          |
|                        | A3. The tutor qualification assessment accurately evaluates a tutor's knowledge and competency in their chosen subject. | 4.14 | Agree          |
|                        | A4. Learner pre-test and post-test scores agree with the answer key and scoring rules. | 4.43 | Agree          |
|                        | A5. The available functions let each authorized role complete its assigned tutoring tasks without unnecessary workarounds. | 4.29 | Agree          |
| Performance Efficiency | B1. Login and dashboard pages respond within the agreed response-time target. | 4.29 | Agree          |
|                        | B2. Tutor searches and matching results are processed and displayed efficiently. | 4.43 | Agree          |
|                        | B3. Assessment submissions are processed within the agreed response-time target. | 4.14 | Agree          |
|                        | B4. Measured CPU, memory, and database use remain within the agreed resource limits during the test. | 4.14 | Agree          |
|                        | B5. The system supports the agreed number of simultaneous users while meeting the defined performance targets. | 4.00 | Agree          |
| Interaction Capability | C1. Screen labels and instructions make the purpose of each main function clear. | 3.86 | Agree          |
|                        | C2. The navigation lets users learn how to complete the main tutoring tasks. | 3.71 | Agree          |
|                        | C3. Session and assessment controls provide clear feedback about the result of each action. | 3.43 | Neutral        |
|                        | C4. Validation messages help users correct invalid input before submission. | 3.14 | Neutral        |
|                        | C5. The interface is accessible and easy to use, with keyboard navigation and readable text contrast. | 3.57 | Agree          |
| Reliability            | D1. Repeated execution of the core tutoring workflow completes without unexpected application failures. | 3.86 | Agree          |
|                        | D2. The system remains available and accessible to users during normal operating hours. | 3.86 | Agree          |
|                        | D3. A controlled network or service interruption does not corrupt a saved session or assessment record. | 3.86 | Agree          |
|                        | D4. The system successfully restores backed-up data without losing important records. | 3.71 | Agree          |
|                        | D5. Retrying a submission after an interruption avoids creating duplicate session or assessment records. | 3.57 | Agree          |
| Security               | E1. Role and record-level access controls prevent users from viewing another user's restricted personal or assessment data. | 3.86 | Agree          |
|                        | E2. Server-side controls reject unauthorized changes to session records, assessment results, and user roles. | 3.86 | Agree          |
|                        | E3. Authentication and session controls prevent access with invalid credentials or an expired or logged-out session. | 3.86 | Agree          |
|                        | E4. Audit records identify the responsible account, action, and time for the critical events defined in the test plan. | 4.00 | Agree          |
|                        | E5. The system protects its endpoints against common security threats, such as injection attacks and repeated unauthorized login attempts. | 3.71 | Agree          |
| Flexibility            | F1. The tutoring tasks function properly across supported desktop and mobile browsers. | 4.00 | Agree          |
|                        | F2. The layout remains usable on the supported screen sizes without hiding essential controls. | 3.86 | Agree          |
|                        | F3. The application can be successfully installed and configured in the intended environment. | 4.29 | Agree          |
|                        | F4. The system can handle an increasing number of users and workloads as usage grows. | 3.71 | Agree          |
|                        | F5. The system can be transferred to another environment without losing important data or affecting its core functionalities. | 4.14 | Agree          |

As shown in Table 25, 28 of the 30 indicators were rated Agree and two were rated Neutral. The highest-rated indicators were the agreement of pre-test and post-test scores with the answer key and the efficiency of tutor searches and matching results (4.43 each), followed at 4.29 each by the ranking of eligible tutors, the completion of each role's tasks without workarounds, the response time of the login and dashboard pages, and installation in the intended environment. The two Neutral indicators both concern Interaction Capability: validation messages that help users correct invalid input (3.14) and clear feedback about the result of session and assessment actions (3.43). Table 26 presents the weighted mean of each statement in the end-user evaluation form.

***Table 26\. Statement-level** results of the end-user evaluation form (n \= 35\)*

| Characteristic         | Statement                                                    | WM   | Interpretation |
| ---------------------- | ------------------------------------------------------------ | ---- | -------------- |
| Functional Suitability | 1\. Katuwang had the features I needed to do my task.        | 3.91 | Agree          |
|                        | 2\. The results I saw were correct (e.g., the right class, schedule, score, or total). | 3.83 | Agree          |
|                        | 3\. I could finish the tasks inside Katuwang without needing another app. | 3.74 | Agree          |
|                        | 4\. The chatbot gave a useful answer or pointed me to the right page. | 3.66 | Agree          |
| Performance Efficiency | 1\. Logging in and opening my dashboard was quick.           | 3.80 | Agree          |
|                        | 2\. Pages and lists loaded without long waiting.             | 3.86 | Agree          |
|                        | 3\. When I submitted something (a form, test, or class), I got the result quickly. | 3.63 | Agree          |
| Interaction Capability | 1\. I understood what Katuwang is for as soon as I started.  | 3.63 | Agree          |
|                        | 2\. I could figure out what to do without anyone explaining it to me. | 3.66 | Agree          |
|                        | 3\. The words, labels, and buttons were easy to understand.  | 3.94 | Agree          |
|                        | 4\. It was easy to find the page or feature I was looking for. | 3.91 | Agree          |
|                        | 5\. After I clicked a button, it was clear whether the action worked or not. | 3.89 | Agree          |
|                        | 6\. When I made a mistake in a form, the message told me how to fix it. | 3.83 | Agree          |
|                        | 7\. The text was easy to read and the screens looked neat and organized. | 3.80 | Agree          |
|                        | 8\. I am confident I could use Katuwang again next time without help. | 3.86 | Agree          |
| Reliability            | 1\. Katuwang worked without errors, blank pages, or crashes. | 3.60 | Agree          |
|                        | 2\. What I saved (account, enrollment, answers, class) was still there when I came back to it. | 3.71 | Agree          |
|                        | 3\. When I refreshed the page or went back, nothing was lost or doubled. | 3.83 | Agree          |
| Security               | 1\. I feel my personal information is kept private on Katuwang. | 3.66 | Agree          |
|                        | 2\. Seeing anonymous IDs (STU-/TUT-) instead of real names makes me more comfortable joining tutoring. | 3.86 | Agree          |
|                        | 3\. I could only see my own records, not other students' personal information. | 3.74 | Agree          |
|                        | 4\. Logging in and out felt secure.                          | 3.77 | Agree          |
|                        | 5\. I understood the privacy consent I agreed to when signing up. | 3.83 | Agree          |
| Flexibility            | 1\. Katuwang worked well on the device I used today.         | 3.83 | Agree          |
|                        | 2\. I could see and use all the buttons and information without zooming or scrolling sideways. | 3.89 | Agree          |
|                        | 3\. I would be able to use Katuwang on the device I have at home. | 3.86 | Agree          |

As shown in Table 26, the 35 end users agreed with all 26 statements. They rated the clarity of words, labels, and buttons highest (3.94), followed by having the features they needed and finding pages easily (3.91 each), and they reported that anonymous IDs made them more comfortable joining tutoring (3.86). The lowest-rated statement was that Katuwang worked without errors, blank pages, or crashes (3.60), followed by understanding Katuwang's purpose at first use and getting quick results after a submission (3.63 each).

### **4.5.3 Deployment Environment and Strategy**

 	To document the hardware and software stack supporting system execution and pilot deployment, Table 27 contrasts the local development and automated-testing environment with the production hosting configuration used for live school access. 

***Table 27\.** Development/testing environment and target production environment*

| Component                | Development and testing environment                          | Production deployment environment                            |
| ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Application runtime      | Next.js 16.2.12, React 19.2.4, Node.js 24.21.0               | Next.js 16.2.12 production server (next start), run together with a certificate-processing worker |
| Language and type system | TypeScript 5                                                 | TypeScript 5                                                 |
| Database engine and ORM  | MariaDB/MySQL via Prisma ORM 7.8.0 (MariaDB adapter)         | Managed MySQL-compatible cloud database via Prisma ORM 7.8.0 |
| Authentication framework | NextAuth.js 4.24.15 (JWT sessions)                           | NextAuth.js 4.24.15 (JWT sessions over HTTPS)                |
| Hosting infrastructure   | Local developer workstations (Windows 11 / Debian 13\)       | Render Web Service                                           |
| Outbound email service   | Optional local SMTP; without a configured provider, email is not sent and a notice is logged | Brevo or Resend transactional email over HTTPS               |
| Domain and TLS           | localhost (HTTP)                                             | Custom student domain (.tech / .me) with managed TLS         |
| Client devices verified  | Desktop workstation (Intel Core i5, 8 GB RAM, SSD) and Android smartphone (Snapdragon 680, 4–6 GB RAM) | TRIS computer laboratory desktops and student/teacher mobile browsers |

 	As detailed in Table 27, Katuwang runs as a persistent Next.js server process on a Render Web Service, together with a certificate-processing worker, backed by a managed MySQL-compatible cloud database. This setup removes the need to maintain a local school server and keeps the system reachable from both TRIS computer laboratory workstations and student mobile devices. Free-tier hosting sleeps after 15 minutes of inactivity, so the first request afterward can take up to a minute while the service wakes, and the certificate-processing worker also pauses until then, resuming its queued jobs on wake. Access can be kept responsive by pre-warming the service before scheduled school sessions, by an external uptime monitor that pings it at regular intervals, or by moving the same build to an always-on paid instance. That move needs no code changes, because the database and email settings are read from environment variables. 

# 