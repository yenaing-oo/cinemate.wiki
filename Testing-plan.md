# TEST PLAN FOR
## MatrixPlus

---

## Change Log

| Version | Change Date | By | Description |
|--------|-------------|----|-------------|
| V1 | 26 February, 2026 | Krish Patel | Initial Setup, mentioning scope and roles, add Test level for feature 1 |
| V2 | 5 March, 2026 | Krish Patel | Updated scope, added test level for Core feature 2 and 4 |

---

# Introduction

## Scope

This is our testing scope for Sprint 2:

### Tested Modules in the Backend (Server Side)
- Movie Data and Utilities  
- Booking and Cancellation Logic  
- Seat Reservation and Booking Session Management  

### Tested Components in the Frontend (Client Side)
- Now Playing Screen Components  
- Movie Details Rendering Components  
- Search Functionality Components  
- Order History Components  
- Booking Dropdown and Cancellation Components  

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
1. Return movies when no limit is provided  
2. Return movies when a limit is provided  
3. Fetch and parse movies when the status is OK  
4. Throw an error when the status is not OK  
5. Fetch and parse movie details when the status is OK  
6. Throw an error when the movie details page responds with a non-OK status  
7. Format runtime in hours and minutes  
8. Format runtime in hours when minutes are 0  
9. Format ratings to one decimal place  
10. Return “Not rated” for null or non-finite values  

---

## Core Feature 2: Order History and Cancellation

### Unit Tests

#### Frontend Tests
1. Render components such as movie posters, title, showtime, and date  
2. Render booking number, amount, and seats in the dropdown  
3. Render booking rows when the query returns data  
4. Render a message when there are no bookings  
5. Render the cancel button only if the booking is cancellable  
6. Do not render the cancel button if the booking is not cancellable  

#### Backend Tests
1. Test that a booking is cancellable if it is confirmed and the showtime is beyond the cancellation window  
2. Test that a booking is cancellable only if it is within the cancellation window  
3. Format showtime to the correct format  
4. Format show date to the correct format  

---

## Core Feature 4: Booking (Part 1)

### Unit Tests

#### Backend Tests
1. Return bookings for the current user  
2. Cancel a booking and free the seats in the theatre  
3. Return an active booking session for a user  
4. Return null if no active session exists  
5. Include selected seats with seat details  
6. Handle the case when a session is not found  
7. Throw an error when a session belongs to another user  
8. Throw an error if the session has expired  
9. Successfully reserve seats  
10. Return the correct status of the selected seats  
11. Test whether a seat is booked  
12. Test whether a seat is not held  
13. Test whether the seat hold has expired  
14. Test whether a seat is held by another user and the hold has not expired  

---

# Testing Tools and Environment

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

# CI/CD Regression Workflow

An automated CI pipeline was implemented using **GitHub Actions** to ensure code quality and reliability. Whenever code is pushed or a pull request is created, the pipeline automatically installs dependencies, runs linting and formatting checks, and executes all unit tests using **Vitest**.

This ensures that new changes do not break existing functionality and that the codebase remains consistent before being merged into the **main branch**.

---

# Terms / Acronyms

| Term / Acronym | Definition |
|---------------|-----------|
| API | Application Program Interface |
| AUT | Application Under Test |