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