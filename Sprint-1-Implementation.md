### Overview
For our first sprint, our team started working on the StudentAtlas website and putting together some of the main features we planned during our earlier deliverables. We divided the work among our group members so everyone could focus on a different part of the website.

Our main focus for this sprint was getting the frontend set up and creating the first working parts of StudentAtlas.
### Original Use Case Diagram
<img width="554" height="407" alt="Screenshot 2026-11-04 at 8 52 28 PM" src="https://github.com/user-attachments/assets/6338e83c-1333-4e1c-854f-99858c3ea466" />

### Revised Use Case Diagram Sprint 1

<img width="978" height="653" alt="Screenshot 2026-11-05 at 12 08 42 AM" src="https://github.com/user-attachments/assets/a49de988-9d28-4296-adb7-10a919ecaaf2" />

### Changes
For Sprint 1, we updated our original use case diagram to reflect the features our team worked on during this sprint.

Our original diagram included several features we wanted StudentAtlas to have. For the revised diagram, we focused more on the features we actually started implementing, including the main dashboard, adding applications, updating application statuses, filtering applications, and viewing follow-up dates.

We also included smaller actions, such as entering application details, selecting a status, and applying filters, to show how users interact with these features.

Some features, like saving job resources, managing documents, and accessing the Career Hub, are still planned for future development.

Overall, the revised diagram shows the progress we made during Sprint 1 and what we still plan to work on in upcoming sprints.

### GitHub Sprint 1 Project Board

The project board organizes and tracks the features implemented during Sprint 1. 

https://github.com/users/mivelelia05/projects/1


### Frontend Setup

We decided to use React and Vite for our frontend. This allows us to work on separate components and eventually connect everything together.

We created a `frontend` folder in our GitHub repository where we can keep our React files and share our work with the rest of the team.

### Main Dashboard

We created the main dashboard using React and CSS. The dashboard is the first page users see when they open StudentAtlas.

It includes:
*  A navigation bar for the different sections of the website.
*  A welcome message.
*  Four cards for Application Tracker, Search Resources, Document Hub, and Career Hub.
*  A table showing recent applications.
*  A table showing upcoming deadlines.

We also changed the colors to match the neutral color theme our group agreed on.

For now, the tables display sample information, and some of the navigation links are not connected yet. We plan to connect everything as the other features are completed.

### Add Application Feature

Another feature we worked on was the Add Application form. This allows students to enter information about jobs or internships they have applied to.

Users can enter the company name, position, application date, current status, and any additional notes.

When an application is submitted, the form displays a success message and adds the information to a list stored in React.

We tested this feature and confirmed that the submitted applications appeared in the browser console. However, the applications are not permanently saved yet, and they do not automatically appear in the dashboard's Recent Applications table.

### Testing

After adding the components to GitHub, we downloaded the updated project and ran it locally to make sure everything was working.

We were able to open the dashboard and test the Add Application form by entering sample applications.

Both components displayed correctly, and the Add Application form successfully passed the information into React.

### Challenges and Improvements

One challenge was getting everyone set up with React and making sure we could access the same project files through GitHub.

Since everyone is working on different features, we also need to make sure the components work together once they are finished.

Another thing we noticed during testing is that the applications are only stored temporarily. We will need to work on saving the information and displaying it in the application tracker.

### Next Steps

For our next sprint, we plan to continue connecting the different components and adding more functionality to StudentAtlas.

We also want to make sure users can navigate between pages and view the applications they have submitted.

As more features are completed, we will continue testing the website and making improvements based on feedback.

### Summary

Overall, we made progress during our first sprint by setting up the frontend and creating the main dashboard and Add Application form. There is still more work to do, but we now have a starting point that we can continue building on in the next sprint.

### Implementation Summary
For Sprint 1, our team used React, JavaScript, and CSS to build the main features of StudentAtlas.
* App.jsx: Connects the components and manages application data.
* Dashboard.jsx /.css: Creates and styles the main dashboard and navigation.
* AddApplication.jsx/.css: Allow users to add job applications.
* ApplicationStatus.jsx/.css: Allow users to update application statuses.
* FilterApplicationsFollowUp.jsx/.css: Allow users to filter applications and view follow-up dates.
* main.jsx: Loads the React application.

These files make up our Sprint 1 MVP. We plan to improve the features and connect everything more fully in future sprints.