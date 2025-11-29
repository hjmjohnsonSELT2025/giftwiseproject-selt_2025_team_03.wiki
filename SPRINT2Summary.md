[Home](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/wiki)
# Sprint 2 Summary

## UI Sketches

**Pictured below are our lo-fi sketches for Sprint 2 features:**

### 1. Dashboard
![Dashboard](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/images/sprint2_dashboard_sketch.png)

### 2. Create Recipient Form
![Recipient Form](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/images/sprint2_recipient_form_sketch.png)

### 3. Recipients List
![Recipient List](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/images/sprint2_recipients_list_sketch.png)

### 4. Create Event Form
![Event Form](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/images/sprint2_event_form_sketch.png)

### 5. Event List
![Event List](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/images/sprint2_events_list_sketch.png)

### 6. User Profile
![Profile](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/images/profile_sketch.png)

---

## Sprint 2 User Flow Storyboard
![User Flow Storyboard](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/images/sprint2_storyboard.png)

**Navigation Flow:**
- New users: Login → Sign Up → Dashboard
- Returning users: Login → Dashboard
- Managing recipients: Dashboard → Recipients List → Add/Edit/Delete
- Managing events: Dashboard → Events List → Add/Edit/Delete
- Logout: Any page → Login

---

## Database Schema

### Tables for Sprint 2
![Database Schema](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/images/sprint2_database_schema_sketch.png)

Users Table:
- Stores user account information
- Required fields: name, email, password

Recipients Table:
- Stores gift recipient information
- Belongs to a user (user_id foreign key)
- Contains details for AI gift suggestions

Events Table:
- Store upcoming occasions
- Belongs to a user
- Includes event details such as date, theme, budget and location

EventRecipients Table
- Join table linking events and recipients
- Represents which recipient is assigned to which event
- Tracks budget for each recipient and notes for a specific event

GiftIdeas Table:
- Stores gift suggestions for specific event-recipient pair
- Belongs to user, event_recipient
- Contains gift title, price, status, URL and notes

---

## Summary of Iteration

### Feature Completion

**List of selected features for Sprint 2:**
* **User logout** – Completed
* **Dashboard with summary cards** – Completed
* **Create page for User Profile** - In Progress
* **Create recipient with detailed profile** – Completed 
* **View recipients list** – Completed 
* **Delete recipient** – Completed 
* **Create event with details** - Completed
* **Delete event** – In Progress 
* **Add gift** - Completed
* **Gift idea tracking** - Completed
* **Assign recipients to events** - Completed
* **Gift budget** - Completed
* **Set gift status** - In Progress
* **View gift status** -In Progress
* **Hide gift ideas from recipients** - Completed (Sprint 2 scope), In Progress (Sprint 3 scope)
* **Edit event details** - In Progress
* **Session management** - In Progress
* **Profile customization** - In Progress
* **View all events** - Completed


**Summary:** For Sprint 2, We have built on out progress from sprint 1. We ensured that our login and signup pages work properly and as intended. We have set up our dashboard with summary cards, the dashboard contains buttons that allows the user to navigate to other pages on the website such as the events page, user profile page, and recipients page.

---

## Mitigation Actions for Future Iterations
* Write tests before implementation code
* Clearly assign tasks to specific team members
* Hold each other accountable with weekly check-ins

---

## Conclusion
**Sprint Results:** Sprint 2 has progressed well, we have been able to set up many different functional views for our website alongside improved UI styling. We have been more successful working together as well working with Git and our different branches. We ensured to properly merge our branches into main by using a pull request template. Moving forward we need to improve on writing tests before implementing code as well communicating the tasks of each teammate.

**Next Steps:** For sprint 3 out goal is to finish the remaining user stories left over from sprint 2. Furthermore, we want to focus LLM integration for gift suggestions as well as allowing users to collaborate on events for gifts. 