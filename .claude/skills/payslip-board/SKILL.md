---
name: payslip-board
description: How FAYD's live Payslip Board (index.html) works — Trello structure it reads, the stage rules, the buckets, file-name conventions, how to test and deploy. Load before changing index.html or answering questions about why a card sits in a column.
---

# FAYD Payslip Board

Live page for the office TV: https://faydconsultancy.github.io/FAYD/
Repo: FAYDCONSULTANCY/FAYD (GitHub Pages serves branch `claude/dreamy-mendel-ov4iwf`, root). The repo is **public**: never commit customer data, Trello keys or tokens. Key + token live only in each browser's localStorage (Tetapan panel).

Single file `index.html`, no build. Deploy = commit + push to that branch; the page updates within 1–2 minutes. The owner (Stephy, non-technical) watches the board and reports wrong cards by customer name; read those cards with the Trello MCP tools (list_comments, list_attachments) before changing a rule, then add the case to the regression test.

## Trello structure (one board per telesales)

- Boards: Syazwani, Ain, Yaziq, Ardila, Ezza, Yusnita (names configurable in Tetapan). Admin boards (Submmission All, AGENT CHECK KELAYAKAN) are not read.
- Lists: month lists (NOVEMBER 2026 …) plus outcome lists: Tiada Kelayakan / Tidak Berminat / FOLLOW UP / KIV / Preparing submit / Submitted / COMPLETED DOC.
- Labels are inconsistent per board. The owner decided **stage is never read from labels**; only *outcome* labels are trusted (see buckets).
- "Today" = card **Started date** (Asia/Kuala_Lumpur), not create date.
- Admins: Daphne, Xin Hui ("fayd admin 2", username xinhui_). The owner's own account "stephy lee" posts bot comments starting `🤖 KIRAAN PA`; her non-bot comments count as admin.

## Which cards appear

A card appears only if it has a recognised **payslip** file, or any consent / CTOS / calc file. Lead cards ("… (FB LEADS)", admin asks tele to get the payslip, no files yet) are not payslips and never appear, whatever the comments say.

## Stage rules (classify() in index.html; "furthest step reached" wins, stages never go backwards except a new payslip after 7 quiet days = new cycle)

| Stage | Evidence |
|---|---|
| 1 Get Payslip | payslip file attached (clock starts at upload) |
| 2 Preparing Consent | bot `KIRAAN PA · PRINT CTOS … ✅ BOLEH PROCEED`, or admin "can proceed print CTOS" |
| 3 Pending CTOS | consent file (CONSENT / CL … / BORANG … SIGN / CamScanner), or tele comment asking for CTOS, or admin "pending ctos" |
| 4 Pending Kiraan (Tele) | CTOS file (named `CTOS …`, or a PDF named only with the customer's name, esp. uploaded by admin), bot kiraan comment, or **any Excel file** (calc files alone do NOT move to 5) |
| 5 Pending Check (Admin) | tele comment to admin with semak / check / calc / kiraan / lengkap / attach / upload |
| 6 Pending Close Cust | admin "done checked, proceed close cust" / "cust layak" |

Post-close admin work (owner's decision 2026-12-08, no 7th column): label `pending agreement` / `Done akad Pending agreement`, tele comment with done close + fee / done akad / email agreement / send agreement, or admin comment send agreement / prepare dokumen for submission → the card is forced into column 5 with the tag "Agreement / submission" until it is Submitted.

Admin question (contains ? / confirm / sila / tolong / perlu …) with no tele reply after it → yellow marker "Admin tanya, tele belum reply".

## Buckets (top tiles)

Order: Payslip hari ini · Dalam proses · Dah Close Cust · Submitted · Submit <bulan> · Collection <bulan> · Keluar / Hold · Lewat.

- **Dalam proses**: stage 1–6. Label `Fund Settle` stays in process (unless the card is in a Submitted list).
- **Dah Close Cust**: labels `Pending cust prepare doc`, `Pending keputusan cust` (close cust done, waiting on customer). Not in columns.
- **Submitted**: lists/labels Preparing submit, Submitted, COMPLETED DOC.
- **Submit <bulan>** and **Collection <bulan>** (monthly tiles, reset on the 1st MYT): source is the owner's Bee Solution page (https://stephy.zo.space/bee, built and hosted by her Zo agent). Dashboard calls `POST https://stephy.zo.space/api/bee` with `{action:'login', pin}` once (token kept in localStorage as cfg.beeToken) and `{action:'data', token}` on every refresh; CORS for https://faydconsultancy.github.io was added by Zo on 2026-12-04. Each case has telesales, account_name, nric, koperasi, opp_name, submission_date (YYYY-MM-DD), stage, submission_amount, target_amount, collection_amount, present. Tiles: count of cases with submission_date in the current month, present or not (owner's decision 2026-12-08: a case that finished and left FirstLink's processing list still counts for the month, so the tile can exceed what the Bee tables show); Collection tile (green, prominent) = sum of collection_amount for those cases, with a small per-telesales line under it (highest first, zeros omitted). Cases whose Bee stage matches reject / cancel / withdraw / decline / tolak / batal / deleted / padam are silently dropped ("In Conversation with banker" DOES count, owner's decision 2026-12-08) from the count, the total and the per-telesales line (owner's choice: no visible deduction note). The owner does NOT want submission_amount shown. If Bee is not logged in / unreachable, the Submit tile falls back to Trello: admin comment matching `done submit` this month (loan amount parsed from `LOAN AMT 123,000`) and the Collection tile is hidden.
- **Keluar / Hold**: outcome lists, labels Tak Berminat / Tiada Kelayakan / Reject / KIV / On Hold, or admin comment "proceed reject / tak layak / tiada kelayakan".
- Priority when several apply: Submitted list > Keluar (list/label) > Submitted label > Dah Close Cust label.
- "Hari ini" = Started today; late after 2 h in a stage. "Semua open" = Started within 30 days; late after 2 days. All numbers in Tetapan.
- The owner removed the "Perlu tindakan" alert box; do not bring it back unless asked.

## File-name conventions (classifyAttachment)

payslip: PAYSLIP / slip / gaji / ACE Scanner / Payroll / `DEC_2025_(C01)…` HRMIS exports · consent: consent / CL / borang / persetujuan / akuan / camscanner / sign · ctos: CTOS / CCRIS, or customer-name PDF · kiraan: any .xlsx, CALC / KIRAAN / overlap / RCE · other docs: IC, KWSP, statement, HRMIS, `MM-YYYY@NAME.pdf`, bank names (affin, maybank …). Images are ignored. The owner tells tele staff to name files `PAYSLIP / CONSENT / CTOS / CALC - NAMA CUST`.

## Testing

- `index.html?demo=1` renders fake data (demoData()) — use Playwright screenshots at 1920×1080.
- `window.__payslipBoard` exposes classify / classifyAttachment / roleOf for unit checks; the two reference histories (Syazwani's IZWAN card, Ezza's NASIR card) must keep giving 3→4→5→6 snapshots. Re-run those checks after every rule change.
- Colours follow the dataviz skill; the stage ramp was validated with its validator on both light and dark surfaces.

## Working style the owner expects

Confirm the plan in one short message before changing behaviour, then push directly. Explain results in simple Chinese/English, one or two steps at a time. Don't propose Trello restructuring; staff workflow must stay as it is.
