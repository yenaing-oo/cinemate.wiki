```mermaid
flowchart TB
    subgraph Client["Client (Browser)"]
        ClientComponents["Client Components"]
        TRPCClient["tRPC Client"]
    end

    subgraph Server["Server (Next.js)"]
        ServerComponents["Server Components<br/>(default)"]
        TRPCServer["tRPC Server"]
        SupabaseSSR["Supabase SSR Client"]
        Prisma["Prisma Client (ORM)"]
        EmailService["Email Service"]
    end

    subgraph External["External Services"]
        SupabaseAuth["Supabase Auth"]
        Resend["Resend API"]
    end

    subgraph Storage["Supabase PostgreSQL"]
        DB[(PostgreSQL)]
    end

    %% Server Components use tRPC (not Prisma directly)
    ServerComponents -->|"Calls procedures"| TRPCServer
    ServerComponents -->|"Get session/user"| SupabaseSSR
    SupabaseSSR -->|"Validate session"| SupabaseAuth

    %% Client Components -> tRPC
    ClientComponents -->|"User interactions"| TRPCClient
    TRPCClient -->|"Queries/Mutations"| TRPCServer
    TRPCServer -->|"Typed responses"| TRPCClient

    %% Auth/session via Supabase
    ClientComponents -->|"Sign in/out, token refresh"| SupabaseAuth
    SupabaseAuth -->|"Session state"| ClientComponents
    TRPCServer -.->|"Get session/user"| SupabaseSSR
    SupabaseSSR -->|"Auth context"| TRPCServer

    %% tRPC + ORM
    TRPCServer <-->|"Data access"| Prisma

    %% Email
    TRPCServer -->|"Trigger emails"| EmailService
    EmailService -->|"Send via API"| Resend

    %% Shared storage backend
    SupabaseAuth -->|"Auth users/sessions in DB"| DB
    Prisma -->|"SQL queries"| DB
    DB -->|"Results"| Prisma
```