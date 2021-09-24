***
# Welcome to the FS-CSCI150-F21-Team9 wiki!
## 1. Introduction
### 1.1 Purpose: 
The project that our group decided upon is a task manager web application, called Pawlender. This web application will have many features and will be oriented towards Fresno State students by having the Fresno State schedule (all events) automatically synced to the task manager. 

### 1.2 Scope:
Some of the main features of this web application will be automatic calendar updates: sporting events, important dates, it will be linked to the students Fresno State mail. This application will also have a schedule feature along with alerts/reminders, there will also be a section for note taking and have an option to create lists, the final feature will be a progress bar/ring that will display words of encouragement and will fill up as the student completes daily tasks. 

### 1.3 Definitions:
Calendar: Monthly view of student’s events. 
Task Manager: Section that allows users to record ideas or events. 
Progress Bar: A bar across the screen that shows the progress of our daily goals. Intended to motivate users to complete their tasks.
Daily Tasks: Section on the calendar page that shows tasks. 
 

## 2. Description
> > ### 2.1 The Client
> > The website is our client and it stores the users' information. Once the users logged into the website, they can choose which features they will be using. The data input by the users will be store in a database and users can share their data to other users. 
> > 
> > ### 2.2 The Server
> > 
> > ### 2.3 The Database
> > The database stores users' information. When users logged in to their account, the data previously stored will be displayed. The database will store the users' log-in information, the schedule that they created, and the notes they made.

## 3. Requirements
> > ### 3.1 UI Requirements: Home page, sign up page, login page, calendar page, notes page, progress bar,
> >
> > Upon running the IP address, a window will display the sign-up/login page. On the left side of the page, it will prompt the user for a 
> >  username and password and save it to the database. On the right side, it will display a slideshow of the features provided (i.e. calendar, 
> > taskbar). After signing in, the user will be redirected to the home page which displays snippets of both the calendar and taskbar features that 
> >  redirect the user to the feature upon clicking on it.
> >
> >
> > ### 3.2 Functional Requirements
> > > > 3.2.1 ID: FD1
> > > > >* Login page
> > > > >* Description: prompt user to login or sign up in order to allow users to use the features of the website.
> > > > >* Rationale: To store the user authentication and display the data previously saved by the user.
> > > > >* Dependency: N/A
> >
> >
> > > > 3.2.2 ID: FD2
> > > > >* Home page
> > > > >* Description: Home page for the website after users logged in.
> > > > >* Rationale: It lets users choose which page they want to use.
> > > > >* Dependency: FD1
> >
> >
> > > > 3.2.3 ID: FD3
> > > > >* Schedule page
> > > > >* Description: Display calendar, schedule and task. Users can create their own schedule and tasks. They can also share their schedule with other users.
> > > > >* Rationale: Allow users to make schedules or create tasks quickly and share with other users
> > > > >* Dependency: FD2
> >
> > 



> > ### 3.3 Non-functional Requirements
> > > > 3.3.1 NFR1 
> > > > >* ID: Performance
> > > > >* Description: Web Page is loaded based on the internet connection from the user, and depending on the webpage they are in, some pages may require more loading time depending on the content they display.

## 4. Prioritization
> > | Week | Back End | Front End |
> > | --- | --- | --- |
> > | 9/14 | Php, FireBase, Python | JavaScript, HTML, CSS |
> > | 9/21 | FireBase SetUp | Web Page Layout |


## 5. Diagrams
### Wireframe
![Login Page](https://github.com/FS-CSCI150-F21/FS-CSCI150-F21-Team9/blob/main/wiki-img/login-page.PNG)