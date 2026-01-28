```mermaid
flowchart TB
    subgraph Client["Client (Browser)"]
        ClientComponents["Client Components<br/>(use client)"]
        TRPCClient["tRPC Client"]
    end
    
    subgraph Server["Server (Next.js)"]
        ServerComponents["Server Components<br/>(default)"]
        TRPCServer["tRPC Server"]
        NextAuth["NextAuth.js"]
        GoogleOAuth["Google OAuth"]
        Prisma["Prisma Client"]
        EmailService["Email Service"]
    end
    
    subgraph External["External Services"]
        EmailProvider["Email Provider"]
    end
    
    subgraph Database
        DB[(PostgreSQL)]
    end
    
    %% Server Components - Direct data access
    ServerComponents -->|"Direct access"| Prisma
    ServerComponents -->|"Get session"| NextAuth
    
    %% Client Components - tRPC only
    ClientComponents -->|"User interactions"| TRPCClient
    TRPCClient -->|"Queries/Mutations"| TRPCServer
    TRPCServer -->|"Typed responses"| TRPCClient
    
    %% Auth flow
    ClientComponents -->|"Sign in/out"| NextAuth
    NextAuth -->|"Session"| ClientComponents
    NextAuth -->|"Session"| ServerComponents
    
    %% tRPC and data access
    TRPCServer <-->|"Data access"| Prisma
    TRPCServer -.->|"Get session"| NextAuth
    
    %% Email flow
    TRPCServer -->|"Trigger emails"| EmailService
    NextAuth -->|"Send verification/welcome emails"| EmailService
    EmailService -->|"Send via API"| EmailProvider
    EmailProvider -->|"Delivery status"| EmailService
    
    %% OAuth
    NextAuth -->|"OAuth redirect"| GoogleOAuth
    GoogleOAuth -->|"Tokens"| NextAuth
    NextAuth -->|"Store user/session"| Prisma
    
    %% Database
    Prisma -->|"SQL queries"| DB
    DB -->|"Results"| Prisma
```