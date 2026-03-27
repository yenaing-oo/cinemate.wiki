## Feature 1: Movie and Showtime Selection

```mermaid
  sequenceDiagram
    autonumber
    actor User
    participant UI as Next.js UI
    participant API as tRPC API
    participant DB as Prisma/Postgres
    participant TMDB as TMDB Sync (seeded)

    Note over TMDB,DB: Movies, showtimes, and seats are synced ahead of time

    User->>UI: Open Movies page
    UI->>API: movies.list / movies.nowPlaying
    API->>DB: Query movies
    DB-->>API: Movies
    API-->>UI: Movie list

    User->>UI: Open a movie details page
    UI->>API: movies.getById(movieId)
    API->>DB: Query movie details
    DB-->>API: Movie details (description, runtime, genres, ratings, cast)
    API-->>UI: Details payload

    User->>UI: Open showtimes for the movie
    UI->>API: showtimes.getByMovie(movieId)
    API->>DB: Query showtimes (ordered by datetime)
    DB-->>API: Showtime list
    API-->>UI: Showtime list
    UI-->>UI: Group showtimes by date

    User->>UI: Select date
    UI-->>UI: Filter showtimes for selected date

    User->>UI: Select time
    UI->>API: bookingSession.create(showtimeId)
    API->>DB: Create booking session (step: TICKET_QUANTITY)
    DB-->>API: Session
    API-->>UI: Session
    UI-->>User: Redirect to Ticketing page
```

## Feature 2: Order History and Cancellation

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Next.js UI
    participant API as tRPC API
    participant DB as Prisma/Postgres
    participant Email as Resend Email Service

    User->>UI: Open Bookings page
    UI->>API: bookings.list
    API->>DB: Query user's bookings, including showtime, movie, and seat details
    DB-->>API: Booking list
    API-->>UI: Booking list
    UI-->>User: Render collapsible booking rows

    User->>UI: Expand a booking row
    UI-->>User: Show seat details, total amount, booking number, and status
    Note over UI: Client checks if booking is cancellable<br/>(CONFIRMED status + within cancellation window)

    alt Booking is eligible for cancellation
        UI-->>User: Show "Cancel Booking" button
        User->>UI: Click "Cancel Booking" → confirm dialog
        User->>UI: Confirm cancellation
        UI->>API: bookings.cancel(bookingId)
        Note over API: Validate booking ownership and cancellation window server-side
        API->>DB: Transaction:<br/>1. Mark booking as CANCELLED<br/>2. Mark all tickets as CANCELLED<br/>3. Release showtimeSeat rows (isBooked: false, clear holds)
        DB-->>API: Transaction committed
        
        Note over API,Email: After commit, API sends cancellation email with refund details.<br/>Email failures are logged and do not affect response.
        API->>Email: sendCancellationEmail(userEmail, booking details)
        Email-->>User: Cancellation confirmation email delivered
        
        API-->>UI: { success: true }
        UI-->>User: Toast "Booking cancelled successfully"
        UI->>API: bookings.list (refetch)
        API->>DB: Re-query bookings
        DB-->>API: Updated list
        API-->>UI: Updated booking list
        UI-->>User: Booking row now shows "Cancelled"
    else Booking is not cancellable
        UI-->>User: No cancel option shown (or "Cancelled" label)
    end
```

## Feature 3: Email Confirmation

Emails are triggered as part of other feature workflows and do not require a separate sequence diagram.

* **Booking Confirmation Email** triggered in Feature 4 (Booking)
* **Cancellation Email** triggered in Feature 2 (Order History and Cancellation)
* **Watch Party Invitation Email** triggered in Feature 5 (Watch Party)


## Feature 4: Booking

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Next.js UI
    participant API as tRPC API
    participant DB as Prisma/Postgres
    participant Email as Resend Email Service

    Note over UI,DB: Booking session was created when user selected a showtime (Feature 1).<br/>Session has a countdown timer and expires after a fixed duration.

    User->>UI: Arrive at Ticketing page (step: TICKET_QUANTITY)
    UI->>API: bookingSession.get
    API->>DB: Query active, non-expired session for user
    DB-->>API: Session
    API-->>UI: Session (with showtime + movie details)

    UI->>API: showtimes.getAvailableSeatCount(showtimeId)
    API->>DB: Count unbooked, unheld seats for showtime
    DB-->>API: Available seat count
    API-->>UI: Available seat count
    UI-->>User: Show ticket quantity selector (capped at available seats, max 10)

    User->>UI: Select ticket quantity and proceed
    UI->>API: bookingSession.update(sessionId, SEAT_SELECTION, ticketCount)
    Note over API: Validate session ownership and expiry<br/>Re-check available seat count >= ticketCount
    API->>DB: Update session → step: SEAT_SELECTION, ticketCount
    DB-->>API: Updated session
    API-->>UI: Success (session invalidated and refetched)

    UI-->>User: Show interactive seat map (step: SEAT_SELECTION)
    UI->>API: showtimeSeats.getByShowtime(showtimeId)
    API->>DB: Query all showtime seats
    DB-->>API: Showtime seat list
    API-->>UI: Seat map data with availability
    UI-->>User: Render seat map (booked/held seats marked unavailable)

    User->>UI: Select seats (must match ticket count)
    UI->>API: bookingSession.update(sessionId, CHECKOUT, selectedSeatIds)
    Note over API: Validate session ownership and expiry<br/>Selected count matches ticketCount
    API->>DB: Transaction: attempt to hold selected seats for user<br/>(only if unbooked and not held by another user)
    DB-->>API: Hold confirmed (or error if seats taken)
    API->>DB: Update session → step: CHECKOUT, link selected seats
    DB-->>API: Updated session
    API-->>UI: Success (session refetched)

    UI-->>User: Show booking review (step: CHECKOUT)<br/>Movie, showtime, seats, price per ticket, total

    User->>UI: Confirm booking
    UI->>API: bookingSession.update(sessionId, COMPLETED)
    Note over API: Validate held seats still belong to user
    API->>DB: Transaction:<br/>1. Mark seats as booked (isBooked: true, clear hold)<br/>2. Create Booking record (CONFIRMED)<br/>3. Create Ticket records per seat<br/>4. Update session → step: COMPLETED
    DB-->>API: Transaction committed

    Note over API,Email: After commit, API sends booking confirmation email(s).<br/>Email failures are logged and do not roll back booking.
    API->>Email: sendBookingConfirmationEmails(confirmationEmails)
    Email-->>User: Booking confirmation email delivered

    API-->>UI: Success
    UI-->>User: Redirect to Bookings page.
```


## Feature 5: Watch Party

```mermaid
sequenceDiagram
    autonumber
    actor Leader as Party Leader
    participant UI as Next.js UI
    participant API as tRPC API
    participant DB as Prisma/Postgres
    participant Email as Email Service
    actor Guest as Participant

    Note over Leader,DB: Leader selects a showtime on the movie page and the WatchPartyDialog opens.

    Leader->>UI: Click "Create watch party" in WatchPartyDialog
    UI-->>Leader: Show invite email fields (step: invite)

    Leader->>UI: Enter invitee email addresses and submit
    UI->>API: watchParty.create(showtimeId, emails)
    Note over API: Validate emails (no self-invite)<br/>Generate unique invite code
    API->>DB: INSERT WatchParty (hostUserId, showtimeId, inviteCode, status: OPEN)
    DB-->>API: WatchParty record
    API-->>Email: Send invitation emails (fire-and-forget)
    Email-->>Guest: Invitation email with invite code
    API-->>UI: WatchParty { id, inviteCode, ... }
    UI->>API: watchParty.listMine.invalidate()
    UI-->>Leader: Redirect to /watch-party/{partyId}

    Note over Leader,DB: Leader is now on the Watch Party detail page.<br/>Status: OPEN. Invite code is displayed.

    Leader->>UI: View watch party detail page
    UI->>API: watchParty.getById(partyId)
    API->>DB: Query WatchParty (must be host or participant)
    DB-->>API: WatchParty with participants, showtime, movie
    API-->>UI: Watch party detail (viewerRole: LEADER)
    UI-->>Leader: Show invite code, participant list, booking window countdown

    Note over Guest,DB: Participant received the email and navigates to /watch-party.

    Guest->>UI: Navigate to /watch-party page
    UI->>API: watchParty.listMine (joined parties)
    API->>DB: Query watch parties where user is participant
    DB-->>API: Joined parties list
    API-->>UI: Party lists
    UI-->>Guest: Show invite code entry panel + party lists

    Guest->>UI: Enter invite code and submit
    UI->>API: watchParty.join(inviteCode)
    Note over API: Normalize code<br/>Look up party by inviteCode<br/>Validate: not host, not already joined, status OPEN
    API->>DB: UPDATE WatchParty → connect participant
    DB-->>API: Updated party
    API-->>UI: { id, joined: true }
    UI->>API: watchParty.listMine.invalidate()
    UI-->>Guest: Redirect to /watch-party/{partyId}

    Note over Guest,DB: Participant is now on the detail page.

    Guest->>UI: View watch party detail page
    UI->>API: watchParty.getById(partyId)
    API->>DB: Query WatchParty
    DB-->>API: WatchParty detail
    API-->>UI: Watch party detail (viewerRole: PARTICIPANT)
    UI-->>Guest: Show party members, status, leader info

    Note over Leader,DB: When the leader is ready, they start the group booking.<br/>Booking window closes 1 hour before the showtime.

    Leader->>UI: Click "Book Tickets" on watch party detail page
    UI->>API: bookingSession.createForWatchParty(watchPartyId)
    Note over API: Validate: leader only, status not CONFIRMED, ≥1 participant<br/>ticketCount = 1 (leader) + participant count<br/>Check available seats >= ticketCount
    API->>DB: Transaction:<br/>1. Delete any existing booking sessions for user<br/>2. CREATE BookingSession (watchPartyId, ticketCount, step: TICKET_QUANTITY)<br/>3. UPDATE WatchParty → status: CONFIRMED
    DB-->>API: BookingSession
    API-->>UI: Success
    UI-->>Leader: Redirect to /ticketing

    Note over Leader,DB: Leader proceeds through the standard ticketing flow (Feature 3).<br/>Ticket quantity is locked to the party size.<br/>Leader selects seats for the entire group and pays for their own ticket only.
```


