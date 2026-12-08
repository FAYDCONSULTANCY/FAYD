# Payslip Board (FAYD)

Live board untuk TV pejabat: status setiap payslip yang diterima hari ini, dibaca terus dari board Trello setiap tele.

- `index.html` — satu fail sahaja, tiada server. Buka di browser TV.
- Data dibaca dari Trello API dengan key + token yang disimpan dalam browser itu sahaja.
- Stage ditentukan secara automatik daripada attachment & comment pada kad (bukan label):

| Stage | Bukti pada kad |
|---|---|
| 1 Get Payslip | Started date = hari ini |
| 2 Preparing Consent | Bot comment `KIRAAN PA · PRINT CTOS … BOLEH PROCEED` |
| 3 Pending CTOS | Attachment consent / borang sign / CamScanner |
| 4 Pending Kiraan (Tele) | Attachment `CTOS …` atau bot kiraan |
| 5 Pending Check (Admin) | Tele comment kepada admin: `sila semak` / `calc attached, pls check` / `check kiraan`. Juga kerja admin selepas close: label `pending agreement` / `done akad`, comment `done close … fees`, `send agreement`, `prepare dokumen for submission` |
| 6 Pending Close Cust | Admin comment `done checked, proceed close cust` |
| Dah Close Cust | Label Pending cust prepare doc / Pending keputusan cust (close cust dah selesai, tunggu pelanggan) |
| Submitted | List/label Preparing submit / Submitted / Completed doc. Fund Settle kekal dalam proses |
| Submit bulan ini / Collection bulan ini | Dari Bee Solution (PIN dalam Tetapan): bilangan kes dengan submission_date bulan semasa, dan jumlah Collection (RM). Jika Bee tak disambung: comment admin `DONE SUBMIT …` bulan semasa |
| Keluar / Hold | List/label Tiada Kelayakan / Tidak Berminat / KIV / Follow up, atau admin comment `proceed reject` / `tiada kelayakan` |

Preview tanpa Trello: buka `index.html?demo=1`.
