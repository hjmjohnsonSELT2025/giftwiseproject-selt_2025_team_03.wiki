[Home](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/wiki)
# Sprint 3 Summary

## UI Sketches

**Pictured below are our lo-fi sketches for Sprint 3 features:**

### 1. Recipients List
![Recipients List](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/sprint3_add_recipient_sketch.png)

### 2. Edit Event
![Edit Event](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/sprint3_edit_event_sketch.png)

### 3. Gift List
![Gift List](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/sprint3_gifts_sketch.png)

### 4. Gift Form
![Gift Form](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/sptint3_add_gift_sketch.png)

---

## Sprint 3 User Flow Storyboard
![User Flow Storyboard](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/spint3_storyboard_sketch.png)

**Navigation Flow:**
- New users: Login → Sign Up → Dashboard
- Returning users: Login → Dashboard
- Managing recipients: Dashboard → Recipients List → Add/Edit/Delete
- Managing events: Dashboard → Events List → Add/Edit/Delete
- Managing Gift Ideas: 
- Logout: Any page → Login

## Database Schema

### Tables for Sprint 3
![Database Schema](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/sprint3_database_schema_part1.png)
![Database Schema](https://github.com/hjmjohnsonSELT2025/giftwiseproject-selt_2025_team_03/blob/vukovic_sprint2_images/sprint3_database_schema_part2.png)

---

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

EventInvitations Table:
- Allows one user to invite another to an user event
- Tracks invitation status
- Prevents duplicate inivitations for the same event and invitee

Attendees Table:
- Tracks which users are attending an event and their role
- Belongs to event and user
- Ensures a user cannot attend the same event more than once

EventMessages Table
- Stores messages sent by users in a specific event
- Belongs to event and user

Chats Table
- Represents AI or user chat sessions related to a specific event-recipient pair
- Belongs to event recipient and user
- Has many messages

Messages Table
- Stores individual messages in a chat
- Belongs to chat
- Tracks tokens, raw content, and message role

Models Table
- Stores AI model information used for chats
- Includes provider, model type, capabilities, context window, pricing, and metadata
- Has many chats and messages

ToolCalls Table
- Tracks tool calls made during AI chat
- Belongs to a message
- Stores tool name and json arguments

ActiveStorageBlobs Table
- Stores metadata for uploaded files
- Has many attachments and variant records

ActiveStorageAttachments Table
- Links uploaded files to any record in the app
- Belongs to a blob

ActiveStorageVariantRecords Table
- Stores image or file variants
- Belongs to a blob

---

## Summary of Iteration

### Feature Completion

**List of selected features for Sprint 3:**
* **Create page for User Profile** - Completed
* **Delete event** – Completed
* **Set gift status** - Completed
* **View gift status** - Completed
* **Hide gift ideas from recipients** - Completed
* **Edit event details** - Completed
* **Session management** - Completed
* **Profile customization** - Completed
* **Send Notification To User** - Completed
* **Allow user to disable notifications** - Completed
* **View all events** - Completed
* **Using LLM for Gift Ideas** - Completed


**Summary:** For Sprint 3, We have built on out progress from sprint 2. We built on the the recipients and event pages adding functionality so that the user can search through and find any events or recipients that we have added. We have also added the functionality to add gift ideas for events and users. We integrated LLM for gift suggestions. Finally, we have added notifications for users to be notified about their events that are in a day or in a week.

---

## Mitigation Actions for Future Iterations
* Write tests before implementation code
* Start working on the Sprint earlier

---

## Conclusion
**Sprint Results:** Sprint 3 has progressed well, we have been able to set up a working application to present as our final product. We fixed up our existing views, as well our adding extra features. We have been more successful using Github and our different branches. We were successful in splitting up assignments between everyone in the group. In the future we want to ensure that we write tests before implementing code and starting our sprint earlier.
