---
title: Programmatic Bootstrap System Robot
authors:
  - "@Marcusk19"
reviewers:
  - TBD
approvers:
  - TBD
creation-date: 2026-11-03
last-updated: 2026-12-04
status: provisional
see-also:
  - "https://issues.redhat.com/browse/PROJQUAY-12058" # GA tracker
  - "https://issues.redhat.com/browse/PROJQUAY-10436" # Tech Preview (3.18)
  - "https://issues.redhat.com/browse/PROJQUAY-12441" # owner has no User row under external auth
  - "https://issues.redhat.com/browse/PROJQUAY-9856" # backend epic; audit-event acceptance criteria
  - "https://github.com/quay/enhancements/pull/45" # robot API tokens and federated exchange
---

# Programmatic Bootstrap System Robot

## Release Signoff Checklist

- [ ] Enhancement is `implementable`
- [ ] Design details are appropriately documented from clear requirements
- [ ] Test plan is defined
- [ ] Graduation criteria for dev preview, tech preview, GA

## Open Questions

Read the Summary first.

| #   | Question | Why it matters | Recommendation |
| --- | --- | --- | --- |
| 1   | Support MySQL? | Bootstrap needs a database lock that only PostgreSQL has. | Refuse to start on MySQL with a clear error. MySQL is out of the Quay 5.0 documentation; if upstream brings it back, add a MySQL lock first. |
| 2   | Allow the token file when several Quay machines share one database? | They are one registry with one valid token, so each machine that starts cancels the token in the others' files. | Document the file for one machine; pods on Kubernetes share the Secret. Not settled: several machines sharing one database without Kubernetes. |
| 3   | Keep the renewal call `POST /api/v1/bootstrap/renew`? | Tech Preview automation already calls it. | Keep it unchanged. |
| 4   | Add a setting to get past a clash with the robot's two reserved account names? | If an existing account holds one, Quay will not start. | No setting. Block the names at account creation, and report a clash in a pre-upgrade check. |
| 5   | Keep the `user:admin` permission in the token by default? | Without it the robot cannot create organizations. | Keep the Tech Preview default. |
| 6   | Should the robot need superuser full access to work in organizations it does not own? | Without it, automation manages only organizations the robot created and still owns, as for a human superuser. | Yes; no bootstrap-only exception. |
| 7   | Which account do the new audit events name as the actor? | Admins see this name in the audit log. | The system robot. Reviewers confirm the event names. |

## Summary

Quay is an open-source container image registry. Its programmatic bootstrap
feature, a Tech Preview in Quay 3.18, gives setup automation an admin token
when a new install starts, so nobody has to configure it by hand. Today that
token must belong to a named human administrator, so it fails on new installs
that use LDAP, OIDC or Keystone sign-in: that person has no Quay account
until they first log in (PROJQUAY-12441).

This proposal takes the feature to general availability (GA) and makes the
token belong to a built-in robot: a hidden, non-human account that only Quay
controls. Automation can then set up any new install without a person, every
token action is audit-logged, and automation still reads and renews the token
as before. The robot has a human superuser's admin rights, with a few
exceptions, and cannot sign in to the web UI or push or pull images.

A proof of concept (POC) builds everything except the organization hand-over
and the audit events, and passes Quay's wider regression tests.

## Motivation

The Tech Preview cannot graduate as it is:

- **It fails with external sign-in**: startup looks for the owner only in
  Quay's database, so new OIDC installs cannot use it.
- **The owner must be listed in `SUPER_USERS`**, even where LDAP defines
  superusers by a directory filter.
- **The token acts as a person**, with that person's name and full authority.
- **Nothing is audit-logged**, which the backend epic PROJQUAY-9856 requires.

Customers asked (PROJQUAY-10436) for setup with no UI step, no standing
admin credentials, and an unchanged file-based flow on Red Hat Enterprise
Linux. This proposal delivers the first and third (on one machine) and
narrows the second: the token is short-lived and only one is valid.

### Goals

- Remove `BOOTSTRAP_TOKEN_OWNER` and any dependency on a human identity, for
  database, LDAP, OIDC and Keystone sign-in, even before anyone logs in.
- Keep the consumer contract: a file or Kubernetes Secret holding
  `{"access_token": "..."}`, and the renewal endpoint.
- Give the bootstrap actor auditable admin authority without impersonating a
  person or loosening the rules for robots in general.
- Keep the token short-lived, single, revocable, renewable and recoverable
  across restarts.
- Upgrade from the Tech Preview with few configuration changes.

### Non-Goals

- Instance-level robots for general automation, or changes to ordinary
  robots.
- Requiring Kubernetes or workload identity federation (PROJQUAY-11090). The
  bootstrap robot is the first credential; per-workload robots come after it.
- Web UI login or image push and pull for the robot.
- A reusable framework for system accounts.

## Proposal

```mermaid
flowchart TD
    A["Quay starts with the feature on"] --> B["Quay creates the hidden system robot, if missing"]
    B --> C["Quay writes a short-lived token to the file or Secret"]
    C --> D["Automation calls the Management API as an admin"]
    D --> E{"Token near expiry?"}
    E -- yes --> F["Automation renews: Quay writes a new token and revokes the old one"]
    F --> D
    D --> G["Automation creates an organization"]
    G --> H{"Owner named?"}
    H -- yes --> I["That user owns it; the robot never joins"]
    H -- no --> J["The robot owns it until automation adds an owner and removes the robot: the hand-over"]
```

- **The system robot** is a robot account (Quay's non-human account type)
  inside a hidden namespace. Ordinary API calls and admin lists cannot see or
  manage either.
- **The token** lasts one hour by default (15 minutes to 24 hours). It works
  only on the Management API (`/api/v1`, Quay's REST API for configuring the
  registry), and only while it is the current one.
- **Its rights** are a human superuser's, under the same settings: superusers
  turned on, the token's default `super:user` scope, and superuser full
  access to act inside organizations it does not own. The table below lists
  the exceptions.
- **Organizations** are shared namespaces for repositories, teams and robots;
  their owners team holds the admins. The robot owns one it creates only until
  the hand-over.

| | Tech Preview (today) | GA |
| --- | --- | --- |
| Whose token | A configured human superuser | A built-in robot |
| Works with LDAP, OIDC or Keystone before anyone logs in | No | Yes |
| Needs a `SUPER_USERS` entry | Yes | No |
| Audit events | None | Yes |
| Token destination and renewal | File or Secret; `POST /api/v1/bootstrap/renew` | Unchanged |

**What the robot can and cannot do.**

| The robot can | The robot cannot |
| --- | --- |
| Use the Management API as a superuser | Sign in to the web UI, or push or pull images |
| Create organizations, their robots and tokens, OAuth applications and users, and set passwords | Use any credential but its current bootstrap token |
| Renew its own token | Change, rename or delete its own account |
| List, read and delete service keys | Create, approve or update service keys, which carry instance-wide signing trust |
| Own an organization it created, until removed | Take over an existing organization, join other teams, or hold repositories or repository permissions |

Human superusers, ordinary users and other robots see no change.

### User Stories

#### Story 1: new install with OIDC sign-in

An administrator installs Quay with OIDC sign-in and turns the feature on.
Nobody has logged in. Quay creates the robot and writes a one-hour token to
the token file. An automation job reads it, creates organizations and their
robots, links each owners team to a directory group, renews the token, and
removes the robot from each owners team. No person's account is involved.

#### Story 2: Kubernetes with the Quay Operator

The Quay Operator tells Quay to write the token into a Secret and mounts it,
as today. Quay rewrites the Secret on each renewal; if a write fails, the old
token stays valid and the next attempt retries. The Operator no longer
requires `BOOTSTRAP_TOKEN_OWNER`.

#### Story 3: upgrade from the 3.18 Tech Preview

Quay logs that `BOOTSTRAP_TOKEN_OWNER` is now ignored, writes the robot's
token to the same file or Secret, and only then deletes the old token.
Automation that created robots under the admin's personal account
(`PUT /api/v1/user/robots/<name>`) now gets 403, because the robot has no
personal account; it creates organization robots instead.

#### Story 4: turning the feature off

Quay revokes every bootstrap token, clears the file or Secret, removes the
robot from every team, and disables the robot, keeping it and its token
history for the audit trail. Turning the feature back on reuses the robot
with a new token; team memberships are not restored.

### Implementation Details/Notes/Constraints

**Identity.** Quay reserves the namespace `quay-bootstrap-system` and the
robot `quay-bootstrap-system+bootstrap`, and marks them as system accounts in
a new database column; the code checks the mark, not the name. Bootstrap runs
at every start, so an existing registry may already use a reserved name.
Startup then stops with a clear error. Rather than an override setting (Open
Question 4), GA blocks the names at account creation and adds a pre-upgrade
check.

**The token and its states.** Each token is a robot API token
(PROJQUAY-11090). Each renewal issues the next generation.

```mermaid
stateDiagram-v2
    [*] --> pending: issued at start or renewal
    pending --> current: written to the destination, then promoted
    current --> revoked: next token promoted, or feature off
    pending --> revoked: destination holds another token, or feature off
    revoked --> [*]
```

Three rules hold: only one token is current; a token becomes valid only after
it is written; a revoked token never comes back. A failed write or a race can
leave extra `pending` tokens, which cannot authenticate; the next start
promotes the one the destination holds and revokes the rest.

**Startup and renewal.** Quay takes a database lock so that one process
issues tokens at a time, and issues a new token only if the destination does
not already hold the unexpired current one. An expired token renews only
from the same machine, which nginx, the web server in front of Quay, marks on
the request.

**Configuration.** `BOOTSTRAP_TOKEN_OWNER` is ignored for one release, then
removed. `BOOTSTRAP_TOKEN_EXPIRATION` is bounded to 900 to 86400 seconds.
Other settings are unchanged.

**Authentication and authorization.** The current bootstrap token on the
Management API is the robot's only way in; every other credential is refused
for system accounts, registry login included. Existing superuser checks
recognise the robot without a `SUPER_USERS` entry. Methods that act on the
caller's own account, and the denials above, are refused before they run,
and the published list of refused methods is generated from the same code.
Inside organizations it does not own, the robot needs superuser full access,
like the Tech Preview's human superuser (Open Question 6).

**Organizations the robot creates.** GA adds an optional `owner` field to
organization creation. With it, that user owns the organization and the robot
never joins. Without it, the robot owns it and sets up its robots, so a new
install needs no full access; automation then adds a person or directory
group as owner and removes the robot. Until then the robot appears in a
startup report and a metric.

**An organization left with no owner.** Nobody can delete the system accounts
through the API. Turning the feature off removes the robot from every team,
so an organization the robot alone owned keeps an empty owners team. A human
superuser can recover it with the existing take-ownership call, or delete it.
When the feature is turned off, Quay logs a warning naming each organization
left with no admin, meaning no member on any team with the admin role. Admin
rights come from a team's role, not its name, so an organization whose owners
team empties but that still has another admin team is not named. Without the
warning nothing tells the admin: the startup report lists only organizations
the robot still belongs to.

**Audit events (Open Question 7).** The robot is the actor of every bootstrap
event, as its API actions already are. New event types cover token creation,
renewal and revocation (PROJQUAY-9856), failed writes, and turning the robot
on and off.

**Not built in the POC.** The organization `owner` field and hand-over; audit
events and operational signals; blocking reserved names; a database rule for a
single current token; the Operator change and documentation.

### Risks and Mitigations

**Security review.** The Quay security contact reviews the feature switch as
the root of trust, local-only renewal of expired tokens, access to the file or
Secret, rotation races, partial failures between database and Secret, refused
registry login, deactivation and audit integrity. The documentation must say
that reading the file or Secret equals holding an admin credential for the
token's lifetime.

**MySQL (Open Question 1).** Bootstrap would fail on MySQL, as the Tech
Preview already would. Mitigation: refuse to start with a clear error.

**Several machines sharing one database (Open Question 2).** Separate
installs are unaffected. A "skip rotation" mode for shared databases is
rejected: the database would hold a token nobody can read.

**Accepted risks.** The token creates lasting credentials for other accounts
by design. The robot owns new organizations until the hand-over, a window the
automation controls. A new API method acting on the caller's own account
could miss the refusal; a test classifies every registered method.

## Design Details

### Test Plan

Unit and integration tests cover every rule above, and every refused method
is called with the bootstrap token. The tricky parts need more than the POC's
SQLite runs with Kubernetes faked:

- **PostgreSQL lock contention**: two connections racing through startup,
  renewal and a retry after a failed write, and two pods starting at once.
- **Real sign-in backends**: LDAP, OIDC and Keystone with no local account for
  any person.
- **Upgrade**: from a Tech Preview database with a live token; the new token is
  written before the old one is deleted.
- **Hand-over and turning off**: each organization rule, recovery of an
  organization left with no owner, and the warning.
- **Operator end to end** on a real cluster: Secret access, rollout without
  the owner key, and a failed write.

### Graduation Criteria

#### Dev Preview -> Tech Preview

Done in Quay 3.18 (PROJQUAY-10436) with the human-owner model.

#### Tech Preview -> GA

- The Open Questions are decided and recorded here.
- PROJQUAY-12441 is closed: new LDAP, OIDC and Keystone installs get a token
  with no person's account, proven against real backends.
- The Test Plan passes in CI, including the Operator test on a cluster.
- Audit events and operational signals exist and are documented.
- Documentation, the Operator change and the security review are complete.

The feature stays opt-in: GA means supported, not on by default.

#### Removing a deprecated feature flag

Announce the removal of `BOOTSTRAP_TOKEN_OWNER` in the GA release notes, and
remove it from the schema and the Operator in the next release.

### API Design

No new endpoint. `POST /api/v1/bootstrap/renew` keeps its contract (Open
Question 3): only the current token may call it, and it rotates the token and
rewrites the destination.

| Status | When |
| --- | --- |
| 200 | Rotated; the body holds no secret. |
| 401 | Not the current token, or an expired token from another machine. |
| 409 `token_rotation_superseded` | Another renewal already rotated it; re-read the destination. |
| 500 `token_rotation_failed` | The write failed. |

For the bootstrap token only: `POST /api/v1/organization/` accepts an
optional `owner`; the owners-team member delete can remove the robot once
another owner exists; refused methods answer 401 or 403. Scopes are
unchanged; `user:admin` stays in the default because organization creation
needs it (Open Question 5).

### Upgrade / Downgrade Strategy

Upgrade needs no configuration change, except: several pods using the token
file move to the Secret; automation that created personal robots creates
organization robots; a client holding the old token gets 401 once and
re-reads the destination. Clients that treat the token as opaque are
unaffected by its new format. Downgrade to the Tech Preview is unsupported.

### Version Skew Strategy

During a rolling upgrade, an old pod that restarts may write a human-owned
token again; the next new-pod start or renewal replaces it. All pods take the
same lock, so this settles once the last old pod is gone; bootstrap calls may
get 401 meanwhile and must re-read the destination. A Tech Preview Operator
still sends `BOOTSTRAP_TOKEN_OWNER`, which GA ignores; a GA Operator keeps
requiring it for Tech Preview Quay versions.

## Drawbacks

- A special system account type in the identity model, with exact-account
  exceptions in sign-in, permission and visibility code to maintain.
- A second privileged account type next to human superusers, with its own
  denial list.
- The lock is held while the Secret is written, so a slow Kubernetes API
  delays other bootstrap work.

## Alternatives

| Alternative | Why not |
| --- | --- |
| Look the human owner up in LDAP or Keystone at startup | OIDC still needs a first login, and the token still acts as a person. |
| A dedicated local service user | A second privileged user type to hide; robots are already Quay's machine accounts. |
| A separate system-account table | Cleanest, but touches sign-in, permissions, audit and tokens throughout. |
| A federation binding instead of a stored token | Does not work outside Kubernetes. |
| A built-in admin with a first-start password | A shared long-lived password. |
| Always require a named organization owner | Fails on a new OIDC install, where nobody exists before first login. |
| Delete the robot after bootstrap | Ends renewal, and loses the token history. |

## Infrastructure Needed

- A Jira key for the implementation pull requests (PROJQUAY-12058 or a story
  under it).
- A documentation issue for the GA documentation.
