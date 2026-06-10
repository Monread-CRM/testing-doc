# 6 User API Stress Test Plan

Last test session before deployment. Run this as a coordinated 6-person test, with everyone using the app at the same time. All testers are either admins or internal users. The goal is to exercise the API under realistic concurrent internal/admin load, verify permission boundaries, and catch slow or failing Zoho/Supabase/database integrations before release.

## Test Setup

- Use the deployment candidate environment, not local development.
- Each tester should use a separate browser profile or incognito window.
- Do not share accounts between testers during the same run.
- Keep DevTools Network open if possible.
- Record exact time, user, page, action, error message, and screenshot/video for any issue.
- If an action creates real Zoho/Desk/Books data, prefix test records with `STRESS TEST -` so they can be cleaned up.
- Avoid changing live credentials or deleting real business data. Only deactivate/reactivate, revoke, or delete records created for this test.

## Users And Roles

Assign these six roles before starting:

| Tester | Role | Main Purpose |
| --- | --- | --- |
| User 1 | Admin / super admin | Full admin coverage, user access, invites, accounts, settings |
| User 2 | Admin / super admin | Parallel admin workload, users, accounts, tickets, billing |
| User 3 | Internal user with broad access | Operational workload across Tickets, Contacts, Billing, Quotes, WorkDrive |
| User 4 | Internal user with broad access | Heavy read/detail/download coverage and ticket creation |
| User 5 | Internal user with restricted access | Permission enforcement for hidden tabs/actions |
| User 6 | Internal user with restricted or read-only access | Login/session/negative tests plus allowed-section stress |

Recommended permission mix:

- Users 1-2: admin role.
- Users 3-4: internal users with all operational tabs visible.
- User 5: internal user with only Tickets and Contacts visible.
- User 6: internal user with read-only access, no Billing/Quotes/WorkDrive if possible.

## Shared Timing Script

Run the test for 45-60 minutes.

| Time | Activity |
| --- | --- |
| 0-5 min | Everyone logs in at the same time and lands on Dashboard |
| 5-15 min | Everyone repeatedly navigates between high-traffic list pages |
| 15-30 min | Everyone opens details, filters/searches/paginates, downloads PDFs/files where available |
| 30-45 min | Create/update workflows: tickets, contacts, estimates, profile, users, permissions, invites |
| 45-60 min | Negative tests, logout/login, refreshes, direct URL checks, back/forward navigation |

During each phase, testers should perform actions at normal human speed. Do not wait for other testers unless the step says "all users at once".

## Global Checks For Every Tester

Every tester should verify these during their assigned flow:

- Login succeeds and Dashboard loads without blank screens.
- Refreshing the browser on each page keeps the user authenticated.
- Sidebar only shows sections allowed for that admin/internal user.
- Tables load, filter, search, paginate, and recover after clearing filters.
- Detail pages show the record selected from the list, not stale data from a previous row.
- Loading states appear instead of broken or empty UI.
- Errors are readable and do not expose tokens, stack traces, or raw provider secrets.
- API responses do not show data from the wrong company/org.
- Restricted internal users cannot access hidden sections by direct URL.
- Session timeout or logout returns the user to Login and blocks protected API calls.
- Browser back/forward does not show stale protected data after logout.
- Repeated navigation does not cause duplicate records or repeated unintended writes.

## User 1 Flow - Admin / Super Admin

### Authentication And Dashboard

1. Log in as admin.
2. Confirm Dashboard KPIs load: open tickets, estimates, outstanding balance, accounts.
3. Change ticket timeframe tabs: `7D`, `30D`, `90D`, `1Y`.
4. Open each Dashboard rail item: tickets, quotes/estimates, billing, accounts.
5. Refresh the Dashboard twice while other users are active.

Expected API areas: `/users/signIn`, `/users/me/company`, `/zoho/tickets`, `/zoho/contacts`, `/zoho/accounts`, `/zoho/crm-invoices`, `/zoho/subscriptions`, `/zoho/quotes`, `/zoho/estimates`.

### Accounts / Customers

1. Go to `Accounts` / `/admin/customers`.
2. Search for an account by name.
3. Open an account detail page.
4. Confirm account contacts, tickets, billing, quotes, and details are scoped to that account.
5. Edit a safe account field if test data exists, such as phone/website/test note.
6. Save, refresh, and confirm the update persists.
7. Open another account and confirm data does not leak between accounts.

### Contacts

1. Go to `Contacts`.
2. Search by first name, last name, email, and account.
3. Open a contact detail page.
4. Confirm linked account and sales/order data loads where present.
5. Create a contact only if test data is allowed. Use `STRESS TEST - Contact`.
6. Verify validation: try missing required fields, malformed email, then valid data.

### Tickets

1. Go to `Tickets`.
2. Apply filters: status, priority, assignment, due date.
3. Search by ticket number, subject, contact, account, and assignee.
4. Open a ticket detail.
5. Confirm ticket thread/messages load.
6. Create a new ticket with `STRESS TEST - Admin ticket - User 1`.
7. Reopen the created ticket from the list and confirm it appears once.

### Quotes And Estimates

1. Go to `Quotes`.
2. Switch between `Estimates` and `CRM Quotes` tabs.
3. Search and filter by status and expiry.
4. Open one estimate detail and one CRM quote detail.
5. Download estimate PDF and quote PDF if buttons are available.
6. Create a new estimate if test Books data is available.
7. Save as draft first, then reopen it.
8. Approve only a test estimate, never a real customer estimate.

### Admin Users And Access

1. Go to `Admin > Users`.
2. Search users by name/email.
3. Open a user detail.
4. Edit a non-critical test user's first/last name or phone.
5. Deactivate a test user, confirm they move to inactive if visible.
6. Reactivate the same test user.
7. Change password only for a designated test user.
8. Go to `Admin > User access`.
9. Open `Edit access` for User 5.
10. Toggle one visible tab off, save, and ask User 5 to refresh.
11. Confirm User 5 loses access to the hidden section.
12. Toggle it back on and confirm access returns.

### Access Teams

1. Go to `Admin > User access`.
2. Open the `Team access` tab.
3. Create a test access team named `STRESS TEST - Access Team`.
4. Add one internal test user.
5. Apply a preset.
6. Save changes.
7. Ask the affected user to refresh and confirm access matches the preset.
8. Remove the test team and confirm it disappears.

### Invites And Settings

1. Go to `Admin > Invites`.
2. Create an invite for a disposable internal test email if available.
3. Resend the invite.
4. Revoke/delete a test invite.
5. Confirm pending invites update without a full app restart.
6. Go to `Admin > Zoho Settings`.
7. View current CRM/Desk/Books/WorkDrive configuration.
8. Do not modify live credentials unless this is a staging-only environment.

## User 2 Flow - Admin / Super Admin Parallel Admin Load

### Dashboard And Admin Navigation

1. Log in as admin at the same time as everyone else.
2. Open Dashboard, Tickets, Contacts, Accounts, Billing, Quotes, Admin Users, User Access, Invites, then Dashboard.
3. Repeat the navigation loop 2 times.
4. Confirm no page gets stuck in loading state.

### Accounts And Billing

1. Go to `Accounts`.
2. Search for 3 different accounts.
3. Open each account detail page.
4. Confirm linked tickets, contacts, invoices, quotes, and account details load correctly.
5. Go to `Billing`.
6. Switch between `Invoices` and `Subscriptions`.
7. Search invoices by invoice number/account.
8. Filter invoices by status and payment state: open, paid, overdue.
9. Open 3 invoice details.
10. Download one invoice PDF if available.
11. Open 2 subscription details.

### Tickets And Contacts

1. Open Tickets.
2. Search a common term, then clear it.
3. Apply each filter one at a time.
4. Open 5 ticket details in sequence.
5. Use browser back after each detail.
6. Create `STRESS TEST - Admin ticket - User 2`.
7. Open Contacts.
8. Search/filter repeatedly.
9. Open 5 contact details.
10. Try creating a contact with invalid email, then cancel.

### Admin Change Race Check

1. While User 1 is also using admin screens, open `Admin > Users`.
2. Search and open a test internal user.
3. Make a safe profile edit only if User 1 is not editing the same user.
4. Refresh the list and confirm no stale or duplicate data appears.
5. Open `Admin > Invites` and confirm invite list loads while User 1 creates/revokes a test invite.

## User 3 Flow - Internal User With Broad Access

### Operational Navigation

1. Log in as broad-access internal user.
2. Open Dashboard, then quickly visit: Tickets, Contacts, Billing, Quotes, WorkDrive, Dashboard.
3. Repeat this navigation loop 3 times.
4. Confirm no page gets stuck in loading state.

### Tickets Heavy Read And Create

1. Open Tickets.
2. Search a common term, then clear it.
3. Apply each filter one at a time.
4. Open 8 different ticket details in sequence.
5. Confirm thread/messages load each time.
6. Use browser back after each detail.
7. Create `STRESS TEST - Internal ticket - User 3`.
8. Confirm the ticket appears once in the list and detail opens.

### Contacts Heavy Read

1. Open Contacts.
2. Search by name, email, and account.
3. Open 8 contacts.
4. Confirm contact detail pages load linked data without cross-account leakage.
5. Create `STRESS TEST - Contact - User 3` only if test data is allowed.

### Billing And Quotes

1. Open Billing, then Invoices and Subscriptions.
2. Open 5 invoice details.
3. Download one invoice PDF if available.
4. Open 3 subscription details.
5. Open Quotes.
6. Open 3 estimates and 3 CRM quotes.
7. Download one estimate PDF and one quote PDF if allowed.

### WorkDrive

1. Open WorkDrive.
2. Confirm WorkDrive identity loads.
3. Open root folder.
4. Navigate into at least 2 folders.
5. Use file/folder type filters if present.
6. Upload a tiny test file only if upload is enabled and staging cleanup is planned.
7. Confirm folders and files do not show data for the wrong company.

## User 4 Flow - Internal User With Broad Access, Detail Drilldown

### High-Volume Detail Testing

1. Log in as broad-access internal user.
2. Open Tickets and drill into 10 ticket details.
3. Open Contacts and drill into 10 contact details.
4. Open Billing and drill into 5 invoice/subscription details.
5. Open Quotes and drill into 5 quote/estimate details.
6. Open WorkDrive and drill into 5 folders/files if available.
7. Use browser back/forward between every detail and list.
8. Confirm each detail page matches the clicked row.

### Search, Filter, Pagination

1. On Tickets, combine search plus status, priority, assignment, and due filters.
2. On Contacts, search by partial name/email/account.
3. On Billing, combine invoice status and payment filters.
4. On Quotes, combine status and expiry filters.
5. Move between pagination pages where available.
6. Clear filters and confirm original counts return.

### Write Actions

1. Create `STRESS TEST - Internal ticket - User 4`.
2. If allowed, create a draft estimate named or referenced with `STRESS TEST - User 4`.
3. Reopen the created records.
4. Confirm no duplicate records appear after refresh.
5. Do not approve a real estimate.

## User 5 Flow - Restricted Internal User

### Permission Visibility

1. Log in as restricted internal user.
2. Record which sidebar items are visible.
3. Try direct URLs for sections that should be hidden, such as `/billing`, `/quotes`, `/workdrive`, `/admin/users`, `/admin/permissions`, `/admin/invites`, `/admin/settings`, `/admin/customers`.
4. Confirm hidden sections redirect or show access denied.
5. Confirm API calls for restricted sections do not return data.

### Allowed Section Stress

1. Use only visible sections.
2. Open Dashboard and visible list pages.
3. Search/filter/paginate repeatedly for 10 minutes.
4. Open detail pages where allowed.
5. Refresh each allowed detail page.
6. Create a ticket only if the user has ticket creation permission.
7. Confirm denied write actions are hidden or blocked.

### Live Permission Change

1. While logged in, ask User 1 to remove one access permission.
2. Refresh the app.
3. Confirm the sidebar and direct URL access update correctly.
4. Ask User 1 to restore the permission.
5. Refresh and confirm access returns.
6. Confirm the permission change does not log the user out unexpectedly unless expected by design.

## User 6 Flow - Read-Only / Restricted Internal User And Security

### Login Negative Tests

1. Try login with invalid email format.
2. Try valid test email with wrong password.
3. Try empty password.
4. Confirm errors are clear and no protected data loads.
5. Do several failed attempts at normal speed to check rate limiting behavior.
6. Log in successfully with the assigned internal account.

### Session And Security

1. Open Dashboard.
2. Open allowed sections only.
3. Refresh the browser on Dashboard and at least one detail page.
4. Log out.
5. Press browser back and refresh.
6. Confirm protected pages and API data are not visible.
7. Open a protected direct URL while logged out and confirm redirect to Login.
8. Log back in and confirm normal access returns.

### Restricted Direct URL Checks

1. Try `/admin/users`.
2. Try `/admin/permissions`.
3. Try `/admin/invites`.
4. Try `/admin/settings`.
5. Try `/billing`, `/quotes`, and `/workdrive` if those tabs are hidden for this user.
6. Confirm blocked pages do not briefly show protected data before redirecting.

### Read-Only Behavior

1. Open allowed list pages.
2. Search, filter, paginate, and open details.
3. Confirm create/edit/delete buttons are hidden if this user is read-only.
4. Try direct write actions only through visible UI. Do not manually craft API requests unless the test lead explicitly asks.

## Coordinated Concurrent Tests

Run these with all six users at the same time.

### Concurrent Login

1. Everyone starts at Login.
2. Count down and log in together.
3. Everyone lands on Dashboard.
4. Record whether any login fails, stalls, or takes longer than 5 seconds.

### Concurrent Dashboard Refresh

1. Everyone opens Dashboard.
2. Everyone hard-refreshes the browser at the same time.
3. Repeat 3 times.
4. Watch for API rate limit errors, blank charts, or stale auth failures.

### Concurrent List Load

1. Users 1-2 open Accounts or Admin Users.
2. Users 3-4 open Tickets or Billing.
3. Users 5-6 open their allowed sections and run direct URL checks.
4. Everyone searches, filters, and paginates for 5 minutes.
5. Record slow queries and failed API calls.

### Concurrent Ticket Create

1. Users 1, 2, 3, and 4 each create a ticket within the same 60-second window.
2. Use unique subjects:
   - `STRESS TEST - Admin ticket - User 1 - <time>`
   - `STRESS TEST - Admin ticket - User 2 - <time>`
   - `STRESS TEST - Internal ticket - User 3 - <time>`
   - `STRESS TEST - Internal ticket - User 4 - <time>`
3. If Users 5-6 have ticket creation permission, they should create:
   - `STRESS TEST - Restricted internal ticket - User 5 - <time>`
   - `STRESS TEST - Restricted internal ticket - User 6 - <time>`
4. Confirm all created tickets appear once, with no duplicates.
5. Confirm restricted users only see records allowed by their access.

### Concurrent Detail Drilldown

1. Everyone opens a list page.
2. Everyone opens 10 detail pages in sequence using normal clicks and browser back.
3. Include ticket details, invoice details, quote/estimate details, contact details, account details, user details, and WorkDrive folders based on role access.
4. Confirm detail data matches the selected row.

### Concurrent Permission Change

1. User 5 stays logged in.
2. User 1 removes one permission from User 5.
3. User 5 refreshes and tests direct URL access.
4. User 1 restores the permission.
5. User 5 refreshes again.
6. Repeat with User 6 if time allows.
7. Confirm permission changes take effect cleanly and do not affect unrelated users.

### Concurrent Admin Updates

1. User 1 opens `Admin > User access`.
2. User 2 opens `Admin > Users`.
3. User 1 edits permissions for a designated internal test user.
4. User 2 edits that user's safe profile fields only after User 1 saves.
5. Both refresh their pages.
6. Confirm the final user state is consistent and no update is lost.

## API Areas To Watch

Use backend logs, hosting metrics, and browser Network tabs to watch these endpoints:

- Health: `GET /health`
- Auth/session: `POST /users/signIn`, `POST /users/signOut`, `GET /users/getCurrentUser`, `GET /users/me`, `GET /users/me/company`
- Password reset if tested: `POST /users/password-reset/request`, `POST /users/password-reset/confirm`
- Invites: `POST /users/invites`, `GET /users/invites/company/:companyId`, `POST /users/invites/:inviteId/resend`, `DELETE /users/invites/:inviteId`
- Users/admin: `GET /users`, `GET /users/:id`, `PUT /users/:id`, `DELETE /users/:id`, `PATCH /users/:id/reactivate`, `PATCH /users/:id/password`, `PATCH /users/:id/permissions`
- Access teams: `GET /users/access-teams`, `POST /users/access-teams`, `PUT /users/access-teams/:teamId`, `POST /users/access-teams/:teamId/apply`, `DELETE /users/access-teams/:teamId`
- Company/account: `GET /zoho/accounts/:orgId`, `PATCH /zoho/accounts/:orgId/:accountId`, `PATCH /companies/:companyId`
- Contacts: `GET /zoho/contacts/:orgId`, `POST /zoho/contacts/:orgId`, `GET /zoho/contacts/:orgId/contact/:contactId`, `GET /zoho/contacts/:orgId/users/active`
- Tickets: `GET /zoho/tickets/:orgId`, `GET /zoho/tickets/:orgId/ticket/:ticketId/threads`, `POST /zoho/tickets/:orgId`, `GET /zoho/tickets/:orgId/agents`, `GET /zoho/departments/:orgId`
- Billing: `GET /zoho/crm-invoices/:orgId`, `GET /zoho/invoices/:orgId/:invoiceId/pdf`, `GET /zoho/subscriptions/:orgId`
- Quotes/estimates: `GET /zoho/quotes/:orgId`, `GET /zoho/quotes/:orgId/:quoteId`, `GET /zoho/quotes/:orgId/:quoteId/pdf`, `GET /zoho/estimates/:orgId`, `POST /zoho/estimates/:orgId`, `POST /zoho/estimates/:orgId/:estimateId/approve`, `GET /zoho/estimates/:orgId/:estimateId/pdf`, `GET /zoho/estimates/:orgId/customers`, `GET /zoho/estimates/:orgId/items`
- WorkDrive: `GET /zoho/workdrive-identity`, `GET /zoho/workdrive`, `GET /zoho/workdrive/root`, `GET /zoho/workdrive/folders/:folderId`, `POST /zoho/workdrive/files`

## Failure Conditions

Mark the test as failed if any of these happen:

- Any user sees another company/org's data.
- A restricted internal user can view or call a blocked section.
- A restricted internal user sees admin-only pages or controls.
- Login, Dashboard, Tickets, Billing, Quotes, Accounts, or Admin Users fail for more than one tester.
- API returns repeated `500` errors.
- API returns repeated `401`/`403` for users who should have access.
- API returns repeated `429` during normal human usage.
- A create/update action creates duplicate records.
- PDF/download endpoints return corrupt or empty files.
- Permission changes do not take effect after refresh.
- Logout leaves protected data accessible after refresh/back navigation.
- Admin changes overwrite each other or leave user/access state inconsistent.

## Performance Targets

Use these as deployment gates unless the team has stricter targets:

- Login response: under 3 seconds typical, under 6 seconds worst case.
- Dashboard usable: under 5 seconds typical, under 10 seconds worst case.
- List pages: under 5 seconds typical after cache warm, under 12 seconds cold.
- Detail pages: under 4 seconds typical.
- Create ticket: under 8 seconds typical.
- Save user/access changes: under 5 seconds typical.
- PDF downloads: starts within 10 seconds.
- Error rate during test: 0 critical, fewer than 1 percent non-critical failed API requests.

## Evidence To Collect

Each tester should submit:

- Browser and device used.
- Role/account used.
- Start and end time.
- Any failed step numbers.
- Screenshots or video for failures.
- Network request URL, status code, and response message for failures.
- Whether the issue was repeatable.
- Any records created, with IDs or names for cleanup.

Backend/operator should collect:

- API logs for the full test window.
- Error logs and stack traces.
- Request counts by endpoint.
- Slowest endpoints.
- Rate-limit events.
- Zoho/Supabase/Redis/database errors.
- Memory/CPU metrics if available.

## Cleanup

After the test:

- Delete or close `STRESS TEST -` tickets if appropriate.
- Delete `STRESS TEST -` contacts/estimates/access teams if created.
- Revoke test invites.
- Restore changed internal-user permissions.
- Restore edited user profile/account/company test data.
- Confirm all six test accounts have the intended active/inactive state and access level.

