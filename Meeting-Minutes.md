## Jan 15 at 1:00 PM

**Attendance**  
All group members were present.

### Agenda
- Discuss potential novel features for the project
- Decide on tech stack
- Outline application flow and sprint planning
- Decide meeting schedule and workflow tools

### Discussion
- Proposed a novel feature called **Watch Party**.
- Identified key pain points in current cinema booking systems:
  - When booking on behalf of friends, one person has to collect payments afterward.
  - Difficulty coordinating seat selection with friends before seats get taken.
- Brainstormed how Watch Party would work: 
  - Allows a **party leader** to select seats for everyone without paying for others.
  - A **shareable invite link** will be generated. Friends must **sign up** and **add payment information** before joining.
- Created rough UI sketches, which helped determine which features to prioritize for **Sprint 2**.
- Discussed and agreed on using T3 as the tech stack.
- Walked through the overall **web application flow**.
- Reviewed which features will be implemented in which sprint.
- Decided to use **GitHub Projects** instead of Jira for workflow management since it can be publicly viewed.
- Established meeting cadence:
  - **In-person meetings:** Tuesdays after class
  - **Online meetings:** Saturdays (time to be confirmed before each meeting)

### Draft of Functional Features
- **Movie & Showtime Selection**
  - Choose movie
  - Choose timeslot
  - Grey out fully booked showtimes
- **Booking**
  - User selects number of seats from seat map
  - System auto-assigns next available seats starting from A1 in ascending order
- **Review Booking Details**
  - Display user details, showtime details, and seat details
- **Order History / Cancellation**
  - Show booked tickets with QR code
  - Allow cancellations
- **Seat Selection with Live Updates**
- **Email Confirmation with PDF Generation**
- **(Optional) AI Chatbot**
- **(Optional) Watch Party**

### Non-Functional Features
- Authentication

### Outcomes
- Agreed to explore Watch Party as a differentiating feature
- Confirmed stack T3
- Finalized meeting schedule
- Chose GitHub Projects for task management


---

## Jan 20 at 1:00 PM

**Attendance**  
All group members were present.

### Agenda
- Expand on Watch Party feasibility
- Discuss additional UI/UX ideas
- Sketch user flows

### Discussion
- Proposed the idea of adding a **3D view of the theater** for seat visualization.
- Discussed the **concurrency challenges** involved in implementing Watch Party.
- Sketched detailed **user flows** for:
  - Regular booking
  - Watch Party booking
- Concluded that Watch Party is feasible **if kept simple**, specifically:
  - No filtering logic based on number of party members
  - No immediate seat locking before actual seat selection

### Outcomes
- Agreed Watch Party can be implemented with simplified constraints, favoring this feature over Interactive 3D Seat Map View
- Improved clarity on how regular booking differs from Watch Party flow
- Identified concurrency as a key technical consideration going forward

---

## Jan 28 at 4:00 PM

**Attendance**  
All group members were present.

### Agenda
- Go through rubric items for Iteration 1 to make sure everything is checked off / meets requirements
- Discuss plan to start breaking down user stories into dev tasks

### Discussion
- Updated architecture to distinguish between client and server components, and include email server (as per TA feedback)
- Updated user stories to match desired watch party workflow
   - A watch party is created _**after**_ selecting a showtime
   - Payments are processed automatically from each party member after leader confirms the booking (including for leader)
- Kelvin will begin breaking user stories down into dev tasks, which the team can look at and discuss together

---

## Feb 3 at 1:00 PM

**Attendance**  
All group members were present.

### Agenda
- Project set up locally
- Assign tasks

### Discussion
- Dhairya will work on setting up an email server and sending test emails
- Krish will work on collecting movie data for at least 10 movies
   - Our plan is to hardcode movie details in the database (images will be loaded from links)
- Kelvin will create Prisma schema for the data models, update the README for setup instructions
- Hrutil will work on creating the a draft home page populated with hardcoded movies

---

## Feb 8 at 10:00 AM

**Attendance**  
All group members except Dhairya were present.

### Agenda
- Give updates on task progress
- Discuss further tasks

### Discussion
- Hrutil will:
   - open up a draft PR for adding the home page
   - create an issue to create a basic way to book tickets
- Krish will work on addressing comments on his PR
- Kelvin will begin setting up a testing framework
- Brought up how we need to pick up the pace if we intend to complete Sprint 2 on time


---

## Feb 19 at 10:00 AM

**Attendance**  
All group members except were present.

### Agenda
- Walk through changes in local dev setup with adoption of Supabase for authentication

### Notes
- This was more complicated than expected due to issues with cross platform compatibility

---

## Feb 24 at 3:00 PM

**Attendance**  
All group members except Hrutil were present. Hrutil is away on a trip.

### Agenda
- Give updates on task progress
- Discuss further tasks
- Discuss ideas for technical seminar

### Discussion
- Schedule sprint 2 evaluation for this Friday
- Tanha will work on drafting Sequence Diagram for feature 1
- Krish will continue creating unit tests, in addition to the ones he's done writing for Unit 1
- Dhairya will continue working on the UI for ticket quantity and seat selection
- Kelvin will continue working on implementing booking sessions
- Kelvin will be responsible for the Technical Seminar presentation

---

## Mar 11 at 5:00 PM

**Attendance**  
All group members present.

### Agenda
- Demo technical seminar presentation and gain feedback

---

## Mar 15 at 11:00 AM

**Attendance**  
All group members present.

### Agenda
- Discuss game plan for implementing final feature - Watch Party

### Discussion
- Schema changes necessary, user flow and UI for Watch Party
- Task breakdown and assignment

---

## Mar 18 at 1:15 PM

**Attendance**  
All group members present.

### Agenda
- Progress update on Watch Party

---
