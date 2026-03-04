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
        API->>DB: Mark booking and tickets as CANCELLED,<br/>release held seats back to available
        DB-->>API: Success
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