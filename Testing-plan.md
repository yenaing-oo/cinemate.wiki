# TEST PLAN FOR
## MatrixPlus

---

## Change Log

| Version | Change Date | By | Description |
|--------|-------------|----|-------------|
| V1 | 26 February, 2026 | Krish Patel | Initial Setup, mentioning scope and roles, add Test level for feature 1 |
| V2 | 5 March, 2026 | Krish Patel | Updated scope, added test level for Core feature 2 and 4 |
| V3 | 26 March, 2026 | Krish Patel | Added more test levels for al the features, updated scope, added mutation testing library |
| V4 | 7 April, 2026 | Krish Patel | Added information regarding Load Testing|
---

# Introduction

## Scope

This is our testing scope for Sprint 3:

### Tested Modules in the Backend (Server Side)
* Movie Data Fetching and TMDB Integration
* Showtime and Seat Availability Logic
* Booking Session and Seat Reservation Management
* Booking Creation and Cancellation Logic
* Email Confirmation and Notification Services
* Watch Party Management 

### Tested Components in the Frontend (Client Side)
* Now Playing Screen Components
* Movie Details Rendering Components
* Order History and Cancellation Components
* Email Templates (Booking Confirmation and Cancellation) 

---

# Roles and Responsibilities

| Name | Net ID | GitHub Username | Role |
|-----|------|------|------|
| Krish Patel | patelkv | krrish267 | Test Manager, Developer |
| Kelvin Oo | ooyn | yenaing-oo | Developer |
| Dhairya Kachhia | kachhiad | DhairyaKachhia | Developer |
| Hrutil Patel | patelh23 | HrutilPatel | Developer |
| Tanha Patel | patelt6 | Tanpatel | Developer |

---

# Test Methodology

## Automated Regression Testing

---

# Test Levels

## Core Feature 1: Movie and Showtime Selection

### Unit Tests

#### Frontend Tests
1. Render Loading State – Now Playing Screen  
2. Render Error State – Now Playing Screen  
3. Render Successful Data – Now Playing Screen  
4. Search Functionality – Now Playing Screen  
5. Render Movie Details (Poster, Title, etc.)

#### Backend Tests
1.	Return movies when no limit is provided 
2.	Return movies when a limit is provided 
3.	Do not include take when limit is undefined 
4.	Fetch and parse now playing movies (OK response) 
5.	Throw error when now playing fetch fails 
6.	Fetch and parse movie details (OK response) 
7.	Throw error when movie details fetch fails 
8.	Call fetch with correct URL and headers 
9.	Return showtimes for a movie 
10.	Return null when movie not found 
11.	Return empty showtimes when none exist 
12.	Return available seat count 
13.	Return seats with correct availability status 
14.	Format runtime in hours and minutes 
15.	Format runtime in hours only 
16.	Format runtime in minutes only 
17.	Handle invalid runtime values 
18.	Format rating to one decimal place 
19.	Return “Not rated” for null/non-finite values 
20.	Format valid ratings correctly
 
### Integration Tests
1. **Fetch Now Playing Movies:**
Verifies that when movie data exists in the database, the nowPlaying procedure correctly retrieves and returns the expected movie details (title, poster URL, runtime)

2. **Empty Database Handling:**
Verifies that when no movies exist in the database, the nowPlaying procedure returns an empty array without errors.

### Acceptance Tests

#### 1. User Story  : As a user, I want to browse available movies so that I can choose which one to watch.

**Steps:**
- Go to http://bookcinemate.me/  
- The Home Screen will display recently released movies.  
- Click on **"Movies"** from the dashboard.  
- Under **"Now Playing"**, view all available movies with their basic attributes (poster, title, genre, runtime).

#### 2. User Story:  As a user, I want to see the details for a movie including name, description, runtime, genre, current ratings, release date, cast, directors, languages.
**Steps:** 
* Go to [bookcinemate.me](http://bookcinemate.me/) website. 
* Click on “Movies” from the dashboard.
* Under “Now Playing”, you will see all the available movies, including their basic attributes like poster, title, genre and runtime. 
* Click on any movie poster, which will then take you to a separate page.
* This page will display details for a movie including name, description, runtime, genre, current ratings, release date, cast, directors, languages.

#### 3. User Story: As a user, I want to see available showtimes so that I can pick a convenient timeslot.
**Steps:**
* Go to [bookcinemate.me](http://bookcinemate.me/) website.
* Click on “Movies” from the dashboard.
* Under “Now Playing”, you will see all the available movies, including their basic attributes like poster, title, genre and runtime. 
* Click on any movie poster, which will then take you to a separate page.
* This page will display details for a movie.
* Click on the “Get Tickets”, which will take you to a different screen.
* This screen will show all the available showtimes and dates, so you can select whichever you want.

#### 4. User Story: As a user, I want to choose how many tickets to book so that I can purchase for myself or a group.
 **Steps:**
* Go to [bookcinemate.me](http://bookcinemate.me/) website.
* Select a movie of your choice and click on “Get Tickets”.
* Choose a showtime that suits you and click on “Continue with booking”.
* In a “Tickets” box, you can select the number of seats you would like to and proceed.

---

## Core Feature 2: Order History and Cancellation

### Unit Tests

#### Frontend Tests
1.	Show empty state when no bookings exist 
2.	Show empty state when bookings are undefined 
3.	Render booking rows when booking data exists 
4.	Display formatted showtime, date, seat, booking number, and total amount 
5.	Call cancel mutation when cancellation is confirmed 
6.	Render booking poster, title, time, and date correctly 
7.	Render booking details: seats, amount, and booking number 
8.	Show cancel button when booking is cancellable 
9.	Hide cancel button when booking is not cancellable 
10.	Return false when booking is exactly at cancellation boundary 
11.	Return true when confirmed booking is beyond cancellation window 
12.	Return false when confirmed booking is within cancellation window
  

#### Backend Tests
1.	Test that a booking is cancellable if it is confirmed and the showtime is beyond the cancellation window 
2.	Test that a booking is not cancellable if it is inside the cancellation window 
3.	Format showtime to the correct format 
4.	Format show date to the correct format
 

### Integration Tests

1. **Booking cancellation:** Verifies that cancelling a confirmed booking within the allowed window correctly updates the booking status, cancels all associated tickets, and releases the booked seats in the database.

### Acceptance Tests
#### 1. User Story: As a user, I want to cancel a booking within allowed constraints so that I can handle changes in my schedule
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Complete all steps of movie booking where the showtime has at least a 2-hour gap from the current time.
* Navigate to the "Bookings" menu available in the navigation bar.
* You will see your upcoming movie schedule here.
* Click on the movie to open up the dropdown options.
* Click the ‘cancel booking’ button to cancel your movie plan.


#### 2. User Story: As a user, I want to view my past bookings so that I can manage my ticket history.
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Complete all steps of movie booking.
* Navigate to the "Bookings" menu available in the navigation bar.
* You will see your upcoming movie schedule here.

#### 3. User Story: As a user, I want to view my booked tickets and seat details so that I can access them at the cinema.
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Complete all steps of movie booking.
* Navigate to the "Bookings" menu available in the navigation bar.
* You will see your upcoming movie schedule here.
* Click on a movie to open up the dropdown options.
* You will be able to see ticket and seat details for the movie.

---
## Core Feature 3: Email Confirmation

### Unit Tests

#### Frontend Tests
1. Render booking cancellation details correctly 
2.	Include movie poster in cancellation email 
3.	Include VOID stamp in cancellation email 
4.	Show cancellation confirmation message 
5.	Show refund summary details 
6.	Render ticket confirmation details correctly 
7.	Include movie poster in ticket confirmation email 
8.	Include QR code in ticket confirmation email 
9.	Show payment confirmation message 
10.	Show payment summary details 
11.	Render one ticket card per seat label
1.	Render booking cancellation details correctly 
2.	Include movie poster in cancellation email 
3.	Include VOID stamp in cancellation email 
4.	Show cancellation confirmation message 
5.	Show refund summary details 
6.	Render ticket confirmation details correctly 
7.	Include movie poster in ticket confirmation email 
8.	Include QR code in ticket confirmation email 
9.	Show payment confirmation message 
10.	Show payment summary details 
11.	Render one ticket card per seat label

#### Backend Tests
1. Return error when RESEND_EMAIL_API_KEY is missing 
2.	Return error when email sending fails 
3.	Send confirmation email successfully 
4.	Fetch user with correct findUnique query 
5.	Return error when user has no email


### Integration Tests

1. **Confirmation email sending:** Verifies that the confirmation email procedure successfully sends an email for a valid user and returns a successful response, ensuring correct interaction between the API, database lookup, and email service.

2. **Missing user email handling:** Verifies that the confirmation email procedure handles the case where the user does not exist by returning no result, ensuring the system safely handles invalid user data.

### Acceptance Tests
#### 1. User Story: As a user, I want to receive a confirmation email after completing my booking, so that I have clear proof of purchase and access to my ticket details.
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Click on a movie and press the ‘get tickets’ button to see available showtimes.
* Select a showtime for the movie and in the pop-up, click the ‘continue with booking’ button to go with the standard booking process.
* Select the required number of tickets by pressing the ‘+’ or ‘-’ button and then press the ‘select seats’ button.
* Choose required seats by clicking on the seat. If the required number of seats are already selected, click on the selected seat to deselect it if you want to change your seat.
* Click the ‘proceed to payment’ button. Enter your card details in the input section.
* Click the ‘confirm reservation’ button to book your tickets.
* You will redirect to the ‘Bookings’ page and you will receive a confirmation email with your tickets.

#### 2. User Story: As a user, I want to receive a confirmation email after cancellation of my tickets.
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Complete all steps of movie booking where the showtime has at least a 2-hour gap from the current time.
* Navigate to the "Bookings" menu available in the navigation bar.
* You will see your upcoming movie schedule here.
* Click on the movie to open up the dropdown options.
* Click the ‘cancel booking’ button to cancel your movie plan.
* On success, you will receive an email confirming cancellation of your ticket.

---

## Core Feature 4: Booking

### Unit Tests

#### Backend Tests
1. Return false if seat is booked 
2.	Return true if seat is not held 
3.	Return true if hold has expired 
4.	Return true if seat is held by current user
5.	Return active booking session for user 
6.	Return null when no active session exists 
7.	Include selected seats with seat details 
8.	Throw error if session not found 
9.	Throw error if session belongs to another user 
10.	Throw error if session has expired
11.	Reserve seats successfully with correct conditions 
12.	Update booking session with selected seats
13.	Use correct availability conditions when counting seats 
14.	Allow ticket count when available seats match requested
15.	Throw error for invalid step transition 
16.	Advance from ticket quantity to seat selection when valid 
17.	Throw error for invalid watch party step flow
18.	Throw error when member count ≠ selected seats 
19.	Assign tickets in sorted seat order 
20.	Update watch party after booking
21.	Set session expiry correctly 
22.	Create booking session for watch party host 
23.	Throw error if user is not host 
24.	Throw error when insufficient seats available
25.	Return bookings for current user 
26.	Cancel booking successfully (update booking, tickets, seats) 
27.	Throw error when cancellation window has passed 
28.	Allow cancellation at boundary condition 
29.	Handle email failure during cancellation
 
### Integration Tests
1. **Booking completion:** Verifies that a valid booking session can be completed successfully, creating a confirmed booking with tickets and marking selected seats as booked while clearing their hold status. 

2. **Seat availability validation:** Verifies that booking is rejected when selected seats are already booked or held by another user, ensuring the system enforces seat availability and maintains correct session state.

### Acceptance Tests

#### 1. User Story: As a user, I want the system to automatically assign the best available seats so that I can book quickly without manual selection.
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website, choose a movie and showtime, and continue with booking.
* Select the number of tickets and click Select Seats.
* When the seat map opens, the system will automatically preselect available seats for your ticket count, trying to keep them together when possible.
* These seats will appear in green and under the Selected Seat section, and you can either keep them and proceed or change them manually.


#### 2. User Story: As a user, I want to manually select seats from an interactive seat map so that I can choose my preferred seats.
**Steps:**
Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
Start a booking and continue until you reach the seat selection page.
Here you will see an interactive seat map with the screen layout and the available, occupied, and selected seat colors.
If seats are already preselected, click those selected seats first to remove them, then click your preferred available seats.
Your chosen seats will appear under Selected Seat, and once the number matches your ticket count, you can click Proceed to Payment.


#### 3. User Story: As a user, I want my selected seats to remain temporarily reserved while I review my booking so that I don’t lose them during checkout.
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Start a booking, choose your ticket count, select your seats, and click Proceed to Payment.
* On the checkout page, your selected seats will still appear in the booking summary.
* You will also see a Time left countdown at the top of the booking flow.
* During this active checkout period, those seats remain held for your session while you review the booking. If the session expires, you may need to select your seats again.



#### 4. User Story: As a user, I want to review my booking details—including movie, showtime, and seat selection—before confirming my purchase.
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Start a booking and continue through ticket selection and seat selection until you reach checkout.
* On the Review your booking page, you will see the movie title, showtime, ticket count, selected seats, price per ticket, and total amount.
* Review these details carefully before entering payment information. If everything looks correct, click Confirm reservation to complete the purchase.


#### 5. User Story: As a user, I want to securely enter my payment details so that I can complete my booking.
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Start a booking and continue until you reach the checkout page.
* On the checkout page, you will see a section called Secure payment details and fields for Cardholder Name, Card Number, Expiry, and CVV.
* Enter your card details here; if any value is invalid, the form will show validation and the Confirm reservation button will remain disabled.
* Once all details are valid, you can complete the booking.


#### 6. User Story: As a user, I want to be redirected to my ticket or order summary after a successful payment so that I can confirm my booking was successful immediately.
**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Select a movie, click Get Tickets and choose a showtime
* Click Continue with booking. 
* Complete ticket selection, seat selection, and payment details,
* Click Confirm reservation. 
* After the payment is completed successfully, you will be redirected to the Bookings page, which acts as your order summary. Your latest booking will appear there and can be opened to confirm the booking details immediately.
---
## Core Feature 5: Watch Party

### Unit Tests

#### Backend Tests
1. Allow user to join an open watch party 
2.	Reject joins when watch party is closed or confirmed 
3.	Reject host joining their own watch party 
4.	Reject user who already joined 
5.	Send invitations to provided email addresses 
6.	Do not send invitations when host is missing 
7.	Do not send invitations when showtime is missing 
8.	Trim host name when only one name part exists 
9.	Fall back to email when host name is empty 
10.	Return full person name when available 
11.	Return null when person name is empty 
12.	Return trimmed party name 
13.	Generate unique 7-character uppercase invite code 
14.	Throw error after repeated failed code generation attempts 
15.	Map watch party details correctly for host viewer


### Integration Tests

1. **Watch party creation:** Verifies that a watch party can be successfully created for a showtime, with the correct host, name, showtime, and generated invite code stored in the system.

2. **Watch party joining:** Verifies that a user can successfully join a watch party using a valid invite code and is added to the participant list in the database.

### Acceptance Tests

#### 1. User Story: As a party leader, I want to select the seats for my entire party so that the group can attend together.

**Steps:** 
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Navigate to the "Watch Party" menu available in the navigation bar.
* Scroll down the page and find the party that you initiated; you will see a card view for that party with an open status.
* Click the "Open Party" button to view party details.
* Navigate to the bottom right of the page and click "Book Tickets."
* Here you will see the seat selection where you can click and select the seats for your teammates. Once you confirm the seats, click "Proceed to Payment."



#### 2. User Story: As a participant, I want to view the Watch Party status so that I know who is attending and whether the booking is complete.

**Steps:**
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Navigate to the "Watch Party" menu available in the navigation bar.
* Scroll to the end of the page and, if you are part of any Watch Party, you will see a card view for that party.
* Click the "Open Party" button to view party details.
* Here you will see more details about the party, including movie details, other users who have joined the party, and individual payment shares. You will also be able to see a label called "Booked" if the movie night is confirmed.


#### 3. User Story: As a participant, I want to join a Watch Party so that my party leader can book tickets on my behalf.

**Steps:** 
* Once the leader invites you to their Watch Party, you will receive an email with the Watch Party invite code.
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Navigate to the "Watch Party" menu available in the navigation bar.
* Enter the invite code which you received in the email.
* Click the "Open watch party" button to join this party.
* Upon success, you will be able to see details about this Watch Party, including movie details, other users who have joined the party, and individual payment shares.



#### 4. User Story: As a party leader, I want to invite friends via email so that I can gather participants.

**Steps:**  
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* Select the movie you want to watch with your friends.
* Click on the "Get Tickets" button.
* Select the date and time you want to go with your friends for the Watch Party.
* Once you select the time slot, a pop-up will ask you if you want to create a Watch Party or continue with booking. Click "Create Watch Party."
* You will see the option to add an email. Enter the email addresses of the friends whom you want to invite.


#### 5. User Story: As a party leader, I want to create a Watch Party so that I can invite friends for a movie outing.
**Steps:** 
* Log in to the [bookcinemate.me](http://bookcinemate.me/) website.
* From the home screen, select the movie that you want to watch with your friends.
* You will see movie details here. Click the "Get Ticket" button to see available showtimes.
* From all available showtimes, select the date and time that you wish for the movie.
* You will see a pop-up asking whether you want to create a Watch Party or continue. Click "Create Watch Party" to initiate the group booking.
* with traditional movie booking.
* Click the ‘create watch party’ button to begin the watch party for the movie and the showtime.
* Enter your friend's email where it asks for recipients. Click the ‘+’ icon to save the email for the party.
* Click the ‘send invite’ button to send an email invite to your friend and create a watch party with them for the movie.
* You will navigate to the watch party page.



---

## Testing Tools and Environment

### Testing Framework
- **Vitest** – Used to write and run unit tests for both frontend and backend logic.

### Frontend Testing Tools
- **React Testing Library** – Used to test React components by simulating user interactions and verifying UI rendering.

### Mocking and Utilities
- **Vitest Mocking (`vi.mock`)** – Used to mock external modules, APIs, and dependencies during tests.

### Programming Language
- **TypeScript** – Used to implement both the application and the tests.

### Development Environment
- **Node.js runtime environment**
- **Visual Studio Code** as the development IDE

### Test Count
- **Total: 114 Unit Tests**
- **Total: 10 Integration Tests**

---

## CI/CD Regression Workflow

An automated CI pipeline was implemented using **GitHub Actions** to ensure code quality and reliability. Whenever code is pushed or a pull request is created, the pipeline automatically installs dependencies, runs linting and formatting checks, and executes all unit tests using **Vitest**.

This ensures that new changes do not break existing functionality and that the codebase remains consistent before being merged into the **main branch**.

---
# Mutation Testing (Test effectiveness)
* Stryker Mutator (StrykerJS) – Used to evaluate the effectiveness of the test suite by introducing small changes (mutants) into the code and verifying whether tests detect them.

* Mutation testing was run separately for different features using custom Stryker configuration files.

* Vitest runner (@stryker-mutator/vitest-runner) – Integrated with Stryker to execute existing Vitest test suites against generated mutants.

* High mutation score thresholds were enforced to ensure strong test coverage and robustness.

#### Feature 1:
<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/7b553cd9-4d85-405c-972e-5d6992b2197b" />

#### Feature 2:
<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/aadea089-eb14-44ff-bb8d-c8305d01e056" />

#### Feature 3:
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/2f5f3445-0df4-4fe5-bb72-fe292c861223" />

#### Feature 4:
<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/e73c4f41-922c-4df0-b04c-cf6435e039f0" />

#### Feature 5:
<img width="800" height="250" alt="image" src="https://github.com/user-attachments/assets/9d5b1704-9420-44b2-9def-88e99c053426" />

---

# Load Testing

**Tool used:** k6.

**Plan:** simulate heavy concurrent users on key flows (browse, booking, cancellation, watch party) with ramp-up and spike tests.
Measure p95 latency, error rate, and throughput to find limits, fix bottlenecks, and re-test.

- Load Test [report](https://github.com/yenaing-oo/cinemate/tree/main/load-tests/reports) 

## Feature 1: Movie and Showtime Selection
### Request Type 1: Read/GET
 Request to fetch currently playing movies
### Request Type 2: Read/GET
 Request to fetch showtimes for the selected movie

## Feature 2: Order History and Cancellation
### Request Type 1: Read/GET
 Request to retrieve the user’s booking history (bookings.list)
### Request Type 2: Write/POST
  Request to cancel a selected booking (bookings.cancel)

## Feature 3: Email Confirmation
### Request Type 1: Read/GET
 Request to fetch available seats for the selected showtime (showtimeSeats.getByShowtime)
### Request Type 2: Write/POST
 Request to finalize the booking session to COMPLETED (bookingSession.update), which triggers the confirmation email flow.


## Feature 4: Booking
### Request Type 1: Read/GET
 Retrieves the current seat map and availability for the selected showtime so seats can be chosen (showtimeSeats.getByShowtime)
### Request Type 2: Write/POST
 Submits selected seats and advances the booking session from seat selection to checkout (bookingSession.update)
### Request Type 3: Write/POST
 Moves the booking session back from checkout to seat selection to repeat the booking flow in load testing (bookingSession.update)


## Feature 5: Watch Party
### Request Type 1: Write/POST
Creates the watch party and invite code.
### Request Type 2: Write/POST
Adds the invited participant to the party.
### Request Type 3: Write/POST
 Starts the group booking session.
### Request Type 4: Write/POST
 Submits selected seats and moves to checkout.

---
# Terms / Acronyms

| Term / Acronym | Definition |
|---------------|-----------|
| API | Application Program Interface |
| AUT | Application Under Test |