# ### ## # **Deliverable 05 - Endgame Sprint**
## 1. Change log

During our MVP development and usability evaluation, we identified several changes to improve StudentAtlas's functionality and user experience.

**User Interface Changes**
- Reorganized the single-page website into separate pages and navigation tabs.
- Established a green and pink color scheme.
- Introduced color-coded application statuses and error messages.
- Improved component positioning and organization.

**Functionality Changes**
- Replaced hardcoded information with database-driven functionality.
- Identified the need for duplicate handling and one-week follow-up reminders.
- Integrated AI assistance into the search feature.
- Implemented user accounts, personal profiles, and application deletion.

## 2. Technologies Used

Throughout the development of StudentAtlas, we used several technologies and tools to help us build the website and work together as a team.

* React: We used React to develop the frontend of StudentAtlas and create reusable components for the different pages and features.
* Vite: We used Vite to run and test our frontend locally while developing the website.
* Node.js: We used Node.js to run our backend and handle server-side functionality.
* Express.js: We used Express to create API routes that allow the frontend to communicate with the backend.
* SQLite: We used SQLite to store user accounts, profiles, and job application information.
* GitHub: We used GitHub to manage our code, work on separate branches, review changes, and merge our individual contributions.
* Lucid: We used Lucid to create design diagrams that helped us visualize and document how our system works.

## 3. Contributions and Design Decisions

**Mivel Elia |**
Implementation Contributions:
For this deliverable, I mainly worked on the user registration, login, logout, and profile features. I connected these features to the backend and database so students can create their own accounts and save their personal information.
I also worked on separating user data so each student can only see their own profile and job applications. I tested this by creating different accounts and making sure that the information saved under one account did not appear under another.

**Sabrina Habib |**
Implementation Contributions:
My main contribution for this deliverable was creating and implement the Delete Application feature. This would allow students to remove job applications that they no longer needed/wanted. For this feature, I worked both on frontned and backend development to ensure that the deletion is reflected in the user interface and permanently stored in the databse. I modified FilterApplicationsFollowUp.jsx and its corresponding CSS, App.jsx, applicationRoutes.js, applicationController.js, and created 5 backend integration tests to verify successful deletion, authentication requirements, invalid application ID's, and nonexistent applications. 

**Nandita Sugasi |**
Implementation Contributions:
For this deliverable, I worked on the Separate User Data and Document Hub features. For Separate User Data, I helped make sure each student could only access their own applications, profile, and documents. I also tested it with multiple accounts to confirm the data stayed separate. I also implemented the Document Hub feature, which allows users to upload, view, download, and delete their own documents. For this feature, I worked on both frontend and backend development, including App.jsx, documentRoutes.js, documentRepository.js, and the database schema. I also tested the feature to make sure document actions worked correctly and remained connected to the logged in user.

**Shashank Pattem |**
Implementation Contributions:
In this sprint, I worked on connecting backend API endpoints and service porting. In the backend, I structured and wired the Express persistence and connected filter and creation components to these endpoints to prevent duplicates and manage information spread much more efficiently. I also created service tests for the backend to verify integration and endpoint responses between different layers, to ensure that the individual port had no effect on the outcome of the application. This allowed the application to be launched from a variety of locations regardless of the host.

**Muhammad S. Iqbal |**
Implementation Contributions:
For this deliverable, I mainly worked on the AI Search Resources and Career Hub features. I connected Gemini AI to our website so students can search for careers based on their interests, location, and personal information. I also added a feature where students can ask their own career-related questions and receive AI-generated answers.

I worked on the Career Hub, where students can save career recommendations and view them later. I also added options for students to search for jobs through LinkedIn, Indeed, Handshake, and Google Jobs. I connected these features to the backend and SQLite database so saved careers are connected to each user’s account.

### Design Decisions

**Mivel Elia:** I wanted each student to have their own account because StudentAtlas is meant to help students keep track of their personal job applications. I used session-based authentication to keep track of which student is logged in. I also made sure that their information is saved in the database so they can access it again when they log back in.

**Sabrina Habib:** The main design feature I wanted the Delete button to have was to implement a confirmation message to prevent accidental deletions. This way, the feature followed the UX principle of error prevention while also giving freedom and control to the user. I also ensured that users could only delete applications associated with their own accounts by making sure the backend validates both the application ID and the logged-in user's ID before removing the record from the database.

**Nandita Sugasi:** For the Document Hub, I wanted users to be able to manage their documents in one place while keeping each user's files private. I designed it so documents are linked to the logged in user's account, and users can upload, download, and delete only their own files. I also kept the feature consistent with the existing StudentAtlas layout and backend structure.

**Shashank Pattem:** I wanted students to be able to smoothly navigate from discovering future career paths to applying actively without losing track of important information. To accomplish this, I dynamically created searches that would connect to student roles, locations, and work arrangements. I also tested the design to ensure that area of access or porting would not be an issue with the application.

**Muhammad S. Iqbal:** I wanted the AI Search Resources page to be easy to use and give students recommendations related to what they are actually searching for. I made sure the AI focuses on the career entered by the student while also considering their skills, degree, and interests.

I also decided that career recommendations should not automatically be saved. Instead, students can choose which careers they want to save in Career Hub. This keeps the search page organized and allows students to start a new search without seeing their previous results.

### Design Diagrams

**Mivel Elia:** I created four diagrams to show how the features I implemented work and how the frontend, backend, and database communicate with each other.

* Conceptual Class Diagram
* Detailed Class Diagram
* User Registration Sequence Diagram
* User Login Sequence Diagram

LINK: https://github.com/spattemgmu/StudentAtlas/pull/31/changes#diff-b0e0fc68d4dcf644feb8d3ef3eb412f8d5527f8eb79aa8b290baa1446456d5dc

**Sabrina Habib:** My four diagrams focused on how the Delete Application feature works and how its functional requirements are represented throughout our software architecture and implementation.

- Delete Application Use Case Diagram
- Delete Application Activity Diagram
- Delete Application Sequence Diagram
- Delete Application Layered Architecture Diagram

LINK: https://github.com/spattemgmu/StudentAtlas/tree/main/Diagrams/Part_2_Sabrina


**Nandita Sugasi:** My four diagrams focused on the Document Hub and how users interact with their documents while keeping each user's data separate.

- Document Hub Use Case Diagram
- User and Documents Class Diagram
- Document Upload Sequence Diagram
- Document Delete Flowchart

LINK: https://github.com/spattemgmu/StudentAtlas/tree/main/Diagrams/Part_3_nandita6

**Shashank Pattem:** My four diagrams focused on Career Matching with the AI integration and search resource features across the Express backend layers and the SQLite database.

- Search Resources Career Diagram
- Search Resource Detailed Diagram
- Student Career Sequence Diagram
- Match Flow Sequence Diagram

LINK: https://github.com/spattemgmu/StudentAtlas/tree/main/Diagrams/Part_5_spattemgmu

**Muhammad S. Iqbal:** I created four diagrams to show how the features I implemented work and how the frontend, backend, Gemini AI, and database communicate with each other.

- Use Case Diagram
- Activity Diagram
- Sequence Diagram
- Component Diagram

LINK: https://github.com/spattemgmu/StudentAtlas/tree/main/Diagrams/Part%201_%20miqbal28
## 4. Software Reuse

**External Software Reuse**
* [React](https://react.dev/): Reusable components and state management.
* [Express.js](https://expressjs.com/): API routing and middleware.
* [SQLite](https://www.sqlite.org/): Database management.

**Internal Software Reuse**
* Authentication Middleware (requireLogin.js): We reused the existing authentication middleware to protect API endpoints and ensure that users are logged in before accessing or modifying personal information. This avoided implementing separate authentication logic for every feature.
* Application Service (applicationService.js): The Delete Application feature reused the existing removeApplication() function to validate application IDs and verify application ownership before deletion.
* Application Repository (applicationRepository.js): We reused existing repository functions, including getApplicationById() and deleteApplication(), to retrieve and remove application records from the database.
* Application Tracker (FilterApplicationsFollowUp.jsx): Rather than creating an entirely new component for application deletion, we extended the existing application tracker component to include a Delete Application button.
* Database Connection (db.js): We reused our existing database connection throughout the backend, allowing different features to access and modify information through a centralized database connection.

**Benefits of Software Reuse**

Software reuse was beneficial to our project because it reduced development effort and allowed team members to focus on implementing new features rather than recreating existing functionality. It also improved maintainability by centralizing commonly used operations.

## 5. GTA Agreement Meeting - November 20

During our November 20 meeting with the GTA, our team discussed the remaining work needed for the Endgame Sprint. We were given the option to either add an AI based feature or implement another feature that would improve StudentAtlas.

After discussing the options as a team, we decided to implement an additional feature instead of adding AI functionality. We felt this would allow us to focus on completing and improving the main features of StudentAtlas while keeping the application consistent with our original goal.

We also agreed to make sure the final features were properly connected to the database, followed our design documentation, and were fully functional for the final presentation. The team then divided the remaining work and continued implementing, testing, and documenting the final features before our final presentation.


## 6. Takeways from UX Design, Software Design and Implementation

UX Design
- Centralized Tracking & Error Prevention: Reorganized the application site multiple times to provide the user with dedicated navigation pages, such as Applications, Documents, and Career Hub, to reduce clutter and improve usability. Color-coded badges, automatic follow-up reminders, duplication checks, and confirmation alerts also help reduce user error.
- Unified Career Management: Both the Career Hub and Document Hub workflows were simplified by allowing students to upload and store any documents, which can be used with AI Career Matching and external job-site links without leaving the actual application.
- Personalized Accounts: Session-based authentication and user interface reflections tailored the overall platform design to each student while also keeping individual data private.

Software Design and Implementation
- Multi-User Isolation: In order to ensure that students cannot access other records, logins were highly enforced through middleware on protected routes and brought into each SQLite query on delete rules.
- Layered Architecture: Separating the backend into layers such as Controllers, Services, Routes, and Repositories keeps business validation separate from the direct SQL queries, making the code easier to track and identify issues, port across various environments, and verify with testing.

## 7. Future of StudentAtlas

If StudentAtlas were to continue, the next steps would be to focus on deeper automation, tighter cross-feature integration between various components, and cloud deployment.

- Automated Notifications & Sync: Expanding the application tracker and follow-ups would entail reminders along with .ics calendar exports or Google Calendar integration.
- Direct Document/Application Linking & AI Resume Assistance: Enhancing the Document Hub so students can tag and separate documents by section and attach specific document versions depending on the listing. AI can also be used to tailor resumes to specific positions and gain insights on changes needed.
- Application Tracking from Career Hub: Connecting the Career Hub to the Application Tracker directly allows students to convert any external bookmarked careers into a tracked career with intuitive steps.
- Cloud Deployment & Device Access: Migrating from a local development hosting to a larger cloud production environment with a large-scale managed database storage and mobile refinements would greatly increase student accessibility from any devices.

