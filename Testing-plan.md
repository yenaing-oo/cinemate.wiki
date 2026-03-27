# TEST PLAN FOR
## MatrixPlus

---

## Change Log

| Version | Change Date | By | Description |
|--------|-------------|----|-------------|
| V1 | 26 February, 2026 | Krish Patel | Initial Setup, mentioning scope and roles, add Test level for feature 1 |
| V2 | 5 March, 2026 | Krish Patel | Updated scope, added test level for Core feature 2 and 4 |
| V3 | 26 March, 2026 | Krish Patel | Added more test levels for al the features, updated scope, added mutation testing library |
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

---
## Core Feature 3: Order History and Cancellation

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
- An average of **13 unit tests per core feature**
- **Total: 39 tests**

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


---
# Terms / Acronyms

| Term / Acronym | Definition |
|---------------|-----------|
| API | Application Program Interface |
| AUT | Application Under Test |