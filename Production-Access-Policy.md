# Production Access Policy

Related: US 5.5, #214, #75 (item 3). Setup steps: "Production database roles" in backend/README.md.

## Purpose
Production holds real client data. Only the named people below can reach it.
Developers work on the code with local Docker and fake data, and never need production access.

## What counts as production access
| Access | Why it matters |
|---|---|
| Postgres superuser (`operon_user`, `POSTGRES_PASSWORD`) | Can do anything, including create the other roles |
| `operon_migrator` password | Creates, alters and drops tables |
| `operon_app` password | Used only by the backend. No person logs in with it |
| `operon_support` password | Reads data (not stored credentials) to investigate a problem |
| Shell / `docker` access on the production server | Counts as superuser: `psql` inside the postgres container asks for no password |
| The server's `.env` file | Contains all the passwords above |

## Who has access
| Person | Role in team | Server shell | Superuser | Migrator | Support |
|---|---|---|---|---|---|
| <Agency owner name> | Owner, approves access | yes | yes | – | – |
| <Name> | Deployment lead | yes | yes | yes | yes |
| <Name> | Backup / support | – | – | – | yes |

No one else has access. Keep the list as short as possible (2–3 people).

## How access is granted
1. The person opens a GitHub issue labelled `access-request` saying which access, why, and for how long.
2. The agency owner approves it in the issue. Nobody approves their own request.
3. A current holder shares the password through a password manager (not Slack, Discord, email or a commit).
4. For server access, their SSH key is added to the server. Accounts are never shared.
5. The table above and the log below are updated the same day.

Temporary support access (to investigate a bug) ends when the issue is closed and is then removed as below.

## How access is removed
The roles use shared passwords, so removing a person means changing the password.
This happens when someone leaves the team, no longer needs access, or a password may have leaked.

1. Remove their SSH key / account from the production server.
2. Set new values in the server's `.env` for every password they held.
3. Rerun the roles script as the superuser (it updates the passwords):
   `docker compose -f compose.prod.yaml run --rm -e ADMIN_DATABASE_URL -e OPERON_MIGRATOR_PASSWORD -e OPERON_APP_PASSWORD -e OPERON_SUPPORT_PASSWORD backend python -m src.db_roles`
4. If `OPERON_APP_PASSWORD` changed, restart the backend: `docker compose -f compose.prod.yaml up -d backend`
5. If they had superuser access, change `POSTGRES_PASSWORD` too (`ALTER ROLE operon_user PASSWORD ...`).
6. Update the table and the log.

Target: within 24 hours of the decision.

## Rules
- The app never uses the superuser. Day-to-day investigation uses `operon_support` only.
- Schema changes are made as `operon_migrator`, never as the superuser.
- Production data is never copied to a laptop or a dev database.
- Access is reviewed at the end of every iteration by the agency owner.

## Access log
| Date | Person | Change | Approved by | Issue |
|---|---|---|---|---|
| <YYYY-MM-DD> | <Name> | Granted support | <Owner> | #<n> |