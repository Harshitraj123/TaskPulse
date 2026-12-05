# TodoMaster — Event-Driven Task Management System

![Next.js](https://img.shields.io/badge/Next.js-14-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748)
![Clerk](https://img.shields.io/badge/Clerk-Authentication-purple)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38BDF8)
![Status](https://img.shields.io/badge/Status-In_Development-orange)

## Overview

TodoMaster is a full-stack task management application designed to explore modern software development practices, event-driven architecture, role-based access control, and subscription-based application functionality.

The application uses Clerk for authentication, PostgreSQL for persistent data storage, Prisma for database operations, and webhooks for event-driven user synchronization.

I am building this project from scratch as part of my full-stack development learning journey, with a focus on understanding the architecture and implementation of real-world applications.

## Project Objectives

- Understand full-stack application architecture.
- Implement authentication and authorization.
- Learn event-driven architecture using webhooks.
- Design relational database schemas.
- Build RESTful APIs.
- Implement role-based access control.
- Understand subscription-based business logic.
- Develop reusable and responsive frontend components.
- Follow secure and maintainable coding practices.

## Planned Features

### Authentication and Authorization

- User registration and login using Clerk.
- Session management.
- Protected routes.
- Role-based access control (RBAC).
- Separate user and administrator dashboards.
- Authentication middleware.

### Task Management

- Create new tasks.
- View existing tasks.
- Update tasks.
- Delete tasks.
- Mark tasks as completed.
- Search tasks.
- Pagination.
- User-specific task management.

### Event-Driven Architecture

- Clerk webhook integration.
- Handling `user.created` events.
- Automatic user synchronization with PostgreSQL.
- Webhook signature verification using Svix.
- Asynchronous communication between authentication and application services.

### Subscription Management

- Free and subscribed user accounts.
- Maximum of three tasks for free users.
- Removal of the task limit for subscribed users.
- One-month subscription duration.
- Subscription expiry tracking.

### Admin Dashboard

- User management.
- View user tasks.
- Update subscription status.
- Manage user tasks.
- Administrator-only API access.

## Technology Stack

| Technology | Purpose |
|---|---|
| Next.js 14 | Full-stack framework |
| React 18 | Frontend development |
| TypeScript | Type-safe development |
| Tailwind CSS | Styling and responsive design |
| shadcn/ui | Reusable UI components |
| Clerk | Authentication and user management |
| PostgreSQL | Relational database |
| Neon | Cloud database hosting |
| Prisma ORM | Database operations |
| Svix | Webhook signature verification |
| Lucide React | Icons |
| Git and GitHub | Version control |

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[Next.js Frontend]
    B --> C[Authentication Middleware]
    C --> D[Clerk Authentication]
    C --> E[Next.js API Routes]
    E --> F[Prisma ORM]
    F --> G[(Neon PostgreSQL)]

    D -->|user.created event| H[Webhook Endpoint]
    H --> I[Svix Signature Verification]
    I --> F
```

## Event-Driven Workflow

When a new user registers, the application synchronizes user information through an event-driven workflow.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Clerk
    participant W as Webhook API
    participant S as Svix
    participant P as Prisma
    participant D as PostgreSQL

    U->>C: Register account
    C-->>W: user.created event
    W->>S: Verify webhook signature
    S-->>W: Verification result
    W->>P: Create user record
    P->>D: Insert user
    D-->>P: User created
    W-->>C: HTTP 200 response
```

This approach allows user registration and database synchronization to operate as separate processes connected through events.

## Database Design

The application uses a relational database with two primary models.

### User Model

| Field | Type | Description |
|---|---|---|
| id | String | Clerk user identifier |
| email | String | Unique email address |
| isSubscribed | Boolean | Subscription status |
| subscriptionEnds | DateTime | Subscription expiry |
| todos | Todo[] | Tasks belonging to the user |

### Todo Model

| Field | Type | Description |
|---|---|---|
| id | String | Unique task identifier |
| title | String | Task title |
| completed | Boolean | Completion status |
| userId | String | Associated user ID |
| createdAt | DateTime | Creation timestamp |
| updatedAt | DateTime | Last update timestamp |

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ TODO : owns

    USER {
        string id PK
        string email UK
        boolean isSubscribed
        datetime subscriptionEnds
    }

    TODO {
        string id PK
        string title
        boolean completed
        string userId FK
        datetime createdAt
        datetime updatedAt
    }
```

A user can have multiple tasks, while each task belongs to exactly one user.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/todos` | Retrieve user tasks |
| POST | `/api/todos` | Create a task |
| PUT | `/api/todos/:id` | Update a task |
| DELETE | `/api/todos/:id` | Delete a task |
| GET | `/api/subscription` | Retrieve subscription status |
| POST | `/api/subscription` | Activate subscription |
| POST | `/api/webhook/register` | Handle Clerk registration events |
| GET | `/api/admin` | Retrieve administrative user information |
| PUT | `/api/admin` | Update administrative records |
| DELETE | `/api/admin` | Delete a task as administrator |
| GET | `/api/admin/todos` | Retrieve tasks for administration |
| PUT | `/api/admin/todos` | Update task or subscription information |
| DELETE | `/api/admin/todos` | Delete a task as administrator |

## Target Project Structure

```text
todomaster/
│
├── app/
│   ├── (authenticated)/
│   │   ├── admin/
│   │   │   └── dashboard/
│   │   ├── dashboard/
│   │   ├── subscribe/
│   │   └── layout.tsx
│   │
│   ├── api/
│   │   ├── admin/
│   │   ├── subscription/
│   │   ├── todos/
│   │   │   └── [id]/
│   │   └── webhook/
│   │       └── register/
│   │
│   ├── sign-in/
│   ├── sign-up/
│   ├── error/
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
│
├── components/
│   ├── ui/
│   ├── Navbar.tsx
│   ├── TodoForm.tsx
│   ├── TodoItem.tsx
│   ├── Pagination.tsx
│   └── BackButton.tsx
│
├── hooks/
├── lib/
│   ├── prisma.ts
│   └── utils.ts
│
├── prisma/
│   ├── migrations/
│   └── schema.prisma
│
├── types/
├── middleware.ts
├── .env.example
├── .env.local.example
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js compatible with Next.js 14
- npm
- Git
- Clerk account
- Neon PostgreSQL account
- Visual Studio Code

### Installation

After the initial project setup and dependency configuration:

```bash
npm install
```

### Environment Variables

Create a `.env` file for the database connection:

```env
DATABASE_URL=your_neon_database_url
```

Create a `.env.local` file for authentication:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_publishable_key
CLERK_SECRET_KEY=your_secret_key
WEBHOOK_SECRET=your_webhook_signing_secret
```

Never commit actual environment variables or secret keys to GitHub.

### Database Setup

```bash
npx prisma generate
npx prisma db push
```

To inspect the database:

```bash
npx prisma studio
```

### Run the Application

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Webhook Configuration

1. Create an application in Clerk.
2. Navigate to the Webhooks section.
3. Create a webhook endpoint.
4. Configure the endpoint URL:

```text
https://your-domain.com/api/webhook/register
```

5. Select the `user.created` event.
6. Copy the webhook signing secret.
7. Add it to the environment variables.
8. Test user registration and database synchronization.

For local development, a public HTTPS tunnel can be used to expose the webhook endpoint.

## Role-Based Access Control

The application supports two primary roles.

| Permission | User | Admin |
|---|---|---|
| Access personal dashboard | Yes | Redirected to admin dashboard |
| Create personal tasks | Yes | Through user API |
| Manage personal tasks | Yes | Through user API |
| Access admin dashboard | No | Yes |
| Manage other users' tasks | No | Yes |
| Manage subscription status of other users | No | Yes |

Administrator roles are configured through Clerk public metadata:

```json
{
  "role": "admin"
}
```

## Development Roadmap

### Phase 1 — Project Initialization

- [ ] Initialize Next.js project.
- [ ] Configure TypeScript.
- [ ] Configure Tailwind CSS.
- [ ] Set up shadcn/ui.
- [ ] Initialize Git repository.
- [ ] Configure environment variables.

### Phase 2 — Authentication

- [ ] Integrate Clerk.
- [ ] Implement sign-in and sign-up pages.
- [ ] Configure authentication middleware.
- [ ] Implement protected routes.
- [ ] Create authenticated layouts.

### Phase 3 — Database Integration

- [ ] Create Neon PostgreSQL database.
- [ ] Install and configure Prisma.
- [ ] Design User and Todo models.
- [ ] Generate Prisma Client.
- [ ] Establish database connection.

### Phase 4 — Event-Driven Architecture

- [ ] Understand events and webhooks.
- [ ] Create webhook API endpoint.
- [ ] Configure Clerk webhook.
- [ ] Implement Svix signature verification.
- [ ] Handle user registration events.
- [ ] Synchronize users with PostgreSQL.

### Phase 5 — Task Management

- [ ] Implement task creation API.
- [ ] Implement task retrieval API.
- [ ] Implement task update API.
- [ ] Implement task deletion API.
- [ ] Build user dashboard.
- [ ] Add search and pagination.

### Phase 6 — Subscription Management

- [ ] Implement free-user task limits.
- [ ] Implement subscription activation.
- [ ] Track subscription expiry.
- [ ] Build subscription page.

### Phase 7 — Admin Dashboard

- [ ] Configure administrator roles.
- [ ] Implement role-based authorization.
- [ ] Build admin dashboard.
- [ ] Implement administrative APIs.
- [ ] Add user and task management.

### Phase 8 — Testing and Deployment

- [ ] Test authentication.
- [ ] Test API endpoints.
- [ ] Test webhook integration.
- [ ] Test role-based access.
- [ ] Test subscription restrictions.
- [ ] Review security.
- [ ] Deploy application.
- [ ] Add project screenshots.

## Future Improvements

- Stripe or Razorpay payment integration.
- Webhook idempotency and retry handling.
- Automated testing.
- API rate limiting.
- Input validation.
- Task priorities and deadlines.
- Email notifications.
- Activity logs.
- CI/CD pipeline.
- Docker containerization.

## Learning Outcomes

Through this project, I aim to develop practical knowledge of:

- Full-stack web development.
- Event-driven architecture.
- Webhooks and asynchronous communication.
- Authentication versus authorization.
- Role-based access control.
- REST API development.
- Relational database design.
- Object-relational mapping.
- Subscription-based application architecture.
- Secure backend development.
- Git and GitHub workflows.

## Project Status

**Currently in development.**

This project is being implemented from scratch as a guided learning project. Features and documentation will be updated as development progresses.

## Acknowledgements

This project is inspired by a guided full-stack development course and is being independently implemented for educational purposes.

## Author

**Harshit Raj**

Computer Science Engineering Student

Learning full-stack development and modern software architecture.