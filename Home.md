Welcome to the CS-321-Project wiki!

System Overview
Our app is a personal finance tracking app which was designed to help everybody manage and understand their finances. Users will have full control of their finances by manually logging what comes in and out of their bank account with the reassurance of knowing that their bank account information does not have to be provided if that’s what our users choose. Users will have the ability to categorize all their transactions, track monthly subscriptions, and have a visual dashboard to view weekly and monthly summaries easily. Built with our users' safety in mind our system will let  them choose how they want to share their data while having full insight on how they are using their money all within our app.

Feature List:
1. Track Savings
2. Subscription Overview
3. Categorize Overview
4. Monthly Overview
5. Weekly Overview 
6. Adding Purchases
7. Income management

Story Board for user stories below:
<img width="1000" height="773" alt="Storyboard-Template pdf" src="https://github.com/user-attachments/assets/2fe9a34c-72dc-4ba9-a7a1-a65611490b18" />
<img width="606" height="810" alt="image" src="https://github.com/user-attachments/assets/a23835ec-107c-47a1-8634-1f2b3071053b" />
## Challenges Faced During MVP Development

1. Java Swing Navigation Complexity
Java swing doesn't provide built in page navigation, as a result we had to manually transition between our pages by controlling panel visibility.
2. Formatting Issues
As Java Swing is new to us, we had formatting issues at the beginning of the UI development. We fixed this using structured layouts instead of relying on default placement.
3. Building Pie Chart Without Libraries
We implemented a pie chart using Java2D instead of using libraries. This was challenging since we had to calculate slice proportions, then convert them to angles, and render them manually using paintComponent.
4. Asset Path inconsistency Across Machines
We encountered issues loading the logo across different computers when pulled off of GitHub. A few team members ran the project from different working directories causing file paths to break. To address this, we implemented fallback logic to check multiple file paths and to display an error warning if the logo image isn't found in the directory.

## Revised Use Case Diagram Sprint 1
<img width="1070" height="570" alt="image" src="https://github.com/user-attachments/assets/4f54fd61-d249-4305-961f-861b1168a2ab" />

## Implementation Summary
- Main.java  
  Initializes the application window (JFrame), creates the main container panel, and loads all pages into the app.

- LoginPage.java  
  Handles user login by collecting username and password input and controlling the transition to the home page upon successful authentication.

- HomePage.java  
  Serves as the main navigation hub, providing buttons to access the weekly overview, monthly overview, or sign out of the application.

- WeeklyOverviewPage.java  
  Displays a weekly breakdown of spending, including daily placeholders and a calculated weekly average.

- MonthlyOverviewPage.java  
  Shows a monthly summary of spending, including total expenses and a visual breakdown of categories.

- PieChartPanel.java  
  Custom JPanel responsible for rendering a pie chart visualization of spending categories using Java graphics.

## Change Log
The changes we made to our app were just additions to the existing code. We added a database, buttons so users can manually input their income and spending, a sign up page, and now we don't have the hardcoded values anymore, we have calculations happening based off of inputs from the user. These changes were identified after the last project deliverable and we needed to add logic behind the UI, and with that logic comes places for inputs to go as well. 

## Technology Used
We used the model-view-controller design method. We used Java, Swing, awt, Flatlaf, and Sqllite. Java is for the controller/app. Swing, awt, and Flatlaf are mostly for the view/UI. Sqllite is for the model/database. 

## Contributions
Work was distributed based on frontend (UI), backend (database), and integration tasks and issues. Each member focused on specific components and collaborated where necessary. 

Madison: 
- SubscriptionPage.java (100%) 
    - Implemented UI and logic for adding subscriptions
    - Based it off of the subscription page class diagram
- IncomePage.java (100%) 
    - Impelmented UI and logic for managing Income
    - Based implementation off of income page design document
- SpendingPage.java (100%) 
    - Implemented UI and logic for managing spending
    - Based implementation off of spending page class diagram
- Database.java (80%)
    - Implemented the database and model for the system
    - Implemented the intital tables for storing manual inputs 
- Homepage.java (30%)
    - Implemented tabs for weekly and montly overview
    - Implemented buttons for adding subscriptions, income, and spending
    - Based implementation off of the Home Page design sequence diagram

Shafiya:
- TrackSavingsPage.java (100%)
- WeeklyOverviewPage.java (60%)
- HomePage.java (40%)
- LoginPage.java (60%)
- SignUpPage.java (100%)

Matthew:
- **HomePage.java** (100%)
    - Replaced GroupLayout with a BorderLayout header to prevent overlap and properly center the title
    - Improved UI sizing and placement
    - Improved logo scaling
- **LoginPage.java** (100%)
    - Replaced JText Area with JLabel to match SignUpPage
    - Cleaned up layout spacing and other UI alignment issues
- **SignUpPage.java** (100%)
    - Rebuilt layout to improve UI
    - Replaced text components with proper JLabel s
- **TrackSavingsPage.java** (100%)
    - Added home page and sign out buttons
- **AddSavingGoalsPage.java** (100%)
    - Added home page and sign out buttons

Walter:

- **PieChartPanel.java** (100%) - Implemented custom pie chart using Java2D without any chart libraries. Manually calculated slice angles, rendered slices using paintComponent, and added a legend with percentages.
- **MonthlyOverviewPage.java** (60%) - Implemented monthly overview screen and integrated it into the app navigation. Collaborated with Matthew.
- **WeeklyOverviewPage.java** (60%) - Contributed to weekly breakdown UI showing spending by day. Collaborated with Matthew.
- **HomePage.java** (30%) - Connected monthly and weekly overview pages into navigation flow, UI consistency improvements.
- **LoginPage.java** (40%) - Fixed login to authenticate against the database instead of hardcoded credentials. Added logo display with fallback path logic.
- **Database.java** (20%) - Added user authentication, user isolation via user_id filtering, and admin seed account.
- **SignUpPage.java** (20%) - Wired signup form to database to create real user accounts.

Gabriela:
- AddSavingGoalsPage(15%) 
  - Implemented the Sign out and back to homepage button
- Tracking Spending (15%)
  - Implemented the Sign out and back to homepage button
-Database (20%)
  - Implemented deleting subscription
  - implemented deleting spending
  - implemented the closing the connection from database


## Document Designs
<img width="392" height="317" alt="image" src="https://github.com/user-attachments/assets/e85d3d3d-6908-47dd-808a-b3e84fd7a1ca" />  \
This diagram represents the structure of subscriptionPage and how the input is handled and shown. Implemented in subscriptionPage.java \
Created by: Madison  \
Verified by: Shafiya\
\
<img width="437" height="262" alt="image" src="https://github.com/user-attachments/assets/e241514e-18b5-4484-a25a-f4e17d42f914" />  \
This diagram represents the structure of the incomePage and how the the income is handled. Implemented in incomePage.java  \
Created by: Madison  \
Verified by: Gabriela  
\
<img width="364" height="290" alt="image" src="https://github.com/user-attachments/assets/c0064e8b-7759-454c-b295-3add37a40eca" />  \
This diagram represents the structure of the spendingPage and how the spending inputs are handled. Implemented in spendingPage.java  \
Created by: Madison  \
Verified by: Walter  
\
<img width="455" height="310" alt="image" src="https://github.com/user-attachments/assets/9e65592c-a400-48c1-a508-326dc4a403e8" />  \
This sequence diagram represents a user navigating to the home page. Implemetned in homePage.java  \
Created by: Madison  \
Verified by: Matthew



## Software Reuse
No external code or components were resued in our financial app. All functionality was implemented by the group, we have full control over the system and design. Now we can better understand the system build because we implemented it. This approach was beneficial because it helped our understanding of the technology we used. 

## In class demo
https://docs.google.com/presentation/d/1h8E87wLWa_ZiWP-6YdClyL8pv2ETz7tY1O1GS9iuh_E/edit?usp=sharing 