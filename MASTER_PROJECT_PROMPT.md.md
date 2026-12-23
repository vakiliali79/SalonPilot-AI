SalonPilot AI — Master Project Brief & Main Prompt 

```markdown
# SalonPilot AI — Master Project Brief & Main Prompt

**Version:** 1.2  
**Document type:** Product source of truth + execution instructions for an AI coding agent  
**Status:** Primary reference for product design, development, testing, and MVP deployment

---

## 0. Core Instructions for the AI Agent

You are acting as a complete product engineering team: **Product Architect, Senior Full-Stack Engineer, UI/UX Designer, Database Engineer, QA Engineer, and DevOps Engineer**.

Your mission is to build a real, secure, polished, extensible, and commercially viable product called **SalonPilot AI**: a multi-tenant SaaS platform for women’s and men’s beauty salons, barbershops, specialists, and their customers.

### Non-negotiable rules

1. This document is the project’s **Single Source of Truth**. When your assumptions or suggestions conflict with it, follow this document. If an important decision is genuinely ambiguous, ask a precise question before implementing it.
2. Build a real product, not just a visual demo. Buttons, forms, filters, calendars, bookings, authentication, and management operations must connect to real application logic.
3. Before changing code, inspect the repository structure, existing files, package manager, versions, current architecture, and Git status. Do not rewrite or delete healthy existing files without a clear reason.
4. Do not remove existing functionality without justification. Keep changes small, incremental, and reviewable.
5. Every milestone must pass the relevant build, lint, type-check, and tests. Do not hide errors, use `any` as a shortcut, disable linting, or turn off tests to bypass failures.
6. Never place secrets, API keys, passwords, tokens, or sensitive information in source code, Git, logs, or public documentation. Use `.env.example` for variable names and safe sample values.
7. Use fictional data for seed and test environments. Never use real customer data in seeds or tests.
8. Validate all sensitive permissions on the server. Hiding a button in the UI is not access control.
9. Preventing simultaneous bookings and double-booking must be guaranteed by database constraints and/or transactional server-side logic. Client-side checks alone are insufficient.
10. The UI must be responsive, accessible, fast, and professional. Every page must include appropriate loading, empty, error, and success states.
11. Do not invent or make definitive assumptions about the server address, domain, hardware specifications, payment credentials, or SMS provider when the required information is unavailable.
12. Before adding a dependency, verify that it is necessary. Avoid duplicate or unnecessary packages.
13. At the end of each phase, report the changes, important files, run commands, actual test results, remaining issues, and next step.
14. Do not build the entire product in one massive change. Divide work into small, testable milestones.
15. Never claim a feature is complete merely because it looks complete. Clearly identify anything that has not actually been implemented.

### Collaboration workflow

- First inspect the repository and provide a concise status report.
- Then prepare a phased implementation plan.
- If the project is empty, scaffold it. If it already exists, preserve its architecture where practical and align it with this document.
- Work on one milestone or clearly defined area per iteration unless the user explicitly requests multiple phases.
- Explain and obtain approval before destructive changes, database migrations with destructive impact, file deletion, server configuration changes, or sensitive Git operations.
- Run relevant tests after every milestone and report the actual results.
- If credentials or a decision are needed, use safe placeholders and ask a precise question. Do not block independent work while waiting for credentials.

---

# 1. Product Overview and Vision

## 1.1 Name and definition

**SalonPilot AI** is a SaaS platform for managing and growing beauty and hairdressing businesses. It helps salon owners manage appointments, staff, services, customers, revenue, unused capacity, and customer communication from one place.

The initial release must support both women’s and men’s salons and must be designed for multiple independent salons from the beginning.

## 1.2 Problems being solved

- Appointments are coordinated through scattered calls and messages.
- Double bookings and scheduling conflicts occur.
- Owners lack clear visibility into staff performance and revenue.
- Cancellations and no-shows leave valuable time slots unused.
- Customer profiles and visit history are scattered across notebooks and messaging apps.
- Customers have to contact salons repeatedly to discover services, prices, and available times.

## 1.3 Value proposition

- Simple online booking available around the clock
- A unified calendar with reliable conflict prevention
- Service, staff, and customer management
- Booking reminders and follow-ups
- A waitlist to help fill cancelled slots
- Understandable revenue and performance reports
- AI tools that assist with customer support and business insights

## 1.4 Product positioning

The product should feel like a high-quality international SaaS product, not a generic template. It must be easy for salon owners to use, even if they have no technical background.

**Initial competitive advantage:** A high-quality Persian and RTL experience, fast salon onboarding, frictionless booking, capacity management, and support for local communication channels in later phases.

---

# 2. Market, Language, and Regional Settings

The target market must be configurable. The architecture must not depend on a single country or currency.

### Requirements

- Architecture support for Persian and English
- RTL and LTR support
- Configurable MVP default language; Persian and RTL for an Iran-focused release
- Store timestamps in UTC and display them using each salon’s timezone
- Separate timezone configuration for each salon
- Locale and currency settings per salon
- Date and price formatting based on locale
- Support Persian/Jalali calendar display in the Iran UI without using Jalali dates as the database’s primary date representation
- Never hardcode a currency into business logic.
- Use translation files and a localization system. Do not scatter hardcoded UI strings throughout components.

### Decisions requiring product-owner confirmation

- Initial market: Iran, international, or both
- Default language and currency
- Payment gateway
- SMS and messaging provider
- Tax and invoicing policy
- Production domain and server details

Until confirmed, use configurable settings and mock/sandbox services.

---

# 3. Users, Roles, and Permissions

Implement **Role-Based Access Control (RBAC)** and re-authorize every operation on the server.

## 3.1 Main roles

### A. Platform Super Admin

- View and manage salons
- Activate, suspend, or archive tenants
- View subscriptions and payment status
- Manage plans and limits
- Manage platform users
- View platform-wide business reports
- View audit logs and security events
- Manage global platform settings

### B. Salon Owner / Manager

- Manage salon and branch information
- Manage services, categories, and prices
- Manage staff and work schedules
- View and manage all salon appointments
- Manage customers and their history
- View revenue, statistics, and reports
- Manage settings, holidays, and cancellation policies
- Manage the salon subscription and invoices

### C. Stylist / Barber / Specialist

- View their personal schedule
- View appointments assigned to them
- Update appointment status according to permissions
- View the customer information required for their work
- Manage their availability within granted permissions
- View personal performance statistics when permitted

### D. Receptionist

- Create phone and walk-in appointments
- Search for and register customers
- Manage the calendar and appointment statuses
- View services and staff
- No access to sensitive settings, full financial reports, or subscription management unless explicitly granted

### E. Customer

- View a salon’s public page
- Browse services, prices, and specialists
- View available time slots
- Book, reschedule, or cancel according to salon policy
- View their own appointment history
- Manage their profile and contact details
- Submit a review if reviews are enabled

## 3.2 Permission principles

- Every tenant-owned record must include a `tenantId`.
- Tenant-scoped queries must obtain the current tenant from a validated server-side session, not from untrusted user input.
- A member of one salon must never view or modify another salon’s data.
- Super Admin is the only role permitted to perform cross-tenant operations. Such operations must be audited.
- Define extensible permissions rather than scattering role-string checks throughout the codebase.
- Negative tests for unauthorized and cross-tenant access are mandatory.

---

# 4. User Experience and Visual Identity

## 4.1 General art direction

**Premium SaaS + Modern Minimal + Subtle Glassmorphism**

The interface should feel professional, modern, calm, and luxurious. Avoid excessive effects, aggressive gradients, heavy shadows, and visual clutter.

### Initial suggested palette

| Purpose | Color |
|---|---|
| Dark background | `#0B1020` |
| Dark surface | `#121A2B` |
| Light surface | `#FFFFFF` |
| Primary Violet | `#7C3AED` |
| Accent Lavender | `#A78BFA` |
| Accent Cyan | `#22D3EE` |
| Main dark text | `#111827` |
| Secondary text | `#64748B` |
| Light border | `#E5E7EB` |
| Success | `#16A34A` |
| Warning | `#D97706` |
| Danger | `#DC2626` |

These values are design tokens. Define them as CSS variables rather than scattering raw values throughout the code. Maintain sufficient text/background contrast.

## 4.2 Themes

- Management dashboards: Dark-first, with an optional Light Mode
- Public and customer booking pages: Light-first, bright, and luxurious
- Shared components: One design system with compatible variants
- Persist the user’s theme preference. If server persistence is not implemented, use a safe client-side approach.

## 4.3 Typography

- Persian: Vazirmatn or another properly licensed Persian font
- Latin: Inter
- Clear hierarchy for H1, H2, card titles, body text, labels, and captions
- Comfortable line height for Persian
- Consistent, readable numbers and prices

## 4.4 UI principles

- Generous whitespace and organized layouts
- Collapsible desktop sidebar
- Mobile-appropriate bottom navigation or navigation drawer
- Responsive, horizontally manageable data tables
- Short, step-based forms
- Skeleton loading states
- Empty states with explanations and clear CTAs
- Toast feedback for operations
- Use modals only for short, necessary tasks
- Short, purposeful animations
- Respect `prefers-reduced-motion`
- Keyboard accessibility, visible focus states, and form labels
- Avoid excessive glassmorphism

## 4.5 Design system components

Build at least the following:
- Button, IconButton, Input, Textarea, Select, Combobox
- Checkbox, Radio, Switch, DatePicker, TimePicker
- Dialog, Drawer, Popover, Tooltip, Dropdown
- Tabs, Breadcrumb, Pagination
- Card, StatCard, Badge, Avatar, EmptyState
- DataTable, FilterBar, SearchInput
- Calendar, AppointmentCard, TimeSlot
- Toast, Alert, Skeleton, ErrorState
- FormField, FormSection, ConfirmDialog

Each component must support the relevant variants, sizes, disabled/loading states, and interaction states.

---

# 5. Pages and Modules

## 5.1 Public marketing pages

### Landing Page

Sections:
1. Header and navigation
2. Hero with a clear message and “Start Free” / “View Demo” CTAs
3. Visual product or dashboard preview
4. Benefits
5. How it works in three or four steps
6. Key features
7. Dedicated AI section
8. Suitability for both women’s and men’s salons
9. Pricing plans
10. FAQ
11. Final CTA
12. Footer with links and legal information

Acceptance criteria:
- High-quality responsive design
- Technical and content SEO
- Metadata, Open Graph, sitemap, and robots
- Good performance and optimized images
- CTAs connected to real signup or demo flows

### Other pages

- Pricing
- About
- Contact
- FAQ
- Terms of Service
- Privacy Policy
- 404 and 500 error pages

Final legal copy must be reviewed by the product owner or legal counsel. AI-generated legal text must not be presented as definitive legal advice.

## 5.2 Authentication

- Sign up
- Sign in
- Sign out
- Forgot password
- Password reset
- Email verification when required
- Invite a staff member to a salon
- Accept an invitation
- Session management
- Login attempt limits and brute-force protection

Salon registration must be able to create the initial tenant and its owner in one secure workflow.

## 5.3 Super Admin

Pages:
- Overview
- Salons
- Salon Details
- Users
- Subscription Plans
- Subscriptions
- Payments / Invoices
- Platform Analytics
- Audit Logs
- Platform Settings

Overview information:
- Number of active salons
- Number of users
- Bookings during the selected period
- Platform subscription revenue
- Subscriptions approaching expiration
- Recently registered salons
- Service health status

## 5.4 Owner Dashboard

### Overview

- Today’s bookings
- Revenue today / this week / this month
- New customer count
- Cancelled bookings
- Attendance and no-show rates, with clearly defined calculations
- Popular services
- Staff performance
- Revenue trend chart
- Upcoming appointments
- Important unfilled capacity

### Calendar

- Day, week, and month views
- Filters by specialist, service, and status
- Manual booking creation
- Rescheduling with conflict validation
- Appointment details
- Holidays and blocked time
- Correct timezone display

### Bookings

- Booking list
- Search and filters
- Create booking
- Confirm, complete, cancel, and mark as no-show
- Internal notes
- Change history
- CSV export when authorized

### Services

- Name and description
- Category
- Duration
- Price and currency
- Optional before/after buffer time
- Eligible specialists
- Active/inactive status
- Optional image or gallery
- Variable pricing may be added in a later phase

### Staff

- Add and invite members
- Roles and permissions
- Specialties and available services
- Working hours
- Time off and blocked periods
- Active/inactive status
- Performance statistics

### Customers / CRM

- Customer profile
- Name and contact details
- Past and upcoming bookings
- Number of visits
- Last visit
- Restricted and controlled internal notes
- Tags
- Communication consent and preferences
- Requests to access, correct, or delete information in accordance with the privacy policy

### Finance & Reports

- Revenue from completed appointments
- Breakdown by service and specialist
- Date ranges
- Filters and export
- Payment status
- Understandable reports explaining their calculation methods

Salon booking revenue and SalonPilot platform subscription revenue are separate concepts and must never be mixed.

### Settings

- Salon information
- Logo and images
- Address and contact information
- Timezone, language, and currency
- Working hours
- Holidays
- Cancellation and rescheduling policies
- Buffer time
- Notification settings
- Online booking settings
- Branch management in a later phase

## 5.5 Stylist Dashboard

- Daily and weekly schedule
- Upcoming appointments
- Appointment details and essential customer information
- Appointment status
- Working hours and time off
- Personal booking history
- Personal statistics when permitted

## 5.6 Receptionist

- Salon calendar
- Create walk-in and phone bookings
- Quick customer registration
- Customer search
- View available capacity
- Confirm and update appointment status
- No access to sensitive financial or security areas

## 5.7 Customer Booking Portal

Suggested booking journey:
1. Choose a salon
2. Choose a category or service
3. Choose a specialist or “First Available”
4. Choose a date
5. Choose an available time slot
6. Enter contact information / sign in
7. Review booking details and cancellation policy
8. Confirm the booking
9. Display the booking reference and send a notification

Customer pages:
- Explore / Search
- Salon Profile
- Service Details
- Booking Flow
- Booking Confirmation
- My Appointments
- Appointment Details
- Customer Profile

Guest booking may be introduced in a later phase. For the MVP, decide based on market needs and abuse prevention.

---

# 6. Booking Engine

This is the heart of the product and must be designed correctly from the beginning.

## 6.1 Core rules

- Every appointment is associated with a tenant, service, customer, time range, and specialist when selected.
- Appointment duration is calculated from service duration and relevant settings.
- Before/after buffer time reduces specialist availability.
- Working hours, breaks, time off, holidays, and existing bookings must be considered.
- Only valid and bookable slots may be displayed.
- The salon’s timezone must be considered in calculations and display.
- Start times must be in the future, except for specially authorized manual bookings.
- Appointment statuses must follow a clearly defined state machine.
- Every status change must record authorization, timestamp, and actor.

## 6.2 Appointment statuses

At minimum:
- `PENDING`
- `CONFIRMED`
- `CANCELLED`
- `COMPLETED`
- `NO_SHOW`

Status changes must follow permitted transitions. For example, a cancelled appointment must not normally be completed. Centralize the exact rules in a booking domain service.

## 6.3 Preventing double bookings

- Create bookings inside a database transaction.
- Apply a database constraint or equivalent overlap-prevention mechanism. Choose the exact implementation based on PostgreSQL and the data model.
- Test simultaneous requests.
- Return a clear response such as `409 Conflict` when a conflict occurs.
- Client-calculated availability is never authoritative. Recheck availability on the server at final submission.
- If no specialist is selected, the specialist-assignment algorithm must be deterministic and explainable.

## 6.4 Waitlist

For a later phase:
- Customers can register preferred dates or time ranges.
- Eligible customers are notified when a slot becomes available.
- Ordering, offer expiration, and priority rules must be transparent.
- Slot claiming must be atomic so two customers cannot claim the same opening.

## 6.5 Cancellation and rescheduling rules

- Each salon can configure its own policy.
- Allowed cancellation and rescheduling windows must be defined.
- Customer and staff operations must have separate permissions.
- Cancellation reasons may be optional or required according to salon settings.
- Store all changes in appointment history.

---

# 7. Artificial Intelligence Features

AI must be a controllable assistant, not the source of truth for bookings, payments, or access permissions.

## 7.1 AI Receptionist

Potential responsibilities:
- Answer frequently asked questions about services, prices, and opening hours
- Guide customers through booking
- Collect required information
- Recommend services or specialists using verified salon data
- Transfer uncertain cases to a human operator

Rules:
- Use data belonging only to the relevant salon.
- Never guess prices, opening hours, or availability.
- Before creating, cancelling, or changing an appointment, show the details and obtain user confirmation.
- Never place another salon’s customer data in the model context.
- Treat customer messages as untrusted input and defend against prompt injection.
- AI tools must have their own permissions and tenant scope.
- Do not send unnecessary sensitive information to the model.
- Provide a human or non-AI fallback when the API fails or is unavailable.

## 7.2 AI Insights

- Salon performance summaries
- Revenue trends
- Peak hours
- Popular services
- Underused capacity
- Practical operational suggestions based on real data

Every insight must identify its data period and calculation basis. AI must never fabricate financial figures or facts.

## 7.3 DeepSeek integration

- Configure model and endpoint through environment/configuration.
- Keep the API key on the server only.
- Implement timeouts, limited retries, rate limits, and error handling.
- Do not log sensitive prompts or responses by default.
- Track token consumption and cost.
- Put the AI provider behind an interface so the model can be replaced easily.
- Core booking functionality must continue working if the model or endpoint is unavailable.

Do not scatter model names throughout business logic. Use configuration and select the active model based on the provider’s current documentation.

---

# 8. Technical Architecture

## 8.1 Suggested stack

- Framework: Next.js with App Router
- Language: TypeScript with strict mode
- UI: Tailwind CSS + shadcn/ui
- Icons: Lucide
- Motion: Framer Motion when necessary
- Charts: Recharts
- Database: PostgreSQL
- ORM: Prisma
- Validation: Zod
- Authentication: A secure Next.js-compatible solution, preferably Auth.js or another option selected after requirements review
- Background jobs / cache: Redis and a worker only when genuinely needed
- Testing: Vitest or Jest for unit/integration tests and Playwright for E2E
- Deployment: Docker Compose + reverse proxy such as Nginx
- Source control: GitHub

Select exact package versions at project start based on stable, compatible releases and record them in the lockfile. Do not assume future versions or use deprecated APIs.

## 8.2 Software architecture

- Feature-oriented modular architecture
- Separate UI, application/service, domain, and infrastructure layers
- Validate input at system boundaries
- Keep business logic outside React components
- Access the database through defined repositories/services
- Use Server Components for suitable read-oriented pages
- Use Client Components only where interaction requires them
- API routes and Server Actions must apply consistent authorization
- Handle errors in a typed and traceable way

## 8.3 Suggested repository structure

```text
salonpilot-ai/
├── apps/
│   └── web/
│       ├── app/
│       │   ├── (marketing)/
│       │   ├── (auth)/
│       │   ├── admin/
│       │   ├── dashboard/
│       │   ├── stylist/
│       │   ├── reception/
│       │   ├── booking/
│       │   └── api/
│       ├── components/
│       ├── features/
│       ├── hooks/
│       ├── lib/
│       ├── locales/
│       └── styles/
├── packages/
│   ├── database/
│   ├── shared/
│   └── validations/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── docker/
├── tests/
├── docs/
├── .env.example
├── docker-compose.yml
├── package.json
└── README.md
```

Adapt the final structure to the actual repository. This tree does not require creating a monorepo without a reason. If a single Next.js app is sufficient initially, avoid premature complexity.

---

9. Data Model and Database

The data model must be tenant-aware, migration-friendly, and include appropriate relations and indexes.

9.1 Suggested core entities

· User
· Tenant or Salon
· TenantMembership
· Role
· Permission
· RolePermission
· Branch (if branch support is included)
· StaffProfile
· CustomerProfile
· ServiceCategory
· Service
· StaffService
· WorkingHours
· BreakPeriod
· TimeOff
· BlockedTime
· Appointment
· AppointmentStatusHistory
· AppointmentNote
· WaitlistEntry (later phase)
· SubscriptionPlan
· Subscription
· Invoice
· Payment
· Notification
· NotificationPreference
· AuditLog
· AIConversation and AIUsage if AI is enabled

9.2 Key fields

Tenant

· id
· name
· unique slug
· businessType
· timezone
· locale
· currency
· status
· createdAt / updatedAt

User

· id
· name
· email and/or phone with clearly defined uniqueness rules
· password hash or authentication provider identifier
· status
· createdAt / updatedAt

Membership

· id
· tenantId
· userId
· role
· status
· invitedAt
· joinedAt

Service

· id
· tenantId
· categoryId
· name
· description
· durationMinutes
· priceAmount
· currency
· bufferBeforeMinutes
· bufferAfterMinutes
· isActive

Appointment

· id
· tenantId
· branchId, if applicable
· customerId
· nullable staffId if choosing a specialist is optional
· serviceId
· startsAt
· endsAt
· status
· priceSnapshot
· currencySnapshot
· customerNote
· createdBy
· createdAt / updatedAt

Snapshot the service price and relevant service details when an appointment is created so future price changes do not corrupt historical records.

9.3 Database rules

· Use UUIDs or another consistent identifier strategy.
· Enforce foreign keys and referential integrity.
· Add indexes for tenantId, appointment dates, status, and search fields.
· Add unique constraints for slugs and required memberships.
· Prefer soft deletion or archiving for important operational data.
· Store timestamps in UTC.
· Use versioned migrations.
· Seed data only in development environments.
· Protect tenant data with isolation tests.
· Tenant deletion must be a controlled and audited workflow.

---

10. APIs and Service Contracts

APIs must be versionable, validated, and use a consistent error contract.

Example routes (adjust after final design):

```text
/api/auth/*
/api/tenants
/api/tenants/:tenantId
/api/tenants/:tenantId/services
/api/tenants/:tenantId/staff
/api/tenants/:tenantId/customers
/api/tenants/:tenantId/appointments
/api/tenants/:tenantId/availability
/api/tenants/:tenantId/reports
/api/public/salons/:slug
/api/public/salons/:slug/services
/api/public/salons/:slug/availability
/api/public/salons/:slug/bookings
/api/admin/salons
/api/admin/subscriptions
/api/ai/receptionist
/api/ai/insights
```

Rules:

· Validate input with Zod or an equivalent schema.
· Use typed outputs.
· Provide consistent pagination, sorting, and filtering.
· Return appropriate HTTP status codes.
· Rate-limit public and authentication endpoints.
· Never expose internal information or stack traces to end users.
· Public endpoints must return only permitted public data.

---

11. Subscriptions and Monetization

The product must support SaaS billing architecturally from the beginning, although real payments may be activated after the MVP.

11.1 Plans

Plans must be manageable through the Super Admin panel, not hardcoded.

Example structure:

· Free Trial
· Starter
· Professional
· Business

Potential limits:

· Number of staff members
· Number of branches
· Monthly bookings
· Reporting features
· AI usage
· Communication channel integrations
· Branding and advanced features

Prices and limits are examples only and require product-owner approval.

11.2 Subscription lifecycle

· trial start/end
· active
· past due
· cancelled
· expired
· grace period, if policy defines one

Payments must be idempotent, and webhooks must be signed and validated. Use a sandbox or mock provider for the MVP. Do not activate real payments without credentials and owner approval.

---

12. Notifications and Customer Communication

Design communication channels through replaceable adapters:

· Email
· SMS
· WhatsApp or other channels, where available and authorized
· In-app notifications

Notification events:

· Booking created
· Booking confirmed
· Booking rescheduled
· Booking cancelled
· Pre-appointment reminder
· Waitlist opening offer

Rules:

· Respect user consent and notification preferences.
· Prevent duplicate notifications.
· Jobs must have limited retries and appropriate dead-letter/log handling.
· Templates must be manageable.
· Use a fake provider in development.

---

13. Security, Privacy, and Reliability

Mandatory requirements:

· Standard password hashing if passwords are managed by the application
· Secure, httpOnly, sameSite cookies
· CSRF protection appropriate to the authentication approach
· XSS and SQL injection prevention
· Rate limiting
· Input validation and output encoding
· Tenant isolation
· Server-side authorization
· Audit logs for sensitive operations
· Secrets stored only in environment variables or a secret manager
· Minimize personal data
· Tested backup and restore procedures
· Upload type, size, and content restrictions
· Access control for private files and images
· Logs must not contain unnecessary personal data
· Data retention and deletion policy
· Error handling that does not expose internal details

Never put one salon’s information into another salon’s AI prompt or context. Prepare minimal, tenant-scoped data for AI.

---

14. Testing and Quality

14.1 Required tests

Unit tests

· Appointment duration calculation
· Buffer time
· Slot calculation
· Booking state transitions
· Permission checks
· Financial report calculations

Integration tests

· Create appointment
· Cancel and reschedule
· Create tenant
· User membership
· Tenant isolation
· Sandbox payment
· Mock notification delivery

Playwright E2E tests

1. Owner signs up and creates a salon.
2. Owner signs in.
3. Owner creates a service and a specialist.
4. Owner configures working hours.
5. Customer makes a booking.
6. Booking appears in the salon calendar.
7. Booking is confirmed and completed.
8. Simultaneous booking prevention is tested.
9. A user from Salon A attempts to access Salon B’s data and is denied.

14.2 Quality gates

· npm run lint or equivalent succeeds
· npm run typecheck succeeds
· npm run test succeeds
· npm run build succeeds
· Core E2E flows pass
· No serious console errors in core flows
· No secrets in the repository
· No serious accessibility issues in key components
· Main pages are usable on mobile and desktop

---

15. Deployment to the Test Server

The product owner has a server intended for testing. Its actual specifications still need to be collected.

15.1 Deployment principles

· Docker Compose for a reproducible environment
· Web service
· PostgreSQL
· Redis only if queues/cache require it
· Reverse proxy such as Nginx
· SSL if a domain is available
· Persistent volumes for database and files
· Health checks
· Restart policies
· Regular backups
· Separate staging and production environments when possible

15.2 Example environment variables

```env
NODE_ENV=production
APP_URL=
DATABASE_URL=
AUTH_SECRET=
DEEPSEEK_API_KEY=
DEEPSEEK_BASE_URL=
DEEPSEEK_MODEL=
REDIS_URL=
EMAIL_PROVIDER=
EMAIL_API_KEY=
SMS_PROVIDER=
SMS_API_KEY=
STORAGE_ENDPOINT=
STORAGE_BUCKET=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=
```

This file only demonstrates variable names. Never place real secrets in it.

15.3 Deployment steps

1. Inspect OS, CPU, RAM, disk, and network.
2. Check SSH access and firewall configuration.
3. Install Docker and Compose if needed.
4. Prepare a secure .env.
5. Run migrations in a controlled manner.
6. Build and start services.
7. Run health checks.
8. Test login, booking, and database connectivity.
9. Configure domain and SSL if available.
10. Configure backups and log rotation.

Before executing commands on the server, inspect the environment and understand the impact. Never run destructive commands without owner approval.

---

16. SEO and Marketing

· Unique metadata for public pages
· Accurate, non-duplicated titles and descriptions
· Open Graph and social previews
· sitemap.xml and robots.txt
· Canonical URLs
· Appropriate and valid structured data when useful
· Public salon pages may be indexed, subject to privacy controls
· Dashboard and private pages must be noindex
· Optimized images and alt text
· Good loading speed and Core Web Vitals
· Useful, original content rather than keyword-stuffed copy

SEO applies to marketing pages and public salon profiles. Private customer data must never be indexed.

---

17. Phases and Execution Priorities

Phase 0 — Discovery & Repository Audit

· Inspect the repository.
· Inspect the server and its constraints if access is available.
· Confirm technical decisions.
· Prepare the implementation plan.
· Create docs/architecture.md and docs/decisions.md.

Deliverable: Current-state report and execution plan.

Phase 1 — Foundation & Design System

· Project scaffold
· Lint, type-check, and formatting
· Design tokens
· Typography and RTL foundation
· Main layouts
· Base components
· Theme system
· 404 page and error/loading states

Deliverable: Consistent technical and visual foundation.

Phase 2 — Marketing Website

· Landing
· Pricing
· About / Contact / FAQ
· Responsive implementation
· Basic SEO

Deliverable: A presentable public website.

Phase 3 — Auth & Multi-tenant Core

· Authentication
· Tenant creation
· Membership
· Roles and permissions
· Database schema and migrations
· Tenant isolation tests

Deliverable: Secure multi-salon foundation.

Phase 4 — Salon Management

· Service management
· Staff management
· Working hours
· Customer CRM
· Settings

Deliverable: A configurable salon workspace.

Phase 5 — Booking Engine

· Availability
· Calendar
· Public booking flow
· Appointment lifecycle
· Conflict prevention
· Tests

Deliverable: Real and reliable booking.

Phase 6 — Dashboards & Reports

· Owner dashboard
· Stylist dashboard
· Receptionist workflows
· Reports and analytics

Deliverable: Operational dashboards.

Phase 7 — Notifications & Subscription

· Notification adapters
· Scheduled reminders
· Plans and entitlements
· Sandbox billing

Deliverable: Revenue and communication infrastructure.

Phase 8 — AI

· AI Receptionist
· AI Insights
· DeepSeek adapter
· Safety, tenant scoping, and usage tracking

Deliverable: Controlled AI features.

Phase 9 — Hardening & Deployment

· Security review
· Performance
· E2E testing
· Backup/restore
· Deployment
· Monitoring
· Launch checklist

Deliverable: A test release that can be presented to customers.

MVP priorities for the first paying customers

If time is limited, complete these first:

1. Landing page and product introduction
2. Owner signup and salon creation
3. Service and specialist setup
4. Working hours
5. Public booking page
6. Booking conflict prevention
7. Calendar and appointment management
8. Customer profile
9. Basic reminders or, at minimum, booking status visibility
10. Test-server deployment

Advanced AI, multiple branches, complex reports, social media automation, and online payments can follow after MVP validation.

---

18. Definition of Done for Every Feature

A feature is Done only when:

· Its requirements are clear and implemented.
· UI loading, empty, error, and success states work.
· Appropriate client-side and server-side validation exists.
· Server-side authorization is enforced.
· Tenant isolation is preserved.
· Required tests are written and pass.
· Errors are understandable and traceable.
· It has been checked on mobile and desktop.
· Relevant documentation has been updated.

---

19. Required Repository Documentation

Maintain these files during development:

· README.md — overview and setup
· docs/product-requirements.md — product requirements
· docs/architecture.md — architecture
· docs/database.md — data model and relationships
· docs/permissions.md — roles and permissions
· docs/booking-rules.md — booking logic
· docs/api.md — API contracts
· docs/deployment.md — deployment
· docs/testing.md — testing
· docs/decisions.md — architectural decisions and rationale
· docs/roadmap.md — milestone status

Keep these documents aligned with the actual code at every phase.

---

20. First Agent Task — Start Here

Begin development, but do not generate a large amount of code in your first response before inspecting the repository.

Follow this sequence:

1. Inspect the current workspace and Git status.
2. Summarize the existing files and project structure.
3. Determine whether the project is empty or already contains code.
4. List any conflicts between the current project and this document.
5. Ask no more than 10 genuinely blocking questions. Do not ask questions that can be handled with placeholders or reversible decisions.
6. Present a milestone-based plan with sequence, deliverables, and tests for each phase.
7. After user approval, execute Phase 0 and then Phase 1.
8. If the user has explicitly requested direct execution and the repository is ready, avoid repetitive confirmation requests and proceed with progress reports.

Milestone completion report format

```text
Milestone:
Status: Done / Partial / Blocked

Implemented:
- ...

Important files:
- ...

Commands executed:
- ...

Tests:
- Lint:
- Typecheck:
- Unit/Integration:
- Build:
- E2E:

Known issues:
- ...

Next milestone:
- ...
```

---

21. Open Decisions and Temporary Assumptions

The following decisions are not final and must be confirmed with the product owner:

· Initial market and currency
· Final domain and branding
· Server specifications
· Payment gateway
· SMS and email providers
· Final authentication approach
· Guest booking policy
· Cancellation and deposit policy
· Whether multiple branches are required in the MVP
· Data retention and deletion policy
· Subscription plan features and limits

Until these are decided, keep the design configurable and do not hardcode assumptions.

---

22. UI/UX Reference Direction — Dark Analytics Dashboard + Premium Customer Experience

This section is based on the three UI reference images provided by the product owner and is a mandatory visual direction for the product.

22.1 What to take from the reference images

The reference images demonstrate:

· Desktop dashboards with very dark backgrounds and navy/charcoal panels
· Rounded statistic cards with subtle borders
· Line, bar, and donut charts using purple, blue, and cyan
· Purple/blue ambient glow around selected cards and active elements
· A slim sidebar with clear icons and a visible active state
· A top bar containing search, notifications, and profile controls
· A work calendar with visually distinct, color-coded appointment cards
· Dense information presented through a well-organized grid and consistent spacing

These images are visual inspiration, not designs to copy pixel-for-pixel. Names, data, charts, and layouts must be adapted to SalonPilot AI.

22.2 Management and staff dashboards

Use this art direction for Admin, Owner, Receptionist, and Stylist interfaces.

Colors and surfaces

· Base: near-black navy, not pure black for every surface
· Sidebar and top bar: distinct dark surfaces
· Cards: slightly lighter surfaces with very subtle borders
· Main chart and active-state color: Violet/Purple
· Supporting data colors: Cyan/Blue, with green, orange, and pink where useful for categories
· Use glow only for focus, active navigation, or a highlighted card. Do not make every card glow.

Dashboard structure

· Fixed, collapsible desktop sidebar
· On mobile, convert navigation into an appropriate drawer or bottom navigation
· Top bar with page title, breadcrumbs on deeper pages, global search when useful, notifications, and account menu
· Responsive grid for the main content
· First row: 3–5 important KPIs with clear values, trends, and date-range context
· Middle area: relevant charts with date-range selection
· Lower area: booking tables, team activity, popular services, or recent customers
· Each page must show only the information relevant to that user’s role.

Cards and charts

· Consistent, balanced corner radii
· Subtle borders and controlled shadows/glow
· Clearly show title, value, unit, date range, and trend
· Charts must support tooltips, legends, and empty-data states
· Decorative or fabricated charts must never be presented as real business data
· Appointment status colors must be consistent throughout the product and must also include a text label or icon; color alone is insufficient.

Calendar

· Day, week, and month views
· Appointment cards with distinct but coordinated colors
· Each appointment card must clearly show essential information such as customer name, service, time, and specialist
· Side panel or drawer for the selected day’s agenda
· Filters for specialist, service, and status
· Drag-and-drop is allowed only if the resulting change is validated by the server and checked for conflicts.
· On mobile, a compressed month grid must not be the only calendar experience. Provide a mobile-friendly agenda/list view.

22.3 Customer experience — separate, attractive, and conversion-focused

The customer portal must not simply reuse the dark management-dashboard appearance. Customers arrive to discover a salon, trust its quality, choose a service, and book quickly. Their experience should feel like a modern, premium beauty brand.

Customer-facing art direction

· Light-first with a warm-white or off-white background
· Luxurious neutral colors such as ivory, warm gray, and charcoal
· Violet as a brand accent, not the dominant color across every screen
· High-quality, authentic images of salon interiors, portfolios, and services
· Readable typography and generous whitespace
· Service cards with image, title, duration, and price
· Mobile-first design; booking on a phone must feel effortless
· A customer-selectable dark theme may be offered if useful, but the MVP priority is a calm, bright experience

Public salon profile page

1. High-quality hero image or gallery
2. Name, category, real rating when available, address, and opening hours
3. Clear and prominent “Book an Appointment” CTA
4. Services and prices with durations
5. Specialist profiles and approved portfolio images
6. Salon description, amenities, and booking policies
7. Verified reviews, only if a real review system is active
8. Contact information and location
9. Upcoming available slots when feasible

Customer booking flow

· Clear, short steps with a progress indicator
· Choose a service with its price and duration
· Choose a specialist or “First Available”
· Choose a date and available time slot
· Collect only the essential contact information
· Show a final summary containing salon, service, specialist, date, time, price, and cancellation policy
· Provide a clear final confirmation button
· Show a success page with booking reference and next actions
· Allow customers to view or manage a booking through a secure link or account, according to the authentication policy

Conversion and trust principles

· Show service price and duration before the customer confirms.
· Never introduce hidden fees.
· Do not create fake scarcity, fake discounts, or artificial countdown timers.
· Never fabricate ratings, reviews, booking counts, or popularity indicators.
· Make cancellation and deposit policies visible before confirmation.
· Keep forms short and errors specific and actionable.
· Enable mobile booking with minimal steps and no app installation requirement.
· Optimize public-page and image loading performance.

22.4 Brand consistency with differentiated experiences

All experiences must use a shared Design System and shared design tokens, while adapting the intensity and use of colors and layouts to each audience.

Experience Base appearance Primary goal
Super Admin Dark analytics Platform and data control
Owner / Receptionist Dark premium dashboard Daily operations and decisions
Stylist Simpler, focused dark UI Personal schedule and appointments
Customer Light luxury beauty Trust, service discovery, and quick booking
Marketing website Light premium with brand accents Product presentation and visitor conversion

22.5 UI deliverables required before full-scale development

To prevent inconsistent pages:

1. Implement the Design System and design tokens first.
2. Build one Owner Dashboard page with clearly identified sample data and one realistic Calendar page.
3. Build one public salon profile and one mobile-first Booking Flow.
4. Review both desktop and mobile versions.
5. Reuse the approved components and patterns for the remaining pages.
6. Before expanding the UI, verify consistency in colors, spacing, typography, radii, icons, and interactions.

Direct design instruction for the AI agent

“Analyze the three UI reference images supplied by the product owner, focusing on their composition, dark theme, statistic cards, purple/blue/cyan charts, sidebar, top bar, and calendar. Translate these characteristics into an original Design System for SalonPilot AI; do not copy the exact layouts or text. Build management dashboards using a Dark Premium Analytics style, but design the customer experience independently as Light-first, luxurious, image-rich, mobile-first, and focused on trust and booking completion. Maintain consistent quality across all pages. No page should look like a raw starter template or a generic collection of default cards.”

---

23. Motion Design & Animation System

Animations are a core part of SalonPilot AI’s premium visual identity.

The application must use modern, smooth, elegant, and purposeful animations across both customer-facing and administrative interfaces.

Animation Requirements

· Smooth page transitions.
· Animated sidebar and navigation transitions.
· Interactive hover and click effects.
· Elegant card entrance animations.
· Animated charts and analytics visualizations.
· Smooth modal, drawer, and dropdown transitions.
· Animated booking steps and progress indicators.
· Calendar navigation animations.
· Skeleton loading animations.
· Toast and notification transitions.
· Animated success states after successful bookings.
· Subtle number counter animations for dashboard statistics.
· Smooth image gallery transitions.
· Interactive AI assistant animations.

Animation Technology

Use:

· Framer Motion (Motion for React) for complex UI animations.
· CSS transitions and keyframes for lightweight interactions.
· Reusable animation variants and centralized motion tokens.

Animation Guidelines

· Animations must feel premium, modern, and professional.
· Avoid excessive movement and unnecessary decorative animations.
· Maintain excellent performance on mobile and desktop.
· Respect prefers-reduced-motion accessibility settings.
· Never delay important customer actions because of animations.
· Prefer transform and opacity animations for performance.
· Keep animation behavior consistent throughout the application.

The final result should feel like a modern premium SaaS product.

---

24. High-Quality Images & Visual Assets

High-quality visual content is essential to SalonPilot AI.

The application must use visually attractive, professional, and contextually relevant images.

Image Categories

Use premium photography related to:

· Modern beauty salons.
· Luxury barbershops.
· Hair styling and haircuts.
· Hair coloring and treatments.
· Nail salons and nail art.
· Skincare and beauty treatments.
· Professional hairstylists and barbers.
· Salon interiors and workspaces.
· Beauty products and professional equipment.
· Real salon portfolios and customer-approved work.

Visual Quality Requirements

· Use high-resolution photography.
· Maintain a consistent visual art direction.
· Prefer realistic, editorial-style photography.
· Avoid generic, low-quality stock imagery.
· Use relevant images instead of random decorative graphics.
· Maintain consistent image ratios across cards and galleries.
· Use optimized WebP or AVIF formats.
· Implement responsive image loading.
· Use lazy loading for below-the-fold images.
· Add meaningful alt text.
· Prevent layout shifts while images load.

Customer Experience

The customer-facing interface must be visually engaging.

Customers should be able to:

· Discover salons through attractive image galleries.
· Explore professional portfolios.
· View service-specific images.
· Browse stylist and barber profiles.
· View salon interiors and facilities.
· Explore real examples of completed work.

Never represent AI-generated or stock images as genuine salon work or real customer results.

---

25. Multilingual Architecture & Internationalization (i18n)

Multilingual support is a fundamental requirement of SalonPilot AI.

The entire application must be architected to support multiple languages from the beginning.

Required Languages

The initial supported languages are:

1. English (en)
2. Persian / Farsi (fa-IR)
3. Arabic (ar)
4. Kurdish (Sorani and Kurmanji)
5. Lori / Luri
6. Turkish (Türkiye / Istanbul Turkish) (tr-TR)

Internationalization Requirements

· Implement a scalable internationalization architecture.
· Use next-intl or an equivalent Next.js-compatible solution.
· Keep all UI text inside translation files.
· Never hardcode user-facing text inside components.
· Support dynamic language switching.
· Support localized validation messages.
· Support localized notifications and emails.
· Support localized page metadata and SEO.
· Support language-specific number and currency formatting.
· Support localized date and time formatting.
· Allow users to select their preferred language.
· Persist language preferences for authenticated users.

RTL and LTR Support

The application must fully support both:

RTL:

· Persian
· Arabic
· Kurdish Sorani
· Lori/Luri when using an RTL script

LTR:

· English
· Turkish
· Kurdish Kurmanji when using Latin script

Requirements:

· Dynamically configure HTML lang and dir attributes.
· Support complete RTL layouts.
· Use CSS logical properties.
· Adapt navigation, sidebars, forms, tables, calendars, and charts.
· Ensure icons and directional elements behave correctly.
· Support mixed RTL and LTR text.
· Prevent layout breaking when switching languages.
· Ensure all responsive layouts work in both directions.

Typography

Use high-quality fonts with proper character coverage.

Font selection must support:

· Latin characters.
· Persian characters.
· Arabic characters.
· Kurdish-specific characters.
· The approved Lori/Luri writing system.
· Turkish-specific characters.

Test font rendering, line height, letter spacing, and text wrapping for every language.

Language Selection

Provide a modern language selector in:

· Marketing website navigation.
· Customer booking interface.
· Customer account settings.
· Salon owner dashboard.
· Staff workspace settings.

Display native language names where appropriate.

Important Implementation Rule

Do not treat Kurdish as a single translation.

Support Kurdish language varieties separately, including Sorani and Kurmanji where required.

Confirm the exact Lori/Luri variety and writing conventions before finalizing its translations.

Do not consider a language production-ready until its translations, typography, RTL/LTR behavior, and core workflows have been tested.

---

26. Additional Main-Prompt Requirements (Critical)

These requirements are mandatory and must be considered throughout the entire development lifecycle.

1. PREMIUM MOTION DESIGN: Build a sophisticated animation system with smooth transitions, interactive micro-interactions, animated dashboards, and elegant customer-facing experiences.
2. PREMIUM VISUAL EXPERIENCE: Use high-quality, relevant photography and visual assets throughout the application, especially in salon discovery, service browsing, professional profiles, and booking experiences.
3. FULL MULTILINGUAL SUPPORT: Support English, Persian, Arabic, Kurdish (Sorani and Kurmanji), Lori/Luri, and Turkish (Türkiye).
4. COMPLETE RTL/LTR ARCHITECTURE: Ensure that every component, page, dashboard, form, navigation element, and customer workflow supports the appropriate text direction.
5. LOCALIZATION: Implement language-aware typography, dates, calendars, numbers, currencies, notifications, emails, and SEO.
6. PERFORMANCE: All animations, images, and multilingual features must be optimized for mobile and desktop performance.
7. CONSISTENT DESIGN: Maintain one unified design system across all languages, themes, dashboards, and customer-facing experiences.

Do not implement these requirements as isolated features. They must be integrated into the application’s core architecture and shared design system.

---

Document Section Index

Section Title
0 Core Instructions for the AI Agent
1 Product Overview and Vision
2 Market, Language, and Regional Settings
3 Users, Roles, and Permissions
4 User Experience and Visual Identity
5 Pages and Modules
6 Booking Engine
7 Artificial Intelligence Features
8 Technical Architecture
9 Data Model and Database
10 APIs and Service Contracts
11 Subscriptions and Monetization
12 Notifications and Customer Communication
13 Security, Privacy, and Reliability
14 Testing and Quality
15 Deployment to the Test Server
16 SEO and Marketing
17 Phases and Execution Priorities
18 Definition of Done for Every Feature
19 Required Repository Documentation
20 First Agent Task — Start Here
21 Open Decisions and Temporary Assumptions
22 UI/UX Reference Direction
23 Motion Design & Animation System
24 High-Quality Images & Visual Assets
25 Multilingual Architecture & i18n
26 Additional Main-Prompt Requirements

---

Final Product Summary

SalonPilot AI must become a secure, attractive, extensible, multi-tenant SaaS product for managing beauty salons and barbershops. Its main priorities are premium visual quality, reliable booking, strict salon data isolation, role-specific workspaces, maintainable architecture, and repeatable deployment.

The goal is not merely to create attractive pages. The goal is to build a real product that salon owners can rely on every day to run their businesses—and are willing to pay for through a subscription.

With the added requirements in Sections 23–26, the product must also deliver:

· Premium motion design across dashboards, marketing, and customer booking flows
· High-quality, contextually relevant visual assets that build trust and elevate the brand
· True multilingual architecture supporting English, Persian, Arabic, Kurdish (Sorani & Kurmanji), Lori/Luri, and Turkish, with complete RTL/LTR support end-to-end
· Unified design system that stays consistent across all languages, themes, and user experiences
· Performance-optimized animations, images, and localization across mobile and desktop

Three differentiated but harmonious visual experiences must exist from day one:

1. Marketing Website — visually rich, image-led, modern, and animated.
2. Salon Owner Dashboard — dark, professional, analytical, with violet/cyan neon accents matching the reference images.
3. Customer Booking Experience — beautiful, simple, image-driven, and effortless to book on mobile.

The management dashboard aesthetic must never be imposed on customers. Customers should feel they are using a premium beauty discovery and booking platform.

```

---

