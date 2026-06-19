# Household Task Tracker - Architecture Plan

## 1. System Overview
A self-hosted, single-tenant Progressive Web App (PWA) for tracking household tasks and rewarding users with points. The system emphasizes simplicity, mobile-friendliness, and gamification through a leaderboard.

## 2. High-Level Architecture Diagram

```mermaid
graph TD
    subgraph Client_Side [Client Side]
        Mobile[Mobile Browser / PWA Installer]
    end

    subgraph Server_Side [Docker Host]
        subgraph Nginx [Nginx Reverse Proxy]
            Static[PWA Static Assets]
        end
        
        Backend[Backend API (Node.js/NestJS)]
        
        subgraph Database [PostgreSQL]
            Data[(Data Files)]
        end
    end

    Mobile -->|HTTPS/HTTP| Nginx
    Nginx -->|Serves HTML/CSS/JS| Static
    Nginx -->|Proxies /api/*| Backend
    Backend -->|Queries| Database
    
    style Mobile fill:#e1f5fe,stroke:#01579b
    style Backend fill:#fff9c4,stroke:#fbc02d
    style Database fill:#e8f5e9,stroke:#2e7d32
```

## 3. Tech Stack Recommendation

### Frontend (PWA)
* **Framework:** React.js with TypeScript
* **Build Tool:** Vite (for fast HMR and optimized builds)
* **Styling:** Tailwind CSS (mobile-first utility classes)
* **State Management:** Zustand (lightweight, simple API)
* **PWA Capabilities:** `vite-plugin-pwa` for automatic service worker generation, caching strategies, and manifest configuration.
* **Why PWA?** 
  * No app store distribution required.
  * Cross-platform (iOS/Android/Web).
  * Can be "installed" to home screen like a native app.
  * Supports push notifications (with limitations on iOS vs Android).

### Backend
* **Language:** Go
* **Framework:** Echo
  * High-performance framework for building web services.
  * Easy to use middleware system.
  * Built-in support for routing, validation, and security features.
* **ORM:** Prisma
  * Type-safe database queries.
  * Easy migrations.
* **Auth Strategy:** JWT (JSON Web Tokens) stored in `httpOnly` cookies for security

### Database
* **Engine:** PostgreSQL
  * Relational data integrity is crucial for points and tasks.
  * Robust JSONB support if schema flexibility is needed later.
  * Standard for self-hosted apps.

### Infrastructure & Hosting
* **Containerization:** Docker & Docker Compose
* **Reverse Proxy:** Nginx (built into the app or standalone) to serve static files and proxy API requests.
* **Deployment:** Single `docker-compose.yml` managing all services.

## 4. User Management & Roles

### Roles
1. **Admin/Parent:**
   * Can create, edit, delete tasks (templates).
   * Can assign points manually or adjust balances.
   * Can manage users (add/remove household members).
   * View all reports and logs.
2. **User/Family Member:**
   * Can view assigned tasks.
   * Can mark tasks as completed.
   * Can view own points and history.
   * Can view leaderboard.

### Authentication Flow
1. User submits email/password via login form.
2. Backend verifies credentials against hashed password in DB.
3. Backend sets JWT in `httpOnly` cookie (secure, httponly, sameSite=strict).
4. Frontend receives access token in memory from cookie/interceptor for subsequent requests.

## 5. Core Features Specification

### A. Task Management (Admin)
* **Task Templates:** Define recurring tasks (e.g., "Take out trash", every Monday/Friday).
  * Fields: Title, Description, Recurrence Rule (RRFC or simple daily/weekly/monthly), Points Value, Estimated Duration.
* **Assignment Logic:** 
  * Admin can manually assign specific task instances to users.
  * *Future:* Auto-rotation algorithm based on user availability/preferences.

### B. Task Tracking (Users)
* **Task List:** View tasks due today/this week.
* **Completion:** Mark task as done. 
  * Optional: Photo evidence upload (stored in DB or cloud).
  * Timestamp logged.
* **Validation:** Check if task is within due date window before allowing completion.

### C. Gamification & Points
* **Point Accumulation:**
  * Base points defined in Task Template.
  * Bonuses: Early completion (<1 hour before deadline), streaks (consecutive days of tasks done).
  * Penalties: Overdue tasks (optional config).
* **Leaderboard:** 
  * Real-time or near-real-time ranking of users by total points.
  * Displayed prominently on dashboard.

### D. Notifications (PWA)
* Web Push API integration for browser notifications.
* Reminder alerts for due tasks.

## 6. Database Schema Design (Conceptual)

```prisma
// Example Prisma Schema

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  password  String   // Hashed
  name      String
  role      Role     @default(USER)
  points    Int      @default(0)
  
  tasks         TaskAssignment[]
  transactions  PointTransaction[]
}

enum Role {
  ADMIN
  USER
}

model TaskTemplate {
  id          String   @id @default(uuid())
  title       String
  description String?
  points      Int
  recurrence  Json     // Stores recurrence rule info
  
  assignments TaskAssignment[]
}

model TaskAssignment {
  id           String   @id @default(uuid())
  taskId       String
  userId       String
  status       Status   @default(PENDING) // PENDING, ASSIGNED, COMPLETED, OVERDUE
  dueDate      DateTime
  completedAt  DateTime?
  
  task         TaskTemplate @relation(fields: [taskId], references: [id])
  user         User         @relation(fields: [userId], references: [id])
}

model PointTransaction {
  id        String   @id @default(uuid())
  userId    String
  amount    Int      // Positive or Negative
  reason    String   // "Completed task: Take out trash"
  date      DateTime @default(now())
  
  user      User     @relation(fields: [userId], references: [id])
}
```

## 7. Project Directory Structure

```
plan/
├── architecture.md       # This file
├── api_endpoints.md      # Detailed API contract
├── database_schema.prisma # Full Prisma schema
├── frontend_specs.md     # PWA specific requirements
└── deployment.md         # Docker & Nginx setup details
```

## 8. Next Steps

1. **Initialize Backend:** Set up NestJS project with Prisma and PostgreSQL connection.
2. **Design DB:** Implement the Prisma schema locally.
3. **Build Auth API:** Create registration (seed script for admin) and login endpoints.
4. **Initialize Frontend:** Create React + Vite PWA app.
5. **Connect Frontend-Backend:** Implement authentication flow and data fetching hooks.
6. **Develop Core Features:** Task CRUD, Assignment, Completion, Points logic.
7. **Gamification:** Implement leaderboard query and point calculation rules.
8. **Dockerize:** Create `docker-compose.yml` for easy deployment.
9. **Test:** End-to-end testing on mobile devices.
