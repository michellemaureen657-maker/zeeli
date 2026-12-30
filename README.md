# Boarding Portal

## 1. Supabase (database)
1. Create a project at supabase.com.
2. SQL Editor > New query > paste all of `schema.sql` > Run.
3. New query, run this with your own name and 6-digit PIN:
   `select portal.create_admin('admin', 'Your Name', '000000');`
4. Project Settings > API: copy the Project URL and the publishable (anon) key into `config.js`.

## 2. GitHub
Create a **private** repository and upload `index.html`, `config.js`, `qrcode.min.js`, `schema.sql`, `README.md`.
Website: Add file > Upload files.

## 3. Vercel
Add New > Project > import the repository. Framework preset: Other. No build command. Deploy.

## Daily use
- Add students under **Students**; each chooses their own PIN.
- Deposit under **Money**. A student requests a withdrawal; sign in and approve it under **Requests**.
- Sign out before handing the device to a student.
- Each day, compare **Total you should be holding** with the cash.
- **Admin** > check money records, and print the audit trail.

## Good to know
- A scanned QR code must show VERIFIED. NOT FOUND means the slip is not in the records.
- Records cannot be edited. To correct a mistake, record another transaction with a note.
  A wrong deposit is corrected with a student request that you approve.
- Free Supabase projects are paused after a period with no use (for example holidays). Restore it from the dashboard.
- Export your tables monthly as a backup (Table Editor, schema `portal`).
- These are students' records: get the school's permission and do not share logins.
