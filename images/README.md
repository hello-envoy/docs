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

**Captured for SCRUM-384, Dec 21, 2026.** `projects/dashboard-populated.png` and `projects/dashboard-populated-dark.png` were captured from Prod (https://app.hello-envoy.com) on Dec 21, 2026, after [PM #246](https://github.com/hello-envoy/envoy-project-management/pull/246) was deployed, using the seeded Prod demo weddings **Okafor Wedding**, **Columbia Wedding**, and **Sutton & Brooks Wedding**. They show **Today’s Brief**, the **Projects** / **Tasks** / **Emails** summaries, and the **Next 12 months** timeline.

**Needs recapture for SCRUM-415.** `getting-started/project-wizard` still shows the old two-step **Essentials** form. Recapture it as the single-screen **New project** form after this reaches Prod. Use a sample project only. No real customer data.

**Captured for SCRUM-443** from production after [PM #249](https://github.com/hello-envoy/envoy-project-management/pull/249) went live, with sample demo data only. Use a sample project only. No real customer data.

- `projects/project-wizard`: the date field is **Project End Date**.
- `projects/edit-project`: the same label in **Edit project**.
- `projects/budget-summary`: the chart controls are **Sankey** and **Donut** icon tabs.
- `outreach/global-inbox` and `outreach/global-inbox-dark`: the dark shot shows the **Review** button label.
- Still to recapture for SCRUM-443. Desktop rail and tab shots: `projects/project-overview` and `outreach/waiting-dashboard`. The left rail shows the date before the location, the attention count lines up with the Inbox count, and **Today**, **Contacts**, and **Project** keep their labels. `projects/project-chat` was recaptured on Dec 29, 2026; see below.

**Captured for SCRUM-259, Dec 29, 2026.** Ask Envoy screenshots were captured from Prod (https://app.hello-envoy.com) on Dec 29, 2026, after [PM #254](https://github.com/hello-envoy/envoy-project-management/pull/254) went live, using temporary Prod demo data: **Okafor Wedding**, **Columbia Wedding**, and **Sutton & Brooks Wedding**, plus demo chats. Recaptured: `projects/project-chat` and `projects/mobile-ask-envoy`, with the same framing as before. New: `projects/ask-envoy-new-chat`, `projects/ask-envoy-history`, `projects/dashboard-ask-envoy`, `projects/mobile-ask-envoy-history`, and `projects/mobile-ask-envoy-button`, each with a dark twin. The greeting name was replaced with **Alex**, matching the earlier Dashboard shots, and the account photo or **JH** initials in the top right were replaced with the **DU** initials circle from `projects/dashboard-populated`.

**Captured for SCRUM-428.** `projects/edit-project.png` and `projects/edit-project-dark.png` show the **Edit project** window from production after [PM #192](https://github.com/hello-envoy/envoy-project-management/pull/192), cropped to the window, with sample values only. The **Project** tab screenshot was recaptured for SCRUM-363; see below. Recaptured for SCRUM-443 after PM #249 went live in Prod: the date field is **Project End Date**.

**Captured for SCRUM-363.** Over-budget production captures after [PM #196](https://github.com/hello-envoy/envoy-project-management/pull/196), with sample demo data only. Cropped to exclude the browser chrome, sidebar, personal info, and a clock tooltip. Files: `projects/budget-setup.png`, `projects/budget-summary.png` (Sankey, with a dark twin added for SCRUM-380), `projects/budget-donut.png`, `projects/budget-payments.png`, `projects/budget-ledger.png`, and `projects/project-details.png` (with dark siblings). The summary pair shows the summary bar, the **Sankey** / **Donut** view toggle, and the Sankey graph. Recaptured for SCRUM-443 after PM #249 went live in Prod: those text tabs are now **Sankey** and **Donut** icon tabs, with $45,000 **Budgeted**, $29,250 **Spent**, $15,750 **Planned**, and $0 **Remaining**.

**Not captured yet (SCRUM-378).** Import from email has no screenshot, because no capture exists. Add one in both themes when a test mailbox is available.

**Captured for SCRUM-440 and SCRUM-445, Dec 19, 2026.** All 11 light and dark pairs were captured from Prod (https://app.hello-envoy.com) on Dec 19, 2026, after [PM #235](https://github.com/hello-envoy/envoy-project-management/pull/235) and [PM #241](https://github.com/hello-envoy/envoy-project-management/pull/241) were deployed, using the seeded Prod demo weddings **Okafor Wedding**, **Columbia Wedding**, and **Sutton & Brooks Wedding**. The pointer was parked off the app. Browser tabs, the address bar, and the desktop taskbar are cropped out. Full-app shots keep the left menu in frame. Window and card shots are cropped to the window or card.

New: `outreach/global-inbox`, `outreach/global-inbox-review`, `outreach/add-threads-import-thread`, `outreach/add-threads-import-project-mail`, `outreach/thread-view`, `outreach/envoys-take`, and `projects/today-emails`. Recaptured: `projects/project-overview`, `outreach/new-message`, `account/project-defaults`, and `projects/import-contacts-upload` (refreshed for the CSV template text from PM #241).

`outreach/add-threads-import-thread` and `outreach/add-threads-import-project-mail` use the existing Prod Gmail account, as approved, so they show that account's name and address on the sample Okafor threads.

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
| `dashboard-populated.png` | `dashboard-populated-dark.png` | `/dashboard` | **Today’s Brief**, **Projects** / **Tasks** / **Emails** summaries, and the **Next 12 months** timeline. Recaptured Dec 21, 2026 for SCRUM-384 with sample demo weddings. Dark capture includes the white Envoy logo. |
| `dashboard-timeline.png` | `dashboard-timeline-dark.png` | `/dashboard` | Close-up of the **Next 12 months** timeline. Captured Dec 21, 2026 for SCRUM-384. |
| `dashboard-hover-card.png` | `dashboard-hover-card-dark.png` | `/dashboard` | Project card preview above a timeline dot. Captured from Dev, Dec 21, 2026, cropped to the timeline strip. |
| `dashboard-grouped-dot.png` | `dashboard-grouped-dot-dark.png` | `/dashboard` | Grouped dot marked **2** with its list of projects. Captured from Dev, Dec 21, 2026, cropped. |
| `dashboard-projects-panel.png` | `dashboard-projects-panel-dark.png` | `/dashboard` | **Projects** panel with project cards and milestone rings. Captured from Dev, Dec 21, 2026. Sample data includes QA test projects. |
| `dashboard-tasks-panel.png` | `dashboard-tasks-panel-dark.png` | `/dashboard` | **Tasks** panel, empty state (**Nothing is due today across your projects.**). Captured from Dev, Dec 21, 2026. |
| `dashboard-emails-panel.png` | `dashboard-emails-panel-dark.png` | `/dashboard` | **Emails** panel with **Draft ready** threads and **Edit & send**. Captured from Dev, Dec 21, 2026. |
| `new-project-modal.png` | `new-project-modal-dark.png` | `/dashboard` | **New project** form with **Project End Date** and **Import mail**, cropped to the dialog. Captured from Dev, Dec 21, 2026. |
| `project-wizard.png` | `project-wizard-dark.png` | `/dashboard` | Recapture: full single-screen **New project** form from Dashboard (**Title**, **Description**, **Location**, **Project End Date**, **People** optional, **Cancel**, **Create project**). Recaptured Dec 21, 2026 for SCRUM-443: the date field reads **Project End Date**. |
| `project-overview.png` | `project-overview-dark.png` | `/projects/:uuid` | **Today**. Recapture pending for SCRUM-443 / PM #249 once live in Prod: desktop tab labels stay visible, and the left rail shows the date first, with the attention count aligned. |
| `project-chat.png` | `project-chat-dark.png` | `/projects/:uuid` | **Ask Envoy** open on a wedding. Recaptured from Prod Dec 29, 2026 for SCRUM-259 with temporary demo data. Desktop tab labels stay visible, and the left rail shows the date first. |
| `project-details.png` | `project-details-dark.png` | `/projects/:uuid` | **Project** with the wedding name, date, **Edit project details**, and **Budget**. Recaptured for SCRUM-363. Sample demo data. Cropped to exclude the sidebar and personal info. |
| `budget-setup.png` | `budget-setup-dark.png` | `/projects/:uuid` **Budget** | Configure sheet, cropped to the dialog, showing **Left to budget** of -$2,000. Sample demo data. The **Next** button was covered by a clock tooltip in the raw capture and is not in the crop. |
| `budget-summary.png` | `budget-summary-dark.png` | `/projects/:uuid` **Budget** | Summary bar with $45,000 **Budgeted**, $29,250 **Spent**, $15,750 **Planned**, and $0 **Remaining**, plus the **Sankey** / **Donut** view toggle and the Sankey graph. Recaptured Dec 21, 2026 for SCRUM-443: text tabs are now **Sankey** and **Donut** icon tabs. |
| `budget-donut.png` | `budget-donut-dark.png` | `/projects/:uuid` **Budget** | Donut chart with Venue at $13,000 / $12,000, $1,000 over. Cropped to the chart card. |
| `budget-payments.png` | `budget-payments-dark.png` | `/projects/:uuid` **Budget** | Full unclipped **Deposits and payments** timeline, including the rounded bottom edge. |
| `budget-ledger.png` | `budget-ledger-dark.png` | `/projects/:uuid` **Budget** ledger | Ledger table and totals, with **Budget**, **Paid by**, **Paid to**, and **Note** columns. Recaptured for SCRUM-436 from production with sample demo data. Cropped to the table, without the sidebar or personal info. |
| `budget-ledger-note.png` | `budget-ledger-note-dark.png` | `/projects/:uuid` **Budget** | A ledger note open for editing, with the formatting toolbar, **Cancel**, and **Save**. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `budget-ledger-note-hover.png` | `budget-ledger-note-hover-dark.png` | `/projects/:uuid` **Budget** | A note shown in full when you hover over it in the **Note** column. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `budget-ledger-item-form.png` | `budget-ledger-item-form-dark.png` | `/projects/:uuid` **Budget** | The **Add ledger item** form for a deposit: **Type**, **Budget Category**, **Item**, **Amount**, **Due Date**, **Paid**, **Paid on**, **Paid by**, **Paid to**, **Note**. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `budget-totals-info.png` | `budget-totals-info-dark.png` | `/projects/:uuid` **Budget** | The **Contributions** explanation shown when you hover over its (i), above the totals rows. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `budget-sheet.png` | `budget-sheet-dark.png` | `/projects/:uuid` **Budget** | **Budget** sheet: categories, **Budgeted**, calculated **Spent**, **Planned**, **Remaining**, and **Total budgeted**. Added for SCRUM-436. Sample demo data, cropped to the table or window, without the sidebar or personal info. |
| `contacts-all.png` | `contacts-all-dark.png` | `/projects/:uuid` | **Contacts**, then **All**: the list and the contact card side by side, with **Add**. Recaptured for SCRUM-378 with sample demo contacts. Cropped to the page content, without the sidebar or personal info. |
| `mobile-ask-envoy.png` | `mobile-ask-envoy-dark.png` | `/projects/:uuid` | **Ask Envoy** filling a phone screen. Recaptured from Prod Dec 29, 2026 for SCRUM-259 with temporary demo data. |
| `ask-envoy-new-chat.png` | `ask-envoy-new-chat-dark.png` | `/projects/:uuid` | A new **Ask Envoy** chat, with starter suggestions. Captured from Prod Dec 29, 2026 for SCRUM-259. |
| `ask-envoy-history.png` | `ask-envoy-history-dark.png` | `/projects/:uuid` | **Chat history** in **Ask Envoy**, grouped under **Today**, **Yesterday**, and **Earlier**. Captured from Prod Dec 29, 2026 for SCRUM-259. |
| `dashboard-ask-envoy.png` | `dashboard-ask-envoy-dark.png` | `/dashboard` | **Ask Envoy** open on **Dashboard**. Captured from Prod Dec 29, 2026 for SCRUM-259. |
| `mobile-ask-envoy-history.png` | `mobile-ask-envoy-history-dark.png` | `/projects/:uuid` | **Chat history** filling a phone screen. Captured from Prod Dec 29, 2026 for SCRUM-259. |
| `mobile-ask-envoy-button.png` | `mobile-ask-envoy-button-dark.png` | `/dashboard` | Phone **Dashboard**, with the **Ask Envoy** chat icon in the top bar. Captured from Prod Dec 29, 2026 for SCRUM-259. |
| `mobile-tabs.png` | `mobile-tabs-dark.png` | `/projects/:uuid` | Phone row after **Contacts**: **Inbox**, **Compare**, and **All**, with **Today** and **Project** beside them |
| `contacts-page.png` | `contacts-page-dark.png` | `/contacts` | **Contact book** with the list, **Search contacts**, the sort and filter button, **Add**, and the selected contact's card. Recaptured for SCRUM-378 with sample demo contacts. The list count and the search text are blanked so the shot does not show a filtered count. Cropped to the page content. |
| `contacts/contact-book-filter.png` | `contacts/contact-book-filter-dark.png` | `/contacts` and **All** | The sort and filter menu next to **Search contacts**: **Sort by** and **Vendor type**, with **Reset** and **Done**. The list count and search text are blanked. Added for SCRUM-378. Sample demo contacts only. |
| `contacts/contact-edit.png` | `contacts/contact-edit-dark.png` | `/contacts` and **All** | A contact's card in edit mode: **Name**, **Email**, **Vendor type**, **Phone**, **Website**, address, **Cancel**, and **Save changes**. Added for SCRUM-378. Sample demo contacts only. |
| `contacts/contact-projects-timeline.png` | `contacts/contact-projects-timeline-dark.png` | `/contacts` and **All** | A contact card's **Projects** timeline. Added for SCRUM-378. Sample demo contacts only. |
| `contacts/add-from-contact-book.png` | `contacts/add-from-contact-book-dark.png` | `/contacts` and **All** | The **Add from contact book** window with two contacts checked and **Add to project (2)**. The search text is blanked. Added for SCRUM-378. Sample demo contacts only. |
| `import-contacts-upload.png` | `import-contacts-upload-dark.png` | `/contacts` and **All** | Crop of the **Import contacts** window before a file is chosen, with the CSV template intro text. Recaptured for SCRUM-378; refreshed Dec 19, 2026 for SCRUM-445. |
| `import-contacts-review.png` | `import-contacts-review-dark.png` | same panel | Review step after a `.csv` file. **Found 2 contacts in** the file, each row with a **Vendor type**, then **Import 2 contacts to project**. Recaptured for SCRUM-378 with sample demo rows. |
| `project-contacts-toolbar.png` | `project-contacts-toolbar-dark.png` | `/projects/:uuid` **All** | Crop of the **Add** menu open on **All**, listing **From contact book**, **Find Vendors**, **Import from email**, **Import**, and **Add manually**. Recaptured for SCRUM-378. |

## outreach/

| File | Dark | Page | Notes |
|------|------|------|-------|
| `new-message.png` | `new-message-dark.png` | `/projects/:uuid` **Inbox** | A blank **New Thread** in the composer, with **To**/**Cc** and the **+** (**New thread**) button. Recaptured Dec 19, 2026 for SCRUM-440. |
| `import-writing-style.png` | `import-writing-style-dark.png` | `/projects/:uuid` **Inbox** | **Add threads** window with **Train Envoy’s writing style** and **Add to**. Captured from Dev, Dec 21, 2026, cropped to the dialog. The dark capture shows the switch off. |
| `attach-files.png` | `attach-files-dark.png` | `/projects/:uuid` **Inbox** | A file attached on that draft |

## account/

| File | Dark | Page | Notes |
|------|------|------|-------|
| `account-settings.png` | `account-settings-dark.png` | `/account` | **Account** opened from **Settings** |
| `account-menu.png` | `account-menu-dark.png` | planner shell | **Settings**, **Help Center**, **Give Feedback**, and **Logout** |
| `email-connections.png` | `email-connections-dark.png` | `/account#email-accounts` | **Connected Email Accounts**, with Gmail marked **Primary** and **Active**. Recaptured from Prod Dec 29, 2026 for SCRUM-451 / PM #253: shows **Label project mail in your inbox** under the connected inbox. Inbox email replaced with name@example.com. |
| `data-privacy.png` | `data-privacy-dark.png` | `/account` | Data & Privacy section (cropped) |
| `default-location.png` | `default-location-dark.png` | `/account` | Default project location section (cropped) |
| `project-defaults.png` | `project-defaults-dark.png` | `/account` | **Project Defaults** card with **Add all contacts to new projects** (cropped). Added for SCRUM-378; recaptured Dec 19, 2026 for SCRUM-440. Recaptured from Prod Dec 29, 2026 for SCRUM-451 / PM #253: the card now shows only **Add all contacts to new projects**. |
| `vendor-pending.png` | `vendor-pending-dark.png` | `/vendor/pending` | Pro pending approval. Not recaptured. |

## Legacy placeholders

Older docs referenced `.svg` placeholders in the same paths. Help center pages use `.png` light/dark pairs.
