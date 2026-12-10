<!-- Generated from the Airdun MCP guide (apps/api/src/modules/mcp/tools/guide.content.ts) by `pnpm --filter @app/api plugin:export`. Do not edit by hand. -->

# Contact imports: spreadsheets of contacts

A member brings contacts from a spreadsheet in the app (Contacts › Import: upload, map the columns, review, background import, report) or with the airdun command line (`npx airdun login`, then `npx airdun import file.csv`). YOU NEVER CARRY THE FILE: a spreadsheet must not pass through an agent (a retyped row could silently change an email, and the customers' data would leave their workspace). The member drops the file in the app; you help with everything around it. You never see a cell.

Tools: contact_imports_read (list, get), contact_import_create (write), contact_import_configure (write), contact_import_operate (confirmed: start, discard).

The flow when the user asks you to import a spreadsheet:
1. contact_import_create: answers importId and a LINK. Tell the member: "Open this link and drop your CSV file on the page. Tell me when it is done." Do not ask them to paste the content. (A coding agent with a terminal can run the command line instead, which uploads the file itself.)
2. contact_imports_read get: once the file is there (hasFile true): columns (a count), mapping or suggestedMapping by COLUMN NUMBER with the property each column feeds (you never see a header), the analysis (readyRows, invalidRows with refusalCodes, newContacts, existingContacts, conflicts, emailsAlreadyStated, stripeKept, warnings, mappingIssues) and listeningWorkflows.
3. contact_import_configure: change the mapping ({column, field} by column number; null skips a column; "$sms_opt_in" for a yes/no column that opts customers in to SMS marketing), the mode (CREATE_OR_UPDATE, ONLY_NEW = only add new contacts, FILL_EMPTY = fill empty values only) and defaultRegion (two letters, for phone numbers written without a country code). It checks the file again and answers the review. A property that does not exist is refused: create it first with property_write. Email or user_id must be mapped.
4. Ask the member the questions of the app, in its words, none guessed:
   - "Did these contacts agree to receive your marketing emails?" Yes = UNCHANGED (nothing is stated). No, or I do not know = UNSUBSCRIBED (addresses that never chose become unsubscribed; an address that already chose keeps its choice, emailsAlreadyStated says how many). There is NO default: never answer for them. An import never subscribes anyone.
   - Also start workflows? Off by default: listeningWorkflows says how many active workflows start when a contact is added or changed. Above 1,000 rows it needs confirmManyWorkflows.
   - If a column opts customers in to SMS: the member states, in their own name, "I confirm my business has obtained consent from these customers to contact them by text." Only then smsConsentAttested true. Never attest on their behalf.
5. contact_import_operate start {importId, emailMarketing, startWorkflows?, confirmManyWorkflows?, smsConsentAttested?}: a preview in the app's words with the counts, then the confirmation protocol (airdun_guide "confirmation"). The import then runs in the background (one at a time per workspace); read its progress and result with contact_imports_read get, and give the member the link for the report. discard throws a draft away.

How to read a result and what to tell the user:
- A row is created, updated, unchanged, skipped ("Only add new contacts" met a contact that exists) or failed. DONE with failed rows is normal: the rest was written. The refused rows and the full report (a CSV with the reason per row) are in the app: give the link, never try to reconstruct rows.
- refusalCodes: EMAIL_INVALID, NO_IDENTIFIER (no email and no user id), DUPLICATE_IN_FILE (the same email twice: the second row is refused), IDENTIFIER_CONFLICT (the row would change the email or user id of an existing contact), PHONE_INVALID, NUMBER_INVALID, DATE_NOT_ISO (dates must be ISO, 2026-03-31), WRITE_FAILED (a technical failure after retries). The codes are stable; the counts stay when the cells are purged (30 days after the import ends).
- A contact linked to a Stripe customer keeps its Stripe values (plan, country...): the rest of its row is imported (stripeKept counts those rows).
- An import in the same workspace runs one at a time: status RUNNING means a second one cannot start yet.
- origin tells how an import began: APP, CLI (the command line, signed in), API_KEY (the command line with a server key) or MCP (a draft you opened).
