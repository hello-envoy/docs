# Screenshot inventory

Screenshots referenced in help center docs. Capture from https://app.hello-envoy.com (or local dev).

Each PNG has a dark-mode sibling named `*-dark.png`. Docs pages show the light file in light mode and the dark file in dark mode.

Run from repo root (requires Playwright and a running Envoy app with seeded data):

```bash
npm install -D playwright && npx playwright install chromium

# Public pages only (no local app required) — both themes:
node scripts/capture-screenshots.mjs --base-url https://app.hello-envoy.com --path getting-started

# All pages including Account, Chat, and consent (local dev required):
# PASSWORD_AUTH_ENABLED=true node ace serve --no-clear  # in envoy-project-management
node scripts/capture-screenshots.mjs --base-url http://127.0.0.1:18080

# One theme or one path:
node scripts/capture-screenshots.mjs --base-url http://127.0.0.1:18080 --scheme dark
node scripts/capture-screenshots.mjs --base-url https://app.hello-envoy.com --path search-results-badges
```

Production sign-in is **Continue with Google** or **Continue with Microsoft**. For signed-in shots, open a headed browser and sign in once. The session stays in `.playwright/envoy-profile`, which is gitignored:

```bash
node scripts/capture-screenshots.mjs --base-url https://app.hello-envoy.com --manual-auth
node scripts/capture-screenshots.mjs --base-url https://app.hello-envoy.com --manual-auth --signed-in-only --path mobile-tabs
```

**Captured from production** on the three-tab planner: the public homepage, registration, dashboard, project wizard, **Today**, **Ask Envoy**, **Project**, **Contacts** → **All**, **Inbox** drafts, attachments, **Account**, **Connected Email Accounts**, the account menu, and the phone tab row. Use a demo wedding. The script replaces names, email addresses, phone numbers, and street addresses before it writes a file.

**Needs recapture for SCRUM-415.** `getting-started/project-wizard` and `projects/project-wizard` still show the old two-step **Essentials** form. Recapture both as the single-screen **New project** form after this reaches Prod. Use a sample project only. No real customer data.

**Captured for SCRUM-428.** `projects/edit-project.png` and `projects/edit-project-dark.png` show the **Edit project** window from production after [PM #192](https://github.com/hello-envoy/envoy-project-management/pull/192), cropped to the window, with sample values only. The **Project** tab screenshot was recaptured for SCRUM-363; see below.

**Captured for SCRUM-363.** Over-budget production captures after [PM #196](https://github.com/hello-envoy/envoy-project-management/pull/196), with sample demo data only. Cropped to exclude the browser chrome, sidebar, personal info, and a clock tooltip. Files: `projects/budget-setup.png`, `projects/budget-summary.png` (Sankey, with a dark twin added for SCRUM-380), `projects/budget-donut.png`, `projects/budget-payments.png`, `projects/budget-ledger.png`, and `projects/project-details.png` (with dark siblings). The summary pair is cropped to the summary bar and Sankey, without the tab row, so the light and dark frames match.

**Not captured yet (SCRUM-378).** Import from email has no screenshot, because no capture exists. Add one in both themes when a test mailbox is available.

**Needs capture for SCRUM-440.** After [PM #235](https://github.com/hello-envoy/envoy-project-management/pull/235), which replaces PM #231, is on master and deployed to Prod, capture these in light and dark with sample demo data only, matching the framing of existing shots. New: `outreach/global-inbox` (Inbox page from the left menu, with a **Maybe:** card and an **Already added to** card, left menu in frame), `outreach/global-inbox-review` (one card open with the thread and the **Project** picker), `outreach/add-threads-import-thread` (**Add threads** window with results checked and a wedding per thread), `outreach/add-threads-import-project-mail` (**Import Project Mail** with **Source** and **Project** chosen), `outreach/thread-view` (a wedding's **Inbox** thread with **Sent**/**Received** bubbles, **To**/**Cc** lines, a subthread reply count, the reply box, the black **+** (**New thread**) button at the top of the **Inbox** list, and, if sample mail allows, one forwarded message shown in full under **Forwarded message**), `outreach/envoys-take` (details panel with **Envoy’s take on this email**), and `projects/today-emails` (**Ready for your reply** list). Recapture: `projects/project-overview` (Today greeting with **Tasks** and **Emails** boxes), `outreach/new-message` (a blank **New Thread** opened straight in the composer, with **To**/**Cc**, and the **+** button in frame), and `account/project-defaults` (with **Label project mail in your inbox**). Each spot is marked with a SCREENSHOT PLACEHOLDER comment in the page.

**Needs refresh for SCRUM-445.** [PM #241](https://github.com/hello-envoy/envoy-project-management/pull/241) changed the intro text in the **Import contacts** window to say the file follows the template. Refresh `projects/import-contacts-upload.png` and `projects/import-contacts-upload-dark.png` from Prod with the same crop of the window before a file is chosen. No file needs to be uploaded, and no data changes.

**Prod capture attempt, Dec 19 (SCRUM-440 and SCRUM-445).** Light and dark captures were taken in Prod, but none are in the pages yet. All 11 placeholder comments stay, so no page shows a broken image. The cropped tries are kept outside the repo for review. Why each one is held back:

- `outreach/global-inbox`: **Inbox** was empty and shows **You’re all caught up**, not the **Maybe:** and **Already added to** cards. The left menu lists smoke-test projects.
- `outreach/global-inbox-review` and `outreach/envoys-take`: not captured. **Inbox** was empty, and Prod threads are unsent drafts, so **Show details** showed only contact details.
- `outreach/add-threads-import-thread`: shows Jonathan's own name and email addresses, and a mouse pointer. Needs a demo mailbox.
- `outreach/add-threads-import-project-mail`: **Source** and **Project** are not chosen, so it shows the empty "Choose a label, folder, or category" state and **Add 0 threads**.
- `outreach/thread-view`: shows an unsent draft in the composer, not **Sent**/**Received** bubbles. The left menu lists smoke-test projects.
- `outreach/new-message`: the light shot has the details panel open and a text cursor, and the dark shot doesn't, so the pair doesn't match. The left menu lists smoke-test projects.
- `projects/project-overview` and `projects/today-emails`: the project is named **Prod smoke bebdb61**, and the left menu lists smoke-test projects. The dark shots also show a desktop date tooltip over the help button.
- `account/project-defaults`: the light shot has a mouse pointer beside the first switch. The dark shot is clean.
- `projects/import-contacts-upload`: the light shot has a mouse pointer in the window. The dark shot is clean.

To finish, recapture from a demo wedding with sample contacts and a demo mailbox, with the pointer moved off the app, and set Appearance back to System afterward.

**Not recaptured.** These files are unchanged. `dashboard-empty` is not on a page. `consent-preferences` and `vendor-pending` are still on their pages:

| Files | Why |
|-------|-----|
| `projects/dashboard-empty.png`, `projects/dashboard-empty-dark.png` | Production has no email-and-password sign-up for an empty account. |
| `getting-started/consent-preferences.png`, `getting-started/consent-preferences-dark.png` | A signed-in account is sent away from `/onboarding/consent`. |
| `account/vendor-pending.png`, `account/vendor-pending-dark.png` | A consumer account cannot open `/vendor/pending`. |

Playwright is resolved from `../envoy-project-management/node_modules/playwright` when not installed in this repo.

Dark captures set the app to **Dark** via `prefers-color-scheme` and `localStorage color-mode`.

`npm run capture-screenshots:all` overlays wedding-themed screenshot data after seed (Maya Hart planning **Our Charleston Wedding**, contacts like Petal & Stem). That overlay lives in `scripts/seed-screenshot-wedding-data.mjs` so PM test fixtures stay unchanged.

## getting-started/

| File | Dark | Page | Notes |
|------|------|------|-------|
| `landing-intake.png` | `landing-intake-dark.png` | `/` | Intake form with description + ZIP |
| `search-results-badges.png` | `search-results-badges-dark.png` | `/` | Results with Onboarded/Unverified badges |
| `registration-form.png` | `registration-form-dark.png` | `/register` | Create account + mailbox checkbox |
| `consent-preferences.png` | `consent-preferences-dark.png` | `/onboarding/consent` | Choose your data preferences |
| `project-wizard.png` | `project-wizard-dark.png` | first project after registration | Recapture: single-screen **New project** form (no Cancel or close control; Description and Location prefilled when possible; **N contacts selected** in the footer if contacts were chosen). Currently the old **Essentials** step. |
| `journey-overview.svg` | — | — | Unused placeholder |

## projects/

| File | Dark | Page | Notes |
|------|------|------|-------|
| `dashboard-empty.png` | `dashboard-empty-dark.png` | `/dashboard` | No projects yet. Not recaptured. Not used on a page. |
| `dashboard-populated.png` | `dashboard-populated-dark.png` | `/dashboard` | Recent projects. Dark capture includes the white Envoy logo. |
| `project-wizard.png` | `project-wizard-dark.png` | `/dashboard` | Recapture: full single-screen **New project** form from Dashboard (**Title**, **Description**, **Location**, **Deadline**, **People** optional, **Cancel**, **Create project**). Currently the old **Essentials** step. |
| `project-overview.png` | `project-overview-dark.png` | `/projects/:uuid` | **Today** |
| `project-chat.png` | `project-chat-dark.png` | `/projects/:uuid` | **Ask Envoy** open on a wedding |
| `project-details.png` | `project-details-dark.png` | `/projects/:uuid` | **Project** with the wedding name, date, **Edit project details**, and **Budget**. Recaptured for SCRUM-363. Sample demo data. Cropped to exclude the sidebar and personal info. |
| `budget-setup.png` | `budget-setup-dark.png` | `/projects/:uuid` **Budget** | Configure sheet, cropped to the dialog, showing **Left to budget** of -$2,000. Sample demo data. The **Next** button was covered by a clock tooltip in the raw capture and is not in the crop. |
| `budget-summary.png` | `budget-summary-dark.png` | `/projects/:uuid` **Budget** | Summary bar and Sankey graph showing **Over budget** of $1,000. Light and dark cropped to the same area (no tab row). Dark captured for SCRUM-380. |
| `budget-donut.png` | `budget-donut-dark.png` | `/projects/:uuid` **Budget** | Donut chart with Venue at $13,000 / $12,000, $1,000 over. Cropped to the chart card. |
| `budget-payments.png` | `budget-payments-dark.png` | `/projects/:uuid` **Budget** | Full unclipped **Deposits and payments** timeline, including the rounded bottom edge. |
| `budget-ledger.png` | `budget-ledger-dark.png` | `/projects/:uuid` **Budget** ledger | Ledger table and totals, with **Budget**, **Paid by**, **Paid to**, and **Note** columns. Recaptured for SCRUM-436 from production with sample demo data. Cropped to the table, without the sidebar or personal info. |
| `budget-ledger-note.png` | `budget-ledger-note-dark.png` | `/projects/:uuid` **Budget** | A ledger note open for editing, with the formatting toolbar, **Cancel**, and **Save**. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `budget-ledger-note-hover.png` | `budget-ledger-note-hover-dark.png` | `/projects/:uuid` **Budget** | A note shown in full when you hover over it in the **Note** column. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `budget-ledger-item-form.png` | `budget-ledger-item-form-dark.png` | `/projects/:uuid` **Budget** | The **Add ledger item** form for a deposit: **Type**, **Budget Category**, **Item**, **Amount**, **Due Date**, **Paid**, **Paid on**, **Paid by**, **Paid to**, **Note**. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `budget-totals-info.png` | `budget-totals-info-dark.png` | `/projects/:uuid` **Budget** | The **Contributions** explanation shown when you hover over its (i), above the totals rows. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `budget-sheet.png` | `budget-sheet-dark.png` | `/projects/:uuid` **Budget** | **Budget** sheet: categories, **Budgeted**, calculated **Spent**, **Planned**, **Remaining**, and **Total budgeted**. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `contacts-all.png` | `contacts-all-dark.png` | `/projects/:uuid` | **Contacts**, then **All**: the list and the contact card side by side, with **Add**. Recaptured for SCRUM-378 with sample demo contacts. Cropped to the page content, without the sidebar or personal info. |
| `mobile-ask-envoy.png` | `mobile-ask-envoy-dark.png` | `/projects/:uuid` | **Ask Envoy** filling a phone screen |
| `mobile-tabs.png` | `mobile-tabs-dark.png` | `/projects/:uuid` | Phone row after **Contacts**: **Inbox**, **Compare**, and **All**, with **Today** and **Project** beside them |
| `contacts-page.png` | `contacts-page-dark.png` | `/contacts` | **Contact book** with the list, **Search contacts**, the sort and filter button, **Add**, and the selected contact's card. Recaptured for SCRUM-378 with sample demo contacts. The list count and the search text are blanked so the shot does not show a filtered count. Cropped to the page content. |
| `contacts/contact-book-filter.png` | `contacts/contact-book-filter-dark.png` | `/contacts` and **All** | The sort and filter menu next to **Search contacts**: **Sort by** and **Vendor type**, with **Reset** and **Done**. The list count and search text are blanked. Added for SCRUM-378. Sample demo contacts only. |
| `contacts/contact-edit.png` | `contacts/contact-edit-dark.png` | `/contacts` and **All** | A contact's card in edit mode: **Name**, **Email**, **Vendor type**, **Phone**, **Website**, address, **Cancel**, and **Save changes**. Added for SCRUM-378. Sample demo contacts only. |
| `contacts/contact-projects-timeline.png` | `contacts/contact-projects-timeline-dark.png` | `/contacts` and **All** | A contact card's **Projects** timeline. Added for SCRUM-378. Sample demo contacts only. |
| `contacts/add-from-contact-book.png` | `contacts/add-from-contact-book-dark.png` | `/contacts` and **All** | The **Add from contact book** window with two contacts checked and **Add to project (2)**. The search text is blanked. Added for SCRUM-378. Sample demo contacts only. |
| `import-contacts-upload.png` | `import-contacts-upload-dark.png` | `/contacts` and **All** | Crop of the **Import contacts** window before a file is chosen. Recaptured for SCRUM-378. |
| `import-contacts-review.png` | `import-contacts-review-dark.png` | same panel | Review step after a `.csv` file. **Found 2 contacts in** the file, each row with a **Vendor type**, then **Import 2 contacts to project**. Recaptured for SCRUM-378 with sample demo rows. |
| `project-contacts-toolbar.png` | `project-contacts-toolbar-dark.png` | `/projects/:uuid` **All** | Crop of the **Add** menu open on **All**, listing **From contact book**, **Find Vendors**, **Import from email**, **Import**, and **Add manually**. Recaptured for SCRUM-378. |

## outreach/

| File | Dark | Page | Notes |
|------|------|------|-------|
| `new-message.png` | `new-message-dark.png` | `/projects/:uuid` **Inbox** | A draft in **Contacts**, then **Inbox** |
| `attach-files.png` | `attach-files-dark.png` | `/projects/:uuid` **Inbox** | A file attached on that draft |

## account/

| File | Dark | Page | Notes |
|------|------|------|-------|
| `account-settings.png` | `account-settings-dark.png` | `/account` | **Account** opened from **Settings** |
| `account-menu.png` | `account-menu-dark.png` | planner shell | **Settings**, **Help Center**, **Give Feedback**, and **Logout** |
| `email-connections.png` | `email-connections-dark.png` | `/account#email-accounts` | **Connected Email Accounts** |
| `data-privacy.png` | `data-privacy-dark.png` | `/account` | Data & Privacy section (cropped) |
| `default-location.png` | `default-location-dark.png` | `/account` | Default project location section (cropped) |
| `project-defaults.png` | `project-defaults-dark.png` | `/account` | **Project Defaults** card with **Add all contacts to new projects** turned on (cropped). Added for SCRUM-378. |
| `vendor-pending.png` | `vendor-pending-dark.png` | `/vendor/pending` | Pro pending approval. Not recaptured. |

## Legacy placeholders

Older docs referenced `.svg` placeholders in the same paths. Help center pages use `.png` light/dark pairs.
