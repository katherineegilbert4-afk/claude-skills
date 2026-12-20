# Oncology trigger sweep for named accounts

- Use this skill for Katherine's daily oncology news watch, the weekly all-accounts trigger sweep, and any ad-hoc "check my accounts for triggers" request.

- Read the account list from `~/workspace/goals/health-system-news-watch/hidden_files/named_accounts.txt` (144 INF named accounts, health systems only). Existing INF customers (MD Anderson, Vanderbilt, UVA, MUSC, City of Hope, SSM, Moffitt, Baptist Jacksonville) are not prospects; Baylor Scott & White is a prospect despite any "Customer" label in the sheet.

- Include only allowlist triggers: C-suite and oncology leadership hires, podcast episodes or interviews, articles, new cancer centers or oncology expansions, funding/donations for cancer programs, EHR updates, and mergers/acquisitions.

- Exclude sickle-cell items, bed approvals/CON decisions, PET approvals or denials, research studies, pure ER/ED-only items, pure surgical-only items, procedure-launch items, and payer/insurance contract updates.

- Check three sources every run: (1) web news from the last ~24 hours, batched into grouped queries rather than one query per system; (2) Becker's newsletter emails in Katherine's Gmail from the last ~24-36h, scanned for mentions of her accounts; (3) new episodes of Becker's Healthcare Podcast, Becker's Oncology Leadership Podcast, and Becker's Pharmacy Leadership Podcast, scanned for guests from her accounts.

- Verify every item's date, including the year, on the original source page before reporting it. An undated reprint never counts as new.

- Deduplicate against `~/workspace/goals/health-system-news-watch/hidden_files/seen_oncology.json`; append new items (url, title, source, date found) and write it back.

- Deliver by email to katherineegilbert4@gmail.com with full details for every item, grouped by health system: title, source, verified date, one line on why it matters for oncology outreach, and the link. Add headed sections for Becker's newsletter mentions and Becker's podcast interviews when they have matches.

- Stay quiet when nothing new is found; send the recap if any section has a match, even if the others are empty.

- Never auto-log items to account cards or Google Docs; Katherine files items herself. In the INF Named Accounts sheet, set Status to "Trigger logged <date>" only when the cell is blank.

- Frame NCH as expanding its cancer program with new oncologists/specialists, never as a new Cancer Center building.
