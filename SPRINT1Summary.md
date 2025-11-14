# Sprint 1 Summary

## UI Sketches

### 1. Login Page
![Login Page](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/login_sketch.png)

*Users can log into their account with email and password*

### 2. Registration Page
![Registration Page](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/registration_sketch.png)

*New users create an account with basic information*

### 3. Dashboard

![Dashboard](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/dashboard_sketch.png)

*Main home page showing navigational options and recent activity*

### 4. Create Recipient Form
![Recipient Form](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/recipient_form_sketch.png)

*Form to add a new gift recipient with their details*

### 5. Recipients List
![Recipients List](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/recipient_list_sketch.png)

*View all recipients with options to edit or delete*

## Sprint 1 User Flow Storyboard
![User Flow Storyboard](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/sprint_1_storyboard.png)

1. **New User Path:**
   Login Page → Click "Sign Up" → Signup Page → Submit Form → Dashboard

2. **Returning User Path:**
   Login Page → Enter credentials + Click Login → Dashboard

3. **Managing Recipients:**
   Dashboard → Click "Recipients" nav → Recipients List
   Recipients List → Click "+ Add Recipient" → Create Recipient Form
   Create Recipient Form → Click "Save" → Recipients List

4. **Logout:**
   Any Page → Click "Logout" → Login Page

## Database Schema

### Tables for Sprint 1

![Database Diagram](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/database_diagram.png)

Users Table:
- Stores user account information
- Required fields: name, email, password

Recipients Table:
- Stores gift recipient information
- Belongs to a user (user_id foreign key)
- Contains details for AI gift suggestions

## Features Selected for Sprint 1
- User authentication (login/logout/signup)
- User dashboard with summary
- Create and view recipients
- Basic navigation

## Status
In progress Features:
- User signup with validation (email, password)
- User login with session management
- User logout
- Create recipients form
- Recipients list view with delete functionality
- Dashboard with summary card
- Basic navigation between pages

In Progress Testing:
- Cucumber acceptance tests:
- RSpec unit tests: 
- SimpleCov coverage:

In Progress Deployment:
- Successfully deployed Initial Commit to Heroku
- Git tag creation: selt2025_sprint1
- GRADING.json created and committed

## Problems Encountered
### Heroku Deployment Failed
Problem: App crashed on Heroku with database error
Solution: Ran `heroku run rails db:migrate` after deployment. Added PostgreSQL to production

## Actions for Future Iterations



[Home](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/wiki)



