# WorkSphere — Backend Implementation Plan

**Document:** Backend Implementation Roadmap  
**Version:** 1.0  
**Project:** WorkSphere  
**Status:** Planned  
**Architecture:** Modular Monolith  
**Backend:** Node.js + Express + TypeScript  
**Database:** PostgreSQL  
**ORM:** Prisma  
**API Style:** REST API — `/api/v1`

---

# 1. Project Overview

WorkSphere is a multi-tenant Project and Team Management SaaS platform.

It allows multiple organizations to use the same application while keeping their data isolated.

Organizations can manage:

- Employees and memberships
- Roles and permissions
- Teams and team members
- Projects and project members
- Tasks and assignments
- Comments and attachments
- Notifications
- Activity logs and audit logs
- Organization subscriptions and billing

The backend will be developed as a **modular monolith**.

Each business module will have its own structure, responsibilities, routes, controllers, services, validation, and tests.

All modules will operate inside one backend application and share common infrastructure.

# 2. Finalized Technical Decisions

| Area | Technology / Approach |
|---|---|
| Runtime | Node.js |
| Language | TypeScript |
| Backend framework | Express.js |
| Database | PostgreSQL |
| ORM | Prisma |
| Architecture | Modular Monolith |
| API | REST API |
| API version | `/api/v1` |
| Authentication | JWT access and refresh tokens |
| Password hashing | Argon2id or bcrypt |
| Validation | Zod |
| Logging | Pino |
| Cache | Redis |
| Background jobs | BullMQ |
| Real-time communication | Socket.IO |
| API documentation | Swagger / OpenAPI |
| File storage | Cloudinary or S3-compatible storage |
| Payment provider | Stripe |
| Testing | Vitest or Jest + Supertest |
| Containerization | Docker + Docker Compose |
| CI/CD | GitHub Actions |
| Reverse proxy | Nginx |
| Deployment | Cloud hosting |

**Important architectural decisions**

1. Start with a modular monolith, not microservices.
2. Maintain one central Prisma schema.
3. Add database models as their respective modules are implemented.
4. Create and apply migrations module by module.
5. Complete the backend before starting frontend implementation.
6. Keep business logic inside services, not controllers.
7. Enforce organization-level data isolation on the backend.
8. Keep authentication, authorization, and subscription entitlements separate.
9. Do not implement every advanced infrastructure feature during initial setup. Introduce it when the relevant module needs it.
10. Keep this document and the database design document synchronized.

# 3. Development Strategy

## 3.1 Module-by-Module Development

We will not build the entire database first and then develop all APIs.

Instead, each module will be implemented independently, while respecting dependencies between modules.

For example:

**Authentication module**

- Design User and UserSession models.
- Create Prisma migration.
- Implement registration and login.
- Implement password hashing.
- Implement token management.
- Create routes, controllers, services, and validations.
- Write tests.
- Verify the module before moving forward.

Then move to the next module.

## 3.2 Standard Module Development Workflow

Every module should follow this sequence:

1. Understand the module's requirements.
2. Identify dependencies on previously completed modules.
3. Identify its database tables and relationships.
4. Define business rules and edge cases.
5. Add models to the central Prisma schema.
6. Generate and review the migration.
7. Implement service-layer business logic.
8. Implement Zod validation schemas.
9. Implement controllers.
10. Implement routes and middleware.
11. Implement authorization checks.
12. Write unit and integration tests.
13. Test API responses and failure scenarios.
14. Update Swagger/OpenAPI documentation.
15. Update the implementation progress and technical documentation.

Do not move to the next module until the current module meets its exit criteria.

## 3.3 Standard Module Structure

Example:

    src/
    └── modules/
        └── auth/
            ├── auth.routes.ts
            ├── auth.controller.ts
            ├── auth.service.ts
            ├── auth.validation.ts
            ├── auth.types.ts
            ├── auth.constants.ts
            └── auth.test.ts

Files should be added when needed. A separate repository layer is optional; introduce it when it provides a real architectural benefit.

## 3.4 Responsibilities of Each Layer

| Layer | Responsibility |
|---|---|
| Routes | Define endpoints and attach middleware |
| Controller | Handle HTTP requests and responses |
| Service | Implement business logic |
| Validation | Validate request parameters, body, and query |
| Types | Define TypeScript types and contracts |
| Middleware | Authentication, authorization, validation, and other shared request processing |
| Prisma | Database models and database access |
| Tests | Verify expected behavior and failure cases |

Controllers should remain thin. Services should not depend on Express request or response objects.

# 4. Complete Backend Folder Structure

The structure will grow gradually as we implement modules.

    backend/
    │
    ├── prisma/
    │   ├── schema.prisma
    │   ├── migrations/
    │   └── seed.ts
    │
    ├── src/
    │   │
    │   ├── config/
    │   │   ├── env.ts
    │   │   ├── database.ts
    │   │   ├── logger.ts
    │   │   ├── redis.ts
    │   │   ├── storage.ts
    │   │   └── stripe.ts
    │   │
    │   ├── common/
    │   │   ├── constants/
    │   │   ├── errors/
    │   │   ├── responses/
    │   │   ├── utils/
    │   │   ├── types/
    │   │   └── interfaces/
    │   │
    │   ├── middlewares/
    │   │   ├── authenticate.ts
    │   │   ├── authorize.ts
    │   │   ├── validate.ts
    │   │   ├── error-handler.ts
    │   │   ├── not-found.ts
    │   │   ├── rate-limiter.ts
    │   │   └── request-context.ts
    │   │
    │   ├── modules/
    │   │   ├── auth/
    │   │   ├── platform-admin/
    │   │   ├── organizations/
    │   │   ├── memberships/
    │   │   ├── rbac/
    │   │   ├── teams/
    │   │   ├── projects/
    │   │   ├── tasks/
    │   │   ├── comments/
    │   │   ├── attachments/
    │   │   ├── notifications/
    │   │   ├── activity/
    │   │   ├── billing/
    │   │   ├── webhooks/
    │   │   └── health/
    │   │
    │   ├── jobs/
    │   │   ├── queues/
    │   │   ├── workers/
    │   │   └── schedulers/
    │   │
    │   ├── integrations/
    │   │   ├── email/
    │   │   ├── stripe/
    │   │   └── storage/
    │   │
    │   ├── app.ts
    │   └── server.ts
    │
    ├── tests/
    │   ├── integration/
    │   ├── e2e/
    │   └── helpers/
    │
    ├── docs/
    ├── .env
    ├── .env.example
    ├── .gitignore
    ├── Dockerfile
    ├── docker-compose.yml
    ├── package.json
    ├── tsconfig.json
    └── README.md

This is the target structure, not a requirement to create every directory immediately.

# 5. Phase 0 — Repository and Project Foundation

## Step 0.1 — Create Git Repository

- Create the WorkSphere repository.
- Initialize Git.
- Add README.md.
- Add `.gitignore`.
- Add `.env.example`.
- Establish the initial branch strategy.
- Create the initial project commit.
- Use feature branches for significant modules.
- Follow meaningful commit messages.

Suggested branches:

- `main` — stable code
- `develop` — integration branch, if using a separate integration workflow
- `feature/auth`
- `feature/organizations`
- `feature/rbac`

## Step 0.2 — Initialize Backend Project

- Create the backend directory.
- Initialize Node.js project.
- Install TypeScript.
- Configure `tsconfig.json`.
- Install Express.
- Install development tools such as `tsx`.
- Configure scripts.

Expected scripts:

- `dev`
- `build`
- `start`
- `test`
- `test:watch`
- `lint`
- `format`

Verify that TypeScript compilation and Express startup work.

## Step 0.3 — Configure Environment Variables

Implement centralized environment validation using Zod.

Initial configuration:

- `NODE_ENV`
- `PORT`
- `DATABASE_URL`
- `JWT_ACCESS_SECRET`
- `JWT_REFRESH_SECRET`
- `ACCESS_TOKEN_EXPIRES_IN`
- `REFRESH_TOKEN_EXPIRES_IN`
- `CLIENT_URL`
- `API_BASE_URL`

Later, add Redis, Stripe, email, and storage credentials when those integrations are introduced.

Requirements:

- Never hardcode secrets.
- Keep `.env` out of Git.
- Maintain `.env.example`.
- Validate required variables at application startup.
- Fail clearly if required configuration is missing.

## Step 0.4 — Configure PostgreSQL and Prisma

- Install Prisma and Prisma Client.
- Configure PostgreSQL connection.
- Initialize the central Prisma schema.
- Configure Prisma Client.
- Create the first database migration.
- Verify database connectivity.
- Establish a migration workflow.
- Add seed configuration.

**Database rule:** There will be one central `prisma/schema.prisma` file. Each module contributes its models and relations to it.

## Step 0.5 — Create Express Application Foundation

Implement:

- Express application initialization.
- JSON request parsing.
- URL-encoded parsing where needed.
- CORS configuration.
- Security headers.
- Request logging.
- Request ID / correlation ID.
- Global error handler.
- Not-found handler.
- Health-check endpoint.
- API version prefix.

Separate:

- `app.ts` — Express app configuration and middleware.
- `server.ts` — server startup, database connection, and graceful shutdown.

## Step 0.6 — Shared Backend Utilities

Create reusable utilities for:

- Standard API success responses.
- Standard API error responses.
- Custom application errors.
- Async error handling.
- Pagination parameter parsing.
- Date handling.
- ID and input validation.
- Logging context.
- Transaction helpers where appropriate.

Define consistent HTTP status codes and response conventions.

## Step 0.7 — Foundation Tests

- Verify application startup.
- Verify database connection.
- Verify health endpoint.
- Verify invalid environment configuration.
- Verify global error handling.
- Verify not-found responses.
- Verify request validation.

**Exit criteria:** A working Express + TypeScript + PostgreSQL + Prisma foundation with consistent error handling, logging, validation, and migrations.

# 6. Phase 1 — Authentication Module

**Purpose:** Establish global user identity and secure account access.

## Database Models

1. User
2. UserSession
3. EmailVerificationToken
4. PasswordResetToken

The User model is global and is not tied to one organization.

## Step 1.1 — User Registration

- Register using name, email, and password.
- Validate input.
- Normalize email.
- Check email uniqueness.
- Hash password.
- Create user.
- Set initial account status.
- Handle duplicate registration.
- Return safe user information.

## Step 1.2 — Email Verification

- Generate verification token.
- Store token securely, preferably as a hash.
- Set expiration.
- Send verification email.
- Verify submitted token.
- Mark email as verified.
- Prevent token reuse.
- Support resend verification.
- Apply resend rate limits.

## Step 1.3 — Login

- Accept email and password.
- Validate credentials.
- Check account status.
- Verify email policy.
- Generate access token.
- Generate refresh token.
- Create a session record.
- Return safe user information.
- Handle invalid credentials consistently.

## Step 1.4 — JWT Token Management

- Configure access-token expiry.
- Configure refresh-token expiry.
- Validate token signature and claims.
- Implement refresh endpoint.
- Rotate refresh tokens.
- Detect refresh-token reuse.
- Revoke old refresh tokens.
- Support session-level revocation.

Store refresh-token hashes or equivalent secure session credentials rather than reusable raw tokens.

## Step 1.5 — Logout and Session Management

- Logout current session.
- Revoke refresh token.
- Logout from all sessions.
- List active sessions.
- Revoke a selected session.
- Track session creation and last activity.
- Track device and IP metadata where appropriate.

## Step 1.6 — Password Management

- Forgot password.
- Generate secure reset token.
- Send reset email.
- Validate token and expiration.
- Reset password.
- Invalidate existing sessions where policy requires.
- Prevent token reuse.
- Add request rate limiting.

## Step 1.7 — Authentication Middleware

Implement:

- JWT authentication.
- User identity extraction.
- Account status checks.
- Request authentication context.
- Consistent unauthorized responses.

## Step 1.8 — Security and Testing

- Password hashing tests.
- Invalid login tests.
- Token expiration tests.
- Refresh-token rotation tests.
- Session revocation tests.
- Reset-token expiry tests.
- Email-verification tests.
- Rate-limit tests.

**Exit criteria:** Users can register, verify email, log in, manage sessions, refresh tokens, log out, and recover accounts securely.

# 7. Phase 2 — Platform Administration Module

**Purpose:** Manage WorkSphere at the platform level.

Platform administration is independent of organization membership.

## Database Model

1. PlatformAdmin

## Step 2.1 — Platform Admin Authorization

- Define platform administrator records.
- Associate a platform administrator with a global User.
- Define platform-level roles or privileges.
- Protect platform routes.
- Separate platform privileges from organization RBAC.
- Prevent ordinary organization roles from granting platform privileges.

## Step 2.2 — Platform Admin Management

- Create platform administrator.
- List platform administrators.
- View administrator details.
- Update administrator privileges.
- Deactivate administrator.
- Revoke platform access.

Creation and privilege escalation must be restricted to authorized platform administrators.

## Step 2.3 — Platform Organization Management Foundations

Prepare platform-level capabilities for:

- Listing organizations.
- Viewing organization details.
- Activating or suspending organizations.
- Viewing organization status.
- Viewing organization subscription status.

These capabilities will be completed after the Organization and Billing modules exist.

## Step 2.4 — Platform Security

- Platform authorization middleware.
- Platform audit events.
- Sensitive action verification.
- Prevent privilege escalation.
- Test unauthorized organization users against platform endpoints.

**Exit criteria:** Platform administrators are authorized independently of organization memberships, with protected platform-management capabilities.

# 8. Phase 3 — Organizations Module

**Purpose:** Create and manage tenant organizations.

## Database Model

1. Organization

Organization will be the primary tenant boundary for WorkSphere data.

## Step 3.1 — Organization Creation

- Create organization.
- Validate organization name and slug.
- Ensure slug uniqueness.
- Associate creator using `createdByUserId`.
- Set organization status.
- Record creation timestamps.
- Create initial owner membership.
- Bootstrap default organization roles and permissions.
- Execute provisioning inside a database transaction.

## Step 3.2 — First Free Organization Rule

Business rule:

- Every user can create their first organization for free.
- Each additional organization created by that user requires its own paid subscription.
- Joining another organization's workspace through an invitation does not consume the user's organization-creation allowance.

Implement a centralized organization-creation eligibility service.

It must:

- Check the creator's organization-creation history.
- Count pending and archived organizations according to the business rule.
- Prevent deletion or archiving from resetting the free allowance.
- Require paid billing for additional organizations.
- Handle concurrent organization creation safely.

Use a database transaction and appropriate locking or an account-level organization creation entitlement/ledger to prevent two simultaneous requests from both receiving a free organization.

## Step 3.3 — Additional Organization Billing Flow

- Allow creation to enter a pending billing state.
- Create the required billing setup for the new organization.
- Create Stripe Checkout session.
- Activate the organization only after verified payment/subscription confirmation.
- Handle payment cancellation and failed checkout.
- Prevent access to paid organization functionality before activation.

The subscription belongs to the organization, not the user account.

## Step 3.4 — Organization Management

- View organization details.
- Update organization profile.
- Update logo and branding references.
- Update organization settings.
- Archive organization.
- Activate/deactivate organization where authorized.
- Handle organization status transitions.

## Step 3.5 — Organization Context

- Get user's organization memberships.
- Select active organization.
- Switch organization context.
- Validate membership before accessing organization.
- Prevent access to organizations without membership.
- Do not trust a client-provided organization ID without validating access.

## Step 3.6 — Tenant Isolation Foundation

Implement reusable organization-context middleware or request-scoped context.

Every organization-scoped service must:

- Receive a trusted organization context.
- Verify membership or platform authorization.
- Filter queries by organization.
- Validate referenced records belong to the same organization.
- Prevent cross-tenant updates and deletes.

**Exit criteria:** Organization creation, ownership bootstrap, organization switching, lifecycle management, and tenant isolation foundations work correctly.

# 9. Phase 4 — Memberships and Invitations Module

**Purpose:** Connect global users to organizations.

## Database Models

1. Membership
2. Invitation

## Step 4.1 — Membership Management

- Create membership.
- Associate user with organization.
- Assign organization role.
- Support different roles in different organizations.
- List organization members.
- View member details.
- Update member role.
- Deactivate membership.
- Remove member.
- Prevent duplicate memberships.

## Step 4.2 — Invitation System

- Invite by email.
- Select initial role.
- Generate secure invitation token.
- Store token securely.
- Set invitation expiration.
- Send invitation email.
- Resend invitation.
- Revoke invitation.
- List pending invitations.
- Validate invitation.
- Accept invitation.
- Reject expired or revoked invitations.
- Handle an already-registered user.
- Handle a new user who must register before acceptance.
- Prevent duplicate active invitations.

## Step 4.3 — Membership Lifecycle

- Pending invitation.
- Active membership.
- Suspended membership.
- Removed membership.

Define allowed transitions and protect sensitive operations.

## Step 4.4 — Owner and Admin Protection

- Prevent unauthorized owner removal.
- Define ownership transfer.
- Prevent removal of the last required owner.
- Restrict role changes based on permission.
- Prevent users from assigning roles above their authority.

## Step 4.5 — Member Limits

- Integrate organization entitlement checks.
- Check member quota before adding a membership.
- Handle concurrent invitations and acceptances.
- Define whether pending invitations reserve capacity.
- Release reserved capacity when invitations expire or are revoked.

**Exit criteria:** Organizations can securely invite, onboard, manage, and remove members with correct membership and capacity rules.

# 10. Phase 5 — RBAC Module

**Purpose:** Provide flexible organization-level role and permission management.

## Database Models

1. Role
2. Permission
3. RolePermission

## Step 5.1 — Permission Architecture

- Define central permission records.
- Define permission names and descriptions.
- Define permission scope.
- Group permissions by module.
- Distinguish organization-level and resource-level permissions.
- Maintain stable permission identifiers.

Example permission identifiers:

- `organization.view`
- `organization.update`
- `members.invite`
- `members.remove`
- `roles.manage`
- `teams.create`
- `projects.create`
- `tasks.assign`
- `billing.manage`

## Step 5.2 — Role Management

- Create default roles.
- Create custom roles.
- Update role.
- Delete custom role.
- Prevent deletion of protected system roles.
- List organization roles.
- View role details.
- Assign permissions to roles.
- Validate role ownership by organization.

## Step 5.3 — Default Organization Roles

Provision appropriate default roles, including:

- Owner
- Admin
- Manager
- Employee

The exact permissions should be defined through the permission catalog, not hardcoded role checks.

## Step 5.4 — Role Assignment

- Assign role to membership.
- Change membership role.
- Validate assigner's authority.
- Prevent unauthorized privilege escalation.
- Handle role deletion or permission updates safely.

## Step 5.5 — Authorization Middleware

Implement reusable authorization checks:

1. Authenticate user.
2. Resolve organization context.
3. Validate active membership.
4. Check required permission.
5. Check resource-level access where applicable.
6. Continue or deny request.

## Step 5.6 — Resource-Level Authorization

- Project access.
- Task access.
- Team access.
- Resource ownership.
- Explicit project membership.
- Manager-specific permissions.

Organization membership does not automatically grant access to every private project.

## Step 5.7 — RBAC Testing

Test:

- Missing permissions.
- Incorrect roles.
- Cross-organization role access.
- Custom role permissions.
- Role escalation.
- Deleted roles.
- Disabled memberships.
- Resource-level access restrictions.

**Exit criteria:** Default and custom organization roles work with reusable, testable permission enforcement.

# 11. Phase 6 — Teams Module

**Purpose:** Allow organizations to organize their employees into teams.

## Database Models

1. Team
2. TeamMember

## Step 6.1 — Team Management

- Create team.
- Update team.
- View team details.
- List teams.
- Delete or archive team.
- Assign team lead or manager.
- Validate team belongs to organization.

## Step 6.2 — Team Members

- Add member.
- Remove member.
- List members.
- Update team membership.
- Prevent duplicate membership.
- Validate organization membership before assignment.

## Step 6.3 — Team Authorization

- Team visibility.
- Team management permissions.
- Team lead capabilities.
- Restrict unauthorized member changes.
- Validate organization boundaries.

## Step 6.4 — Team Queries

- Filter teams.
- Search teams.
- Paginate results.
- Filter by team lead.
- Retrieve team members.
- Include relevant counts without expensive unbounded queries.

**Exit criteria:** Organizations can create teams and manage their members securely.

# 12. Phase 7 — Projects Module

**Purpose:** Allow organizations to create projects and manage project access.

## Database Models

1. Project
2. ProjectMember

## Step 7.1 — Project Management

- Create project.
- Update project.
- View project details.
- List organization projects.
- Archive project.
- Delete project according to retention policy.
- Set project status.
- Set project dates.
- Set project owner or manager.
- Validate project belongs to organization.

## Step 7.2 — Project Membership

- Add project member.
- Remove project member.
- Update project member role where applicable.
- List project members.
- Prevent duplicate membership.
- Validate member belongs to the same organization.
- Enforce project-level access restrictions.

## Step 7.3 — Project Permissions

- Create project.
- Update project.
- View project.
- Delete/archive project.
- Manage project members.
- Restrict private project access.
- Validate manager and member authority.

## Step 7.4 — Project Quotas

- Check project creation entitlement.
- Check project limit before creation.
- Handle concurrent project creation.
- Preserve existing projects after plan downgrade.
- Block new project creation when over quota.

## Step 7.5 — Project Queries

- Search projects.
- Filter by status.
- Filter by team.
- Filter by manager.
- Filter by member.
- Sort by creation date or due date.
- Paginate.
- Retrieve project summaries and counts.

**Exit criteria:** Projects, project membership, access control, and project quotas work correctly.

# 13. Phase 8 — Tasks Module

**Purpose:** Implement the main task-management functionality.

## Database Models

1. Task
2. TaskAssignee
3. TaskWatcher
4. Label
5. TaskLabel
6. TaskDependency
7. TaskHistory

## Step 8.1 — Task Management

- Create task.
- Update task.
- View task.
- List project tasks.
- Delete or archive task.
- Set title and description.
- Set status.
- Set priority.
- Set start date.
- Set due date.
- Set task creator.
- Set parent task.
- Validate project and organization relationships.

## Step 8.2 — Task Assignment

- Assign task to member.
- Support multiple assignees if required by the product.
- Remove assignee.
- List task assignees.
- Validate assignee belongs to the organization.
- Validate project access.

## Step 8.3 — Task Watchers

- Add watcher.
- Remove watcher.
- List watchers.
- Prevent duplicate watchers.
- Validate access.

## Step 8.4 — Labels

- Create label.
- Update label.
- Delete label.
- List labels.
- Assign labels to tasks.
- Remove labels from tasks.
- Prevent duplicate task-label associations.
- Keep labels organization-scoped.

## Step 8.5 — Subtasks

- Create parent task.
- Create child task.
- Retrieve child tasks.
- Update parent-child relationships.
- Prevent circular hierarchy.
- Prevent invalid cross-project parent relationships.
- Define maximum nesting depth if needed.

## Step 8.6 — Task Dependencies

- Create dependency.
- Remove dependency.
- List dependencies.
- Validate both tasks belong to the same project.
- Prevent self-dependencies.
- Detect circular dependencies.
- Define dependency types if required.

## Step 8.7 — Task History

Record important changes:

- Task created.
- Title or description updated.
- Status changed.
- Priority changed.
- Due date changed.
- Assignee added or removed.
- Label added or removed.
- Parent relationship changed.

Keep actor, event type, timestamp, and relevant before/after data.

## Step 8.8 — Task Filtering and Search

- Filter by status.
- Filter by priority.
- Filter by assignee.
- Filter by creator.
- Filter by due date.
- Filter by label.
- Filter by project.
- Search by task title.
- Sort by supported fields.
- Paginate results.
- Support overdue task queries.

## Step 8.9 — Task Authorization

- Validate project access.
- Validate task belongs to organization.
- Validate user permissions.
- Validate assignment authority.
- Prevent unauthorized status changes.
- Prevent cross-project and cross-tenant references.

## Step 8.10 — Task Quotas

If task quotas are introduced in subscription plans:

- Check quota before creation.
- Define whether archived tasks count.
- Enforce limits atomically.
- Preserve existing tasks after downgrade.

**Exit criteria:** Complete task lifecycle, assignments, watchers, labels, subtasks, dependencies, history, filtering, and authorization work correctly.

# 14. Phase 9 — Collaboration Module

**Purpose:** Enable users to collaborate around projects and tasks.

## Database Models

1. Comment
2. Attachment

## Step 9.1 — Comments

- Create comment.
- Update comment.
- Delete comment.
- Retrieve comments.
- Support replies or threaded comments if included in V1.
- Track comment author.
- Validate task/project relationship.
- Validate comment visibility.
- Restrict edits and deletions based on permissions.

## Step 9.2 — Attachments

- Upload attachment.
- Store metadata.
- Store storage provider reference.
- Associate attachment with a task or comment.
- Validate file type.
- Validate file size.
- Generate safe storage keys.
- Retrieve attachment metadata.
- Delete attachment.
- Handle storage deletion failures.
- Restrict access to authorized users.

## Step 9.3 — Storage Integration

Select Cloudinary or an S3-compatible object-storage provider.

Implement:

- Upload authorization.
- Signed upload or server-mediated upload.
- Secure file retrieval.
- File metadata.
- Deletion.
- Orphaned-file cleanup.
- Storage error handling.

Do not store file contents directly in PostgreSQL.

**Exit criteria:** Users can securely collaborate through comments and upload/retrieve attachments.

# 15. Phase 10 — Notifications Module

**Purpose:** Deliver in-app and external notifications.

## Database Models

1. Notification
2. NotificationPreference
3. NotificationDelivery
4. PushSubscription

## Step 10.1 — Notification Events

Define notification events for:

- Organization invitations.
- Membership changes.
- Project assignments.
- Task assignments.
- Task status changes.
- Task comments and replies.
- Mentions, if supported.
- Task due dates.
- Subscription and billing events.
- Other important organization activities.

## Step 10.2 — In-App Notifications

- Create notification.
- List notifications.
- Mark as read.
- Mark as unread.
- Mark all as read.
- Delete or archive notification.
- Retrieve unread count.
- Paginate notification history.

## Step 10.3 — Notification Preferences

- Enable/disable notification categories.
- Configure email preferences.
- Configure in-app preferences.
- Configure push preferences.
- Support organization-specific and global defaults where needed.
- Handle preference changes consistently.

## Step 10.4 — Email Notifications

- Configure email provider.
- Create reusable email templates.
- Send invitations.
- Send verification emails.
- Send password-reset emails.
- Send task-related notifications.
- Send deadline reminders.
- Handle failures and retries.

## Step 10.5 — Push Notifications

If web push is included:

- Subscribe device.
- Store push subscription.
- Unsubscribe device.
- Handle invalid subscriptions.
- Send push notifications.
- Remove expired subscriptions.

## Step 10.6 — Delivery Tracking

- Track notification delivery attempts.
- Track delivery status.
- Track failure reason.
- Retry transient failures.
- Prevent duplicate delivery.
- Respect notification preferences.

**Exit criteria:** In-app notifications, preferences, email delivery, and delivery tracking work reliably.

# 16. Phase 11 — Activity Logs and Audit Logs

**Purpose:** Provide visibility into user actions and security-sensitive changes.

## Database Models

1. ActivityLog
2. AuditLog

## Step 11.1 — Activity Logging

Capture useful business activities:

- Organization created.
- Member invited.
- Member joined.
- Team created.
- Project created.
- Task created.
- Task status changed.
- Comment added.
- Attachment uploaded.

Store:

- Organization ID.
- Actor/user ID.
- Action.
- Entity type.
- Entity ID.
- Timestamp.
- Relevant metadata.

## Step 11.2 — Audit Logging

Capture sensitive administrative and security actions:

- Role and permission changes.
- Member removal.
- Ownership transfer.
- Organization suspension.
- Subscription changes.
- Billing-related administrative actions.
- Platform administrator actions.
- Sensitive account changes.

## Step 11.3 — Activity and Audit APIs

- List activity logs.
- List audit logs.
- Filter by actor.
- Filter by action.
- Filter by entity.
- Filter by date.
- Paginate results.
- Enforce appropriate visibility.
- Prevent ordinary users from modifying audit records.

## Step 11.4 — Logging Reliability

- Define which actions must be recorded transactionally.
- Avoid logging secrets or sensitive payloads.
- Handle failures without silently losing required audit events.
- Consider the transactional outbox for reliable asynchronous processing.
- Define retention and archival policies.

**Important:** Activity logs and audit logs serve different purposes. Do not treat them as interchangeable.

**Exit criteria:** Business activities and security-sensitive actions are recorded and accessible according to permissions.

# 17. Phase 12 — Subscription and Billing Module

**Purpose:** Implement organization-based subscriptions, Stripe integration, and feature/usage enforcement.

## Database Models

1. Plan
2. PlanPrice
3. PlanEntitlement
4. StripeCustomer
5. Subscription
6. Payment
7. BillingInvoice
8. BillingEvent
9. UsageCounter
10. UsageEvent

## Step 12.1 — Plans

- Create plans.
- Update plans.
- Activate/deactivate plans.
- Define plan descriptions.
- Define pricing.
- Define billing intervals.
- Define available features.
- Define usage limits.
- Support future plan changes.

Example plan categories:

- Free
- Pro
- Business

Exact pricing and quotas must be finalized separately.

## Step 12.2 — Entitlements

Store feature entitlements and quotas in the database.

Examples:

- Maximum projects.
- Maximum members.
- Advanced reports.
- Integrations.
- Advanced analytics.
- Other premium features.

Do not hardcode plan-specific feature checks in controllers.

## Step 12.3 — Organization Subscription

- Create subscription record.
- Associate subscription with organization.
- Associate subscription with plan and price.
- Track Stripe subscription ID.
- Track subscription status.
- Track billing period.
- Track trial dates.
- Track cancellation dates.
- Preserve subscription history.

Each organization has its own subscription.

## Step 12.4 — First Free Organization

Implement the already-defined account-level rule:

- First organization created by a user is free.
- Each additional organization requires its own paid subscription.
- Joining another organization does not require the invited member to pay.
- Archived or pending organizations must not create a loophole for receiving multiple free organizations.

This is an organization-creation eligibility rule, not a normal subscription entitlement check.

## Step 12.5 — Stripe Customer

- Create Stripe customer.
- Associate customer with organization.
- Store Stripe customer ID.
- Reuse existing customer.
- Handle customer update.
- Handle customer lifecycle.

## Step 12.6 — Checkout

- Create Stripe Checkout session.
- Select plan and price.
- Validate organization context.
- Validate checkout eligibility.
- Return checkout URL.
- Handle canceled checkout.
- Handle failed checkout.
- Never activate subscription based only on frontend redirect.

## Step 12.7 — Stripe Webhooks

- Receive Stripe webhook.
- Verify signature using raw request body.
- Validate event.
- Store event.
- Enforce idempotency.
- Process event safely.
- Update subscription state.
- Record payment and invoice information.
- Handle retries.
- Handle out-of-order events appropriately.

Relevant event categories include:

- Checkout completion.
- Subscription creation.
- Subscription update.
- Subscription deletion.
- Invoice payment success.
- Invoice payment failure.
- Payment-related updates.

## Step 12.8 — Subscription Lifecycle

Support states such as:

- Trialing
- Active
- Past Due
- Canceled
- Expired
- Unpaid

Define exact access policies for each status.

For example:

- Active: paid entitlements are available.
- Past Due: apply a defined grace-period policy.
- Canceled: preserve access until the paid-through period ends, if applicable.
- Expired: apply Free entitlements.
- Unpaid: restrict paid features according to policy.

## Step 12.9 — Billing Management

- View current plan.
- View subscription details.
- Upgrade plan.
- Downgrade plan.
- Cancel subscription.
- Resume subscription where supported.
- View invoices.
- View payment history.
- Open Stripe Customer Portal.

## Step 12.10 — Usage Tracking

Track quota usage for resources such as:

- Members.
- Projects.
- Other plan-limited resources.

Implement:

- Usage counters.
- Usage events.
- Atomic usage updates.
- Usage retrieval.
- Usage reconciliation.
- Quota enforcement.
- Concurrent request protection.

## Step 12.11 — Centralized Entitlement Service

Create reusable services such as:

- `organizationCreationEligibilityService`
- `subscriptionService`
- `entitlementService`
- `usageLimitService`

Separate these checks:

**Account-level organization creation eligibility**

Determines whether a user can create another organization for free or must pay.

**Organization-level subscription entitlement**

Determines whether a particular organization can use a feature or create another resource under its plan.

## Step 12.12 — Hard Limit Enforcement

- Check usage before creating a limited resource.
- Block additions when limits are reached.
- Return a consistent quota-exceeded response.
- Display upgrade information through the API response.
- Preserve existing data after downgrade.
- Never automatically delete projects, members, or other resources because of a plan downgrade.
- Allow new resource creation again when usage falls within the limit.

Enforce usage limits atomically to prevent simultaneous requests from exceeding quotas.

**Exit criteria:** Organizations have independent subscriptions, Stripe payment lifecycle is synchronized, and centralized entitlement and usage enforcement works reliably.

# 18. Phase 13 — Background Processing and Integrations

**Purpose:** Move long-running and retryable work outside normal API request handling.

## Infrastructure

- Redis
- BullMQ
- Worker processes
- Scheduled jobs
- Transactional outbox

## Step 13.1 — Redis

- Configure Redis connection.
- Validate connectivity.
- Configure environment variables.
- Handle connection failures.
- Define cache key conventions.
- Define expiration policies.

## Step 13.2 — BullMQ Queues

Create queues as needed for:

- Email delivery.
- Notification delivery.
- Deadline reminders.
- File cleanup.
- Webhook processing.
- Billing-related asynchronous processing.

## Step 13.3 — Workers

Implement:

- Job processors.
- Retry policies.
- Exponential backoff.
- Job failure handling.
- Dead-letter or failed-job management.
- Job monitoring.
- Graceful worker shutdown.

## Step 13.4 — Scheduled Jobs

- Deadline reminder scheduling.
- Expired invitation cleanup.
- Expired token cleanup.
- Subscription reconciliation.
- Usage reconciliation.
- Orphaned attachment cleanup.
- Other periodic maintenance.

## Step 13.5 — Transactional Outbox

- Store required outgoing events in the same transaction as the business change.
- Process events asynchronously.
- Track processing status.
- Retry failed processing.
- Prevent duplicate processing.
- Make consumers idempotent.

## Step 13.6 — External Integrations

Prepare integration boundaries for:

- Email provider.
- Stripe.
- Object storage.
- Future external services.

Keep provider-specific code separate from business services.

**Exit criteria:** Background work is reliable, retryable, observable, and does not block normal API requests unnecessarily.

# 19. Phase 14 — Webhooks Module

**Purpose:** Support controlled incoming and outgoing webhook communication.

## Database Models

1. WebhookEndpoint
2. WebhookDelivery

## Step 14.1 — Incoming Webhooks

For external providers:

- Receive webhook.
- Validate provider signature.
- Validate request format.
- Record event.
- Prevent duplicate processing.
- Process asynchronously where appropriate.
- Handle retries and failures.

Stripe webhook handling will use the Billing module's integration and shared webhook infrastructure.

## Step 14.2 — Outgoing Webhooks

- Register webhook endpoint.
- Update endpoint.
- Delete or deactivate endpoint.
- Select subscribed events.
- Generate signing secret.
- Deliver events.
- Sign payloads.
- Track delivery attempts.
- Retry transient failures.
- Support manual retry.
- Validate endpoint ownership.

Store outgoing signing secrets securely using encryption or a suitable secret-management solution. A hash alone is not sufficient when the original secret is needed to sign requests.

## Step 14.3 — Webhook Reliability

- Use delivery IDs.
- Use idempotency.
- Define timeout policies.
- Define retry schedules.
- Track HTTP status.
- Track delivery response metadata safely.
- Prevent cross-organization endpoint access.

**Exit criteria:** Incoming and outgoing webhook infrastructure is secure, traceable, and resilient.

# 20. Phase 15 — API Performance and Production Hardening

This phase strengthens all completed modules.

## Step 15.1 — Pagination

Implement consistent pagination.

- Page-based pagination.
- Offset/limit pagination where appropriate.
- Cursor pagination for large or frequently changing datasets.
- Maximum page size.
- Default page size.
- Metadata in responses.
- Stable sorting.

## Step 15.2 — Filtering, Sorting, and Searching

- Validate allowed filter fields.
- Validate allowed sort fields.
- Prevent unsafe query construction.
- Support efficient database queries.
- Add indexes based on real access patterns.

## Step 15.3 — Database Optimization

- Review query plans.
- Add appropriate indexes.
- Avoid N+1 queries.
- Select only required fields.
- Use efficient relation loading.
- Optimize count queries.
- Review composite indexes.
- Review transaction boundaries.
- Monitor slow queries.

## Step 15.4 — Redis Caching

Introduce caching where useful:

- Permission lookups.
- Organization settings.
- Plan entitlements.
- Other frequently accessed data.

Define:

- Cache keys.
- TTL.
- Invalidation strategy.
- Cache consistency.
- Cache failure behavior.

Never let stale cached authorization data silently grant access after permission revocation.

## Step 15.5 — Rate Limiting

Implement appropriate rate limits for:

- Login.
- Registration.
- Forgot password.
- Email verification.
- Invitation endpoints.
- Public endpoints.
- Sensitive administrative endpoints.

Use shared storage such as Redis when multiple backend instances are deployed.

## Step 15.6 — Security Review

- Password hashing.
- JWT security.
- Refresh-token rotation.
- Secure cookies if cookies are used.
- CORS restrictions.
- Security headers.
- Input validation.
- SQL injection protection.
- XSS considerations.
- CSRF protection where applicable.
- File-upload validation.
- Secret management.
- Webhook signature verification.
- Authorization checks.
- Tenant isolation.
- Sensitive data redaction.
- Account enumeration protection.

## Step 15.7 — Multi-Tenant Security Testing

Create dedicated tests for:

- User from Organization A accessing Organization B.
- Cross-organization record updates.
- Cross-organization deletes.
- Invalid membership.
- Project access without ProjectMember authorization.
- Task access without project access.
- Cross-organization attachments.
- Cross-organization invitations.
- Cross-organization roles and permissions.
- Platform-only endpoint access.

Tenant isolation must be tested at service and API levels.

## Step 15.8 — Reliability

- Graceful shutdown.
- Database reconnection strategy.
- Redis failure handling.
- Job retry policies.
- Idempotent operations.
- Transaction rollback.
- Consistent error responses.
- Request correlation IDs.
- Health and readiness checks.

**Exit criteria:** All modules meet defined security, performance, reliability, and tenant-isolation expectations.

# 21. Phase 16 — Testing Strategy

Testing must happen throughout module development, not only at the end.

## Step 16.1 — Unit Testing

Test isolated business logic:

- Authentication services.
- Organization eligibility rules.
- Permission evaluation.
- Subscription entitlement evaluation.
- Usage-limit calculations.
- Task business rules.
- Notification preference logic.

## Step 16.2 — Integration Testing

Test:

- Express routes.
- Controllers.
- Services.
- PostgreSQL queries.
- Prisma relations.
- Transactions.
- Redis integration.
- Background jobs.
- Stripe webhook handling.

Use an isolated test database and predictable test data.

## Step 16.3 — End-to-End Testing

Test complete user workflows.

Example:

1. Register user.
2. Verify email.
3. Log in.
4. Create first organization.
5. Become organization owner.
6. Invite employee.
7. Accept invitation.
8. Assign role.
9. Create team.
10. Create project.
11. Add project member.
12. Create task.
13. Assign task.
14. Add comment.
15. Upload attachment.
16. Receive notification.
17. Review activity history.

## Step 16.4 — Billing Workflow Tests

- First free organization.
- Second organization requiring payment.
- Failed checkout.
- Successful checkout.
- Webhook signature failure.
- Duplicate webhook event.
- Subscription upgrade.
- Subscription downgrade.
- Past-due state.
- Cancellation.
- Quota reached.
- Concurrent resource creation.
- Existing resources after downgrade.

## Step 16.5 — Security Tests

- Unauthorized access.
- Forbidden access.
- Privilege escalation.
- Cross-tenant access.
- Invalid tokens.
- Expired tokens.
- Token reuse.
- Rate-limit enforcement.
- Malformed input.
- Sensitive data exposure.

## Step 16.6 — Load and Performance Testing

- Test pagination with large datasets.
- Test high-volume task queries.
- Test notification retrieval.
- Test concurrent quota checks.
- Test database connection behavior.
- Identify slow endpoints.
- Measure response times and throughput.

# 22. Phase 17 — API Documentation

Use Swagger/OpenAPI.

Document:

- Authentication endpoints.
- Organization endpoints.
- Membership endpoints.
- RBAC endpoints.
- Team endpoints.
- Project endpoints.
- Task endpoints.
- Collaboration endpoints.
- Notification endpoints.
- Activity and audit endpoints.
- Billing endpoints.
- Webhook endpoints.

Each endpoint should document:

- HTTP method.
- URL.
- Authentication requirement.
- Required permission.
- Request parameters.
- Request body.
- Success response.
- Error responses.
- Pagination metadata.
- Example requests and responses.

Maintain API documentation as modules are implemented.

# 23. Phase 18 — Docker, CI/CD, and Deployment Preparation

## Step 18.1 — Docker

- Create backend Dockerfile.
- Configure Docker Compose.
- Add PostgreSQL service.
- Add Redis service.
- Configure environment variables.
- Configure persistent database volumes.
- Add health checks.
- Configure development and production containers.
- Keep secrets outside container images.

## Step 18.2 — GitHub Actions

Implement CI pipeline:

1. Install dependencies.
2. Run linting.
3. Run formatting checks.
4. Run TypeScript build.
5. Run unit tests.
6. Run integration tests.
7. Validate Prisma schema.
8. Verify migration consistency.

Add deployment workflow after the CI pipeline is stable.

## Step 18.3 — Production Deployment

- Configure production environment.
- Configure PostgreSQL.
- Configure Redis.
- Configure reverse proxy.
- Configure HTTPS.
- Configure process/worker deployment.
- Configure database migrations.
- Configure secrets.
- Configure file storage.
- Configure Stripe production credentials.
- Configure email provider.

## Step 18.4 — Monitoring

- Application logs.
- Error tracking.
- Performance monitoring.
- Database monitoring.
- Queue monitoring.
- Uptime monitoring.
- Health checks.
- Resource utilization.

## Step 18.5 — Backup and Recovery

- Automated database backups.
- Backup retention.
- Restore testing.
- Recovery procedures.
- Migration rollback/recovery strategy.
- Incident response documentation.

**Exit criteria:** The backend can be built, tested, deployed, monitored, backed up, and recovered in a production-like environment.

# 24. Central Prisma Schema and Migration Rules

We will use one central Prisma schema:

    prisma/
    ├── schema.prisma
    ├── migrations/
    └── seed.ts

Rules:

1. Do not create separate Prisma schemas for each module.
2. Add models as the relevant module is implemented.
3. Keep relations consistent with the database design document.
4. Generate migrations module by module.
5. Review generated SQL before applying important migrations.
6. Never modify an already-applied production migration casually.
7. Use additional SQL migrations for database constraints that Prisma cannot fully express.
8. Keep seed data idempotent.
9. Use transactions for multi-table business operations.
10. Document schema changes and important migration decisions.

Example progression:

| Module | Models added |
|---|---|
| Authentication | User, UserSession, EmailVerificationToken, PasswordResetToken |
| Platform Admin | PlatformAdmin |
| Organizations | Organization |
| Memberships | Membership, Invitation |
| RBAC | Role, Permission, RolePermission |
| Teams | Team, TeamMember |
| Projects | Project, ProjectMember |
| Tasks | Task, TaskAssignee, TaskWatcher, Label, TaskLabel, TaskDependency, TaskHistory |
| Collaboration | Comment, Attachment |
| Notifications | Notification, NotificationPreference, NotificationDelivery, PushSubscription |
| Activity | ActivityLog, AuditLog |
| Billing | Plan, PlanPrice, PlanEntitlement, StripeCustomer, Subscription, Payment, BillingInvoice, BillingEvent, UsageCounter, UsageEvent |
| Background processing | OutboxEvent |
| Webhooks | WebhookEndpoint, WebhookDelivery |
| API reliability | IdempotencyKey, if required |

The database design document remains the detailed reference for fields, indexes, constraints, relationships, and deletion policies.

# 25. Important Database and Business Rules That Must Not Be Missed

These are cross-module rules that need explicit implementation and tests.

## Tenant Isolation

- Every tenant-owned record must have a clear organization relationship.
- Validate organization ownership of all referenced records.
- Use organization-scoped queries.
- Use composite unique keys and foreign keys where appropriate.
- Never rely only on frontend organization selection.

## Relationship Integrity

- Task assignees must be valid organization memberships.
- Project members must belong to the project's organization.
- Team members must belong to the team's organization.
- Parent and child tasks must follow project and tenant rules.
- Task dependencies must belong to the same project where required.
- Attachments must reference valid supported parent records.

## Database Constraints

Review and implement where appropriate:

- Unique email.
- Unique organization slug.
- Unique organization membership.
- Unique role name within organization.
- Unique role-permission relationship.
- Unique team membership.
- Unique project membership.
- Unique task-label relationship.
- Unique subscription or external provider references.
- Foreign keys.
- Check constraints.
- Partial unique indexes.

Some advanced PostgreSQL constraints and indexes may require raw SQL migrations.

## Special Cases

- Notification preferences with nullable organization IDs need a uniqueness strategy that handles PostgreSQL NULL behavior.
- Attachments associated with exactly one supported parent need a database check constraint.
- Polymorphic activity/audit references need explicit service-level validation because they cannot use a normal foreign key to multiple unrelated tables.
- Outgoing webhook secrets need retrievable encrypted storage, not just hashes.
- Subscription records must preserve history while preventing multiple current subscriptions where the business rules require one.
- Usage counters need atomic updates.
- Organization creation eligibility needs concurrency protection.

# 26. Backend API Conventions

Use:

    /api/v1

Suggested route groups:

| Module | Example base route |
|---|---|
| Authentication | `/api/v1/auth` |
| Platform Admin | `/api/v1/platform-admin` |
| Organizations | `/api/v1/organizations` |
| Memberships | `/api/v1/organizations/:organizationId/members` |
| Invitations | `/api/v1/organizations/:organizationId/invitations` |
| RBAC | `/api/v1/organizations/:organizationId/roles` |
| Teams | `/api/v1/organizations/:organizationId/teams` |
| Projects | `/api/v1/organizations/:organizationId/projects` |
| Tasks | `/api/v1/projects/:projectId/tasks` |
| Comments | `/api/v1/tasks/:taskId/comments` |
| Attachments | `/api/v1/attachments` |
| Notifications | `/api/v1/notifications` |
| Activity | `/api/v1/organizations/:organizationId/activity` |
| Billing | `/api/v1/organizations/:organizationId/billing` |
| Webhooks | `/api/v1/organizations/:organizationId/webhooks` |

These are initial route conventions. Final endpoint contracts should be defined during each module's implementation.

# 27. Standard API Response Format

Success response example:

    {
      "success": true,
      "message": "Task created successfully",
      "data": {
        "id": "task-id",
        "title": "Implement authentication"
      }
    }

Paginated response example:

    {
      "success": true,
      "message": "Tasks retrieved successfully",
      "data": [],
      "pagination": {
        "page": 1,
        "limit": 10,
        "total": 100,
        "totalPages": 10
      }
    }

Error response example:

    {
      "success": false,
      "message": "You do not have permission to perform this action",
      "code": "FORBIDDEN",
      "errors": []
    }

Keep response structures consistent throughout the API.

# 28. Recommended Implementation Order

| Phase | Module / Area | Priority |
|---|---|---|
| 0 | Repository and backend foundation | Required |
| 1 | Authentication | Required |
| 2 | Platform administration | Required |
| 3 | Organizations | Required |
| 4 | Memberships and invitations | Required |
| 5 | RBAC | Required |
| 6 | Teams | Required |
| 7 | Projects | Required |
| 8 | Tasks | Required |
| 9 | Collaboration | Required |
| 10 | Notifications | Required |
| 11 | Activity and audit logs | Required |
| 12 | Subscription and billing | Required |
| 13 | Background processing | Required |
| 14 | Webhooks | As required |
| 15 | Performance and security hardening | Required |
| 16 | Testing and integration | Continuous |
| 17 | API documentation | Continuous |
| 18 | Docker, CI/CD, and deployment | Required |

Some infrastructure and testing work will happen continuously rather than waiting until the corresponding final phase.

# 29. Definition of Done for Every Module

A module is not complete merely because its CRUD APIs work.

Before marking it complete, verify:

- [ ] Requirements are documented.
- [ ] Database models are implemented.
- [ ] Relationships are correct.
- [ ] Constraints and indexes are reviewed.
- [ ] Migration is generated and applied.
- [ ] Business logic is implemented in services.
- [ ] Input validation is implemented.
- [ ] Routes and controllers are implemented.
- [ ] Authentication is applied where required.
- [ ] Authorization is applied where required.
- [ ] Tenant isolation is verified.
- [ ] Success responses are consistent.
- [ ] Error responses are consistent.
- [ ] Edge cases are tested.
- [ ] Unit tests are written.
- [ ] Integration tests are written.
- [ ] API documentation is updated.
- [ ] Security concerns are reviewed.
- [ ] Related documentation is updated.

# 30. Final Backend Completion Checklist

Before beginning frontend development, confirm:

## Core Architecture

- [ ] Express and TypeScript structure is stable.
- [ ] Prisma and PostgreSQL are configured.
- [ ] Environment configuration is validated.
- [ ] Logging and error handling are consistent.
- [ ] API versioning is established.

## Business Modules

- [ ] Authentication works.
- [ ] Platform administration works.
- [ ] Organization creation and management work.
- [ ] Memberships and invitations work.
- [ ] RBAC works.
- [ ] Teams work.
- [ ] Projects work.
- [ ] Tasks work.
- [ ] Comments work.
- [ ] Attachments work.
- [ ] Notifications work.
- [ ] Activity and audit logs work.
- [ ] Billing and subscriptions work.
- [ ] Background jobs work.
- [ ] Required webhooks work.

## Security and Reliability

- [ ] Tenant isolation tests pass.
- [ ] Authorization tests pass.
- [ ] Rate limiting is implemented.
- [ ] Input validation is applied.
- [ ] Token and session management are secure.
- [ ] Database transactions are used where necessary.
- [ ] Usage limits are enforced safely.
- [ ] Webhook processing is idempotent.
- [ ] Sensitive information is not logged.

## Performance and Operations

- [ ] Pagination and filtering are implemented.
- [ ] Important indexes are in place.
- [ ] Slow queries are reviewed.
- [ ] Redis caching is used where appropriate.
- [ ] Background workers are monitored.
- [ ] Docker configuration is ready.
- [ ] CI pipeline passes.
- [ ] API documentation is complete.
- [ ] Production environment is configured.
- [ ] Backup and recovery procedures are tested.

# 31. After Backend Completion

Only after the backend is stable will we move to frontend implementation.

The frontend will consume the finalized REST API contracts.

Planned frontend technologies:

- React
- TypeScript
- React Router
- Redux Toolkit
- RTK Query
- React Hook Form
- Zod
- Tailwind CSS
- Shadcn UI
- React Icons

Frontend development will follow its own module-by-module implementation plan.

# 32. Project Documentation

Maintain these documents as the project progresses:

1. `PRD.md` — product requirements and business rules.
2. `DATABASE_DESIGN.md` — complete database schema design.
3. `BACKEND_IMPLEMENTATION_PLAN.md` — this implementation roadmap.
4. `API_DOCUMENTATION.md` — endpoint contracts and API behavior.
5. `ARCHITECTURE.md` — architectural decisions and module boundaries.
6. `PROGRESS.md` — completed steps, pending tasks, and current phase.
7. `DECISIONS.md` — important technical and business decisions.

When a decision changes, update the relevant source-of-truth document rather than allowing documents and implementation to disagree.

---

# Final Development Rule

**We will implement WorkSphere carefully, one module at a time.**

For every module, we will understand the requirements, design the database relationships, implement the backend layers, test the behavior, and verify edge cases before moving forward.

We will not skip a feature simply because its implementation seems small. We will also distinguish between features required for the initial product and infrastructure that can be introduced when its dependent module is developed.

The goal is not just to make APIs work. The goal is to build a maintainable, secure, scalable, and production-oriented backend while understanding every important engineering decision.