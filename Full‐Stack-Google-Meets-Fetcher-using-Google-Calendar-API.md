
## Overview
This full-stack application allows users to fetch and display their **Google Meet/Hangout** events from **Google Calendar** using the Google Calendar API. Users can sign in with Google, view scheduled and past meetings, and add/edit notes for each meeting.

### Technologies Used
- **Frontend:** React.js, JavaScript
- **Backend:** GoLang, Gin Framework
- **Database:** PostgreSQL
- **Caching:** Redis
- **Containerization:** Docker, Docker Compose

---

## Application Flow

### **Frontend Flow**
1. **User Authentication**
   - User clicks **Sign in with Google** button.
   - Redirects to Google Authentication page for user consent.

2. **Redirects to Backend**
   - Upon successful authentication, the user is redirected back to the backend with an **authorization code**.

### **Backend Flow**
3. **Access Token Retrieval**
   - The backend exchanges the authorization code for an **Access Token**.
   - This token is used to fetch user details and calendar events.

4. **User Profile Fetching & Storage**
   - The backend retrieves user details (userId, name, email) using the **Google People API**.
   - A new user is created in the `Users` table if not already present.

5. **Fetch Meetings from Google Calendar**
   - The backend sends a request to the **Google Calendar API** to fetch all events.
   - Filters only **Google Meet** (Hangout) events.
   - Stores relevant meeting data in the `Meetings` table with a foreign key (`UserId`).

6. **Session Creation**
   - A session is created and sent back to the frontend as a **cookie**.
   - The session info is stored in **Redis** for faster retrieval.
   - User is redirected to `/my-meetings`.

### **Frontend UI for Meetings**
7. **Displaying Meetings**
   - User sees two tabs: **Scheduled** and **Past** meetings.
   - Meetings are fetched from the backend and displayed accordingly.

8. **Adding or Editing Notes**
   - Users can add/edit notes for a specific meeting using **Quill Editor**.
   - Notes are stored in the database with a reference to the meeting (`MeetingId`).

### **Backend Notes Handling**
9. **Notes Management**
   - The backend appends or overwrites the notes based on `notesId`.
   - Notes updates are reflected in the frontend.

---

## Database Schema

### Users Table
| Column   | Type      | Description            |
|----------|----------|------------------------|
| user_id       | TEXT     | Primary Key            |
| user_name     | STRING   | User's full name       |
| email_address    | STRING   | User's email address   |
| access_token | STRING   | Google OAuth Access Token       |

### Meetings Table
| Column    | Type      | Description                           |
|-----------|----------|---------------------------------------|
| meeting_id        | UUID     | Primary Key                           |
| user_id   | UUID     | Foreign Key - References `Users.id`  |
| meeting_title     | STRING   | Meeting title                         |
| meeting_starttime| TIMESTAMP| Start time of the meeting            |
| meeting_endtime  | TIMESTAMP| End time of the meeting              |
| notes     | TEXT     | Notes added by the user              |
| meeting_organizer     | TEXT     | Organizer of the meeting            |


## Future Enhancements
- Implement a **notification system** for upcoming meetings.
- Allow users to **sync notes** back to Google Calendar event descriptions.
- Add **pagination** for better event listing.

---

