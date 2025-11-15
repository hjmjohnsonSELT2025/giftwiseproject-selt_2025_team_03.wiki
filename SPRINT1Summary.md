# Sprint 1 Summary
[Home](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/wiki)

## UI Sketches

**Pictured below are our lo-fi sketches for Sprint 1 features:**

### 1. Login Page
![Login Page](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/login_sketch.png)

### 2. Registration Page
![Registration Page](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/registration_sketch.png)

### 3. Dashboard
![Dashboard](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/dashboard_sketch.png)

### 4. Create Recipient Form
![Recipient Form](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/recipient_form_sketch.png)

### 5. Recipients List
![Recipients List](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/recipient_list_sketch.png)

---

## Sprint 1 User Flow Storyboard
![User Flow Storyboard](https://raw.githubusercontent.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/main/images/sprint_1_storyboard.png)

**Navigation Flow:**
- New users: Login → Sign Up → Dashboard
- Returning users: Login → Dashboard
- Managing recipients: Dashboard → Recipients List → Add/Edit/Delete
- Logout: Any page → Login

---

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

---

## Summary of Iteration

### Feature Completion

**List of selected features for Sprint 1:**

* **User sign up** – Completed
* **User login** – Completed
* **User logout** – Completed
* **Create recipient with detailed profile** – In Progress 
* **View recipients list** – In Progress 
* **Delete recipient** – In Progress 
* **Dashboard with summary cards** – In Progress

**Summary:** For Sprint 1, We have successfully set up our development environment, GitHub repository, and deployed initial version to Heroku. Implemented features for User Login and Logout, Signup, and Dashboard. Core authentication and recipient functionality will be implemented in the next sprint. 

---

## Problems / Issues Encountered

* **Heroku PostgreSQL Configuration** – Initial deployment failed due to SQLite vs PostgreSQL mismatch. Resolved by updating Gemfile and running migrations.
* **Git Workflow and Merge Conflicts** – Learning curve with branching and pull requests.
* **Time Management** – Underestimated initial Rails setup time.

---

## Mitigation Actions for Future Iterations

* Start sprints earlier
* Implement daily standups to track progress
* Clearly assign tasks to specific team members
* Write tests before implementation code
* Use feature branches to avoid merge conflicts
* Hold each other accountable with weekly check-ins

---

## Conclusion
**Sprint Results:** Sprint 1 is progressing well. We completed planning, created UI sketches and storyboards, designed our database schema, and began implementing core features. The initial learning curve with Rails and Git slowed us slightly, but we've established good processes going forward.

**Next Steps:** Completing user authentication, finishing recipients CRUD operations, implementing dashboard functionality, and recipient functionality will get pushed into next iteration. For Sprint 2, we will focus on the user stories that contain events feature, LLM integration for gift suggestions, and UI styling improvements.

[Home](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/wiki)



