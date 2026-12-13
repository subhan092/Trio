# WorkSphere — Complete Database Design

**Document:** `DATABASE_DESIGN.md`  
**Version:** 1.0  
**Status:** Proposed database specification  
**Backend:** Node.js + Express + TypeScript  
**Database:** PostgreSQL  
**ORM:** Prisma  
**Architecture:** Multi-tenant modular monolith  
**API:** REST API

---

# 1. Database Design Overview

WorkSphere is a multi-tenant project and team management SaaS.

The database must support:

- Multiple organizations.
- Global user accounts.
- Organization memberships.
- Organization-level roles and permissions.
- Platform administration.
- Teams and projects.
- Tasks and collaboration.
- Notifications and activity tracking.
- Subscription plans and billing.
- Stripe payment integration.
- Plan-based usage limits.
- Background jobs and webhooks.

## 1.1 Database Design Principles

1. Every main entity uses a UUID primary key.
2. A user is a global identity and can belong to multiple organizations.
3. Organization-specific data must be isolated using `organizationId`.
4. Membership determines a user's organization-level role.
5. Platform administrators are separate from organization roles.
6. Projects belong to organizations.
7. Tasks belong to projects.
8. Permissions are centrally defined and assigned to roles.
9. Subscription plans determine organization features and resource limits.
10. All important relationships must have foreign keys.
11. Use transactions for operations involving multiple related records.
12. Use indexes for frequently queried fields.
13. Avoid hardcoding subscription limits inside application controllers.
14. Payment status must be synchronized through verified Stripe webhooks.
15. Existing organization data must not be deleted automatically after a plan downgrade.

## 1.2 Naming Conventions

| Item | Convention |
|---|---|
| Database tables | snake_case |
| Database columns | snake_case |
| Prisma models | PascalCase |
| Prisma fields | camelCase |
| Primary key | id |
| Foreign key | relatedEntityId |
| Timestamps | createdAt, updatedAt |
| Boolean fields | isActive, isDefault, etc. |

Example:

```prisma
model Organization {
  id        String   @id @default(uuid()) @db.Uuid
  name      String
  createdAt DateTime @default(now()) @map("created_at")

  @@map("organizations")
}
```

---

# 2. Database Enums

These are the initial enum types required by the platform.

Final names can be adjusted during Prisma implementation.

## 2.1 UserStatus

```text
ACTIVE
INACTIVE
SUSPENDED
```

## 2.2 OrganizationStatus

```text
PENDING_BILLING
ACTIVE
SUSPENDED
ARCHIVED
```

`PENDING_BILLING` is used when an additional organization is created but its required payment has not yet been confirmed.

## 2.3 MembershipStatus

```text
ACTIVE
SUSPENDED
REMOVED
```

## 2.4 InvitationStatus

```text
PENDING
ACCEPTED
EXPIRED
REVOKED
```

## 2.5 ProjectStatus

```text
PLANNING
ACTIVE
ON_HOLD
COMPLETED
ARCHIVED
```

## 2.6 ProjectMemberAccess

```text
OWNER
EDITOR
VIEWER
```

This is an additional project-level access setting. Organization RBAC permissions still apply.

## 2.7 TaskStatus

```text
TODO
IN_PROGRESS
IN_REVIEW
COMPLETED
CANCELED
```

## 2.8 TaskPriority

```text
LOW
MEDIUM
HIGH
URGENT
```

## 2.9 TaskDependencyType

```text
BLOCKS
IS_BLOCKED_BY
RELATES_TO
```

## 2.10 AttachmentStatus

```text
UPLOADING
ACTIVE
FAILED
DELETED
```

## 2.11 NotificationType

```text
TASK_ASSIGNED
TASK_UPDATED
TASK_COMMENTED
PROJECT_CREATED
PROJECT_UPDATED
INVITATION_RECEIVED
MEMBER_JOINED
DEADLINE_REMINDER
SUBSCRIPTION_UPDATED
PAYMENT_FAILED
SYSTEM
```

## 2.12 DeliveryChannel

```text
IN_APP
EMAIL
PUSH
```

## 2.13 DeliveryStatus

```text
PENDING
PROCESSING
SENT
FAILED
CANCELED
```

## 2.14 SubscriptionStatus

```text
PENDING
TRIALING
ACTIVE
PAST_DUE
CANCELED
EXPIRED
UNPAID
```

## 2.15 BillingInterval

```text
MONTHLY
YEARLY
```

## 2.16 PaymentStatus

```text
PENDING
SUCCEEDED
FAILED
REFUNDED
PARTIALLY_REFUNDED
```

## 2.17 BillingEventStatus

```text
RECEIVED
PROCESSING
PROCESSED
FAILED
```

## 2.18 OutboxEventStatus

```text
PENDING
PROCESSING
PROCESSED
FAILED
```

## 2.19 WebhookDeliveryStatus

```text
PENDING
PROCESSING
SUCCEEDED
FAILED
```

## 2.20 AuditAction

```text
CREATE
UPDATE
DELETE
LOGIN
LOGOUT
INVITE
ACCEPT_INVITATION
ROLE_CHANGED
PERMISSION_CHANGED
SUBSCRIPTION_CHANGED
PAYMENT
SUSPEND
RESTORE
```

---

# 3. Identity and Authentication Tables

These tables manage global user accounts, authentication sessions, password resets, and platform administration.

## 3.1 User

**Purpose:** Stores global user account information.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | User identifier |
| name | VARCHAR(150) | NOT NULL | Full name |
| email | VARCHAR(255) | NOT NULL, UNIQUE | User email |
| passwordHash | VARCHAR(255) | NOT NULL | Hashed password |
| avatarUrl | TEXT | NULL | Profile image |
| phone | VARCHAR(30) | NULL | Phone number |
| status | UserStatus | DEFAULT ACTIVE | Account status |
| emailVerifiedAt | TIMESTAMP | NULL | Email verification time |
| lastLoginAt | TIMESTAMP | NULL | Last login |
| createdAt | TIMESTAMP | DEFAULT NOW() | Creation time |
| updatedAt | TIMESTAMP | AUTO UPDATE | Last update |
| deletedAt | TIMESTAMP | NULL | Optional account deletion marker |

**Relationships:**

- User → UserSession (1:N)
- User → Membership (1:N)
- User → Organization (1:N, through createdByUserId)
- User → Invitation (1:N, invitedBy)
- User → PlatformAdmin (1:1 optional)
- User → Notification (1:N)
- User → PushSubscription (1:N)

**Constraints and indexes:**

- Primary key: `id`
- Unique email, preferably enforced case-insensitively using normalized email or a PostgreSQL unique index on `LOWER(email)`.
- Index on `status`.
- Index on `createdAt`.

**Important:** Normalize emails before storing or comparing them. Never store plaintext passwords.

## 3.2 UserSession

**Purpose:** Manages authenticated sessions and refresh-token rotation.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Session identifier |
| userId | UUID | FK → User.id | Session owner |
| refreshTokenHash | VARCHAR(255) | NOT NULL, UNIQUE | Hashed refresh token |
| tokenFamilyId | UUID | NOT NULL | Token rotation family |
| replacedBySessionId | UUID | NULL, FK → UserSession.id | Replacement session |
| ipAddress | VARCHAR(45) | NULL | Client IP |
| userAgent | TEXT | NULL | Browser/device |
| lastUsedAt | TIMESTAMP | NULL | Last activity |
| expiresAt | TIMESTAMP | NOT NULL | Expiration |
| revokedAt | TIMESTAMP | NULL | Revocation |
| createdAt | TIMESTAMP | DEFAULT NOW() | Creation time |

**Relationships:**

- User → UserSession (1:N)
- UserSession → UserSession (optional replacement reference)

**Constraints and indexes:**

- Foreign key: `userId`.
- Unique: `refreshTokenHash`.
- Index: `(userId, expiresAt)`.
- Index: `tokenFamilyId`.
- Index: `revokedAt`.

## 3.3 EmailVerificationToken

**Purpose:** Stores email verification tokens.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| userId | UUID | FK → User.id |
| tokenHash | VARCHAR(255) | NOT NULL, UNIQUE |
| expiresAt | TIMESTAMP | NOT NULL |
| usedAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique token hash.
- Index on `(userId, expiresAt)`.
- Used tokens cannot be reused.

## 3.4 PasswordResetToken

**Purpose:** Manages password reset requests.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| userId | UUID | FK → User.id |
| tokenHash | VARCHAR(255) | NOT NULL, UNIQUE |
| expiresAt | TIMESTAMP | NOT NULL |
| usedAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique token hash.
- Index on `(userId, expiresAt)`.
- Expired or used tokens must be rejected.

## 3.5 PlatformAdmin

**Purpose:** Identifies users who can access platform-level administration.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| userId | UUID | FK → User.id, UNIQUE |
| isActive | BOOLEAN | DEFAULT TRUE |
| createdByUserId | UUID | NULL, FK → User.id |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Relationships:**

- User → PlatformAdmin (1:0..1)

**Important:**

- Platform administration is separate from organization membership.
- A platform admin does not automatically have unrestricted access to organization content.
- Platform admin actions must be audited.

---

# 4. Organization and Membership Tables

These tables form the foundation of multi-tenancy.

## 4.1 Organization

**Purpose:** Stores each tenant organization.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Organization identifier |
| name | VARCHAR(180) | NOT NULL | Organization name |
| slug | VARCHAR(180) | NOT NULL, UNIQUE | URL-friendly identifier |
| description | TEXT | NULL | Organization description |
| logoUrl | TEXT | NULL | Organization logo |
| status | OrganizationStatus | DEFAULT PENDING_BILLING | Organization status |
| createdByUserId | UUID | FK → User.id, NOT NULL | Original creator |
| createdAt | TIMESTAMP | DEFAULT NOW() | Creation time |
| updatedAt | TIMESTAMP | AUTO UPDATE | Last update |
| archivedAt | TIMESTAMP | NULL | Archive time |

**Relationships:**

- User → Organization (1:N through `createdByUserId`)
- Organization → Membership (1:N)
- Organization → Invitation (1:N)
- Organization → Role (1:N)
- Organization → Team (1:N)
- Organization → Project (1:N)
- Organization → Subscription (1:N history, one current)
- Organization → ActivityLog (1:N)
- Organization → AuditLog (1:N)

**Constraints:**

- Unique `slug`.
- Foreign key: `createdByUserId`.
- Unique composite key: `(id, createdByUserId)` is not required unless used by a composite relation.
- Index on `(createdByUserId, createdAt)`.
- Index on `status`.

**Important organization creation rule:**

- The first organization created by a user is free.
- Any additional organization requires its own paid subscription.
- Count organizations by `createdByUserId`, including pending and archived organizations, to prevent bypassing the limit by archiving an organization.
- Do not physically delete organization records as a way of resetting this limit.
- Additional organizations can be created with `PENDING_BILLING` status and activated only after successful payment confirmation.

The organization creation eligibility check is a backend service rule, not an organization-level plan limit.

## 4.2 Membership

**Purpose:** Connects global users to organizations and assigns organization-specific roles.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| userId | UUID | FK → User.id |
| roleId | UUID | FK → Role.id |
| status | MembershipStatus | DEFAULT ACTIVE |
| joinedAt | TIMESTAMP | NULL |
| invitedAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |
| removedAt | TIMESTAMP | NULL |

**Relationships:**

- Organization → Membership (1:N)
- User → Membership (1:N)
- Role → Membership (1:N)
- Membership → TeamMember (1:N)
- Membership → ProjectMember (1:N)
- Membership → TaskAssignee (1:N)

**Constraints:**

- Unique: `(organizationId, userId)`.
- Foreign key: `organizationId`.
- Foreign key: `userId`.
- Composite foreign key: `(organizationId, roleId)` → Role `(organizationId, id)`.
- Unique composite key: `(organizationId, id)` for tenant-safe references.
- Index on `(organizationId, status)`.
- Index on `(userId, status)`.
- Index on `(organizationId, roleId)`.

**Important:**

- A user can have different roles in different organizations.
- The Owner is represented by an organization membership assigned the Owner role.
- Ownership transfer must ensure that the organization always has at least one active Owner.
- The role must belong to the same organization as the membership.

## 4.3 Invitation

**Purpose:** Stores invitations sent to users to join an organization.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| email | VARCHAR(255) | NOT NULL |
| roleId | UUID | FK → Role.id |
| tokenHash | VARCHAR(255) | NOT NULL, UNIQUE |
| invitedByUserId | UUID | FK → User.id |
| acceptedByUserId | UUID | NULL, FK → User.id |
| status | InvitationStatus | DEFAULT PENDING |
| expiresAt | TIMESTAMP | NOT NULL |
| acceptedAt | TIMESTAMP | NULL |
| revokedAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Unique token hash.
- Composite foreign key: `(organizationId, roleId)` → Role.
- Index on `(organizationId, status)`.
- Index on `(email, status)`.
- Index on `expiresAt`.

**Business rules:**

- Only authorized organization users can send invitations.
- Invitation email must be normalized.
- Pending invitations should reserve member seats.
- A pending invitation cannot be accepted after expiration or revocation.
- An existing active member cannot be invited again unnecessarily.
- Accepting an invitation creates a Membership record.

---

# 5. Role-Based Access Control (RBAC)

## 5.1 Role

**Purpose:** Stores organization-specific roles.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| name | VARCHAR(100) | NOT NULL |
| description | TEXT | NULL |
| isSystem | BOOLEAN | DEFAULT FALSE |
| isDefault | BOOLEAN | DEFAULT FALSE |
| isOwner | BOOLEAN | DEFAULT FALSE |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Unique: `(organizationId, name)`.
- Unique composite key: `(organizationId, id)`.
- Index on `organizationId`.

**Business rules:**

- Default roles are initialized when an organization is created.
- Owners and Admins may create custom roles if authorized.
- System roles cannot be deleted while assigned or required.
- The Owner role must not be assigned to multiple memberships unless multiple-owner support is explicitly enabled.
- Role names must be unique within an organization.

## 5.2 Permission

**Purpose:** Stores the central permission catalogue.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| key | VARCHAR(150) | NOT NULL, UNIQUE |
| name | VARCHAR(120) | NOT NULL |
| description | TEXT | NULL |
| module | VARCHAR(80) | NOT NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

Example permission keys:

```text
organization.view
organization.update
organization.delete

member.view
member.invite
member.remove
member.update_role

role.view
role.create
role.update
role.delete

team.create
team.update
team.delete

project.create
project.update
project.delete
project.view

task.create
task.update
task.delete
task.assign
task.view

billing.view
billing.manage

reports.view
```

**Constraints:**

- Unique permission key.
- Index on `module`.

## 5.3 RolePermission

**Purpose:** Many-to-many relationship between roles and permissions.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| roleId | UUID | FK → Role.id |
| permissionId | UUID | FK → Permission.id |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique: `(roleId, permissionId)`.
- Composite foreign key: `(organizationId, roleId)` → Role.
- Index on `permissionId`.

**Important:** Permission definitions are global. Role assignments are organization-specific.

---

# 6. Team Management Tables

## 6.1 Team

**Purpose:** Stores teams within organizations.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| name | VARCHAR(150) | NOT NULL |
| description | TEXT | NULL |
| createdByMembershipId | UUID | FK → Membership.id |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |
| deletedAt | TIMESTAMP | NULL |

**Constraints:**

- Unique: `(organizationId, name)` for non-deleted teams, enforced using a partial unique index if soft deletion is used.
- Unique composite key: `(organizationId, id)`.
- Composite foreign key: `(organizationId, createdByMembershipId)` → Membership.
- Index on `(organizationId, createdAt)`.

## 6.2 TeamMember

**Purpose:** Connects memberships to teams.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| teamId | UUID | FK → Team.id |
| membershipId | UUID | FK → Membership.id |
| joinedAt | TIMESTAMP | DEFAULT NOW() |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique: `(teamId, membershipId)`.
- Composite foreign key: `(organizationId, teamId)` → Team.
- Composite foreign key: `(organizationId, membershipId)` → Membership.
- Index on `membershipId`.

A team member must belong to the same organization as the team.

---

# 7. Project Management Tables

## 7.1 Project

**Purpose:** Stores organization projects.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| name | VARCHAR(180) | NOT NULL |
| description | TEXT | NULL |
| status | ProjectStatus | DEFAULT PLANNING |
| startDate | TIMESTAMP | NULL |
| dueDate | TIMESTAMP | NULL |
| createdByMembershipId | UUID | FK → Membership.id |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |
| deletedAt | TIMESTAMP | NULL |

**Constraints:**

- Unique composite key: `(organizationId, id)`.
- Composite foreign key: `(organizationId, createdByMembershipId)` → Membership.
- Index on `(organizationId, status)`.
- Index on `(organizationId, createdAt)`.
- Index on `(organizationId, dueDate)`.

## 7.2 ProjectMember

**Purpose:** Stores project-level membership and access.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| projectId | UUID | FK → Project.id |
| membershipId | UUID | FK → Membership.id |
| accessLevel | ProjectMemberAccess | DEFAULT VIEWER |
| addedByMembershipId | UUID | FK → Membership.id |
| joinedAt | TIMESTAMP | DEFAULT NOW() |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique: `(projectId, membershipId)`.
- Composite foreign key: `(organizationId, projectId)` → Project.
- Composite foreign key: `(organizationId, membershipId)` → Membership.
- Composite foreign key: `(organizationId, addedByMembershipId)` → Membership.
- Index on `(membershipId, projectId)`.

A project member must be an active member of the same organization.

Project-level access does not replace organization RBAC.

---

# 8. Task Management Tables

## 8.1 Task

**Purpose:** Stores project tasks.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| projectId | UUID | FK → Project.id |
| parentTaskId | UUID | NULL, FK → Task.id |
| title | VARCHAR(250) | NOT NULL |
| description | TEXT | NULL |
| status | TaskStatus | DEFAULT TODO |
| priority | TaskPriority | DEFAULT MEDIUM |
| startDate | TIMESTAMP | NULL |
| dueDate | TIMESTAMP | NULL |
| completedAt | TIMESTAMP | NULL |
| position | INTEGER | DEFAULT 0 |
| createdByMembershipId | UUID | FK → Membership.id |
| updatedByMembershipId | UUID | NULL, FK → Membership.id |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |
| deletedAt | TIMESTAMP | NULL |

**Constraints:**

- Unique composite key: `(organizationId, id)`.
- Composite foreign key: `(organizationId, projectId)` → Project.
- Composite foreign keys for creator and updater memberships.
- Check: `dueDate >= startDate` when both are present.
- Check: task cannot be its own parent.
- Index on `(projectId, status)`.
- Index on `(projectId, priority)`.
- Index on `(projectId, dueDate)`.
- Index on `(organizationId, createdAt)`.

## 8.2 TaskAssignee

**Purpose:** Supports assigning multiple organization members to a task.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| taskId | UUID | FK → Task.id |
| membershipId | UUID | FK → Membership.id |
| assignedByMembershipId | UUID | FK → Membership.id |
| assignedAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique: `(taskId, membershipId)`.
- Composite foreign key: `(organizationId, taskId)` → Task.
- Composite foreign key: `(organizationId, membershipId)` → Membership.
- Composite foreign key: `(organizationId, assignedByMembershipId)` → Membership.
- Index on `membershipId`.

## 8.3 TaskWatcher

**Purpose:** Allows members to follow tasks without being assigned.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| taskId | UUID | FK → Task.id |
| membershipId | UUID | FK → Membership.id |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique: `(taskId, membershipId)`.
- Composite foreign keys to Task and Membership.
- Index on `membershipId`.

## 8.4 Label

**Purpose:** Stores organization-specific task labels.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| name | VARCHAR(80) | NOT NULL |
| color | VARCHAR(20) | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Unique: `(organizationId, name)`.
- Unique composite key: `(organizationId, id)`.
- Index on `organizationId`.

## 8.5 TaskLabel

**Purpose:** Many-to-many relationship between tasks and labels.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| taskId | UUID | FK → Task.id |
| labelId | UUID | FK → Label.id |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique: `(taskId, labelId)`.
- Composite foreign key: `(organizationId, taskId)` → Task.
- Composite foreign key: `(organizationId, labelId)` → Label.

## 8.6 TaskDependency

**Purpose:** Tracks dependencies between tasks.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| taskId | UUID | FK → Task.id |
| dependsOnTaskId | UUID | FK → Task.id |
| dependencyType | TaskDependencyType | DEFAULT BLOCKS |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique: `(taskId, dependsOnTaskId)`.
- Both tasks must belong to the same organization and project, unless cross-project dependencies are explicitly enabled.
- `taskId` cannot equal `dependsOnTaskId`.
- Index on `dependsOnTaskId`.

## 8.7 TaskHistory

**Purpose:** Records changes to tasks.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| taskId | UUID | FK → Task.id |
| actorMembershipId | UUID | NULL, FK → Membership.id |
| fieldName | VARCHAR(100) | NOT NULL |
| oldValue | JSONB | NULL |
| newValue | JSONB | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Composite foreign key to Task.
- Composite foreign key to Membership.
- Index on `(taskId, createdAt)`.
- Index on `(organizationId, createdAt)`.

This table supports task history and change tracking.

---

# 9. Collaboration Tables

## 9.1 Comment

**Purpose:** Stores comments on tasks, including threaded replies.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| taskId | UUID | FK → Task.id |
| parentCommentId | UUID | NULL, FK → Comment.id |
| membershipId | UUID | FK → Membership.id |
| content | TEXT | NOT NULL |
| editedAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |
| deletedAt | TIMESTAMP | NULL |

**Constraints:**

- Composite foreign key: `(organizationId, taskId)` → Task.
- Composite foreign key: `(organizationId, membershipId)` → Membership.
- Composite parent-comment reference to ensure replies belong to the same organization and task.
- Index on `(taskId, createdAt)`.
- Index on `(parentCommentId)`.

A reply uses `parentCommentId`. A separate reply table is not required.

## 9.2 Attachment

**Purpose:** Stores file metadata and references to uploaded files.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| taskId | UUID | NULL, FK → Task.id |
| commentId | UUID | NULL, FK → Comment.id |
| uploadedByMembershipId | UUID | FK → Membership.id |
| originalFileName | VARCHAR(255) | NOT NULL |
| storageProvider | VARCHAR(50) | NOT NULL |
| storageKey | TEXT | NOT NULL |
| fileUrl | TEXT | NOT NULL |
| mimeType | VARCHAR(150) | NOT NULL |
| fileSize | BIGINT | NOT NULL |
| status | AttachmentStatus | DEFAULT UPLOADING |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |
| deletedAt | TIMESTAMP | NULL |

**Constraints:**

- Exactly one of `taskId` or `commentId` must be non-null.
- Composite foreign keys ensure target and uploader belong to the same organization.
- Check: `fileSize > 0`.
- Index on `(organizationId, createdAt)`.
- Index on `taskId`.
- Index on `commentId`.
- Unique `(storageProvider, storageKey)` where applicable.

Store actual file content in Cloudinary or another object-storage provider, not PostgreSQL.

---

# 10. Notification Tables

## 10.1 Notification

**Purpose:** Stores notifications for individual users.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| userId | UUID | FK → User.id |
| organizationId | UUID | NULL, FK → Organization.id |
| type | NotificationType | NOT NULL |
| title | VARCHAR(200) | NOT NULL |
| message | TEXT | NOT NULL |
| data | JSONB | NULL |
| readAt | TIMESTAMP | NULL |
| expiresAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Index on `(userId, readAt, createdAt)`.
- Index on `(organizationId, createdAt)`.
- User must be authorized to access the related organization context.

A notification can be platform-level when `organizationId` is null.

## 10.2 NotificationPreference

**Purpose:** Stores user notification preferences.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| userId | UUID | FK → User.id |
| organizationId | UUID | NULL, FK → Organization.id |
| notificationType | VARCHAR(100) | NOT NULL |
| channel | DeliveryChannel | NOT NULL |
| isEnabled | BOOLEAN | DEFAULT TRUE |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Unique: `(userId, organizationId, notificationType, channel)`, using appropriate NULL handling.
- Index on `userId`.

## 10.3 NotificationDelivery

**Purpose:** Tracks email and push delivery attempts for notifications.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| notificationId | UUID | FK → Notification.id |
| channel | DeliveryChannel | NOT NULL |
| status | DeliveryStatus | DEFAULT PENDING |
| providerMessageId | VARCHAR(255) | NULL |
| attempts | INTEGER | DEFAULT 0 |
| lastError | TEXT | NULL |
| sentAt | TIMESTAMP | NULL |
| nextRetryAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Index on `(status, nextRetryAt)`.
- Index on `(notificationId, channel)`.

## 10.4 PushSubscription

**Purpose:** Stores browser push notification subscriptions.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| userId | UUID | FK → User.id |
| endpoint | TEXT | NOT NULL |
| p256dhKey | TEXT | NOT NULL |
| authKey | TEXT | NOT NULL |
| userAgent | TEXT | NULL |
| isActive | BOOLEAN | DEFAULT TRUE |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Unique endpoint.
- Index on `(userId, isActive)`.

Protect subscription credentials and never expose them to other users.

---

# 11. Activity and Audit Tables

## 11.1 ActivityLog

**Purpose:** Stores business activity visible to authorized organization members.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| actorUserId | UUID | NULL, FK → User.id |
| actorMembershipId | UUID | NULL, FK → Membership.id |
| entityType | VARCHAR(100) | NOT NULL |
| entityId | UUID | NOT NULL |
| action | VARCHAR(100) | NOT NULL |
| description | TEXT | NULL |
| metadata | JSONB | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Composite foreign key for membership.
- Index on `(organizationId, createdAt)`.
- Index on `(entityType, entityId)`.
- Index on `(actorUserId, createdAt)`.

Example activities:

- Project created.
- Task assigned.
- Task status changed.
- Comment added.
- Member joined.

## 11.2 AuditLog

**Purpose:** Stores sensitive administrative and security events.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | NULL, FK → Organization.id |
| actorUserId | UUID | NULL, FK → User.id |
| actorMembershipId | UUID | NULL, FK → Membership.id |
| action | AuditAction | NOT NULL |
| entityType | VARCHAR(100) | NULL |
| entityId | UUID | NULL |
| oldValues | JSONB | NULL |
| newValues | JSONB | NULL |
| ipAddress | VARCHAR(45) | NULL |
| userAgent | TEXT | NULL |
| metadata | JSONB | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Organization may be null for platform-level events.
- Membership and organization must match when membership is provided.
- Index on `(organizationId, createdAt)`.
- Index on `(actorUserId, createdAt)`.
- Index on `(action, createdAt)`.

Audit records should be append-only for normal application users.

---

# 12. Subscription and Billing Tables

This module manages Free, Pro, and Business plans, organization subscriptions, payment records, and Stripe integration.

**Important architecture rule:**

- The first organization created by a user receives a Free subscription.
- Every additional organization requires its own paid subscription.
- Each organization has its own subscription history.
- Organization creation eligibility is checked using the user's created organizations, not a plan-level organization quota.
- Plan entitlements control resources and features within each organization.

## 12.1 Plan

**Purpose:** Stores available subscription plans.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| code | VARCHAR(50) | NOT NULL, UNIQUE |
| name | VARCHAR(100) | NOT NULL |
| description | TEXT | NULL |
| isActive | BOOLEAN | DEFAULT TRUE |
| isPublic | BOOLEAN | DEFAULT TRUE |
| displayOrder | INTEGER | DEFAULT 0 |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

Example records:

```text
FREE
PRO
BUSINESS
```

**Constraints:**

- Unique plan code.
- Index on `(isActive, displayOrder)`.

## 12.2 PlanPrice

**Purpose:** Stores plan pricing and Stripe Price mappings.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| planId | UUID | FK → Plan.id |
| billingInterval | BillingInterval | NOT NULL |
| currency | VARCHAR(3) | NOT NULL |
| amount | BIGINT | NOT NULL |
| stripePriceId | VARCHAR(255) | NULL, UNIQUE |
| isActive | BOOLEAN | DEFAULT TRUE |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Foreign key: `planId`.
- Check: `amount >= 0`.
- Unique: `(planId, billingInterval, currency)`.
- Stripe price ID must be unique when present.
- Free plans can use zero-priced internal billing configuration.

Store amounts in the smallest currency unit, such as cents or paisa, according to the currency's rules.

## 12.3 PlanEntitlement

**Purpose:** Stores features and limits associated with each plan.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| planId | UUID | FK → Plan.id |
| featureKey | VARCHAR(150) | NOT NULL |
| isEnabled | BOOLEAN | DEFAULT TRUE |
| limitValue | BIGINT | NULL |
| unit | VARCHAR(50) | NULL |
| metadata | JSONB | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

Example entitlement records:

| Plan | Feature key | Enabled | Limit |
|---|---|---|---:|
| Free | projects.max | Yes | 1 |
| Free | members.max | Yes | 5 |
| Free | reports.advanced | No | NULL |
| Pro | projects.max | Yes | 20 |
| Pro | members.max | Yes | 25 |
| Pro | reports.advanced | Yes | NULL |
| Business | projects.max | Yes | NULL |
| Business | members.max | Yes | 100 |
| Business | reports.advanced | Yes | NULL |

**Constraints:**

- Unique: `(planId, featureKey)`.
- Foreign key: `planId`.
- `limitValue = NULL` represents unlimited only when the entitlement definition specifies that meaning.
- `isEnabled = false` means the feature is unavailable.

Do not use `NULL` ambiguously for both unlimited and unavailable. `isEnabled` determines feature access.

## 12.4 StripeCustomer

**Purpose:** Maps an organization to its Stripe customer.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id, UNIQUE |
| stripeCustomerId | VARCHAR(255) | NOT NULL, UNIQUE |
| email | VARCHAR(255) | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Relationships:**

- Organization → StripeCustomer (1:1)
- StripeCustomer → Subscription (1:N through organization/customer association)

An organization is the billing customer, not an individual employee.

## 12.5 Subscription

**Purpose:** Stores current and historical subscriptions for organizations.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| planId | UUID | FK → Plan.id |
| planPriceId | UUID | NULL, FK → PlanPrice.id |
| stripeSubscriptionId | VARCHAR(255) | NULL, UNIQUE |
| stripeCheckoutSessionId | VARCHAR(255) | NULL, UNIQUE |
| status | SubscriptionStatus | NOT NULL |
| isCurrent | BOOLEAN | DEFAULT TRUE |
| billingPeriodStart | TIMESTAMP | NULL |
| billingPeriodEnd | TIMESTAMP | NULL |
| trialStart | TIMESTAMP | NULL |
| trialEnd | TIMESTAMP | NULL |
| cancelAtPeriodEnd | BOOLEAN | DEFAULT FALSE |
| canceledAt | TIMESTAMP | NULL |
| endedAt | TIMESTAMP | NULL |
| gracePeriodEndsAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Foreign key: `organizationId`.
- Foreign key: `planId`.
- Foreign key: `planPriceId`.
- Only one current subscription per organization, enforced by a partial unique index on `organizationId WHERE isCurrent = TRUE`.
- A paid subscription must reference an applicable paid plan price.
- Free subscriptions can use an internal plan price or a null planPriceId.
- Index on `(organizationId, status)`.
- Index on `(status, billingPeriodEnd)`.

**Important:**

- Keep historical subscription records.
- Do not overwrite the entire subscription history when a user upgrades or downgrades.
- When replacing a subscription, mark the old record as no longer current and create/update the new current record transactionally.
- A pending additional organization must not become active before payment is confirmed.

## 12.6 Payment

**Purpose:** Stores payment transaction records.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| subscriptionId | UUID | NULL, FK → Subscription.id |
| stripePaymentIntentId | VARCHAR(255) | NULL, UNIQUE |
| stripeInvoiceId | VARCHAR(255) | NULL |
| amount | BIGINT | NOT NULL |
| currency | VARCHAR(3) | NOT NULL |
| status | PaymentStatus | DEFAULT PENDING |
| paymentMethodType | VARCHAR(80) | NULL |
| receiptUrl | TEXT | NULL |
| failureCode | VARCHAR(150) | NULL |
| failureMessage | TEXT | NULL |
| paidAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Foreign key: `organizationId`.
- Foreign key: `subscriptionId`.
- Check: `amount >= 0`.
- Unique Stripe payment intent when present.
- Index on `(organizationId, createdAt)`.
- Index on `(subscriptionId, status)`.

Do not store card numbers, CVCs, or raw payment credentials.

## 12.7 BillingInvoice

**Purpose:** Stores invoice information synchronized from Stripe.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| subscriptionId | UUID | NULL, FK → Subscription.id |
| stripeInvoiceId | VARCHAR(255) | NOT NULL, UNIQUE |
| invoiceNumber | VARCHAR(150) | NULL |
| status | VARCHAR(50) | NOT NULL |
| currency | VARCHAR(3) | NOT NULL |
| subtotal | BIGINT | DEFAULT 0 |
| total | BIGINT | DEFAULT 0 |
| amountPaid | BIGINT | DEFAULT 0 |
| amountDue | BIGINT | DEFAULT 0 |
| hostedInvoiceUrl | TEXT | NULL |
| invoicePdfUrl | TEXT | NULL |
| periodStart | TIMESTAMP | NULL |
| periodEnd | TIMESTAMP | NULL |
| issuedAt | TIMESTAMP | NULL |
| paidAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Unique Stripe invoice ID.
- Index on `(organizationId, createdAt)`.
- Index on `(subscriptionId, status)`.

Stripe remains the source of truth for invoice generation.

## 12.8 BillingEvent

**Purpose:** Stores incoming Stripe webhook events and prevents duplicate processing.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| stripeEventId | VARCHAR(255) | NOT NULL, UNIQUE |
| eventType | VARCHAR(150) | NOT NULL |
| payload | JSONB | NOT NULL |
| status | BillingEventStatus | DEFAULT RECEIVED |
| attempts | INTEGER | DEFAULT 0 |
| errorMessage | TEXT | NULL |
| receivedAt | TIMESTAMP | DEFAULT NOW() |
| processedAt | TIMESTAMP | NULL |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Unique: `stripeEventId`.
- Index on `(status, receivedAt)`.
- Store enough event information to retry failed processing safely.

**Important:** Verify Stripe signatures before trusting or processing webhook payloads.

## 12.9 UsageCounter

**Purpose:** Maintains resource usage counters for hard plan-limit enforcement.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| metricKey | VARCHAR(100) | NOT NULL |
| currentValue | BIGINT | DEFAULT 0 |
| periodStart | TIMESTAMP | NULL |
| periodEnd | TIMESTAMP | NULL |
| updatedAt | TIMESTAMP | AUTO UPDATE |

Example metrics:

```text
projects.count
members.count
storage.bytes
```

**Constraints:**

- Unique: `(organizationId, metricKey)`.
- Check: `currentValue >= 0`.
- Index on `organizationId`.

For lifetime resource counts such as projects and members, period fields can remain null. Period-based metrics can use them.

Counters must be updated in the same database transaction as the corresponding resource operation. Reconciliation jobs should periodically compare counters with actual records.

## 12.10 UsageEvent

**Purpose:** Records metered resource changes for auditing and reconciliation.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| metricKey | VARCHAR(100) | NOT NULL |
| quantity | BIGINT | NOT NULL |
| sourceType | VARCHAR(100) | NULL |
| sourceId | UUID | NULL |
| idempotencyKey | VARCHAR(255) | NOT NULL, UNIQUE |
| metadata | JSONB | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique idempotency key.
- Index on `(organizationId, metricKey, createdAt)`.
- Check: `quantity <> 0`.

This table is useful for storage usage, consumption tracking, and usage reconciliation. Simple project/member counts can also be derived from their source tables.

---

# 13. Webhooks and Background Processing Tables

## 13.1 OutboxEvent

**Purpose:** Stores business events reliably so they can be processed asynchronously.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | NULL, FK → Organization.id |
| eventType | VARCHAR(150) | NOT NULL |
| aggregateType | VARCHAR(100) | NOT NULL |
| aggregateId | UUID | NOT NULL |
| payload | JSONB | NOT NULL |
| status | OutboxEventStatus | DEFAULT PENDING |
| attempts | INTEGER | DEFAULT 0 |
| lockedAt | TIMESTAMP | NULL |
| processedAt | TIMESTAMP | NULL |
| nextRetryAt | TIMESTAMP | NULL |
| lastError | TEXT | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Index on `(status, nextRetryAt)`.
- Index on `(aggregateType, aggregateId)`.
- Index on `(organizationId, createdAt)`.

**Usage examples:**

- Task created.
- Invitation sent.
- Notification requested.
- Subscription changed.
- Webhook delivery requested.

Write the business record and its OutboxEvent in the same database transaction.

## 13.2 WebhookEndpoint

**Purpose:** Stores organization-configured outgoing webhook endpoints.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| name | VARCHAR(150) | NOT NULL |
| url | TEXT | NOT NULL |
| secretHash | VARCHAR(255) | NOT NULL |
| subscribedEvents | JSONB | NOT NULL |
| isActive | BOOLEAN | DEFAULT TRUE |
| createdByMembershipId | UUID | FK → Membership.id |
| lastTriggeredAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Unique composite key: `(organizationId, id)`.
- Composite foreign key for creator membership.
- Index on `(organizationId, isActive)`.

The signing secret should be securely generated and managed. Store only a hash if the secret is used exclusively for verification, or use encrypted secret storage if it must be retrieved to sign outgoing payloads.

## 13.3 WebhookDelivery

**Purpose:** Tracks outgoing webhook delivery attempts.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| organizationId | UUID | FK → Organization.id |
| endpointId | UUID | FK → WebhookEndpoint.id |
| outboxEventId | UUID | NULL, FK → OutboxEvent.id |
| eventType | VARCHAR(150) | NOT NULL |
| payload | JSONB | NOT NULL |
| status | WebhookDeliveryStatus | DEFAULT PENDING |
| attempts | INTEGER | DEFAULT 0 |
| responseStatusCode | INTEGER | NULL |
| responseBody | TEXT | NULL |
| lastError | TEXT | NULL |
| nextRetryAt | TIMESTAMP | NULL |
| deliveredAt | TIMESTAMP | NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |
| updatedAt | TIMESTAMP | AUTO UPDATE |

**Constraints:**

- Composite foreign key: `(organizationId, endpointId)` → WebhookEndpoint.
- Index on `(status, nextRetryAt)`.
- Index on `(endpointId, createdAt)`.

Retries must be bounded and use an appropriate backoff strategy.

---

# 14. Optional API Idempotency Table

## 14.1 IdempotencyKey

**Purpose:** Prevents duplicate execution of sensitive API operations, such as checkout session creation.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | PK |
| userId | UUID | FK → User.id |
| idempotencyKey | VARCHAR(255) | NOT NULL |
| requestHash | VARCHAR(255) | NOT NULL |
| responseStatus | INTEGER | NULL |
| responseBody | JSONB | NULL |
| resourceType | VARCHAR(100) | NULL |
| resourceId | UUID | NULL |
| expiresAt | TIMESTAMP | NOT NULL |
| createdAt | TIMESTAMP | DEFAULT NOW() |

**Constraints:**

- Unique: `(userId, idempotencyKey)`.
- Index on `expiresAt`.

Use this for retry-safe operations where duplicate requests could create unwanted resources or payments.

---

# 15. Complete Table Inventory

The following is the proposed initial database inventory.

| Module | Tables |
|---|---|
| Identity | User, UserSession, EmailVerificationToken, PasswordResetToken, PlatformAdmin |
| Organizations | Organization, Membership, Invitation |
| RBAC | Role, Permission, RolePermission |
| Teams | Team, TeamMember |
| Projects | Project, ProjectMember |
| Tasks | Task, TaskAssignee, TaskWatcher, Label, TaskLabel, TaskDependency, TaskHistory |
| Collaboration | Comment, Attachment |
| Notifications | Notification, NotificationPreference, NotificationDelivery, PushSubscription |
| Activity and Audit | ActivityLog, AuditLog |
| Billing | Plan, PlanPrice, PlanEntitlement, StripeCustomer, Subscription, Payment, BillingInvoice, BillingEvent, UsageCounter, UsageEvent |
| Background Processing | OutboxEvent |
| Webhooks | WebhookEndpoint, WebhookDelivery |
| API Reliability | IdempotencyKey |

**Total: 41 tables.**

This count includes the optional API idempotency table. The core inventory without it is 40 tables.

---

# 16. Important Database Relationships

## 16.1 Identity and Organization

```text
User
 ├── UserSession
 ├── EmailVerificationToken
 ├── PasswordResetToken
 ├── Membership
 └── PlatformAdmin

Organization
 ├── Membership
 ├── Invitation
 ├── Role
 ├── Team
 ├── Project
 └── Subscription
```

## 16.2 RBAC

```text
Organization
    |
    └── Role
         |
         ├── Membership
         |
         └── RolePermission
                  |
                  └── Permission
```

## 16.3 Teams and Projects

```text
Organization
    |
    ├── Team
    |    |
    |    └── TeamMember
    |             |
    |             └── Membership
    |
    └── Project
         |
         ├── ProjectMember
         |       |
         |       └── Membership
         |
         └── Task
```

## 16.4 Tasks and Collaboration

```text
Project
  |
  └── Task
       |
       ├── TaskAssignee
       ├── TaskWatcher
       ├── TaskLabel
       ├── TaskDependency
       ├── TaskHistory
       ├── Comment
       |     |
       |     └── Attachment
       |
       └── Attachment
```

## 16.5 Billing

```text
Plan
 ├── PlanPrice
 ├── PlanEntitlement
 └── Subscription
         |
         └── Organization
               |
               ├── StripeCustomer
               ├── Payment
               ├── BillingInvoice
               ├── UsageCounter
               └── UsageEvent

Stripe
  |
  └── BillingEvent
```

## 16.6 Background Processing

```text
Business Operation
       |
       v
  OutboxEvent
       |
       ├── Notification Processing
       ├── Email Processing
       └── Webhook Processing
                |
                ├── WebhookEndpoint
                └── WebhookDelivery
```

---

# 17. Critical Multi-Tenancy Constraints

This is one of the most important parts of the database design.

We must prevent users from accidentally or intentionally accessing data belonging to another organization.

## 17.1 Composite Foreign Keys

For organization-owned relationships, use composite foreign keys where practical.

Example:

```text
Project
  UNIQUE (organizationId, id)

Task
  FOREIGN KEY (organizationId, projectId)
  REFERENCES Project (organizationId, id)
```

This prevents a task belonging to Organization A from referencing a project belonging to Organization B.

Apply the same principle to:

- Membership and Role.
- Team and TeamMember.
- Project and ProjectMember.
- Task and TaskAssignee.
- Task and TaskWatcher.
- Task and Comment.
- Task and Label.
- WebhookEndpoint and WebhookDelivery.

## 17.2 Backend Tenant Authorization

Every organization-scoped API request must:

1. Authenticate the user.
2. Identify the requested organization.
3. Verify active membership or explicit platform authorization.
4. Verify resource ownership by that organization.
5. Check the user's permission.
6. Check subscription entitlements when the operation is plan-restricted.

Never trust organization IDs supplied by the frontend without validating their relationships.

## 17.3 Database-Level Protection

- Use foreign keys.
- Use composite foreign keys.
- Use unique constraints.
- Use check constraints.
- Use transactions.
- Add indexes to tenant-scoped queries.

PostgreSQL Row-Level Security may be evaluated as an additional defense later, but it is not a replacement for application authorization.

---

# 18. Subscription and Usage Enforcement Rules

The database stores plan configuration and usage information. A backend service enforces the business rules.

## 18.1 First Organization Creation

```text
User requests organization creation
             |
             v
Check organizations created by user
             |
       +-----+-----+
       |           |
      Zero        One or more
       |           |
       v           v
Create free     Require paid plan
organization        |
                    v
              Create pending
              organization
                    |
                    v
              Stripe Checkout
                    |
                    v
             Verified payment
                    |
                    v
             Activate organization
```

The organization count should include pending and archived records. This prevents users from repeatedly creating organizations to bypass the rule.

## 18.2 Project Creation

```text
Check active organization subscription
             |
             v
Get plan entitlements
             |
             v
Get current project usage
             |
             v
Compare usage with project limit
             |
       +-----+-----+
       |           |
   Within limit  Limit reached
       |           |
       v           v
   Create task?   Block request
   Create project Return upgrade response
```

## 18.3 Member Invitations

The member limit should count:

- Active memberships, including the Owner.
- Pending invitations that reserve a seat.

When an invitation expires or is revoked, its reserved seat is released.

When an invitation is accepted, the reserved seat becomes an active membership seat. It must not be counted twice.

## 18.4 Atomic Usage Updates

For resource creation, check and increment usage within a transaction.

For example:

```text
BEGIN TRANSACTION

1. Lock relevant organization usage counter.
2. Read current plan entitlement.
3. Verify current usage is below the limit.
4. Create project.
5. Increment projects.count.

COMMIT
```

If any step fails, roll back the transaction.

This prevents concurrent requests from exceeding a hard limit.

---

# 19. Indexing Strategy

Indexes should support actual application queries.

Recommended indexes include:

| Table | Index |
|---|---|
| User | email unique |
| UserSession | userId, expiresAt |
| Organization | createdByUserId, createdAt |
| Membership | organizationId, status |
| Membership | userId, status |
| Invitation | organizationId, status |
| Role | organizationId |
| RolePermission | roleId, permissionId unique |
| Team | organizationId, name |
| TeamMember | teamId, membershipId unique |
| Project | organizationId, status |
| ProjectMember | projectId, membershipId unique |
| Task | projectId, status |
| Task | projectId, priority |
| Task | projectId, dueDate |
| TaskAssignee | membershipId |
| TaskHistory | taskId, createdAt |
| Comment | taskId, createdAt |
| Notification | userId, readAt, createdAt |
| ActivityLog | organizationId, createdAt |
| AuditLog | organizationId, createdAt |
| Subscription | organizationId, status |
| Payment | organizationId, createdAt |
| BillingEvent | stripeEventId unique |
| UsageCounter | organizationId, metricKey unique |
| OutboxEvent | status, nextRetryAt |
| WebhookDelivery | status, nextRetryAt |

Avoid creating indexes on every column. Review query plans with PostgreSQL `EXPLAIN ANALYZE` as the project grows.

---

# 20. Delete and Update Policies

Define deletion behavior deliberately.

| Relationship | Recommended behavior |
|---|---|
| User → Sessions | Cascade or revoke sessions |
| Organization → Membership | Restrict physical deletion; use status/soft deletion |
| Organization → Projects | Restrict physical deletion |
| Organization → Subscription | Preserve billing history |
| Role → Membership | Restrict deletion while assigned |
| Role → RolePermission | Cascade when role is safely deleted |
| Project → Tasks | Soft delete or restrict physical deletion |
| Task → Comments | Soft delete or controlled cascade |
| Task → Attachments | Soft delete and remove storage object through a job |
| Notification → Delivery | Cascade when notification is permanently deleted |
| Subscription → Payment | Preserve payment records |
| WebhookEndpoint → Delivery | Preserve delivery history where required |

**General rule:** Avoid hard-deleting financial, audit, and historical records.

For user or organization deletion requests, implement an explicit retention and anonymization policy rather than blindly cascading through all related tables.

---

# 21. Prisma Implementation Notes

When translating this design into Prisma:

1. Use `String @db.Uuid` for UUID columns.
2. Define the enums in `schema.prisma`.
3. Use `@map()` for snake_case columns.
4. Use `@@map()` for database table names.
5. Use `@relation()` for foreign keys.
6. Use `@@unique()` for composite unique constraints.
7. Use `@@index()` for normal indexes.
8. Use `@updatedAt` for automatically updated timestamps.
9. Use `Json` for PostgreSQL JSONB fields.
10. Use `BigInt` for large amounts and byte counts where appropriate.

Example:

```prisma
model Membership {
  id             String   @id @default(uuid()) @db.Uuid
  organizationId String   @map("organization_id") @db.Uuid
  userId         String   @map("user_id") @db.Uuid
  roleId         String   @map("role_id") @db.Uuid
  status         MembershipStatus @default(ACTIVE)

  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  organization Organization @relation(
    fields: [organizationId],
    references: [id]
  )

  user User @relation(
    fields: [userId],
    references: [id]
  )

  role Role @relation(
    fields: [organizationId, roleId],
    references: [organizationId, id]
  )

  @@unique([organizationId, userId])
  @@unique([organizationId, id])
  @@index([organizationId, status])
  @@map("memberships")
}
```

**Prisma limitation to account for:** Some database features, such as partial unique indexes and certain CHECK constraints, may require custom SQL migrations. Do not omit these constraints just because they are not directly expressible in the Prisma schema.

---

# 22. Implementation Sequence

Do not implement all 41 tables at once. Build and migrate the database in logical phases.

## Phase 1 — Identity and Authentication

- User
- UserSession
- EmailVerificationToken
- PasswordResetToken
- PlatformAdmin

**Exit criteria:** User registration, login, refresh, logout, and platform admin identification work.

## Phase 2 — Organizations and Memberships

- Organization
- Membership
- Invitation

**Exit criteria:** Organization creation eligibility, membership management, invitation acceptance, and tenant isolation work.

## Phase 3 — RBAC

- Role
- Permission
- RolePermission

**Exit criteria:** Default roles, custom roles, permission assignment, and backend permission checks work.

## Phase 4 — Teams and Projects

- Team
- TeamMember
- Project
- ProjectMember

**Exit criteria:** Teams and projects can be created and managed with correct organization isolation.

## Phase 5 — Tasks and Collaboration

- Task
- TaskAssignee
- TaskWatcher
- Label
- TaskLabel
- TaskDependency
- TaskHistory
- Comment
- Attachment

**Exit criteria:** Task management, assignments, comments, file metadata, and project authorization work.

## Phase 6 — Notifications and Activity

- Notification
- NotificationPreference
- NotificationDelivery
- PushSubscription
- ActivityLog
- AuditLog

**Exit criteria:** Important activities are recorded and notifications are delivered to the correct recipients.

## Phase 7 — Subscription and Billing

- Plan
- PlanPrice
- PlanEntitlement
- StripeCustomer
- Subscription
- Payment
- BillingInvoice
- BillingEvent
- UsageCounter
- UsageEvent

**Exit criteria:** Free plan activation, paid organization creation, Stripe checkout, webhook synchronization, and hard limit enforcement work.

## Phase 8 — Background Jobs and Integrations

- OutboxEvent
- WebhookEndpoint
- WebhookDelivery
- IdempotencyKey

**Exit criteria:** Events can be processed reliably, retries work, and duplicate operations are controlled.

---

# 23. Final Database Design Rules

Before considering any table complete, verify:

- [ ] Primary key defined.
- [ ] All required fields defined.
- [ ] Correct PostgreSQL data types selected.
- [ ] Foreign keys defined.
- [ ] Unique constraints defined.
- [ ] Check constraints defined where necessary.
- [ ] Indexes defined for expected queries.
- [ ] Organization isolation considered.
- [ ] Delete behavior defined.
- [ ] Created and updated timestamps included where appropriate.
- [ ] Sensitive information protected.
- [ ] Prisma relationships validated.
- [ ] Migration tested against a local PostgreSQL database.

**This document is the proposed database source of truth for WorkSphere.** Any schema changes during implementation should be reviewed against the PRD and documented here before being treated as final.