# WorkSphere — Product Requirements Document (PRD)

**Version:** 1.1  
**Status:** Updated  
**Product:** Multi-tenant Project & Team Management SaaS

## 1. Product Overview

WorkSphere is a multi-tenant SaaS platform that allows organizations to manage employees, teams, projects, tasks, collaboration, notifications, and activity tracking.

The platform supports multiple organizations with isolated data, role-based permissions, and subscription-based feature access.

## 2. Product Objectives

- Provide secure organization and team management.
- Support multiple organizations on one platform.
- Ensure organization-level data isolation.
- Provide flexible role and permission management.
- Support project and task collaboration.
- Provide real-time notifications and activity tracking.
- Offer Free and Paid subscription plans.
- Enforce plan-based usage limits and feature access.
- Support secure online payments through Stripe.

## 3. User Roles

### 3.1 Platform Super Admin
- Manage all organizations.
- Activate or suspend organizations.
- Manage platform administrators.
- View platform-level metrics.
- Access platform audit logs.

### 3.2 Organization Owner
- Manage organization settings.
- Manage members and invitations.
- Manage roles and permissions.
- Create and manage teams and projects.
- Manage organization subscription and billing.
- View organization usage and plan limits.

### 3.3 Organization Admin
- Manage organization operations according to assigned permissions.
- Manage members, teams, projects, and tasks where authorized.

### 3.4 Manager
- Manage assigned projects.
- Manage project members and tasks.
- Assign tasks and track progress.

### 3.5 Employee
- Access authorized projects and tasks.
- Update task status.
- Comment and upload attachments.
- Receive notifications.

## 4. Functional Requirements

### FR-01: Authentication
- User registration and login.
- Logout and session management.
- Access and refresh token handling.
- Password reset.
- Secure authentication using HTTP-only cookies.

### FR-02: Organization Management
- Users can create and manage organizations.
- The first organization created by a user is free.
- Creating additional organizations requires a paid subscription for each additional organization.
- Users can belong to multiple organizations through invitations.
- Each organization has independent settings, members, projects, and subscription.
- Platform administrators can activate or suspend organizations.

### FR-03: Membership and Invitations
- Organization Owners and authorized Admins can invite employees.
- Invitations are sent through email.
- Users can accept, reject, or allow invitations to expire.
- Authorized users can revoke and resend invitations.
- Membership status and role are maintained per organization.

### FR-04: Role-Based Access Control
- Support default and custom organization roles.
- Maintain a central permission catalogue.
- Assign permissions to roles.
- Assign roles through organization memberships.
- Enforce permissions on the backend.
- Support separate platform administration permissions.

### FR-05: Teams
- Create, update, and delete teams.
- Add and remove team members.
- Manage team information.
- Restrict access according to permissions.

### FR-06: Projects
- Create, update, and delete projects.
- Add and remove project members.
- Manage project status and deadlines.
- Support project-level access control.
- Enforce project limits according to the organization's subscription.

### FR-07: Tasks
- Create and manage tasks.
- Assign tasks to employees.
- Support task status and priority.
- Add due dates and labels.
- Support filtering, sorting, and pagination.
- Enforce task-related access permissions.

### FR-08: Comments and Attachments
- Add, edit, and delete comments.
- Upload and manage attachments.
- Restrict access to authorized users.
- Store uploaded files using Cloudinary or another finalized object-storage provider.

### FR-09: Notifications
- In-app notifications.
- Email notifications.
- Real-time notifications.
- Browser push notifications.
- Notification read/unread status.

### FR-10: Activity Logs
- Track important organization activities.
- Record actions performed by users.
- Display activity history to authorized users.

### FR-11: Audit Logs
- Track sensitive administrative and security actions.
- Record actor, action, timestamp, and relevant metadata.
- Restrict access to authorized administrators.

### FR-12: Dashboards
- Platform Super Admin dashboard.
- Organization dashboard.
- Employee dashboard.
- Display relevant projects, tasks, activities, and notifications.
- Display subscription plan, usage, and available limits to organization owners.

### FR-13: Webhooks and Integrations
- Support outgoing webhooks.
- Track webhook delivery status.
- Support retries for failed deliveries.
- Protect webhook endpoints and validate incoming events.

## 5. FR-14: Subscription and Billing Management

WorkSphere will use a subscription-based business model.

### 5.1 Subscription Model

- Each organization has its own subscription.
- Each organization can independently use Free, Pro, or Business plans.
- The first organization created by a user receives the Free plan.
- Every additional organization requires its own paid subscription.
- A user can belong to other organizations through invitations without purchasing their subscriptions.
- The Organization Owner manages subscription and billing.

### 5.2 Subscription Plans

The platform will initially support three plans.

| Feature | Free | Pro | Business |
|---|---:|---:|---:|
| Organizations created | First organization free | Additional organizations paid | Additional organizations paid |
| Projects per organization | 1 | 20 | Unlimited |
| Members per organization | 5 | 25 | 100 |
| Advanced reports | No | Yes | Yes |
| Advanced integrations | No | Yes | Yes |
| Advanced analytics | No | Limited | Yes |

*These are initial example limits. Final pricing, quotas, and feature availability will be defined before launch.*

### 5.3 Plan Management

- Display available subscription plans.
- Show plan features, limits, and pricing.
- Allow organization owners to upgrade and downgrade plans.
- Display current subscription status.
- Display resource usage against plan limits.
- Support subscription renewal and cancellation.

### 5.4 Organization Creation Limits

Organization creation must be checked separately from organization subscription limits.

Rules:

1. When a user creates their first organization, the backend allows creation under the Free plan.
2. When the user tries to create another organization, the backend checks their organization creation eligibility.
3. Additional organizations require a paid subscription.
4. The additional organization can be created in a pending billing state.
5. Its paid subscription becomes active after successful payment confirmation.
6. Each additional organization has its own subscription.

### 5.5 Usage Limits

The platform must enforce plan limits for resources such as:

- Projects per organization.
- Members per organization.
- File storage, when storage quotas are introduced.
- Other metered resources added in future plans.

When an organization reaches its limit:

- Block additional resource creation.
- Return a clear API error.
- Display an upgrade prompt.
- Preserve existing data.

If an organization downgrades to a plan with lower limits, existing resources must not be automatically deleted. New additions remain blocked until usage is within the new plan's limits.

### 5.6 Subscription Authorization

The backend must implement a centralized Subscription and Entitlement Service.

Before allowing a restricted operation, the backend must check:

1. User authentication.
2. Organization membership and access.
3. User's RBAC permission.
4. Organization subscription status.
5. Feature entitlement.
6. Resource usage against the applicable plan limit.

RBAC and subscription authorization are separate checks. Both must pass.

Organization creation must use a separate account-level organization eligibility check because the user may not yet have an organization subscription for the new organization.

Plan limits and feature entitlements must not be hardcoded inside controllers. They should be managed through database-backed plan configuration.

### 5.7 Stripe Payment Integration

Stripe will handle payment processing and subscription billing.

Required functionality:

- Create Stripe Checkout Sessions from the backend.
- Redirect users to Stripe Checkout.
- Verify Stripe webhook signatures.
- Process subscription and payment events.
- Synchronize subscription status with PostgreSQL.
- Support subscription renewals.
- Support upgrades and downgrades.
- Handle payment failures.
- Handle cancellations and expiration.
- Prevent duplicate webhook processing.
- Maintain payment history.

The frontend must never independently activate a paid subscription based on a successful checkout redirect. Subscription activation must be based on verified backend payment events.

### 5.8 Subscription Status Handling

| Status | Expected behavior |
|---|---|
| Active | Allow subscribed features |
| Trialing | Allow eligible features during trial |
| Past Due | Apply configured grace-period policy |
| Canceled | Preserve access until the paid period ends, when applicable |
| Expired | Apply Free plan entitlements |
| Unpaid | Restrict paid features |

Payment failures and subscription changes must be handled without automatically deleting organization data.

## 6. Non-Functional Requirements

### NFR-01: Security
- Secure authentication and authorization.
- Organization-level data isolation.
- Backend permission and subscription checks.
- Input validation and rate limiting.
- Secure payment webhook verification.
- Protect sensitive user and payment-related information.

### NFR-02: Performance
- Database indexing and query optimization.
- Pagination for large datasets.
- Redis caching where appropriate.
- Lazy loading and frontend optimization.

### NFR-03: Reliability
- Centralized error handling.
- Background job retries.
- Reliable notification delivery.
- Idempotent payment and webhook processing.
- Database backups and recovery planning.

### NFR-04: Maintainability
- Modular monolith architecture.
- Reusable services and middleware.
- Consistent API responses.
- Type-safe development with TypeScript.
- Centralized entitlement and authorization logic.

### NFR-05: Scalability
- Support multiple organizations and users.
- Support increasing project and task volumes.
- Keep the architecture ready for horizontal scaling.

### NFR-06: Observability
- Structured application logging.
- Error monitoring.
- Health checks.
- Performance monitoring.

## 7. Core Business Rules

1. A user has one global account.
2. A user can belong to multiple organizations.
3. A user's first created organization receives the Free plan.
4. Every additional created organization requires its own paid subscription.
5. Each organization has an independent subscription and usage limits.
6. Organization roles are assigned through memberships.
7. Platform administrators are managed separately from organization roles.
8. Custom roles belong to their organization.
9. Projects belong to one organization.
10. Project members must be authorized organization members.
11. Tasks belong to projects.
12. Task assignees must have appropriate project access.
13. Backend authorization is mandatory; frontend restrictions alone are insufficient.
14. Subscription entitlements and RBAC permissions must be checked independently.
15. Reaching a plan limit blocks new additions but never automatically deletes existing data.
16. Only verified Stripe events can synchronize payment-related subscription changes.
17. Notifications are accessible only to their intended recipients.

## 8. Core User Workflows

### Workflow 1: User Creates First Organization
1. User registers or logs in.
2. User creates their first organization.
3. Backend checks organization creation eligibility.
4. Organization is created with the Free plan.
5. Default roles and permissions are initialized.
6. User becomes the Organization Owner.
7. User is redirected to the organization dashboard.

### Workflow 2: User Creates Additional Organization
1. User requests another organization.
2. Backend checks whether the user has already created an organization.
3. Backend requires a paid subscription for the additional organization.
4. User selects a plan.
5. Backend creates the organization in a pending billing state and creates a Stripe Checkout Session.
6. User completes payment.
7. Verified Stripe webhook confirms the subscription.
8. Organization subscription becomes active.
9. User can access the new organization.

### Workflow 3: Employee Invitation
1. Authorized user enters employee email and role.
2. Backend checks membership limits and permissions.
3. Invitation is created and emailed.
4. Employee accepts the invitation.
5. Membership is created.
6. Employee gains authorized organization access.

### Workflow 4: Project Creation
1. Authorized manager opens the project creation form.
2. Backend validates membership and permissions.
3. Backend checks organization subscription and project limit.
4. Project is created if all checks pass.
5. Activity and notification events are generated.

### Workflow 5: Task Assignment
1. Manager creates a task.
2. Manager assigns authorized employees.
3. Backend validates project and organization access.
4. Task is saved.
5. Activity and notification events are generated.

### Workflow 6: Subscription Upgrade
1. Organization Owner opens billing.
2. Owner selects a higher plan.
3. Backend creates a Stripe Checkout Session or applicable subscription update.
4. Stripe processes the payment.
5. Verified webhook updates the subscription.
6. New plan entitlements become available.

### Workflow 7: Subscription Downgrade or Expiration
1. Subscription is canceled, downgraded, or expires.
2. Backend synchronizes the subscription state.
3. Applicable lower-plan entitlements are enforced.
4. Existing resources are preserved.
5. New resource creation is restricted when usage exceeds the new plan limits.

## 9. Technical Constraints

- Backend: Node.js, Express.js, TypeScript.
- Frontend: React and TypeScript.
- Database: PostgreSQL.
- ORM: Prisma.
- API: REST API with `/api/v1`.
- State management: Redux Toolkit and RTK Query.
- Validation: Zod.
- Authentication: Secure session and token management.
- Payments: Stripe.
- Background jobs: Redis and BullMQ.
- File storage: Cloudinary or finalized object-storage provider.
- Realtime: Socket.IO and SSE where appropriate.
- Deployment: Docker and CI/CD.

## 10. Release Plan

### Release 1: Foundation
- Project setup.
- Authentication and users.
- Organizations and memberships.
- Organization creation eligibility checks.
- Invitations.
- RBAC.
- Tenant isolation.

### Release 2: Core Management
- Teams.
- Projects and project members.
- Tasks and assignees.
- Comments and attachments.
- Filtering, sorting, and pagination.

### Release 3: Collaboration
- Activity logs.
- In-app notifications.
- Email notifications.
- Deadline reminders.
- Dashboards.

### Release 4: Subscription and Advanced Features
- Pricing plans.
- Plan and feature management.
- Organization subscriptions.
- Usage tracking and hard limit enforcement.
- Stripe Checkout and webhooks.
- Billing management.
- Redis caching and BullMQ.
- WebSockets, SSE, and browser push.
- Webhooks and integrations.

### Release 5: Production Readiness
- Unit, integration, and end-to-end testing.
- Security testing.
- Query optimization.
- Monitoring and logging.
- Docker and CI/CD.
- Production deployment.
- Backups and recovery.

## 11. Out of Scope for Initial Versions

- Microservices architecture.
- Kubernetes.
- Kafka.
- Advanced AI task management.
- Native mobile applications.
- Complex enterprise billing arrangements.
- Multiple payment providers.
- Advanced accounting and tax management.

## 12. Acceptance Criteria

WorkSphere will be considered ready for its initial production release when:

- Users can register and authenticate securely.
- Users can create their first organization under the Free plan.
- Additional organization creation requires a separate paid subscription.
- Organization data is isolated.
- RBAC works correctly.
- Project and member limits are enforced by the backend.
- Subscription feature access is enforced by the backend.
- Stripe payment events are verified and processed safely.
- Duplicate webhook events do not cause duplicate updates.
- Existing data is preserved after downgrades.
- Core project and task workflows work correctly.
- Critical authorization and tenant-isolation tests pass.

## 13. Success Metrics

- Successful user registration and organization creation.
- Successful invitation acceptance.
- Active organizations and users.
- Project and task usage.
- Free-to-paid subscription conversion.
- Successful payment and renewal rates.
- Subscription cancellation rate.
- API performance and error rate.
- Background job reliability.

## 14. Key Product Decisions

| Area | Decision |
|---|---|
| Architecture | Modular monolith |
| Multi-tenancy | Shared database with organization-level isolation |
| Authentication | Secure session/token-based authentication |
| RBAC | Organization-level custom roles and permissions |
| Platform administration | Separate PlatformAdmin authorization |
| First organization | Free |
| Additional organizations | Separate paid subscription for each |
| Subscription model | Organization-based |
| Plan limits | Hard backend enforcement |
| Downgrade behavior | Preserve existing data |
| Payment provider | Stripe |
| Entitlement checks | Centralized backend service |
| Database | PostgreSQL |
| ORM | Prisma |
| Backend | Express + TypeScript |
| Frontend | React + TypeScript |

## 15. Next Document

**DATABASE_DESIGN.md**

The next document will define:

- Complete ERD.
- Database tables and columns.
- Data types and relationships.
- Primary and foreign keys.
- Unique constraints and indexes.
- Organization-level data isolation.
- RBAC relationships.
- Subscription and billing relationships.
- Usage tracking and entitlement design.