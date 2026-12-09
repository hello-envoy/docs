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
| `budget-ledger.png` | `budget-ledger-dark.png` | `/projects/:uuid` **Budget** ledger | Ledger table and totals. Cropped to exclude the sidebar, personal info, and clock tooltip. Needs a recapture for SCRUM-436: the columns now read **Budget**, **Paid by**, and **Paid to** (initials circles), the sheet is roomier, and totals have (i) icons. |
| `contacts-all.png` | `contacts-all-dark.png` | `/projects/:uuid` | **Contacts**, then **All**. Needs a recapture for SCRUM-378: the list and the contact card side by side, with the **Add** button. |
| `mobile-ask-envoy.png` | `mobile-ask-envoy-dark.png` | `/projects/:uuid` | **Ask Envoy** filling a phone screen |
| `mobile-tabs.png` | `mobile-tabs-dark.png` | `/projects/:uuid` | Phone row after **Contacts**: **Inbox**, **Compare**, and **All**, with **Today** and **Project** beside them |
| `contacts-page.png` | `contacts-page-dark.png` | `/contacts` | **Contact book** with the list, **Search contacts**, the sort and filter button, **Add**, and the selected contact's card. Needs a recapture for SCRUM-378. |
| `import-contacts-upload.png` | `import-contacts-upload-dark.png` | `/contacts` and **All** | Crop of the **Import contacts** window before a file is chosen. Needs a recapture for SCRUM-378 (the window title changed). |
| `import-contacts-review.png` | `import-contacts-review-dark.png` | same panel | Review step after a `.csv` file. **Found 2 contacts in** the file, each row with a **Vendor type**, then **Import 2 contacts**. Needs a recapture for SCRUM-378. |
| `project-contacts-toolbar.png` | `project-contacts-toolbar-dark.png` | `/projects/:uuid` **All** | Crop of the **Add** menu open on **All**, listing **From contact book**, **Find Vendors**, **Import from email**, **Import**, and **Add manually**. Needs a recapture for SCRUM-378. |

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
| `vendor-pending.png` | `vendor-pending-dark.png` | `/vendor/pending` | Pro pending approval. Not recaptured. |

## Legacy placeholders

Older docs referenced `.svg` placeholders in the same paths. Help center pages use `.png` light/dark pairs.
