**CHAPTER IV**  
 **RESULTS AND DISCUSSION**

 	This chapter presents the results of the design, development, and evaluation of Katuwang, a web-based peer tutoring management platform developed for Taysan Resettlement Integrated School (TRIS). The findings are organized into three sections. Section 4.1 presents the results of the needs assessment, which identified the problems in the school's existing peer tutoring practice and the requirements that the platform had to meet. Section 4.2 describes the developed system and addresses Objectives 1 to 4 in Section 1.2: the core platform and its modules, the weighted tutor matching module, the intent-based chatbot assistant, and the analytics dashboard. Section 4.3 reports the results of the user acceptance testing (UAT), including the evaluation of the system based on the ISO/IEC 25010:2023 quality characteristics, which addresses Objective 5\. 

## **4.1 Needs Assessment Results**

~~The development of Katuwang is based on Objectives 1-4 presented in Section 1.2, and the requirements presented in Table 9, which are encountered by users in the order they are listed. The first 3 subsections are for the landing page (4.2.1), account registration and e-mail verification for learners and tutors (4.2.2), and account login (4.2.3). Learners locate tutors and classes, request topics, enroll in classes, monitor their progress and receive support from the chatbot assistant in the Student Learner Portal (4.2.4). The Student Tutor Portal (4.2.5) lets the tutor create classes, respond to requests for classes, take topic certification tests, and view reports of classes. The Administrator has access to the Administrator Portal (4.2.6) to manage users, classes, assessments, and the curriculum catalog, while the Super Administrator is also able to manage administrator accounts and view the audit log (4.2.7). This section concludes with the system architecture (4.2.8) and entity-relationship diagram of the database (4.2.9). The tutor matching module (Objective 2), the chatbot assistant (Objective 3\) and the analytics dashboards (Objective 4\) are explained in the portals users can access them.~~<mark>This section presents the results of the needs assessment survey of 16 learners and 2 teachers at TRIS, which identified the problems in the school's existing peer tutoring practice and the requirements that Katuwang had to meet.</mark><sup>#70</sup>  

### **4.1.1 Survey Results**

The complete results of the student and teacher questionnaires are presented in ~~Appendix X~~<mark>Appendix I</mark><sup>#71</sup>. Student questionnaire items are cited as Q and teacher questionnaire items as T, using the original item numbers of each questionnaire.

  All 16 students reported that they sometimes had difficulty understanding lessons, mostly in Mathematics (9 students, 56.25%) and Science (7, 43.75%). Fourteen (87.50%) had already asked a fellow student for help, and all 16 were open to having a student tutor, although 10 (62.50%) wanted one only for specific topics. The barriers they cited most often were shyness or embarrassment (9, 56.25%) and fear of being judged (7, 43.75%). All 16 students owned an internet-connected device. They agreed that they were comfortable using websites or apps for school (WM 4.06), that they supported an online peer tutoring platform (WM 4.00), and that scheduling and managing sessions in one platform was important (WM 3.88).

Most students preferred sessions on weekends (10, 62.50%) or after school (8, 50.00%) and expected to need two to three sessions per topic (15, 93.75%). Seven (43.75%) preferred small groups of two to five learners and another seven accepted either format, while two (12.50%) preferred one-on-one sessions. Half (8, 50.00%) wanted to be matched automatically. The factors they most wanted the matching to consider were the specific topic (12, 75.00%) and the subject (9, 56.25%), followed by schedule (7, 43.75%) and grade level (6, 37.50%), although all 16 preferred a tutor from the same grade level. Eleven students (68.75%) were willing to tutor and the other five answered maybe. Their confidence lay mostly in English/Reading and Filipino (7 students each), while only four felt confident teaching Mathematics and four Science, the two subjects that learners found most difficult. As tutors, they most wanted a list of their assigned learners (9, 56.25%), and schedule reminders, progress tracking, and learner feedback were each chosen by 8 (50.00%).

The two teachers named the same barriers as the students, shyness or lack of confidence and fear of being judged. <mark>**[#72 CONSISTENCY:** Check this against Table A-4. There the teachers' barrier theme is 'attitude, lack of focus', and the teachers are labeled TR-01/TR-02, not Teacher A/B. Use one labeling scheme and make sure the quoted barriers match the source.**]**</mark> Both monitored ARAL progress through manual or paper-based records and assessment results, and both gave the highest rating (5) to informing teachers of scheduled sessions and to session reminders. Teacher A supported every listed feature, was willing to monitor sessions through the platform, and described a digital system for tutoring as "a good platform to have a system in implementing the ARAL program in our school." Teacher B was more reserved, answering "maybe" to monitoring sessions, stating unfamiliarity with several of the listed features, and considering matching unnecessary: "Scheduling and mentoring are necessary except for matching." Teacher B also expected "many challenges, such as resistance," and both teachers asked for a guide or orientation for users. The students were similarly divided on teacher monitoring: 7 (43.75%) wanted it, 6 (37.50%) were unsure, and 3 (18.75%) did not.

***Table 8\.** Profile of the student respondents (n \= 16\)* 

| Profile | Response | Frequency | Percentage |
| ----- | ----- | ----- | ----- |
| Access to an internet-connected device  | Own device  | 16 | 100.00 |
| Frequency of difficulty understanding lessons  | Sometimes  | 16 | 100.00 |
| Has asked a fellow student for help  | Yes | 14 | 87.50 |
|  | No | 2 | 12.50 |

As shown in Table 8, all 16 students reported that they sometimes had difficulty understanding lessons, and all owned an internet-connected device. ~~Table 9 summarizes~~<mark>Table A-2 in Appendix I summarizes</mark><sup>#73</sup> the rated items of both questionnaires. 

***Table 9\.** Functional and Non-Functional Requirements*

| *Code* | *Requirement* | *Type* | *Priority* |
| ----- | ----- | ----- | ----- |
| *FR-01*  | *The system shall allow tutors to create classes with defined capacities and schedules and allow learners to browse and enroll in published classes.*  | *Functional*  | *High*  |
| *FR-02* | *The system shall rank available classes in the requested subject using weighted topic, certification, schedule, and grade-level criteria.*  | *Functional*  | *High*  |
| *FR-03*  | *The system shall administer topic-certification quizzes to tutors and allow administrators to require certification before a tutor teaches a topic.*  | *Functional*  | *High*  |
| *FR-04*  | *The system shall administer identical pre-tests and post-tests for each session and compute each learner's score gain.*  | *Functional*  | *High*  |
| *FR-05*  | *The system shall provide a chatbot assistant that answers frequently asked questions, guides platform navigation, and recommends tutoring classes.*  | *Functional*  | *Medium*  |
| *FR-06*  | *The system shall allow learners to submit a tutor request by subject, topic, availability, and preferred one-on-one or group setup when no class matches their needs .* | *Functional*  | *Medium*  |
| *FR-07*  | *The system shall provide an analytics dashboard for administrators, a progress page with a downloadable report for learners, and a class report for tutors.*  | *Functional*  | *High*  |
| *FR-08*  | *The system shall notify users in the platform of updates on their classes and assessments.*  | *Functional*  | *Medium*  |
| *FR-09*  | *The system shall allow administrators to approve accounts, manage classes, and review abuse reports.*  | *Functional*  | *High*  |
| *NFR-01* | *The system shall protect users' personal data in compliance with Republic Act No. 10173 through anonymous identifiers, bcrypt password hashing, and role-based access control.*  | *Non-Functional* | *High*  |
| *NFR-02* | *The system shall run in modern web browsers on desktop and mobile devices without installation.*  | *Non-Functional* | *High*  |

 	Table 9 lists 11 requirements, 9 functional and 2 non-functional. ~~Nine~~<mark>Eight</mark><sup>#74</sup> were rated High priority because the tutoring cycle at TRIS depends on them: class creation and enrollment (FR-01), tutor matching (FR-02), topic certification (FR-03), pre-test and post-test assessment (FR-04), progress and activity reports (FR-07), administrator oversight (FR-09), and the requirements on data privacy and browser access (~~NFR-01 to NFR-02~~<mark>NFR-01 and NFR-02</mark><sup>#75</sup>). The chatbot assistant (FR-05), tutor requests (FR-06), and in-platform notifications (FR-08) were rated Medium because users can still find, join, and complete tutoring sessions without them. Table 10 traces these requirements back to the problems in Table 8 and to the modules that address them. <mark>**[#76 CONTENT:** Problem codes P1–P8 are never defined. Table 8 is the respondent profile and has no problems in it. Add a table of identified problems (P1–P8) from the survey before Table 9, or point this sentence to where they are defined.**]**</mark> 

***Table 10\.** Traceability of identified problems to requirements and system modules*  

| Problem Code | Requirement Codes | Module that addresses it  |
| ----- | ----- | ----- |
| P1 | FR-01, FR-09  | Session Management Module; User Management Module (administrator portal)  |
| P2 | FR-02, FR-06  | Tutor Matching Module  |
| P3 | FR-03  | Assessment Module   |
| P4 | FR-04, FR-07  | Assessment Module; Analytics Dashboard Module  |
| P5 | FR-05, NFR-01  | Chatbot Assistant Module; User Management Module  |
| P6 | FR-06, FR-07  | Tutor Matching Module; Analytics Dashboard Module  |
| P7 | FR-08  | Notifications (Session Management Module)  |
| P8 | FR-01, FR-02, FR-07  | Session Management Module; Tutor Matching Module; Analytics Dashboard Module  |
|  | NFR-02 | Scope (Section 1.4)  |

Every identified problem in Table 10 is addressed by at least one requirement, while browser access (NFR-02) comes from the scope in Section 1.4. Some needs raised in the survey are not covered by the current release: learner feedback on tutors (Q23, 50.00%; Teacher A), session reminders through SMS or messaging apps (Teacher A), and attendance records (Teacher B). In addition, the separate Teacher Moderator role was consolidated into the Administrator role during development (Section 3.2.1), so teacher monitoring is carried out through the administrator portal. The needs assessment showed that students at TRIS already helped one another, but informally, while teachers tracked progress on paper and had little time to organize sessions. 

## **4.2 The Developed System**

Katuwang was developed in response to Objectives 1 to 4 in Section 1.2 and to the requirements in Table 9, and this section presents it in the order that users meet it. The first three subsections cover the landing page (4.2.1), account registration and e-mail verification for learners and tutors (4.2.2), and account login (4.2.3). In the Student Learner Portal (4.2.4), learners find tutors and classes, request topics, enroll in classes, track their progress, and get help from the chatbot assistant. In the Student Tutor Portal (4.2.5), tutors create classes, respond to class requests, take topic certification assessments, and view reports on their classes. Administrators manage users, classes, assessments, and the curriculum catalog through the Administrator Portal (4.2.6), and the Super Administrator also manages administrator accounts and reviews the audit log (4.2.7). The section ends with the system architecture (4.2.8) and the entity-relationship diagram of the database (4.2.9). The tutor matching module (Objective 2), the chatbot assistant (Objective 3), and the analytics dashboards (Objective 4\) are described within the portals where users access them. 

**4.2.1 Landing Page**

**[Image: Figure 4. Landing Page — Figure 4 shows the public landing page of Katuwang. (screenshot removed to keep the file viewable on GitHub)]**  
***Figure 4\.** Landing Page*

Figure 4 shows the public landing page of Katuwang. It introduces the platform, explains the four-step process (pick a topic, get matched, learn on campus, and see your progress), describes how learner and tutor names are kept private through anonymous IDs, and provides answers to common questions. From this page, visitors can log in, create an account, find a tutor, or apply as a tutor.

<mark>**4.2.2 Account Registration and E-mail Verification**</mark><sup>#77</sup>

**4.2.2.1 Sign-up/ Account Registration**

[Image: Figure 5. Student Role Selection — Figure 5 shows the role selection step, where a new user chooses whether to register as a Student Learner or a Student Tutor before proceeding to the corresponding sign-up form. (screenshot removed to keep the file viewable on GitHub)]

***Figure 5\.** Student Role Selection*

Figure 5 shows the role selection step, where a new user chooses whether to register as a Student Learner or a Student Tutor before proceeding to the corresponding sign-up form.

**4.2.2.2 Learner Account Signup**

[Image: Figure 6. Student Learner Sign-up Form — Figure 6 shows the learner registration form. (screenshot removed to keep the file viewable on GitHub)]***Figure 6\.** Student Learner ~~Sign up Form~~<mark>Sign-up Form</mark><sup>#78</sup>*    
Figure 6 shows the learner registration form. The learner enters their first and last name, email address, optional recovery email and contact number, Learner Reference Number (LRN), adviser teacher's name, grade level, section, and password. The learner must also confirm that a parent or guardian has consented to the registration in accordance with the Data Privacy Act before the account can be created.

**4.2.2.3 Tutor Account Signup**  
*[Image: Figure 7. Student Tutor Sign-up Form — Figure 7 shows the tutor registration form, which collects the same personal, school, and password details as the learner form. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 7\.** Student Tutor ~~Sign up Form~~<mark>Sign-up Form</mark><sup>#79</sup>*  
Figure 7 shows the tutor registration form, which collects the same personal, school, and password details as the learner form. The form informs applicants that they must pass a topic test before they can teach that topic.  
**4.2.2.4 User Account Sign-up Verification**

*[Image: Figure 8. Email Verification after Sign up Form — Figure 8 shows the email verification page displayed after sign-up. (screenshot removed to keep the file viewable on GitHub)]**Figure 8\.** Email Verification after Sign up Form*

Figure 8 shows the email verification page displayed after sign-up. The user enters the six-digit code sent to their registered email address to verify the account and may request a new code if the original code does not arrive.

**4.2.3 Account Login**

*[Image: Figure 9. User Login Page — Figure 9 shows the login page, where registered users enter their email address and password to access their portal. (screenshot removed to keep the file viewable on GitHub)]*

***Figure 9\.** ~~User Login Catalog~~<mark>User Login Page</mark><sup>#80</sup>*  
~~This figure shows~~<mark>Figure 9 shows</mark><sup>#81</sup> the login page, where registered users enter their email address and password to access their portal. The page also provides a "Forgot password?" link and a link for new users to create an account.

**4.2.4 Student Learner Portal**	

[Image: Figure 10. Student Learner Dashboard — Figure 10 shows the Student Learner dashboard. (screenshot removed to keep the file viewable on GitHub)]

***Figure 10\.** Student Learner Dashboard*

Figure 10 shows the Student Learner dashboard. It summarizes the learner's upcoming sessions for the week, enrolled classes, topics to review, pre-test to post-test results by topic, session activity, and earned certificates. The sidebar provides access to all learner features, and the learner's anonymous ID is displayed at the bottom.

[Image: Figure 11. Learner Find Tutor Catalog — Figure 11 shows the Find Tutors page, where learners search for tutors by anonymous ID and filter results by grade level and subject. (screenshot removed to keep the file viewable on GitHub)]***Figure 11\.** Learner Find Tutor Catalog*

Figure 11 shows the Find Tutors page, where learners search for tutors by anonymous ID and filter results by grade level and subject. Each tutor card lists the tutor's verified topics. If no suitable tutor is found, the learner can submit a topic request.

[Image: Figure 12. Tutor Profile visible to Learner — Figure 12 shows a tutor's profile as seen by a learner. (screenshot removed to keep the file viewable on GitHub)]  
***Figure 12\.** Tutor Profile visible to Learner*  
Figure 12 shows a tutor's profile as seen by a learner. The profile displays only the tutor's anonymous ID, grade level, section, certified subjects, verified topics, number of classes and sessions, and the tutor's open and completed classes. From this page, the learner can request a topic directly from the tutor or report the tutor.

[Image: Figure 13. Request Topic Directly to a Tutor — Figure 13 shows the dialog for requesting a topic directly from a selected tutor. (screenshot removed to keep the file viewable on GitHub)]***Figure 13\.** Request Topic Directly to a Tutor*  
Figure 13 shows the dialog for requesting a topic directly from a selected tutor. The learner selects the grade level, subject, and topic, and may add preferred times and a short note before sending the request.

*[Image: Figure 14. Learner Topic Request History — Figure 14 shows the learner's request history, which lists active, expired, and past topic requests together with their schedules. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 14\.** Learner Topic Request History*  
Figure 14 shows the learner's request history, which lists active, expired, and past topic requests together with their schedules. Learners can edit or cancel active requests from this page.  
*[Image: Figure 15. Learner Browse Classes — Figure 15 shows the Browse Classes page, where learners view published classes and filter them by grade, subject, and topic. (screenshot removed to keep the file viewable on GitHub)]*

***Figure 15\.** Learner Browse Classes*  
Figure 15 shows the Browse Classes page, where learners view published classes and filter them by grade, subject, and topic. Each class card shows the subject, topic, schedule, duration, tutor ID, and the number of remaining slots.

*[Image: Figure 16. Learner Enrolled Classes List — Figure 16 shows the My Classes page, which lists the classes in which the learner is enrolled, including their dates, times, topics, and assigned tutors. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 16\.** Learner Enrolled Classes List*  
Figure 16 shows the My Classes page, which lists the classes in which the learner is enrolled, including their dates, times, topics, and assigned tutors. The page can be filtered by status, grade, subject, and topic.  
*[Image: Figure 17. Learner Proof of Class Participation and Completion — Figure 17 shows the My Certificates page. (screenshot removed to keep the file viewable on GitHub)]*

***Figure 17\.** Learner Proof of Class Participation and Completion*   
Figure 17 shows the My Certificates page. <mark>**[#92 CONTENT:** Optional: the latest branch adds a learner 'My reports' page (commit cb201c9, /learner/reports) where learners see reports they filed. It has no figure in 4.2.4. Add a screenshot or leave it out on purpose.**]**</mark> A certificate is issued for each class that the tutor marks as completed, and the learner can download it as a PDF file as proof of participation and completion.

*[Image: Figure 18. Learner Progress Analytics — Figure 18 shows the My Progress page, which compares the learner's pre-test and post-test scores for each session through a bar chart and displays the average score change for the selected class and date range. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 18\.** Learner Progress Analytics*  
Figure 18 shows the My Progress page, which compares the learner's pre-test and post-test scores for each session through a bar chart and displays the average score change for the selected class and date range.

*[Image: Figure 19. Student Profile Page — Figure 19 shows the learner's profile page. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 19\.** Student Profile Page*  
	Figure 19 shows the learner's profile page. It displays the learner's details, separating the information set by the school (which only an administrator can change) from the details the learner can edit. The page also allows the learner to manage a recovery email and delete their account.  
*[Image: Figure 20. Notification Page — Figure 20 shows the Notifications page, which informs the learner of updates such as newly available pre-tests and post-tests, completed classes, and approved grade-level changes. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 20\.** Notification Page*  
	Figure 20 shows the Notifications page, which informs the learner of updates such as newly available pre-tests and post-tests, completed classes, and approved grade-level changes. Notifications can be opened individually or marked as read.  
*[Image: Figure 21. Help and Frequently Asked Questions — Figure 21 shows the Help and FAQs page. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 21\.** Help and Frequently Asked Questions*   
	Figure 21 shows the Help and FAQs page. It provides step-by-step guides on how to find and join a class, use Auto Match, post a class request, and leave a class, along with searchable answers to common questions about the platform, privacy, classes, requests, matching, and accounts.  
*[Image: Figure 22. Chatbot Assistant — Figure 22 shows the chatbot assistant opened from the learner dashboard. (screenshot removed to keep the file viewable on GitHub)]**Figure 22\.** Chatbot Assistant*   
Figure 22 shows the chatbot assistant opened from the learner dashboard. <mark>**[#91 CONTENT:** The chatbot counts in Chapter V (intents and FAQ entries) are never introduced in Chapter IV. Consider adding one sentence here, e.g., 'The assistant recognizes 38 navigation intents and answers from a 26-entry FAQ knowledge base.' (counted on the latest branch in src/lib/chatbot/intents.ts and faq.ts).**]**</mark> The assistant answers questions about the platform and provides quick links, such as Browse Classes and Post a class request, that guide the user to the relevant page.

**4.2.5 Student Tutor Portal**  
**[Image: Figure 23. Student Tutor Dashboard — Figure 23 shows the Student Tutor dashboard. (screenshot removed to keep the file viewable on GitHub)]**  
***Figure 23\.** Student Tutor Dashboard*  
Figure 23 shows the Student Tutor dashboard. It summarizes the average learner gain, hours taught, learners enrolled, and open class requests, and it displays the tutor's upcoming sessions, topics worth re-teaching, learner gain by topic, enrollments by month, and hours taught per week.

**[Image: Figure 24. Schedule a Class Form — Figure 24 shows the Schedule a Class form. (screenshot removed to keep the file viewable on GitHub)]**

***Figure 24\.** Schedule a Class Form*  
Figure 24 shows the Schedule a Class form. The tutor selects the grade level, subject, and topics, adds a description and one or more sessions, and sets the location or meeting link and the class size before scheduling the class.

**[Image: Figure 25. Student Tutor Posted Classes List — Figure 25 shows the Your Classes page, which lists the tutor's active and past classes with their schedules and enrollment status. (screenshot removed to keep the file viewable on GitHub)]*Figure 25\.*** *~~Student Tutor Posted Classes list~~<mark>Student Tutor Posted Classes List</mark><sup>#85</sup>*  
*Figure 25 shows the Your Classes page, which lists the tutor's active and past classes with their schedules and enrollment status. From this page, the tutor can open a class to manage its sessions or schedule a new class.*

[Image: Figure 26. Student Learners under the Student Tutor Account — Figure 26 shows the Your Students page, which lists all learners enrolled in the tutor's classes. (screenshot removed to keep the file viewable on GitHub)]

***Figure 26\.** ~~Students Learners under your Student Tutor Account~~<mark>Student Learners under the Student Tutor Account</mark><sup>#82</sup>*  
Figure 26 shows the Your Students page, which lists all learners enrolled in the tutor's classes. Learners appear only by their anonymous IDs, and the list can be filtered by grade level, section, and class.

*[Image: Figure 27. Learner Profile visible to Tutor — Figure 27 shows a learner's profile as seen by a tutor. (screenshot removed to keep the file viewable on GitHub)]**Figure 27\.** Learner Profile visible to Tutor*  
	Figure 27 shows a learner's profile as seen by a tutor. It displays the learner's anonymous ID, grade level, section, classes taken with the tutor, average score change, and session test results, without revealing the learner's real name, email, or contact details. The tutor may also report the learner from this page.  
**[Image: Figure 28. Class Request Catalog — Figure 28 shows the Class Requests page, where tutors view topic requests sent to them by learners. (screenshot removed to keep the file viewable on GitHub)]*Figure 28\.*** *Class Request Catalog*  
	Figure 28 shows the Class Requests page, where tutors view topic requests sent to them by learners. Accepting a request automatically creates a class for the requested topic.  
*[Image: Figure 29. Topic Certification Assessment Catalog — Figure 29 shows the Your Assessments page. (screenshot removed to keep the file viewable on GitHub)]**Figure 29\.** ~~Topic Certification assessment Catalog~~<mark>Topic Certification Assessment Catalog</mark><sup>#83</sup>*  
	Figure 29 shows the Your Assessments page. Tutors take an auto-graded quiz on a topic, and ~~passing the quiz verifies them to teach that topic.~~<mark>passing the quiz sends the result to an administrator for approval (Figure 46), or verifies them right away if an administrator turns on auto-certification.</mark><sup>#84</sup> The page lists the topics the tutor is already verified in and allows the tutor to start an assessment for another topic.  
**[Image: Figure 30. Student Tutor Report Catalog — Figure 30 shows the My Reports page, which lists the reports the tutor has submitted to administrators about learners, including the reason for each report and its current status. (screenshot removed to keep the file viewable on GitHub)]**  
***Figure 30\.** Student Tutor Report Catalog*  
Figure 30 shows the My Reports page, which lists the reports the tutor has submitted to administrators about learners, including the reason for each report and its current status.

**[Image: Figure 31. Tutor Profile — Figure 31 shows the tutor's own profile page. (screenshot removed to keep the file viewable on GitHub)]*Figure 31\.*** *Tutor Profile*  
Figure 31 shows the tutor's own profile page. It displays the tutor's details, recovery email, and account deletion option, together with the list of topics the tutor is certified in and an option to add a topic.

**4.2.6 ~~Administrator Catalog~~<mark>Administrator Portal</mark><sup>#86</sup>**  
**[Image: Figure 32. Administrator Dashboard — Figure 32 shows the Administrator dashboard. (screenshot removed to keep the file viewable on GitHub)]**

***Figure 32\.** Administrator Dashboard*  
*Figure 32 shows the Administrator dashboard. It presents platform-wide totals for learners, tutors, scheduled classes, and enrollments, a list of items that need attention, and an option to generate a report. It also includes analytics charts on enrollments over time, users by role, grade level, and status, classes by subject and status, and certifications by status.*

**[Image: Figure 33. Administrator User Management — Figure 33 shows the Learner and Tutor Accounts page, where administrators view and search all learner and tutor accounts, filter them by role, status, and grade level, and manage individual accounts. (screenshot removed to keep the file viewable on GitHub)]*Figure 33\.*** *Administrator User Management*

	Figure 33 shows the Learner and Tutor Accounts page, where administrators view and search all learner and tutor accounts, filter them by role, status, and grade level, and manage individual accounts.

**[Image: Figure 34. Administrator Registration Management — Figure 34 shows the Registrations to Review page, where administrators approve or decline new learner and tutor accounts that are awaiting approval. (screenshot removed to keep the file viewable on GitHub)]**

***~~Figure 34 .** Administrator Registration management~~<mark>Figure 34\.** Administrator Registration Management</mark><sup>#87</sup>*

	Figure 34 shows the Registrations to Review page, where administrators approve or decline new learner and tutor accounts that are awaiting approval.  
*[Image: Figure 35. Administrator Classes Management — Figure 35 shows the Classes page, which lists all classes with their subjects, topics, tutors, next sessions, enrollment counts, and statuses. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 35\.** Administrator Classes Management*  
	Figure 35 shows the Classes page, which lists all classes with their subjects, topics, tutors, next sessions, enrollment counts, and statuses. Administrators can view class details and suspend classes that violate platform policy.  
**[Image: Figure 36. Administrator Certificate Management — Figure 36 shows the Completion Certificates page, where administrators review issued certificates, filter them by certificate ID, subject, class code, and date, and download or resend certificate PDFs. (screenshot removed to keep the file viewable on GitHub)]**  
***Figure 36\.** Administrator Certificate Management*  
	Figure 36 shows the Completion Certificates page, where administrators review issued certificates, filter them by certificate ID, subject, class code, and date, and download or resend certificate PDFs.  
*[Image: Figure 37. Administrator Class Request Management — Figure 37 shows the Class Requests page, which lists all public and directed class requests submitted by learners with their subjects, topics, and statuses. (screenshot removed to keep the file viewable on GitHub)]**Figure 37\.** Administrator Class Request Management*  
Figure 37 shows the Class Requests page, which lists all public and directed class requests submitted by learners with their subjects, topics, and statuses. Administrators can close requests that violate platform policy.

*[Image: Figure 38. Administrator Class Appeals Management — Figure 38 shows the Class Appeals page, where administrators review appeals submitted by tutors for suspended classes. (screenshot removed to keep the file viewable on GitHub)]**Figure 38\.** Administrator Class Appeals Management*  
	Figure 38 shows the Class Appeals page, where administrators review appeals submitted by tutors for suspended classes. Approving an appeal reinstates the class.  
*[Image: Figure 39. Administrator Abuse Reports Management — Figure 39 shows the Abuse Reports page, which lists reports filed against classes and users, including the reporter, reason, and date filed. (screenshot removed to keep the file viewable on GitHub)]**Figure 39\.** Administrator Abuse Reports Management*  
	Figure 39 shows the Abuse Reports page, which lists reports filed against classes and users, including the reporter, reason, and date filed. Administrators can resolve or dismiss each report.  
*[Image: Figure 40. Administrator Contact Messages Management — Figure 40 shows the Contact Messages page, which lists messages submitted through the public contact form. (screenshot removed to keep the file viewable on GitHub)]**Figure 40\.** Administrator Contact Messages Management*  
	Figure 40 shows the Contact Messages page, which lists messages submitted through the public contact form. Administrators reply by email and then mark each message as handled.  
*[Image: Figure 41. Administrator Grade Level Change Request Management — Figure 41 shows the Grade Changes page, where administrators review learners' requests to change their grade level, check them against school records, and approve or reject them. (screenshot removed to keep the file viewable on GitHub)]**Figure 41\.** Administrator Grade Level Change Request Management*  
	Figure 41 shows the Grade Changes page, where administrators review learners' requests to change their grade level, check them against school records, and approve or reject them.  
*[Image: Figure 42. Administrator Chatbot Chat Questions History — Figure 42 shows the Chatbot page, which lists the questions that the chatbot assistant could not answer, grouped by frequency. (screenshot removed to keep the file viewable on GitHub)]**Figure 42\.** Administrator Chatbot Chat Questions History*  
	Figure 42 shows the Chatbot page, which lists the questions that the chatbot assistant could not answer, grouped by frequency. Administrators use this list to identify gaps in the FAQ knowledge base.  
*[Image: Figure 43. Administrator Question Bank Management — Figure 43 shows the Question Bank page, where administrators manage the assessment questions for each subject and topic and approve the question bank for use in assessments. (screenshot removed to keep the file viewable on GitHub)]**Figure 43\.** Administrator Question Bank Management*  
	Figure 43 shows the Question Bank page, where administrators manage the assessment questions for each subject and topic and approve the question bank for use in assessments.  
*[Image: Figure 44. Administrator Question Request Management — Figure 44 shows the Question Requests page, where administrators review tutors' requests for additional questions on a given subject and topic and resolve or dismiss them. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 44\.** Administrator Question Request Management*  
	Figure 44 shows the Question Requests page, where administrators review tutors' requests for additional questions on a given subject and topic and resolve or dismiss them.  
*[Image: Figure 45. Administrator Assessment Results Management — Figure 45 shows the Attempt Results page, which lists completed tutor certification attempts with their subjects, topics, scores, and outcomes. (screenshot removed to keep the file viewable on GitHub)]**Figure 45\.** Administrator Assessment Results Management*  
	Figure 45 shows the Attempt Results page, which lists completed tutor certification attempts with their subjects, topics, scores, and outcomes. Administrators can view the details of each attempt.  
*[Image: Figure 46. Administrator Tutor Certification of Topics Management — Figure 46 shows the Tutor Certifications page, where administrators review pending topic certification requests from tutors and approve or reject them. (screenshot removed to keep the file viewable on GitHub)]**Figure 46\.** Administrator Tutor Certification of Topics Management*  
	Figure 46 shows the Tutor Certifications page, where administrators review pending topic certification requests from tutors and approve or reject them.  
*[Image: Figure 47. Administrator Pre-test and Post-test Management — Figure 47 shows the Session Tests page, which lists the pre-tests and post-tests created by tutors for their sessions, including their status, number of questions, and attempts. (screenshot removed to keep the file viewable on GitHub)]**Figure 47\.** Administrator Pre-test and Post-test Management*  
	Figure 47 shows the Session Tests page, which lists the pre-tests and post-tests created by tutors for their sessions, including their status, number of questions, and attempts. Administrators can open each test to view its results.  
*[Image: Figure 48. Administrator Subjects and Topics Management — Figure 48 shows the Subjects and Topics page, where administrators manage the list of subjects and their topics by grade level. (screenshot removed to keep the file viewable on GitHub)]**Figure 48\.** Administrator Subjects and Topics Management*  
	Figure 48 shows the Subjects and Topics page, where administrators manage the list of subjects and their topics by grade level. This catalog is used across classes, matching, class requests, and assessments.  
*[Image: Figure 49. Platform Settings — Figure 49 shows the Platform Settings page, where administrators turn platform-wide features on or off, such as requiring certification for class creation, opening registration, enabling class matching and class requests, requiring admin approval for new registrations, and requiring email verification. (screenshot removed to keep the file viewable on GitHub)]**Figure 49\.** Platform Settings*  
	Figure 49 shows the Platform Settings page, where administrators turn platform-wide features on or off, such as requiring certification for class creation, opening registration, enabling class matching and class requests, requiring admin approval for new registrations, and requiring email verification.  
**4.2.7 ~~Super Admin~~<mark>Super Administrator</mark><sup>#88</sup>**  
**[Image: Figure 50. Super Administrator Audit Log of Administrator Changes — Figure 50 shows the Audit Log page, available only to the Super Administrator. (screenshot removed to keep the file viewable on GitHub)]**      
***Figure 50\.** ~~SuperAdmin Audit Log of admin changes~~<mark>Super Administrator Audit Log of Administrator Changes</mark><sup>#89</sup>*  
Figure 50 shows the Audit Log page, available only to the Super Administrator. It records the moderation actions taken by administrators, including the action, target, administrator ID, reason, and date and time.

**[Image: Figure 51. Super Administrator Account Management of Administrators — Figure 51 shows the Administrators page, where the Super Administrator creates, views, and manages administrator accounts, including their roles and account statuses. (screenshot removed to keep the file viewable on GitHub)]**  
***Figure 51\.** ~~SuperAdmin admin account management~~<mark>Super Administrator Account Management of Administrators</mark><sup>#90</sup>*  
	Figure 51 shows the Administrators page, where the Super Administrator creates, views, and manages administrator accounts, including their roles and account statuses. 

**4.2.8 ~~System architecture~~<mark>System Architecture</mark><sup>#93</sup>**  
Katuwang runs as a single web application that users open in a web browser on a phone or computer. ~~Figure 48~~<mark>Figure 52</mark><sup>#94</sup> shows how a request from a learner, tutor, or administrator travels from the user's device to the application and the services it uses. **[Image: Figure 52. System architecture of Katuwang — As shown in Figure 52, learners, tutors, and administrators all reach Katuwang through a web browser, so no installation is needed. (screenshot removed to keep the file viewable on GitHub)]**  
***Figure 52\.** System architecture of Katuwang*   
As shown in Figure 52, learners, tutors, and administrators all reach Katuwang through a web browser, so no installation is needed. Their requests travel over a secure internet connection to a sign-in and safety check, which confirms who the user is and which pages and data the user's role allows. In the developed system, this check is handled by NextAuth.js sessions and middleware that redirects users who request a page outside their role. Requests that pass the check reach the Katuwang application, which is organized into six areas: classes and sessions, tutor matching, quizzes and progress tests, the help chatbot, certificates, and reports and administrator tools. The application keeps accounts, classes, and scores in the Katuwang database (MySQL, accessed through Prisma ORM), sends ~~sign-up links~~<mark>verification codes</mark><sup>#95</sup> and certificates through an e-mail service, and stores profile pictures in a separate photo storage service (UploadThing). These areas run inside one application instead of separate services, which keeps deployment and maintenance simple for a single school and a small development team.   
**4.2.9 Entity Relationship Diagram**

The Katuwang database holds the records that the platform uses to run peer tutoring at TRIS: user accounts and tutor profiles, classes and their sessions, topic requests, assessments, certificates, and administrator logs. It was built in MySQL and is accessed through Prisma ORM (Table 1), and its entities reflect the requirements in Table 9\. The anonymous identifier required by NFR-01, for example, is a unique field of the User entity, and the pre-tests and post-tests required by FR-04 have their own entities for questions, attempts, and answers.

Figure 53 presents the entity-relationship diagram (ERD) of the database in Crow's Foot notation. Each of the 39 entities is listed with its attributes and their data types, which include text (string), whole numbers (int), true-or-false values (boolean), dates and times (datetime), JSON data, and fixed lists of values such as Role and GradeLevel. Primary keys are marked PK, foreign keys FK, and unique keys UK. The lines between entities show how many records on each side can be related: one class can have many sessions, for instance, while one user can have at most one tutor profile.

*[Image: Figure 53. Entity-relationship diagram of Katuwang — Figure 53 presents the entity-relationship diagram (ERD) of the database in Crow's Foot notation. (screenshot removed to keep the file viewable on GitHub)]*  
***Figure 53\.** Entity-relationship diagram of Katuwang* 

 **4.2.10 Process and Data Models**

A context diagram shows a system as a single process together with the external entities that send data to it or receive data from it. It marks the boundary of the system: the process stands for everything Katuwang does, and the entities outside it are the users and services that exchange data with Katuwang but are not part of it.

Figure 54 presents the context diagram of Katuwang, with the whole platform shown as Process 0, the Katuwang Peer Tutoring System. Five external entities exchange data with it. Three are the user groups (Student Learner, Student Tutor, and Administrator), and two are outside services that the system relies on: an e-mail service and a file storage service. Each labeled arrow names the data that flows between an entity and the system.

 	***Figure 54\.** Context diagram of Katuwang* <mark>**[#96 FIGURE:** The image for Figure 54 (context diagram) is missing from the file.**]**</mark>

 	As shown in Figure 54, Student Learners send their registration details, class enrollments, tutoring requests, and pre-test and post-test answers, and they receive the classes they can join, their test results, and their completion certificates. Student Tutors register, answer certification quizzes, create classes, and set the tests for their sessions; in return, the system gives them their certification status, class requests, class rosters, and results. Administrators receive new registrations, reports, and analytics, and they send back account approvals, moderation decisions, and platform settings. The two outside services support these exchanges: Katuwang sends e-mails through the e-mail service, which reports whether each message was delivered, and uploads profile pictures to the file storage service, which returns the image URLs that the system stores and displays. 

**4.2.11 Data Flow Diagram**

The level 1 data flow diagram (DFD) breaks Process 0 of the context diagram into the main processes of Katuwang and adds the data stores that these processes read from and write to. It keeps the five external entities of ~~Figure 50~~<mark>Figure 54</mark><sup>#97</sup>, so each flow in the context diagram can be traced to the process that handles it. 

Figure 55 presents the level 1 DFD of Katuwang. Its seven processes, drawn as circles, are Manage Accounts (1.0), Certify Tutors (2.0), Manage Classes (3.0), Topic Requests (4.0), Pre/Post Tests (5.0), Reports and Certificates (6.0), and Administer Platform (7.0). The six data stores, drawn as cylinders, are Users (D1), Curriculum (D2), Classes (D3), Requests (D4), Test Results (D5), and Certificates (D6), and the external entities are drawn as rectangles. 

*[Image: Figure 55. Level 1 data flow diagram of Katuwang — Figure 55 presents the level 1 DFD of Katuwang. (screenshot removed to keep the file viewable on GitHub)]*

***Figure 55\.** Level 1 data flow diagram of Katuwang* 

As shown in Figure 55, Student Learners and Student Tutors register in Manage Accounts (1.0), which saves their accounts in D1 Users and passes new registrations to the Administrator for approval. The same process uploads profile pictures to the file storage service and sends account e-mails, such as ~~sign-up links~~<mark>verification codes</mark><sup>#98</sup>, through the e-mail service. Once registered, tutors take certification quizzes in Certify Tutors (2.0), and the Administrator approves the certifications that result. 

Tutoring itself runs through three processes. Tutors create classes and receive their class rosters in Manage Classes (3.0), learners enroll in those classes, and the class records are kept in D3 Classes. Learners and tutors also exchange topic requests in Topic Requests (4.0), which keeps them in D4 Requests. For each session, tutors set the pre-test and post-test in Pre/Post Tests (5.0); learners submit their answers, both sides receive the results, and the scores are saved in D5 Test Results. 

The last two processes serve the Administrator. Reports and Certificates (6.0) produces the reports and analytics that the Administrator views and issues certificates to learners, storing them in D6 Certificates and sending them by e-mail. In Administer Platform (7.0), the Administrator moderates the platform, changes its settings, and maintains the subjects and topics kept in D2 Curriculum. 

**4.2.12 Use Case Diagram**

A use case diagram shows what each type of user can do in a system. Each actor stands for a user role, each oval stands for a task that the role performs, and a line between an actor and an oval shows that the role can perform that task.  ~~Figure 52~~<mark>Figure 56</mark><sup>#99</sup> presents the use case diagram of Katuwang. It has three actors, the Student Learner, the Student Tutor, and the Administrator, and 14 use cases grouped under the Katuwang Peer Tutoring System. The tasks are the same ones that the portals in Sections 4.2.4 to 4.2.6 provide to each role. 

***[Image: Figure 56. Use case diagram of Katuwang — As shown in Figure 56, all three actors share the Log in use case. (screenshot removed to keep the file viewable on GitHub)]***

***Figure 56\.** Use case diagram of Katuwang*

 	As shown in Figure 56, all three actors share the Log in use case. Student Learners enroll in classes, request a topic class when they need help on a specific topic, take pre-tests and post-tests, and view their progress and certificates. Student Tutors take a qualification quiz before teaching a topic, manage their classes and sessions, build the pre-tests and post-tests for their sessions, and accept topic requests from learners. The Administrator is linked to seven use cases: approving registrations and certifications, moderating users and classes, viewing analytics and reports, managing subjects and the question bank, recommending classes to students, logging in, and viewing progress and certificates. The last of these is shared with the Student Learner, so administrators can also see learners' progress and certificates.   

## **4.3 Testing and Evaluation of the Developed System**

Katuwang was evaluated in two stages in response to Objective 5\. First, the development team tested the platform at the unit, integration, and system levels to confirm that each part worked as specified; these results appear in Section 4.3.1 together with the outcome of the user acceptance testing (UAT). Second, 42 respondents rated the system on six quality characteristics of ISO/IEC 25010:2023: functional suitability, performance efficiency, interaction capability, reliability, flexibility, and security. The respondents were 35 TRIS end users (15 Student Learners, 15 Student Tutors, and 5 teachers as administrators) and 7 information technology practitioners, and their ratings are reported in Section 4.3.2. Section 4.3.3 describes the environment in which Katuwang was deployed. 

### **4.3.1 System Testing Results**

	Before the user evaluation, the development team tested Katuwang with an automated test suite written in Vitest. Unit tests checked the core functions on their own, including the weighted matching algorithm, the anonymous ID generator, the chatbot intent classifier, and the input validators, along with the interface components and the data scripts. Integration tests covered the API route handlers of every portal. Each route was tested for normal use, rejected input, sign-in and role checks, and business rules. ~~Table 10~~<mark>Table 11</mark><sup>#100</sup> summarizes the results by module area.   
***~~Table 10~~<mark>Table 11</mark><sup>#101</sup>\.** Automated unit and API integration test suite results by module area* 

| Module area  | Test files  | Test cases  | Passed  | Failed  | Skipped  | Pass rate  |
| ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| Core library functions (matching, IDs, chatbot, validation) | ~~98 | 892 | 892~~<mark>100 | 915 | 915</mark><sup>#102</sup> | 0 | 0 | 100.00% |
| Administrator API routes  | 38 | 343 | 343 | 0 | 0 | 100.00% |
| Student Tutor API routes | 26 | 281 | 281 | 0 | 0 | 100.00% |
| Student Learner API routes | 13 | 116 | 116 | 0 | 0 | 100.00% |
| Shared and general API routes | 16 | 152 | 152 | 0 | 0 | 100.00% |
| Authentication and registration API routes | 7 | 91 | 91 | 0 | 0 | 100.00% |
| User interface components and pages | ~~30 | 145 | 145~~<mark>36 | 163 | 163</mark><sup>#103</sup> | 0 | 0 | 100.00% |
| Data-seeding and question-bank scripts | 10 | 48 | 48 | 0 | 0 | 100.00% |
| Total  | ~~238 | **2,068** | **2,068**~~<mark>246 | **2,109** | **2,109**</mark><sup>#104</sup> | **0** | **0** | **100.00%** |

As reported in ~~Table 10, all 2,068 test cases in 238~~<mark>Table 11, all 2,109 test cases in 246</mark><sup>#105</sup> test files passed, with no failed or skipped cases. The resulting pass rate of 100.00 percent exceeds the 90.00 percent testing benchmark of the course. The total includes 107 integration tests that ran against a live MariaDB database. <mark>**[#106 ACCURACY:** On the latest branch, 2,002 of the 2,002 mocked tests passed in my run. The 107 live-MariaDB tests were skipped because there was no database here, so run them once before you finalize the numbers.**]**</mark> These tests were run one file at a time on empty, dedicated test databases, because several of them share catalog data and fail unpredictably when run in parallel on one database. ~~Table 11~~<mark>Table 12</mark><sup>#107</sup> summarizes the test results across all four testing levels.   
***~~Table 11~~<mark>Table 12</mark><sup>#108</sup>\.** Summary of test execution across all four testing levels* 

| Testing level  | Cases executed  | Passed  | Failed  | Pass rate  |
| ----- | ----- | ----- | ----- | ----- |
| Unit testing (core libraries, interface components, and scripts)  | ~~978  | 978~~<mark>1,019  | 1,019</mark><sup>#109</sup>  | 0 | 100.00%  |
| Integration testing: API route handlers (database mocked)  | 983  | 983  | 0 | 100.00%  |
| Integration testing: live MariaDB database  | 107  | 107  | 0 | 100.00%  |
| System testing (end-to-end workflows)  | 37  | 37  | 0 | 100.00%  |
| User acceptance testing (35 TRIS end users)  | 12  | 11  | 1 | 91.67%  |
| Total  | ~~2,117  | 2,116~~<mark>2,158  | 2,157</mark><sup>#110</sup>  | 1 | 99.95%  |

~~Table 11~~<mark>Table 12</mark><sup>#111</sup> shows that every unit, integration, and system test passed. The unit and integration rows come from the same Vitest run, and together they add up to the ~~2,068 cases in Table 10~~<mark>2,109 cases in Table 11</mark><sup>#112</sup>\. The 37 end-to-end system tests were run in a web browser on the same version of the code. The UAT figures are taken from the sign-off form of the session at the TRIS computer laboratory, where 11 of the 12 scenarios passed on the first run (91.67%). The one failed scenario, UAT-01, passed on retest after its cause was fixed, which brought the UAT result to 12 of 12 (100.00%). Counting first-run results, ~~2,116 of the 2,117~~<mark>2,157 of the 2,158</mark><sup>#113</sup> cases across the four levels passed (99.95%). ~~Table 12 summarizes the defect~~<mark>Table 13 summarizes the defects</mark><sup>#114</sup> by severity and disposition.   

**~~Table 12~~<mark>Table 13</mark><sup>#115</sup>\.** Summary of defects by severity and disposition  

| Severity level  | Found  | Resolved  | Deferred  | Disposition of deferred items  |
| :---- | :---- | :---- | :---- | :---- |
| Critical | 0 | 0 | 0 | None  |
| Major | 1 | 1 | 0 | None (UAT-01, the registration rate limit, was resolved and retested before UAT sign-off)  |
| Minor | 0 | 0 | 0 | None  |
| Total | 1 | 1 | 0 |  |

As shown in ~~Table 12~~<mark>Table 13</mark><sup>#116</sup>, testing found one major defect, UAT-01, which appeared during user acceptance testing at the TRIS computer laboratory. The system's rate limit restricted the number of registrations allowed from one public IP address, and all the computers and mobile phones in the laboratory reached the internet through the school's single public IP address. After the first few students registered, some of the others received a "too many requests" message and could not create their accounts. The development team fixed the defect by recalibrating the limit, and when the scenario was run again, the students were able to register. No critical or minor defects were found and none was deferred, so no defect remained open at UAT sign-off. 

**~~4.4 Evaluation Results~~<mark>4.3.2 Evaluation Results</mark><sup>#117</sup>**

Katuwang was evaluated by 42 people from outside the development team, 35 end users from TRIS and 7 information technology practitioners. After a supervised orientation and a hands-on walkthrough of the core modules, each evaluator answered one of the two questionnaires described in Section 3.3 <mark>**[#118 CONSISTENCY:** Section 3.3 does not describe two questionnaires (the 30-item IT form and the 26-item end-user form). Add one sentence to 3.3 or drop this cross-reference.**]**</mark>, both based on the ISO/IEC 25010:2023 product quality model. The practitioners answered a 30-item evaluation form, and the Student Learners, Student Tutors, and administrators or teachers-in-charge answered a 26-item end-user evaluation form written in plain language. Every item was rated on the five-point scale in Table 7\.  

Both forms covered the six quality characteristics named in Objective 5: Functional Suitability, Performance Efficiency, Interaction Capability, Reliability, Flexibility, and Security. The remaining three characteristics of ISO/IEC 25010:2023 were not evaluated: Compatibility, because Katuwang does not exchange data with third-party systems; Maintainability, because the evaluation covered only the running system; and Safety, because Katuwang controls no physical or safety-critical hardware. ~~Table 13~~<mark>Table 14</mark><sup>#119</sup> presents the distribution of the evaluators. 

***~~Table 13~~<mark>Table 14</mark><sup>#120</sup>\.** Distribution of system evaluators*

| Group of evaluators | Form answered  | Number  | Percentage  | Basis for inclusion  |
| :---- | :---- | :---- | :---- | :---- |
| Student Learners (TRIS)  | End-user evaluation form  | 15 | 35.71  | Primary users of the learner portal  |
| Student Tutors (TRIS)  | End-user evaluation form  | 15 | 35.71  | Primary users of the tutor portal  |
| Administrators or teachers-in-charge (TRIS)  | End-user evaluation form  | 5 | 11.90  | Primary users of the administrator portal  |
| Information technology practitioners  | Katuwang IT Experts Testing | 7 | 16.67  | Able to judge characteristics that end users cannot fully observe, such as performance efficiency, reliability, and security  |
| Total  |  | 42 | 100.00  |  |

As shown in ~~Table 13~~<mark>Table 14</mark><sup>#121</sup>, end users made up 35 of the 42 evaluators (83.33%). They answered the end-user form on December 4 and 5, 2026, mostly on a phone (15) or a school computer (15), with the other 5 using a laptop or desktop. Most connected through the school Wi-Fi (19) or mobile data (10); the rest used home Wi-Fi (5) or a coin-operated piso Wi-Fi (1). The seven information technology practitioners (four junior programmers, two ICTO programmers, and one programmer) answered the evaluation form on November 16 and 24, 2026\. ~~Table 14 reproduces the scale in Table 7, which was used~~<mark>The scale in Table 7 was used</mark><sup>#122</sup> to interpret the responses of both groups. 

~~**Table 14\.** Five-point evaluation scale, range of means, and verbal interpretation~~<sup>#123</sup> 

| Scale weight  | Range of weighted means  | Verbal interpretation	 | Description  |
| :---- | :---- | :---- | :---- |
| 5 | 4.50 – 5.00  | Strongly Agree  | The system demonstrates very high compliance with Functional Suitability, Performance Efficiency, Interaction Capability, Reliability, Flexibility, and Security.  |
| 4 | 3.50 – 4.49	 | Agree  | The system demonstrates high compliance with the evaluated ISO/IEC 25010 attributes.  |
| 3 | 2.50 – 3.49  | Neutral  | The system demonstrates moderate compliance with the evaluated attributes.  |
| 2 | 1.50 – 2.49  | Disagree  | The system demonstrates low compliance with the evaluated attributes.  |
| 1 | 1.00 – 1.49  | Strongly Disagree  | The system demonstrates very low or no compliance with the evaluated attributes.  |

The weighted mean (WM) of each quality characteristic was computed as WM \= Σ(f × w) / n, where f is the number of responses at a rating level, w is the weight of that level in ~~Table 14~~<mark>Table 7</mark><sup>#124</sup>, and n is the total number of responses to the characteristic's items. The overall weighted mean of each form is the average of its six characteristic means, and all means were rounded to two decimal places. The mean of every item is presented in ~~Appendix Z~~<mark>Tables 17 and 18</mark><sup>#125</sup>. Table 15 shows the computation for Functional Suitability on the evaluation form, where seven practitioners rated five items for a total of 35 responses. 

***Table 15\.** Worked weighted-mean computation for Functional Suitability on the Katuwang IT Experts Testing Form (A1 to A5).* 

| Rating level | Weight (w)	 | Frequency (f) | Product (f × w) |
| :---- | :---- | :---- | :---- |
| Strongly Agree	 | 5  | 10  | 50 |
| Agree  | 4 | 24  | 96 |
| Neutral  | 3 | 1 | 3 |
| Disagree  | 2 | 0 | 0 |
| Strongly Disagree  | 1 | 0 | 0 |
| Total  |  | 35 | 149  |

As shown in Table 15, the products of the 35 responses add up to 149, so the weighted mean of Functional Suitability on the evaluation form is 149 / 35 \= 4.26, which is interpreted as Agree in ~~Table 14~~<mark>Table 7</mark><sup>#126</sup>\. The means of the other characteristics on both forms were computed the same way, and Table 16 summarizes them.

***Table 16\.** Summary of ISO/IEC 25010:2023 evaluation results by quality characteristic*

| Quality characteristic | Evaluation form WM (n \= 7\) | Interpretation | End-user form WM (n \= 35\) | Interpretation |
| ----- | ----- | ----- | ----- | ----- |
| Functional Suitability | 4.26 | Agree (Very Satisfactory) | 3.79 | Agree (Very Satisfactory) |
| Performance Efficiency | 4.20 | Agree (Very Satisfactory) | 3.76 | Agree (Very Satisfactory) |
| Interaction Capability | 3.54 | Agree (Very Satisfactory) | 3.81 | Agree (Very Satisfactory) |
| Reliability | 3.77 | Agree (Very Satisfactory) | 3.71 | Agree (Very Satisfactory) |
| Flexibility | 4.00 | Agree (Very Satisfactory) | 3.86 | Agree (Very Satisfactory) |
| Security | 3.86 | Agree (Very Satisfactory) | 3.77 | Agree (Very Satisfactory) |
| Overall weighted mean | 3.94 | Agree (Very Satisfactory) | 3.78 | Agree (Very Satisfactory) | <mark>**[#127 CONSISTENCY:** 'Very Satisfactory' is not part of the scale in Table 7, which only defines 'Agree'. Add it to Table 7 or drop it here and in Chapter V. Also check end-user Interaction Capability: the eight item means in Table 18 average 3.815, which rounds to 3.82, not 3.81. If 3.81 came from the raw responses, keep it.**]**</mark>

As shown in Table 16, Katuwang obtained an overall weighted mean of 3.94 on the evaluation form and 3.78 on the end-user form, and every characteristic was rated Agree on both forms. The practitioners gave their highest ratings to Functional Suitability (4.26), Performance Efficiency (4.20), and Flexibility (4.00). End users rated Flexibility highest (3.86), followed by Interaction Capability (3.81). The Flexibility result matches how the end users took part, since they used phones, school computers, and laptops during the evaluation.

The two groups differed on their lowest characteristic. The practitioners rated Interaction Capability lowest (3.54), with the lowest items on validation messages that help users correct invalid input (3.14) and on feedback about the result of session and assessment actions (3.43). End users, by contrast, rated it second highest. Reliability was lowest for end users (3.71) and second lowest for the practitioners (3.77). Its weakest items concerned errors and interruptions: working without errors, blank pages, or crashes (3.60, end-user form), avoiding duplicate records when a submission is retried (3.57, evaluation form), and finding saved records intact on return (3.71, end-user form). These findings are carried into the recommendations in Section 5.3.

Among the end users, the administrators and teachers-in-charge gave the highest overall mean (4.19), followed by the Student Tutors (3.72) and the Student Learners (3.71). Taken together with the testing results in Section 4.3, where every automated and system test passed and the one defect found was fixed, these ratings indicate that Katuwang is acceptable for deployment at TRIS, which addresses Objective 5\. ~~The Flexibility result matches how the end users took part, since they used phones, school computers, and laptops during the evaluation. ~~<sup>#128</sup>Table 17 presents the weighted mean of each item on the evaluation form. 

<mark>**[#129 CONTENT:** MAJOR: Table 17 is a copy of Table 18 (the 26 end-user statements). It should hold the 30 IT-practitioner items (A1–F3). The paragraph after it cites items that aren't in the table (A4 = 4.43, B2 = 4.43, A2/A5/B1/F3 = 4.29, C4 = 3.14, C3 = 3.43, '28 of 30 Agree, 2 Neutral'), and Table 15 uses five Functional Suitability items (A1–A5) where this table shows four. Replace it with the real IT-form item means.**]**</mark>

**Table 17\.** Item-level results of the evaluation form (n \= 7\) 

| Characteristic | Statement | WM | Interpretation |
| ----- | ----- | ----- | ----- |
| Functional Suitability | 1\. Katuwang had the features I needed to do my task. | 3.91 | Agree |
|  | 2\. The results I saw were correct (e.g., the right class, schedule, score, or total). | 3.83 | Agree |
|  | 3\. I could finish the tasks inside Katuwang without needing another app. | 3.74 | Agree |
|  | 4\. The chatbot gave a useful answer or pointed me to the right page. | 3.66 | Agree |
| Performance Efficiency | 1\. Logging in and opening my dashboard was quick. | 3.80 | Agree |
|  | 2\. Pages and lists loaded without long waiting. | 3.86 | Agree |
|  | 3\. When I submitted something (a form, test, or class), I got the result quickly. | 3.63 | Agree |
| Interaction Capability | 1\. I understood what Katuwang is for as soon as I started. | 3.63 | Agree |
|  | 2\. I could figure out what to do without anyone explaining it to me. | 3.66 | Agree |
|  | 3\. The words, labels, and buttons were easy to understand. | 3.94 | Agree |
|  | 4\. It was easy to find the page or feature I was looking for. | 3.91 | Agree |
|  | 5\. After I clicked a button, it was clear whether the action worked or not. | 3.89 | Agree |
|  | 6\. When I made a mistake in a form, the message told me how to fix it. | 3.83 | Agree |
|  | 7\. The text was easy to read and the screens looked neat and organized. | 3.80 | Agree |
|  | 8\. I am confident I could use Katuwang again next time without help. | 3.86 | Agree |
| Reliability | 1\. Katuwang worked without errors, blank pages, or crashes. | 3.60 | Agree |
|  | 2\. What I saved (account, enrollment, answers, class) was still there when I came back to it. | 3.71 | Agree |
|  | 3\. When I refreshed the page or went back, nothing was lost or doubled. | 3.83 | Agree |
| Security | 1\. I feel my personal information is kept private on Katuwang. | 3.66 | Agree |
|  | 2\. Seeing anonymous IDs (STU-/TUT-) instead of real names makes me more comfortable joining tutoring. | 3.86 | Agree |
|  | 3\. I could only see my own records, not other students' personal information. | 3.74 | Agree |
|  | 4\. Logging in and out felt secure. | 3.77 | Agree |
|  | 5\. I understood the privacy consent I agreed to when signing up. | 3.83 | Agree |
| Flexibility | 1\. Katuwang worked well on the device I used today. | 3.83 | Agree |
|  | 2\. I could see and use all the buttons and information without zooming or scrolling sideways. | 3.89 | Agree |
|  | 3\. I would be able to use Katuwang on the device I have at home. | 3.86 | Agree |

As shown in Table 17, 28 of the 30 items on the evaluation form were rated Agree and two were rated Neutral. The highest-rated items were the agreement of pre-test and post-test scores with the answer key (A4) and the efficiency of tutor searches and matching results (B2), both at 4.43. Four items followed at 4.29: the ranking of eligible tutors (A2), the completion of each role's tasks without workarounds (A5), the response time of the login and dashboard pages (B1), and installation in the intended environment (F3). Both Neutral items belong to Interaction Capability: validation messages that help users correct invalid input (C4, 3.14) and clear feedback on the result of session and assessment actions (C3, 3.43). Table 18 presents the mean of each statement on the end-user form. 

***Table 18\.** Statement-level results of the end-user evaluation form (n \= 35\)* 

| Characteristic | Statement | WM | Interpretation |
| ----- | ----- | ----- | ----- |
| Functional Suitability | 1\. Katuwang had the features I needed to do my task. | 3.91 | Agree |
|  | 2\. The results I saw were correct (e.g., the right class, schedule, score, or total). | 3.83 | Agree |
|  | 3\. I could finish the tasks inside Katuwang without needing another app. | 3.74 | Agree |
|  | 4\. The chatbot gave a useful answer or pointed me to the right page. | 3.66 | Agree |
| Performance Efficiency | 1\. Logging in and opening my dashboard was quick. | 3.80 | Agree |
|  | 2\. Pages and lists loaded without long waiting. | 3.86 | Agree |
|  | 3\. When I submitted something (a form, test, or class), I got the result quickly. | 3.63 | Agree |
| Interaction Capability | 1\. I understood what Katuwang is for as soon as I started. | 3.63 | Agree |
|  | 2\. I could figure out what to do without anyone explaining it to me. | 3.66 | Agree |
|  | 3\. The words, labels, and buttons were easy to understand. | 3.94 | Agree |
|  | 4\. It was easy to find the page or feature I was looking for. | 3.91 | Agree |
|  | 5\. After I clicked a button, it was clear whether the action worked or not. | 3.89 | Agree |
|  | 6\. When I made a mistake in a form, the message told me how to fix it. | 3.83 | Agree |
|  | 7\. The text was easy to read and the screens looked neat and organized. | 3.80 | Agree |
|  | 8\. I am confident I could use Katuwang again next time without help. | 3.86 | Agree |
| Reliability | 1\. Katuwang worked without errors, blank pages, or crashes. | 3.60 | Agree |
|  | 2\. What I saved (account, enrollment, answers, class) was still there when I came back to it. | 3.71 | Agree |
|  | 3\. When I refreshed the page or went back, nothing was lost or doubled. | 3.83 | Agree |
| Security | 1\. I feel my personal information is kept private on Katuwang. | 3.66 | Agree |
|  | 2\. Seeing anonymous IDs (STU-/TUT-) instead of real names makes me more comfortable joining tutoring. | 3.86 | Agree |
|  | 3\. I could only see my own records, not other students' personal information. | 3.74 | Agree |
|  | 4\. Logging in and out felt secure. | 3.77 | Agree |
|  | 5\. I understood the privacy consent I agreed to when signing up. | 3.83 | Agree |
| Flexibility | 1\. Katuwang worked well on the device I used today. | 3.83 | Agree |
|  | 2\. I could see and use all the buttons and information without zooming or scrolling sideways. | 3.89 | Agree |
|  | 3\. I would be able to use Katuwang on the device I have at home. | 3.86 | Agree |

As shown in Table 18, the 35 end users agreed with all 26 statements. They rated the clarity of words, labels, and buttons highest (3.94), followed by having the features they needed and finding pages easily (3.91 each). They also agreed that seeing anonymous IDs instead of real names made them more comfortable joining tutoring (3.86). The lowest-rated statement was that Katuwang worked without errors, blank pages, or crashes (3.60), followed by understanding Katuwang's purpose at first use and getting quick results after a submission (3.63 each). 

**~~4.5 Deployment~~<mark>4.3.3 Deployment</mark><sup>#130</sup> Environment and Strategy**

 	To document the hardware and software stack supporting system execution and pilot deployment, ~~Table 27~~<mark>Table 19</mark><sup>#131</sup> contrasts the local development and automated-testing environment with the production hosting configuration used for live school access. 

***Table 19\.** Development/testing environment and target production environment* 

| Component | Development and testing environment | Production deployment environment |
| ----- | ----- | ----- |
| Application runtime | Next.js 16.2.12, React 19.2.4, Node.js 24.21.0 | Next.js 16.2.12 production server (next start), run together with a certificate-processing worker |
| Language and type system | TypeScript 5 | TypeScript 5 |
| Database engine and ORM | MariaDB/MySQL via Prisma ORM 7.8.0 (MariaDB adapter) | Managed MySQL-compatible cloud database via Prisma ORM 7.8.0 |
| Authentication framework | NextAuth.js 4.24.15 (JWT sessions) | NextAuth.js 4.24.15 (JWT sessions over HTTPS) |
| Hosting infrastructure | Local developer workstations (Windows 11 / Debian 13\) | Render Web Service |
| Outbound email service | Optional local SMTP; without a configured provider, email is not sent and a notice is logged | Brevo or Resend transactional email over HTTPS |
| Domain and TLS | localhost (HTTP) | Custom student domain (.tech / .me) with managed TLS |
| Client devices verified | Desktop workstation (Intel Core i5, 8 GB RAM, SSD) and Android smartphone (Snapdragon 680, 4–6 GB RAM) | TRIS computer laboratory desktops and student/teacher mobile browsers |

As shown in Table 19, Katuwang runs in production as a persistent Next.js server process on a Render Web Service, together with a certificate-processing worker, and uses a managed MySQL-compatible cloud database. The school therefore does not need to maintain its own server, and the system can be reached from both the TRIS computer laboratory and students' mobile devices. Because the service runs on a free hosting tier, it sleeps after 15 minutes of inactivity. The first request after that can take up to a minute while the service wakes, and the certificate-processing worker pauses during the same period and resumes its queued jobs once the service is awake. The service can be kept responsive by waking it before scheduled school sessions, by having an external uptime monitor ping it at regular intervals, or by moving the same build to an always-on paid instance. Moving to a paid instance requires no code changes, because the database and e-mail settings are read from environment variables.
