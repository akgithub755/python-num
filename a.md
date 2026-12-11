Enterprise Ticketing System: Architecture,
Cost and Roadmap
Prepared for review before any implementation. Date: 11 December 2026.
1. Executive Summary
Recommended stack: Django 5.2 LTS + Django REST Framework, PostgreSQL, a server-
rendered core with HTMX/Alpine for most screens (React only if you need a rich
board/Kanban UI), Redis, Celery, Nginx, Gunicorn, Docker Compose, Prometheus +
Grafana. A modular monolith.
The honest headline on cost: open-source frameworks remove licence fees, not cost.
Building a Jira-class product costs roughly ₹50 lakh up front plus ₹10–30 lakh per year to
maintain. On that basis a custom build does not pay back against Jira Standard below
roughly 400 users, and breaks even against Jira Premium at roughly 120–150 users
(section 12). If the real goal is low cost with no licence lock-in, also evaluate adopting a
self-hosted open-source product (Zammad, GLPI, Znuny, Redmine, OpenProject, Plane)
and extending it. That route can cost a fraction of a custom build. Decide this before
Phase 1.
Please confirm before I proceed: (1) expected user count, (2) whether you need
software-project features (sprints, boards) or mainly IT/service desk, (3) in-house
developer capacity, (4) whether the build-vs-adopt question above is settled.
2. Technology Evaluation
I judge each option on maturity, upgrade path, licence, community and fit. Versions and
LTS dates change, so verify them on the official sites at project start; I have not re-verified
every version number here.
2.1 Backend
Criterion Django + DRF FastAPI Flask
Auth, sessions,
permissions
Built in Add libraries Add libraries
ORM and migrations Built in, excellent SQLAlchemy +
Alembic
SQLAlchemy +
Alembic
1 / 20
Decision: Django LTS + DRF. A ticketing system is mostly relational data, permissions,
workflows and an admin back office, which is exactly what Django bundles. FastAPI's
async advantage matters little here. Always run on a currently supported LTS and plan to
hop LTS-to-LTS.
2.2 Frontend
Decision: start with Django templates + HTMX for 80% of screens, keep the REST API
clean and versioned, and add a small React island only for the Kanban board and rich-text
editor. This keeps the team to one primary language and avoids a full SPA toolchain to
maintain for 15 years. If you already have React developers and want a full SPA, it is a valid
choice; the API-first design supports it.
Criterion Django + DRF FastAPI Flask
Admin interface Built in (large time
saver)
None Third-party
LTS releases Yes (about 3 years
each)
No No
Backward-compat
culture
Very strong,
documented
deprecation cycle
Younger, faster-
moving
Stable but
minimal
Background jobs Celery (mature) Celery/ARQ Celery
Fit for a 10–15 year
CRUD-heavy,
permission-heavy
business app
Best Good for APIs,
more assembly
Needs most
assembly
Option Complexity Long-term risk Fit
Django templates +
HTMX + Alpine.js
Low Very low (tiny libraries,
plain HTML)
Excellent for lists, forms,
detail pages, dashboards
React Medium–
high
Medium (ecosystem
churn, build tooling)
Best for drag-and-drop
boards, rich editors
Vue Medium Medium Good, smaller ecosystem
Angular High Medium (major-
version migrations)
Heavy for this need
2 / 20
2.3 Database
Decision: PostgreSQL. Annual major releases, 5-year support per major, a neutral
governance model, and features this app benefits from (partial indexes, JSONB for
custom fields, built-in full-text search, partitioning, row-level security).
2.4 Supporting components: mandatory, optional, later
PostgreSQL MySQL MariaDB
Licence PostgreSQL (permissive) GPL, Oracle-
owned
GPL
Partitioning, JSONB, full-
text, CTEs
Excellent Adequate Adequate
Row-level security Yes No No
Django feature support Best (full-text, JSON,
constraints, exclusion)
Good Good
Component Choice Status
Web server Nginx Mandatory
App server Gunicorn Mandatory
Background
jobs
Celery Mandatory (email, SLA timers,
exports)
Broker/cache Redis (Valkey is a compatible fork if
licensing concerns you)
Mandatory for Celery; caching
optional at first
Containers Docker + Compose Mandatory
Auth Django auth + optional SSO via
OIDC/SAML library
Mandatory; Keycloak only if you
need a central identity provider
File storage Local disk or NFS volume Start here; MinIO/S3-compatible
later, behind django-storages
Search PostgreSQL full-text Start here; OpenSearch only past
several million tickets with heavy
search
Monitoring Prometheus + Grafana, Sentry (self-
hosted) optional
Optional at small scale
3 / 20
Modular monolith vs microservices: Microservices add network failure modes,
distributed transactions and operations overhead that a team of 3–5 cannot justify. Use
strict module boundaries inside one deployable. Because modules talk only through
service functions and domain events, any module (notifications, reporting) can later be
extracted if scale demands.
3. Architecture
User (browser)
│ HTTPS
▼
Nginx (TLS, static files, rate limiting, gzip)
│
▼
Gunicorn → Django app (modular monolith)
│ ├─ API layer (DRF views, serializers, permissions)
│ ├─ Service layer (business rules, workflow engine, SLA engine)
│ └─ Data layer (Django ORM, repositories where needed)
│
├──► PostgreSQL (primary data, audit, history)
├──► Redis ──► Celery workers ──► SMTP (email), exports, SLA timers
├──► File storage (attachments, virus-scan before release)
└──► Prometheus / Grafana / log files
Backups: nightly pg_
dump + WAL archiving (pgBackRest or WAL-G) → encrypted
copy off-site
Request flow example (create ticket): browser → Nginx → Gunicorn → permission check
→ TicketService.create() opens a transaction, writes the ticket, history and audit
rows, evaluates assignment rules, computes SLA due dates, then commits and enqueues
Component Choice Status
Logging JSON logs to files; Loki later Optional
API docs drf-spectacular (OpenAPI/Swagger) Mandatory, free
Testing pytest, pytest-django, factory_
boy Mandatory
CI/CD GitHub Actions or self-hosted
GitLab CI
Mandatory
Kubernetes Not used Only if you outgrow a few hosts
Microservices Not used See below
4 / 20
a notification task. The user gets a response immediately; Celery sends the email
afterwards.
Key design rules for longevity
Views are thin; all business rules live in the service layer.
Modules do not import each other's models directly; they call each other's services.
Cross-module reactions use internal domain events (for example
ticket
_
status
_
changed), so notification and SLA code never clutter ticket code.
Every external integration (email, storage, SSO) sits behind an interface so it can be
replaced.
The REST API is versioned from day one ( /api/v1/).
4. Project Structure
ticketing_
system/
├── backend/
│ ├── config/ # settings split: base / dev / prod, urls,
celery, wsgi
│ ├── apps/
│ │ ├── accounts/ # users, roles, permissions, SSO
│ │ ├── organization/ # departments, teams
│ │ ├── projects/
│ │ ├── tickets/ # models, services, selectors, api, admin
│ │ ├── workflows/ # definitions, transitions, rule engine
│ │ ├── sla/ # policies, calendars, timers, breaches
│ │ ├── notifications/
│ │ ├── reporting/ # read-only queries, exports
│ │ └── audit/ # append-only log
│ ├── common/ # base models, pagination, exceptions, utils
│ ├── integrations/ # email, storage, sso adapters
│ ├── tests/ # unit, integration, permission, load
│ └── manage.py
├── frontend/ # templates, static, HTMX partials; optional
React islands
├── infrastructure/
│ ├── docker/ nginx/ monitoring/ backup/
├── documentation/ # ADRs (architecture decision records),
runbooks
├── scripts/
├──
.github/workflows/ # CI
├── docker-compose.yml
└── README.md
5 / 20
Improvements over the sketch you gave: each app has services.py (writes),
selectors.py (reads) and api/; an integrations/ adapter folder isolates replaceable
parts; and an ADR folder in documentation records why every major choice was made.
5. Security Architecture
Area Approach
Passwords Argon2 hasher, Django password validators,
lockout after repeated failures
Sessions vs JWT Server-side sessions with secure, HttpOnly,
SameSite cookies for the web UI; short-lived
tokens only for API clients. Sessions are simpler to
revoke.
RBAC Roles map to Django groups and permissions;
object-level checks via django-guardian or a
custom policy layer
CSRF / XSS / SQLi Django CSRF middleware, auto-escaping
templates, sanitise rich text (nh3/bleach), ORM
parameterised queries only, strict Content-
Security-Policy
Rate limiting Nginx limit
_
req plus DRF throttling on login,
reset and API
File uploads Extension and MIME allow-list, size limit, random
storage names, served via authenticated download
view, optional ClamAV scan
Password reset Single-use signed tokens, short expiry, no account
enumeration
HTTPS Let's Encrypt (free), HSTS
Secrets Environment variables or Docker secrets; never in
git; rotate on staff changes
DB access App role with least privilege, DB not exposed
publicly, TLS between app and DB
Audit Append-only table; the application DB role has
INSERT and SELECT but no UPDATE or DELETE
6 / 20
Department and project isolation: every ticket carries department
_
id and project
_
id.
All reads go through a single TicketQuerySet.visible
_
to(user) method that filters by
the user's memberships and role. Never write ad hoc filters in views. For defence in depth,
PostgreSQL row-level security can enforce the same rule at the database layer.
Permission tests must assert that user A can never see department B's tickets.
6. Performance and Scalability
Do not build the later stages up front. Add them when monitoring shows the trigger (for
example p95 query time over 300 ms, or dashboard load over 2 s). Always use keyset or
capped offset pagination, never unbounded list queries, and avoid N+1 queries with
select
_
related/ prefetch
_
related.
7. Deployment
Option A: Self-hosted on your own server
Ubuntu LTS server, Docker Compose stack (nginx, web, worker, beat, postgres, redis).
Area Approach
Backups Encrypted at rest (age/GPG), restore-tested
quarterly
Stage Users / Tickets What you need
Small 25 / 50k One server, one Postgres, indexes on foreign keys
and status/assignee/created, pagination
Medium 100 / 500k Redis caching for dashboards, Celery for all
emails/exports, PgBouncer, tuned Postgres
memory, proper slow-query logging
Large 500 / 5M Separate DB host, 2+ app instances behind Nginx,
materialised/summary tables for reports,
attachments to MinIO/S3-compatible storage, read
replica for reporting
Enterprise 2,000 / 20M Partition ticket
_
history, audit
_
logs,
notifications by month; archive closed tickets
older than N years; OpenSearch if search latency
demands; HA Postgres (Patroni)
7 / 20
Starting spec for up to ~100 users: 4 vCPU, 16 GB RAM, 200 GB SSD (RAID 1), UPS, a
second disk or NAS for backups.
Maintenance: monthly OS patching, quarterly restore test, UPS and power are on you.
Weakness: a single machine is a single point of failure, and office power/internet is
often the weakest link.
Option B: Low-cost cloud VPS
I have not pulled live price sheets for these providers in this document, so the hosting
figures in section 12 are planning estimates, not quotes. Verify on each provider's site.
Best value for most Indian organisations: a mid-sized VPS in an Indian region
(DigitalOcean Bangalore or AWS Mumbai) for latency and data-residency comfort, with
off-site encrypted backups. Hetzner is cheaper if latency and data location are
acceptable.
Local to production: Docker images built in CI → pushed to a registry → docker compose
pull && up -d on the server, with migrations run as a release step. Keep dev, staging and
production identical in container layout.
Provider Strengths Watch-outs
Hetzner Lowest price per resource, EU/US
regions
No Indian region; latency from India is
higher; support is lean
DigitalOcean Simple, managed DB option,
Bangalore region
Costs more than Hetzner; managed
DB adds cost
AWS
(Mumbai)
Reliability, Indian region, many
services
Complex billing; costs creep
Azure (India) Good if you are a Microsoft shop Same complexity
8 / 20
8. Database Design (PostgreSQL)
8.1 Entity relationships
departments 1---< teams 1---< team
_
members >--- users >---< user
_
roles >---
roles >---< role
_permissions >--- permissions
projects 1---< tickets >--- ticket
_
statuses / ticket
_priorities /
ticket
_
categories
tickets 1---< ticket
_
comments, ticket
_
attachments, ticket
_
history,
ticket
_
assignments, ticket
_
links
tickets >--- users (requester
_
id, assignee
_
id) tickets >--- departments
workflow
_
definitions 1---< workflow
_
transitions (projects/categories point
to a workflow)
sla
_policies 1---< sla
_
targets (per priority) tickets 1---< sla
_
timers 1--
-< sla
_
violations
users 1---< notifications every write path -> audit
_
logs
8.2 Core tables
All tables have id (bigint identity primary key) and created
_
at/ updated
_
at
(timestamptz) unless noted. Store all timestamps as timestamptz in UTC.
Table Key columns and types Constraints Indexes (and why)
users email citext, full
_
name
varchar(150), password
varchar(128), is
_
active
bool, department
_
id FK,
last
_
login timestamptz
unique(email) unique email (login
lookup);
(department
_
id) for
department filtering
roles name varchar(50),
is
_
system bool
unique(name) unique name
permissions codename varchar(100),
description
unique(codename) unique codename
departments name, code, parent
_
id
FK self, is
_
active
unique(code) unique code
teams name, department
_
id FK,
lead
_
id FK users
unique(department
_
id,
name)
(department
_
id)
projects key varchar(10), name,
department
_
id FK,
workflow
_
id FK,
is
_
archived
unique(key) unique key (ticket ID
prefix)
9 / 20
Table Key columns and types Constraints Indexes (and why)
ticket
_
statuses name, category
enum(open, active,
pending, done),
order
_
no, is
_
terminal
unique(name) none (small table)
ticket
_priorities name, rank smallint unique(name) none
ticket
_
categories name, parent
_
id FK self unique(parent
_
id, name) (parent
_
id)
tickets project
_
id FK, number
int, title varchar(255),
description text,
category_
id FK,
priority_
id FK, status
_
id
FK, requester
_
id FK,
assignee
_
id FK null,
department
_
id FK,
due
_
at,
first
_
response
_
at,
resolved
_
at, closed
_
at,
is
_
archived,
custom
_
fields jsonb,
search
_
vector tsvector
unique(project
_
id,
number);
check(resolved
_
at >=
created
_
at)
(assignee
_
id, status
_
id)
agent queue;
(requester
_
id) my
tickets;
(department
_
id,
status
_
id, created
_
at
DESC) department
lists; partial index on
(due
_
at) where status
is not terminal for
overdue scans;
GIN(search
_
vector)
full-text; (created
_
at)
reports
ticket
_
comments ticket
_
id FK, author
_
id
FK, body text, is
_
internal
bool
(ticket
_
id, created
_
at)
thread load
ticket
_
attachments ticket
_
id FK,
comment
_
id FK null,
file
_
key, original
_
name,
size
_
bytes, mime
_
type,
sha256, uploaded
_
by FK
check(size
_
bytes > 0) (ticket
_
id)
ticket
_
history ticket
_
id FK, actor
_
id FK,
field varchar(50),
old
_
value text,
new
_
value text,
changed
_
at
append-only (ticket
_
id, changed
_
at);
partition by month at
scale
ticket
_
assignments ticket
_
id FK, assignee
_
id
FK, assigned
_
by FK,
assigned
_
at,
unassigned
_
at
(ticket
_
id);
(assignee
_
id,
unassigned
_
at)
ticket
_
links from
_
ticket
_
id,
to
_
ticket
_
id, link
_
type
enum
unique(from, to, type);
check(from <> to)
(to
_
ticket
_
id) reverse
lookup
workflow
_
definitions name, version, is
_
active unique(name, version)
10 / 20
The display ID is PROJECT
_
KEY-number, for example IT-1042. Generate number per
project inside the creation transaction using a per-project counter row with SELECT ...
FOR UPDATE, which avoids gaps and races.
8.3 Example queries
-- Agent queue: my open tickets, highest priority first
SELECT t.id, t.title, p.rank, t.due
_
at
FROM tickets t
JOIN ticket
_priorities p ON p.id = t.priority_
id
JOIN ticket
_
statuses s ON s.id = t.status
_
id
WHERE t.assignee
_
id = :uid AND NOT s.is
_
terminal
ORDER BY p.rank DESC, t.due
_
at NULLS LAST
LIMIT 50;
-- Overdue tickets
SELECT t.id FROM tickets t JOIN ticket
_
statuses s ON s.id = t.status
_
id
Table Key columns and types Constraints Indexes (and why)
workflow
_
transitions workflow
_
id FK,
from
_
status
_
id,
to
_
status
_
id,
required
_
role
_
id null,
requires
_
approval bool,
requires
_
comment bool
unique(workflow
_
id, from,
to)
(workflow
_
id,
from
_
status
_
id) valid-
moves lookup
sla
_policies name, priority_
id FK,
response
_
minutes,
resolution
_
minutes,
calendar
_
id FK
unique(name, priority_
id)
business
_
calendars /
holidays
working hours per
weekday, timezone;
holidays(calendar
_
id,
date)
unique(calendar
_
id, date)
sla
_
violations ticket
_
id FK, policy_
id
FK, kind enum(response,
resolution), due
_
at,
breached
_
at
unique(ticket
_
id, kind) (breached
_
at)
reporting
notifications user
_
id FK, ticket
_
id FK
null, type, body, is
_
read,
created
_
at
(user
_
id, is
_
read,
created
_
at DESC) for
the bell icon
audit
_
logs actor
_
id, action,
entity_
type, entity_
id,
before jsonb, after jsonb,
ip_
address, occurred
_
at
append-only; no UPDATE
or DELETE grant
(entity_
type, entity_
id,
occurred
_
at); (actor
_
id,
occurred
_
at); partition
by month
11 / 20
WHERE NOT s.is
_
terminal AND t.due
_
at < now();
-- Tickets created per month with average resolution hours
SELECT date
_
trunc('month'
, created
_
at) AS month, count(*),
avg(extract(epoch FROM (resolved
_
at - created
_
at))/3600) AS avg_
hours
FROM tickets WHERE created
_
at >= :from GROUP BY 1 ORDER BY 1;
-- Full-text search
SELECT id, title FROM tickets
WHERE search
_
vector @@ websearch
_
to
_
tsquery('english'
, :q)
ORDER BY ts
_
rank(search
_
vector, websearch
_
to
_
tsquery('english'
, :q)) DESC
LIMIT 25;
8.4 Data retention and operations
Backups: nightly base backup plus continuous WAL archiving gives point-in-time
recovery. Test restores quarterly.
Retention: archive tickets closed more than N years ago (set by policy) to an archive
table or cold storage; keep audit logs per your compliance rule.
Pooling: add PgBouncer in transaction mode once you pass roughly 100 concurrent
users.
High availability: single primary with a streaming replica first; Patroni only at the
Enterprise stage.
Use Django migrations only. Make migrations backward compatible (add column,
backfill, switch code, then drop) so deployments can roll back.
9. Workflow, SLA and Notification Design
9.1 Configurable workflows without hardcoding
Store the workflow as data: statuses, allowed transitions, and per-transition rules
(required role, required fields, approval needed, auto-actions). A single
WorkflowService.transition(ticket, to
_
status, actor) checks the transition table,
applies guards, writes history and audit rows in one transaction, and emits an event.
Assignment and escalation rules are rows of (condition JSON, action JSON, order),
evaluated in order. Version workflows so tickets in flight keep the version they started on.
Resist building a general scripting engine: a small set of conditions (category, priority,
department, keyword) and actions (assign to team, set priority, notify, escalate) covers
nearly every real case.
12 / 20
9.2 SLA calculation
1. On creation, and on priority change, look up the policy for the priority.
2. Compute the due time by adding the target minutes only across business hours,
skipping non-working hours and holidays from the ticket's calendar and timezone.
3. Store due
_
at per timer (response and resolution).
4. Pause the resolution clock while the status category is pending (waiting on the
requester); record pause and resume timestamps so remaining time is exact.
5. A Celery beat job runs every minute: timers past 75% fire warnings; timers past 100%
write an sla
_
violations row and trigger escalation rules.
6. Reports read stored timers and never recompute history, so changing a policy later
does not rewrite the past.
9.3 Notifications
Domain event, then notification rule, then an in-app row immediately plus an email task on
Celery via SMTP. Offer per-user digests for noisy events and user preferences, retry with
backoff, and never send email inside the web request.
10. Roles and Authorization
Permissions are fine-grained codenames ( ticket.assign, ticket.delete,
report.view) attached to roles. Roles are attached to users per scope (department or
project), which is what makes isolation work. Dashboards are role-aware views over the
same read-only selectors.
Role Scope of power
Super Administrator Everything, including system settings and audit
access
Administrator Users, workflows, SLA, categories; cannot edit or
delete audit records (nobody can)
Manager Department-wide view, reports, reassignment
Team Lead Team queue, assign within team
Agent Work assigned or team tickets, comment, resolve
Employee / Requester Create and view own tickets
Read-only View permitted scope only
13 / 20
11. Testing Strategy
12. Cost Analysis
12.1 Pricing sources and limits (read first)
Jira Cloud list prices come from Atlassian's pages and Atlassian Community's 2026
pricing guide: at about 100 users, Standard is roughly $9.05 and Premium roughly
$18.30 per user per month. Other Atlassian pages showed different figures for other
tiers (for example $14.54 for Premium at a smaller tier, and an older page showing $7.16
and $12.48). Atlassian says pricing is progressive and varies by user count and billing
cycle, and I could not extract the full official tier table.
My planning assumption: Standard $9 and Premium $18 per user per month, held flat
at every size. Real volume discounts at 250 and 500 users would lower Jira's bill, so
treat those rows as upper bounds. Please confirm with Atlassian's calculator before
deciding. Marketplace apps, Atlassian Guard and Confluence are extra and excluded.
Jira Free covers up to 10 users, so at 10 users Jira can cost nothing, with limits on
storage, automation and support.
Type Tools Focus
Unit pytest, factory_
boy Services, SLA calendar maths,
workflow guards
Integration / DB pytest-django, real PostgreSQL in
CI
Migrations, constraints,
transactions
API DRF test client, schemathesis
against OpenAPI
Contracts and status codes
Permission Parametrised matrix tests Role x action x scope; cross-
department leak tests
Security bandit, pip-audit, OWASP ZAP Static scan, dependency CVEs,
dynamic scan
Load /
performance
Locust or k6 Seed 5M tickets, check p95 latency
Regression Full suite on every merge Aim for 80%+ coverage on services
UAT Staging with real users, scripted
scenarios
Sign-off per phase
14 / 20
Exchange rate: about ₹95 per USD (recent mid-market quotes ranged from about
₹93.5 to ₹95.3). GST (18% on SaaS in India, usually claimable as input credit for
registered businesses) is excluded.
Custom build costs are my estimates, not quotes, and depend heavily on your salary
levels. 1 lakh = 100,000; 100 lakh = 1 crore.
12.2 Custom application expenses
One-time development (about 9 months): 3 engineers (2 backend/full-stack, 1 frontend)
plus a half-time QA/DevOps person at about ₹1.5 lakh per person-month loaded gives
about ₹50 lakh (about $52,600). Add about ₹10 lakh for scale hardening if you target
250+ users.
Hosting figures are planning estimates; I did not pull live price sheets from the hosting
providers.
Recurring people cost (the real expense): maintenance and support at 0.5 FTE up to 50
users (about ₹9 lakh/yr), 0.75 FTE at 100 users (about ₹13.5 lakh), 1 FTE at 250 (about ₹18
lakh), 1.5 FTE at 500 (about ₹27 lakh).
Hidden expenses: security audits and pen tests (₹1 to 3 lakh/yr), framework LTS
migrations every 2 to 3 years (one to two engineer-months), staff turnover and
knowledge loss, feature requests, on-call burden, user training, and the opportunity cost
Item Scenario A: existing
hardware
Scenario B:
affordable VPS
Scenario C: redundant
production
Server / VPS ₹0 extra (power and
ISP about ₹6k/yr)
₹3,000 to
5,000/mo
₹25,000 to 40,000/mo (2
app hosts, DB primary +
replica, load balancer)
Database hosting Same host Same VPS Included above
Storage and
backups
NAS + off-site copy
about ₹15k/yr
About
₹1,000/mo
₹3,000 to 5,000/mo
Domain ₹1,000/yr ₹1,000/yr ₹1,000/yr
SSL ₹0 (Let's Encrypt) ₹0 ₹0
Email delivery ₹0 (own SMTP) ₹500 to
2,000/mo
₹2,000 to 5,000/mo
Monitoring ₹0 (self-hosted) ₹0 ₹0 to 2,000/mo
Infrastructure
per year
about ₹20k about ₹1 lakh about ₹4 to 7 lakh
15 / 20
of building rather than using.
12.3 Jira vs the custom application
Custom annual run cost = infrastructure + maintenance, using Scenario B up to 100 users
and Scenario C beyond. Custom five-year cost = development + 5 years of run cost.
Annual and five-year columns are in ₹ lakh.
USD reference at ₹95 per dollar: Jira Standard at 100 users is about $900/month
($10,800/year, $54,000 over five years). The custom app's five-year cost is about $129,000
at 100 users, $179,000 at 250 users and $242,000 at 500 users.
Five-year savings from building (positive = custom is cheaper), ₹ lakh:
What this means
Below about 100 users, buying Jira (or using its free plan) is far cheaper than building.
The licence fee you avoid is small compared with developer salaries.
Against Jira Premium, a custom build breaks even at roughly 120 to 150 users. Against
Standard, at roughly 400 users.
Users Jira
Standard /
month (₹)
Jira
Premium /
month (₹)
Custom
run /
month (₹)
Std
annual
Prem
annual
Custom
annual
Std 5-
yr
Prem
5-yr
Custom
5-yr
10 8,550 17,100 81,700 1.03 2.05 9.8 5.13 10.26 99
25 21,375 42,750 81,700 2.57 5.13 9.8 12.83 25.65 99
50 42,750 85,500 81,700 5.13 10.26 9.8 25.65 51.3 99
100 85,500 171,000 120,800 10.26 20.52 14.5 51.3 102.6 122.5
250 213,750 427,500 183,300 25.65 51.3 22 128.3 256.5 170
500 427,500 855,000 283,300 51.3 102.6 34 256.5 513 230
Users vs Jira Standard vs Jira Premium
10 -93.9 -88.7
25 -86.2 -73.4
50 -73.4 -47.7
100 -71.2 -19.9
250 -41.7 +86.5
500 +26.5 +283
16 / 20
These totals ignore inflation, salary growth and discounting, and assume the build is
delivered on time. Overruns of 30 to 50% on development are common.
The picture improves for building if you already have idle developers, must keep data
on your own servers, or need workflows Jira cannot do cheaply.
Cheapest credible route for small teams: Jira Free (10 users or fewer) or a self-hosted
open-source tool with light customisation, which can cost roughly ₹5 to 15 lakh over
five years versus ₹99 lakh for a custom build (my estimate).
13. Long-Term Maintenance Strategy
Topic Practice
Dependencies Pin versions with hashes (pip-tools or uv lockfile),
keep dependencies few, review
Dependabot/Renovate PRs weekly
Framework upgrades Move LTS to LTS; fix deprecation warnings
continuously by running tests with warnings as
errors
Database upgrades Upgrade PostgreSQL majors before end of support
using pg_
upgrade, rehearsed on staging
Testing CI gate on every merge; upgrades are only safe
because tests exist
API stability Versioned /api/v1/; add fields, never change
meaning; deprecate for at least 12 months
Migrations Backward compatible, expand-then-contract
pattern
Security pip-audit and container image scanning in CI;
monthly OS patch window; emergency patch
process
Documentation ADRs for decisions, runbooks for restore, upgrade
and incident response, onboarding guide
Disaster recovery Written RPO/RTO targets (for example 15 minutes /
4 hours), annual full-restore drill
Replacing a component Adapters isolate email, storage, auth, search and
broker; replacing one means writing a new adapter,
not rewriting the app
17 / 20
No technology here is guaranteed to last 15 years unchanged. The strategy is continuous
small upgrades rather than periodic rewrites.
14. Development Roadmap
Topic Practice
Vendor lock-in Standard SQL, S3-compatible storage API, SMTP,
OIDC/SAML, OpenAPI, Docker; no proprietary
services
Phase Objectives and
key work
Main
technologies
Output Testing
requirement
1. Architecture
and selection
Confirm build-
vs-adopt, scope,
stack, ADRs
Documents Signed-off
architecture
Review only
2. Environment
and
infrastructure
Repo, Docker
Compose, CI,
settings split,
linting
Docker,
GitHub
Actions, pytest
One-command
dev
environment
CI runs green
3. Database
design
Core models,
migrations,
constraints,
seed data
Django ORM,
PostgreSQL
Schema and ER
diagram
Constraint and
migration tests
4. Auth and
users
Login, reset,
roles, scopes,
optional SSO
Django auth,
OIDC
RBAC working Permission
matrix tests
5. Ticket CRUD
and assignment
Create, update,
archive, search,
filters,
numbering
DRF, HTMX Usable core
tracker
Service and API
tests
6. Workflow
management
Workflow tables,
transition
engine, admin UI
Services,
Django admin
Configurable
statuses and
rules
Transition
guard tests
7. Comments
and
attachments
Threads,
mentions,
uploads,
validation
Storage
adapter
Collaboration
features
Upload security
tests
18 / 20
Each phase depends on the one before it; phases 7 to 9 can overlap with two developers.
A realistic total is 8 to 10 months for a small team. I will expand each phase with exact files
and implementation steps once the architecture is approved.
15. Risks and Trade-offs
Cost risk: at small scale, building costs several times more than buying or adopting.
This is the biggest threat to your goal of minimum recurring cost.
Key-person risk: a custom app depends on the people who understand it;
documentation and tests are the mitigation.
Phase Objectives and
key work
Main
technologies
Output Testing
requirement
8. Notifications Events, in-app,
SMTP,
preferences
Celery, Redis Alerts working Task and retry
tests
9. SLA
management
Calendars,
timers, pause,
breaches,
escalation
Celery beat SLA tracking Calendar maths
tests including
holidays
10. Dashboards
and reports
Role
dashboards,
CSV and Excel
export
openpyxl,
selectors
Reports Query-count
and accuracy
tests
11. Security and
audit
Audit log, rate
limits, CSP,
hardening
Nginx, bandit Hardened app Security scans,
pen test
12. Testing and
performance
Load test at
target scale,
tuning
Locust or k6 Performance
report
p95 targets
met
13. Docker
deployment
Production
images,
backups, restore
scripts
Compose,
pgBackRest
Reproducible
deploy
Restore drill
14. Production
and monitoring
Go-live,
dashboards,
alerts, runbooks
Prometheus,
Grafana
Live system UAT sign-off
19 / 20
Scope creep: Jira-class parity (boards, roadmaps, marketplace) is years of work, so
define an explicit MVP.
Security ownership: you carry patching and incident response yourselves.
Technology drift: Redis licensing has changed in recent years (Valkey exists as a
fork); keeping the broker behind an adapter limits exposure.
16. Next Steps
Please answer the four questions in section 1. Once the architecture is agreed, I will write
the detailed schema as Django models and migrations, starting with Phases 2 to 4. I will
not generate application code until you approve this design.
20 / 20