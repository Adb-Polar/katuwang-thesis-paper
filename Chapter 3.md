# **CHAPTER III**

# **MATERIALS AND METHODS**

This chapter presents the strategies, tools, and methods utilized in the development of Katuwang. It outlines the materials, the software engineering framework, and the procedures used to evaluate the system’s functionality, performance, and user acceptability. 

# **3.1 Materials**

The development and deployment of the Katuwang platform required specific technical environments for both the research team and the end-users. The development team built the system on laptops running Windows 11 and Debian 13 (Linux), which served as the primary workstations for coding, testing, and debugging. End-users accessed the platform through any desktop or mobile device with a modern web browser and a stable internet connection, with no additional software to install, consistent with the web-based nature of the system. 

## **3.1.1 Software** 

Katuwang was developed with a modern full-stack technology stack to provide a responsive, accessible, and secure peer tutoring environment for student learners, student tutors, and administrators. The software and versions used are listed in Table 1\.

The user interface was built with Next.js 16.2.12 and React 19.2.4, which provided responsive, mobile-adaptive pages for each user role. Tailwind CSS 4.3 and the DaisyUI 5 component library were used for utility-first styling and consistent interface components, and Lucide React supplied the interface icons. TypeScript 5.9 was used across the whole codebase to improve reliability, maintainability, and type safety. The charts on the administrator dashboard were drawn with Recharts 3\.

Server-side logic was handled through Next.js Route Handlers, which managed the core processes of user management, class and session scheduling, tutor matching, assessments, the chatbot assistant, and analytics. Node.js served as the server-side runtime. All incoming request data was validated against Zod 4 schemas before it reached the database.

Prisma ORM 7.8.0 served as the type-safe interface between the application and the relational database, connecting through the Prisma MariaDB driver adapter. MySQL 9.7.0 was used in the development and testing environments, while the production deployment on Render connected to a managed MySQL-compatible cloud database over an encrypted (TLS) connection. The database stored user accounts, tutoring classes and sessions, assessment records, and other system data.

Authentication and session management were implemented with NextAuth.js 4.24.15, using a credentials provider and JSON Web Token (JWT) sessions that carried each user's role for role-based access control. Passwords were hashed with bcrypt, as discussed in Section 3.1.3.1.

Two supporting services were integrated. Transactional email for account verification, password recovery, and notifications was sent through the Brevo email API, with Resend as an alternative provider and Nodemailer for local development. Profile pictures were stored through UploadThing, the only file upload the platform accepts. Automated unit and API integration tests were written and run with Vitest 4.1.11.

Git was used to track changes in the source code, and GitHub hosted the remote repository, supporting team collaboration, code backup, and version management. Google Chrome was the primary browser for development, testing, and performance profiling because of its built-in developer tools. Visual Studio Code was the main integrated development environment, and Figma was used during the design phase to create wireframes and interface prototypes for each user role. The versions in Table 1 are those in use at the end of Capstone Project 2; minor patch upgrades were applied during development for security and stability fixes.

***Table 1\.** Software Versions*

| Software           | Version                   |
| ------------------ | ------------------------- |
| Next.JS            | 16.2.12                   |
| React              | 19.2.4                    |
| TypeScript         | 5.9.3                     |
| Tailwind CSS       | 4.3.0                     |
| DaisyUI            | 5.6.13                    |
| Prisma ORM         | 7.8.0                     |
| NextAuth.js        | 4.24.15                   |
| bcrypt             | 6.0.0                     |
| Zod                | 4.4.3                     |
| Recharts           | 3.10.1                    |
| UploadThing        | 7.7.4                     |
| Nodemailer         | 7.0.13                    |
| Vitest             | 4.1.11                    |
| Git                | 2.47.3                    |
| GitHub             | 2.54.0                    |
| Visual Studio Code | 1.118                     |
| Figma              | 3.5.6                     |
| Render             | Web-Service(Cloud hosted) |

As shown in Table 1, Katuwang was built mostly on open-source frameworks and libraries, which kept software costs low for a public school deployment. Next.js, React, and TypeScript formed the core of both the user interface and the server logic. Tailwind CSS and DaisyUI handled styling, Prisma ORM and MySQL handled data storage, and NextAuth.js and bcrypt secured user accounts. Zod, Recharts, UploadThing, and Nodemailer supported input validation, dashboard charts, profile picture storage, and email, while Vitest verified the system through automated tests. Git, GitHub, Visual Studio Code, and Figma supported version control, coding, and interface design throughout development.

## **3.1.2 Hardware**

To support the development, testing, and deployment of Katuwang, specific workstation and mobile hardware were used throughout development. Because the platform follows a responsive web-based design, both workstations and mobile devices were needed for system evaluation and performance profiling, as presented in Tables 2 and 3\.

**Table 2\.** Workstation Hardware Specifications

| Component           | Minimum Specification   |
| ------------------- | ----------------------- |
| Processor           | Intel Core i5 or higher |
| Memory (RAM)        | 8 GB DDR4               |
| Storage             | 256 GB SSD              |
| Operating System    | Windows 10 or higher    |
| Internet Connection | 25 Mbps broadband/fiber |

As shown in Table 2, the workstations were used for local development, database management, and system testing. A solid-state drive was used for fast processing and smooth execution of development tools and local servers. For mobile testing, a budget-range Android device was used to evaluate system responsiveness and interface performance under real-world conditions. 

***Table 3**. Mobile Testing Hardware Specifications*

| Component        | Minimum Specification               |
| ---------------- | ----------------------------------- |
| Operating System | Android 11 (MIUI 13\)               |
| Processor        | Snapdragon 680 (Octa-core, 2.4 GHz) |
| Memory(RAM)      | 4 GB / 6 GB                         |
| Storage          | 128 GB                              |
| Display          | 6.43-inch FHD+ AMOLED, 90Hz         |

These specifications reflect the higher end of the testing environment and were used to confirm that the system performed consistently across different screen sizes and device configurations. As shown in Table 3, end-users at Taysan Resettlement Integrated School need only minimal hardware, since the system is web-based and runs on standard smartphones or desktop computers with an internet connection.

## **3.1.3 System Security and Algorithmic Design**

	Because Katuwang serves secondary students, many of them minors, its development required well-founded choices on system security and core algorithmic design. Beyond choosing a technology stack, the research team assessed specific implementation decisions that directly affect the platform's effectiveness, safety, and integrity. This section explains the reasoning behind four of these choices: a weighted scoring algorithm to match student learners with suitable peer tutors, Role-Based Access Control (RBAC) to enforce user permissions, bcrypt to secure user passwords, and a policy for generating displayed names. Each decision was made by comparing the available alternatives on relevant criteria, so that the selected approach was technically sound and proportionate to the operational scale, resource limits, and data privacy obligations of a platform serving the Taysan Resettlement Integrated School community.

### **3.1.3.1 Password Hashing Using Bcrypt** 

Password hashing is a crucial security precaution that transforms a plaintext password into an irreversible, fixed-length string of characters. Hashed passwords are much safer to store in a database than encrypted ones, since they cannot be decrypted (Grassi et al., 2017). Among the available hashing algorithms, bcrypt was chosen for Katuwang because its design is especially well suited to password security in web applications.

By adding a randomly generated salt to each password prior to hashing, bcrypt is an adaptive hashing function that stops attackers from cracking stored passwords using precomputed hash tables, also referred to as rainbow tables. More significantly, bcrypt has an adjustable cost factor that regulates the computational cost of the hashing procedure. Because the cost factor can be raised to prevent brute-force attacks, bcrypt is intrinsically future-resistant by design (Grassi et al., 2017). According to Aumasson (2024), bcrypt is far more resistant to contemporary attack vectors than general-purpose hashing functions because of its intentional slowness and salting mechanism. 

Faster hashing algorithms like MD5 and SHA-256, on the other hand, were created for data integrity verification and speed rather than password storage. Because of their computational efficiency, they are susceptible to dictionary and brute-force attacks, because modern hardware allows an attacker to try billions of guesses every second (Grassi et al., 2017). Although SHA-3 is more secure than MD5 and SHA-256, it still lacks the native adaptive cost factor and built-in salting that bcrypt offers (Dworkin et al., 2015). The 2015 Password Hashing Competition winner, Argon2, is currently regarded as the most theoretically sound choice and provides memory-hard defense against GPU-based attacks (Biryukov et al., 2016); however, for a school-based platform functioning at the scale of TRIS, it necessitates extra configuration and dependency management, which increases implementation complexity without offering much practical benefit. The comparison of these hashing algorithms is summed up in Table 4\.

***Table 4:** Comparison of Password Hashing Algorithms*

| Algorithm             | Built-in Salting | Adaptive Cost Factor |     Hashing Speed      | Brute force Resistance | Implementation Complexity | Suitability for Password Storage |
| --------------------- | :--------------: | :------------------: | :--------------------: | :--------------------: | :-----------------------: | :------------------------------: |
| MD5                   |        No        |          No          |       Very fast        |        Very low        |            Low            |         Not recommended          |
| SHA-256               |        No        |          No          |       Very fast        |          Low           |            Low            |         Not recommended          |
| SHA-3                 |        No        |          No          |          Fast          |        Moderate        |            Low            |  Acceptable with manual salting  |
| **Bcrypt (selected)** |     **Yes**      |       **Yes**        | **Intentionally slow** |        **High**        |     **Low–Moderate**      |      **Highly recommended**      |
| Argon2                |       Yes        |         Yes          |   Intentionally slow   |       Very high        |       Moderate-High       |        Highly recommended        |

As demonstrated in Table 4, bcrypt continues to be the industry standard for web applications because of its native salting, configurable cost factor, broad library support, and low implementation complexity, all of which are in line with Katuwang's technical scope and resource constraints, despite Argon2's potential advantage in fending off GPU-based attacks.

### **3.1.3.2 Role-Based Access Control for User Permissions** 

A security model called Role-Based Access Control (RBAC) limits system access according to the roles that each user is assigned. Rather than giving each user direct access to permissions, RBAC links permissions to roles. Users are then given a role that matches their role in the system. This lowers the possibility of illegal access, data breaches, and unintentional abuse of system functions by guaranteeing that users can only access features and information pertinent to their duties (Hu et al., 2018).

Katuwang has four user roles: Super Administrator, Administrator, Student Tutor, and Student Learner. Each role has its own set of permissions, enforced twice: by edge middleware on every page request, and by a session and role check inside every API route. Student learners can browse and enroll in classes, request tutoring, take session pre-tests and post-tests, and view a tutor's public profile (anonymous ID, grade level, section, certified subjects, and teaching record), but they cannot see other users' personal details or the analytics dashboard. Student tutors can create and manage their own classes, take topic-certification quizzes, and build session tests, but cannot reach any administrative function. Administrators manage users, classes, certifications, the subject catalog, reports, and platform settings. The Super Administrator holds every administrator permission plus two reserved ones: managing administrator accounts and reading the moderation audit log, which records each administrator's actions. This arrangement applies the principle of least privilege, under which each user receives only the minimum access their role requires (Servos and Osborn, 2017).

Because RBAC offers a framework for a multi-role educational platform that is organized, controllable, and auditable, it was chosen over other access control models. Since permissions must be set up per user per resource, the Discretionary Access Control (DAC) and Access Control List (ACL) models become unmanageable as the number of users increases (Servos and Osborn, 2017). Despite being extremely secure, Mandatory Access Control (MAC) is too strict for a voluntary school-based platform and is intended for classified government or military settings (Santos et al., 2020). Although powerful and adaptable, Attribute-Based Access Control (ABAC) adds needless policy complexity to a system with only four fixed user roles. RBAC was straightforward to implement with NextAuth.js, since each signed session token carries the user's role, which maps directly to Katuwang's four pre-established user roles.

**Table 5:** *Comparison of Access Control Models*

| Access Control Model                            |                   Permission Assignment                    | Scalability | Ease of Management | Auditability | Suitable for Multi-role Systems |  Suitability for Katuwang   |
| ----------------------------------------------- | :--------------------------------------------------------: | :---------: | :----------------: | :----------: | :-----------------------------: | :-------------------------: |
| Discretionary Access Control (DAC)              |                 Owner-defined per resource                 |     Low     |     Difficult      |     Low      |               No                |        Not suitable         |
| Mandatory Access Control (MAC)                  |              System-enforced security labels               |  Moderate   |      Complex       |     High     |            Partially            | Not suitable — overly rigid |
| Access Control List (ACL)                       |                Per-user, per-resource rules                |     Low     | Difficult at scale |   Moderate   |               No                |        Not suitable         |
| Attribute-Based Access Control (ABAC)           |         Policies based on user/resource attributes         |    High     |      Complex       |     High     |               Yes               | Overkill for current scope  |
| **Role-Based Access Control (RBAC) (selected)** | **Permissions assigned to roles; users assigned to roles** |  **High**   |     **Simple**     |   **High**   |             **Yes**             |     **Highly suitable**     |

Given its simplicity, scalability, and direct alignment with the platform's well-defined user role structure, RBAC is the best access control model for Katuwang, as Table 5 illustrates. 

### **3.1.3.3 Weighted Scoring Algorithm for Tutor Matching** 

A weighted scoring algorithm is a decision-making method that evaluates multiple criteria simultaneously by assigning a numerical weight to each criterion based on its relative importance, computing a score for each candidate against those criteria, and selecting the candidate with the highest total weighted score (Zavadskas et al., 2016). In the context of tutor matching, this approach considers the most relevant factors together rather than in isolation: whether a tutor's class covers the topics the learner needs, whether the tutor is certified in those topics, whether the class sessions fall within the learner's preferred schedule, whether the class suits the learner's grade level, and how soon the next session begins. The result is a match that is both academically appropriate and logistically feasible. 

The weighted scoring algorithm was chosen over alternative matching techniques because it is transparent, adaptable, and computationally light. Black-box machine learning models require substantial computational resources and large training datasets (Jordan and Mitchell, 2015), whereas a weighted scoring algorithm uses pre-established, human-interpretable rules whose weights are kept in a single configuration file that the development team can adjust as TRIS requirements change. Weighted scoring also produces an ordered list of candidates so that the best match is always given priority, unlike simple rule-based filtering, which only removes unqualified tutors without ranking them (Zavadskas et al., 2016). Collaborative filtering works well in large-scale recommendation systems, but it needs a large history of interaction data to produce accurate recommendations, which a newly deployed single-school platform does not yet have (Zhang et al., 2019). Constraint-based matching produces matches that are technically valid but not necessarily ideal, because it checks hard requirements without the flexibility to prioritize some criteria over others (Zhang et al., 2019). The weighted scoring algorithm addressed all of these drawbacks: it evaluates all relevant criteria at once, generates a ranked list of tutoring classes from qualified tutors, requires no training data, runs comfortably on modest school infrastructure, and allows the weight of each criterion to be adjusted as the program develops. The weights used in the developed system are presented in Chapter IV. The comparison of these matching approaches is summarized in Table 6\.

**Table 6:** *Comparisons of Matching Approaches*

| Approach                                  | Multi-Criteria | Ranked Results | Transparency | Training Data Required | Computational Load | Reconfigurable |     Suitability for Katuwang     |
| ----------------------------------------- | :------------: | :------------: | :----------: | :--------------------: | :----------------: | :------------: | :------------------------------: |
| Manual Matching (Admin-assigned)          |   Partially    |       No       |     High     |           No           |        None        |      Yes       |           Not scalable           |
| Simple Rule-Based Filtering               |   Partially    |       No       |     High     |           No           |      Very low      |      Yes       |      Acceptable but limited      |
| Collaborative Filtering                   |      Yes       |      Yes       |     Low      |   Yes, large dataset   |        High        |       No       | Not suitable  insufficient data  |
| Machine Learning-Based Matching           |      Yes       |      Yes       |     Low      | Yes, extensive dataset |        High        |       No       | Not suitable  overkill for scope |
| Constraint-Based Matching                 |      Yes       |      Yes       |     High     |           No           |        Low         |      Yes       |    Acceptable but inflexible     |
| **Weighted Scoring Algorithm (selected)** |    **Yes**     |    **Yes**     |   **High**   |         **No**         |    **Very low**    |    **Yes**     |       **Highly suitable**        |

Given its transparency, adaptability, low computational requirements, and compatibility with the operational limitations of a recently implemented school-based platform, the weighted scoring algorithm is the best matching strategy for Katuwang, as indicated in Table 6\. 

### **3.1.3.4 Displayed Name Generation Policy** 

To protect the identity of student users while keeping the platform structured and traceable, Katuwang automatically generated a display identifier for every registered user. Users could not choose their own display names, which prevented impersonation, inappropriate names, and duplicates. Instead, the platform assigned a unique system-generated identifier upon successful registration. In line with the data minimization principle of the Data Privacy Act of 2012 (Republic Act No. 10173), a student's real name, email address, and Learner Reference Number (LRN) were never shown to other students. 

Identifiers follow a role-based prefix format. Student Tutors receive TUT-XXXX, Student Learners receive STU-XXXX, and Administrators receive ADM-XXXX, where XXXX is a four-digit, zero-padded sequential number. The first registered tutor received TUT-0001, the second TUT-0002, and so on, with each prefix numbered independently. The prefix shows a user's role at a glance without disclosing any personal information. To help learners choose a suitable tutor, a tutor's public profile also shows their grade level and section. 

Identifiers were generated with a sequential counter. A counter table stored the last number issued for each prefix. On each registration, the system incremented the counter for the user's role in a single atomic database operation, so two users registering at the same moment could never receive the same number. The new value was padded with leading zeros to four digits and joined to its prefix. As an added safeguard, administrator identifiers were also checked against the users table, and the counter was incremented again if the identifier was already taken. 

# **3.2 Software Methodology**

The researchers adopted the Agile Software Development Life Cycle (SDLC) using the Scrum framework to guide the development of Katuwang. Agile Scrum was selected for its flexibility, iterative approach, and strong emphasis on continuous feedback. According to Schwaber and Sutherland (2020) in the official Scrum Guide, Scrum is a lightweight framework designed to help teams generate value through adaptive solutions for complex problems, which made it especially suitable for this project, whose requirements evolved through stakeholder engagement. This flexibility allowed the research team to refine and improve the platform at any stage before final delivery. This was particularly important for Katuwang, as the specific academic support needs of Taysan Resettlement Integrated School could only be fully understood through ongoing consultations with the school principal, selected faculty, and selected students. Furthermore, Agile's iterative structure, organized into short development cycles or sprints, enabled the team to deliver functional system increments regularly rather than waiting for full completion before presenting results to stakeholders (Schwaber & Sutherland, 2020). This approach allowed the selected faculty of TRIS to review progress and provide timely feedback, ensuring that the platform consistently reflected the actual academic needs of the school community.

The Agile Scrum process followed in this study is illustrated in Figure 2, which depicts the cyclical flow from Requirements Planning and User Design through the Product Backlog, Sprint Planning, Daily Scrum, Sprint Release, Retrospective, and Refinement, all supported by continuous feedback loops from the selected faculty, and selected students of Taysan Resettlement Integrated School.  

***Figure 2\.** Agile Process Flow (Scrum.org, 2020\)*

### **3.2.1 Requirements Planning**

The first phase of the development process focused on the systematic gathering, analysis, and documentation of the system requirements that Katuwang had to fulfill. This phase combined a review of related literature and existing peer tutoring platforms with direct stakeholder consultation at TRIS, including the school principal, selected faculty members, and selected students. Data were collected through semi-structured interviews and a needs assessment survey, ensuring that the identified requirements accurately reflected the actual academic support workflow of the school, including the voluntary and free of charge nature of the peer tutoring services and the specific subject areas and grade levels that required intervention. All gathered requirements were organized into a structured list of system features and constraints that defined the expected functionalities for each user role. The initial requirements named four roles: Student Learner, Student Tutor, Teacher Moderator, and Administrator. During development, the Teacher Moderator's duties were consolidated into the Administrator role, and a Super Administrator role was added to manage administrator accounts and the audit log. This list served as the foundation for the Product Backlog and guided the development of Katuwang's six core modules, which were later joined by a seventh, the administrator-managed curriculum catalog of subjects and topics.

**3.2.2 User Design**

After establishing system requirements, the study proceeded to the User Design phase, which focused on creating prototypes and visual representations of Katuwang's interface. This phase aligned with Agile principles that promote iterative development and continuous stakeholder feedback through working prototypes (Schwaber & Sutherland, 2020), and functioned as an essential bridge between requirements planning and actual system development. During this phase, the research team designed wireframes and UI/UX prototypes for all major system components, including the student tutoring request and tutor profile browsing pages, the tutor session management and progress tracking interfaces, the chatbot assistant module, and the administrator analytics dashboard. These prototypes were presented to the selected faculty of TRIS for evaluation, focusing on usability, navigation flow, visual clarity, and alignment with the school's operational needs. Feedback gathered during this stage guided design refinements before implementation began. The finalized design served as the official blueprint for development, ensuring that the system was intentionally shaped around the needs of TRIS students rather than being improvised during coding.

### **3.2.3 Product Backlog**

Following the design phase, all identified system features and requirements were organized into a structured Product Backlog. Each Product Backlog Item (PBI) included a brief description of the task, specified the team members to whom it was assigned, and indicated its priority and estimated timeline (Schwaber & Sutherland, 2020). The backlog for Katuwang was arranged according to system importance, with core and high-impact features positioned at the top and addressed first during sprint execution: the tutor-learner matching algorithm, the session management module, the user authentication and role-based access control system, and the pre-test and post-test assessment module. Each PBI was directly linked to specific system objectives, maintaining alignment between the study's goals and implementation tasks. As development progressed and feedback was gathered from TRIS stakeholders, the backlog was continuously updated to reflect changing priorities and newly identified requirements, ensuring that the most critical features were consistently developed ahead of lower-priority enhancements.

### **3.2.4 Sprint Planning**

With the product backlog established, sprint planning sessions were conducted to determine which tasks would be completed in each development cycle. Agile project planning organizes work into iterative units called sprints, in which the Scrum Master identifies the product backlog items for the upcoming cycle, logs them on the scrum board, and sets the sprint duration based on resource availability and team capacity (Schwaber & Sutherland, 2020). In this study, the research team leader assumed the role of the Scrum Master, responsible for organizing sprint planning sessions, distributing tasks among team members, and maintaining the scrum board. Each sprint focused on a specific set of related modules or features, and its duration was determined by task complexity and the team's available working hours within their academic schedule.

### **3.2.5 Daily Scrum**

During each sprint, the team held regular Daily Scrum meetings to monitor progress and address any challenges encountered. These short, structured meetings promoted transparency, coordination, and the timely resolution of issues by reviewing ongoing tasks and identifying obstacles (Schwaber & Sutherland, 2020). The Scrum Master oversaw task progress using a digital scrum board, which visually tracked the status of all development activities and ensured that tasks remained aligned with the sprint timeline. Technical or implementation issues encountered during the development of Katuwang's modules, such as difficulties in implementing the weighted scoring algorithm for tutor-learner matching or configuring the intent-based chatbot logic, were discussed during these sessions and resolved promptly. This continuous communication promoted accountability, minimized delays, and kept all team members coordinated throughout each sprint.

### **3.2.6 Sprint Release**

At the end of each sprint, a Sprint Release was conducted, wherein the completed system features were presented to the selected faculty of TRIS for review. This allowed stakeholders to interact with a working increment of the platform and evaluate its effectiveness in addressing the school's academic support needs. Feedback gathered during this stage was documented and used to guide subsequent improvements. This regular delivery of functional system increments to end-users is a core principle of Agile, as it enables continuous stakeholder involvement; in this study, it kept development aligned with the actual needs of TRIS students and faculty rather than with assumptions made at the outset of the project (Schwaber & Sutherland, 2020).

### **3.2.7 Retrospective**

After each sprint release, the team conducted a Retrospective meeting to evaluate the completed sprint before proceeding to the next development cycle. This session provided an opportunity to reflect on what was accomplished, identify challenges encountered during development, and determine areas for process improvement (Schwaber & Sutherland, 2020). The team discussed what worked well, what issues arose, and how workflows could be refined in subsequent sprints. Feedback from TRIS stakeholders gathered during the sprint release was also reviewed during this session to identify necessary adjustments or enhancements to the platform. Insights gained from each retrospective directly informed the planning and execution of the following sprint, supporting continuous improvement throughout the project lifecycle.

### **3.2.8 Refinement**

The final recurring phase in each sprint cycle was Refinement, during which the Product Backlog was reviewed and updated based on the outcomes of the recently completed sprint and feedback from stakeholders. This process ensured that all remaining tasks stayed relevant, clearly defined, and accurately estimated (Schwaber & Sutherland, 2020). During refinement sessions, the team revisited backlog items scheduled for upcoming sprints to incorporate any new requirements or modifications surfaced during the sprint release and retrospective. Changes such as additions to the chatbot knowledge base, adjustments to the tutor assessment criteria, or modifications to the analytics dashboard reports, were formally documented and integrated into the backlog during this phase. This continuous updating kept the backlog accurate and the development plan aligned with TRIS's evolving needs and the study's objectives across all remaining development cycles.

# **3.3 Evaluation procedure**

The system was evaluated using the ISO/IEC 25010:2023 software product quality model to determine how effectively Katuwang addressed peer tutoring coordination and academic support needs at Taysan Resettlement Integrated School (TRIS). Respondents were selected through purposive sampling, a non-probability technique in which participants are chosen based on specific institutional roles, operational relevance, or technical expertise directly aligned with the objectives of the study. Inclusion criteria required end-user respondents to be currently enrolled secondary students or active faculty or administrative personnel at TRIS, and technical evaluators to be practicing programmers or information technology practitioners qualified to assess software architecture, reliability, and security. Six of the ISO/IEC 25010:2023 quality characteristics were evaluated: Functional Suitability, Performance Efficiency, Interaction Capability, Reliability, Flexibility, and Security.

A total of 42 external evaluators participated in the formal evaluation, comprising 35 TRIS end-users; 15 Student Learners, 15 Student Tutors, and 5 Teachers/Administrators and 7 external IT practitioners. Actual respondent counts across groups reflected institutional availability during the scheduled testing window, as split-shift teaching loads and competing school activities constrained faculty turnout while higher availability among secondary students and IT practitioners yielded additional participants beyond initial targets. Prior to answering the structured survey questionnaire, all evaluators completed a supervised hands-on orientation and walkthrough of *Katuwang*'s core modules including account registration, tutor qualification assessment, weighted tutor matching, session management, the chatbot assistant, and the analytics dashboard ensuring that ratings were grounded in direct system interaction. Responses were analyzed using a 5-point Likert scale, and the Weighted Mean (WM) for each quality characteristic was computed and interpreted using the scale ranges presented in Table 7\.

***Table 7\.** Likert Scale Evaluation*

| Scale Weight | Range of weighted means | Verbal Interpretation |                         Description                          |
| :----------: | :---------------------: | :-------------------: | :----------------------------------------------------------: |
|      5       |       4.50 – 5.00       |    Strongly Agree     | The system demonstrates very high compliance with Functional Suitability, Performance Efficiency, Interaction Capability, Reliability, Flexibility, and Security. |
|      4       |       3.50 – 4.49       |         Agree         | The system demonstrates high compliance with the evaluated ISO/IEC 25010 attributes. |
|      3       |       2.50 – 3.49       |        Neutral        | The system demonstrates moderate compliance with the evaluated attributes. |
|      2       |       1.50 – 2.49       |       Disagree        | The system demonstrates low compliance with the evaluated attributes. |
|      1       |       1.00 – 1.49       |   Strongly Disagree   | The system demonstrates very low or no compliance with the evaluated attributes. |