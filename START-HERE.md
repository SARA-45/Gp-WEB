# Start Here — KSU Graduation Attendance

## 1. Open this folder in VS Code
The project root must contain:
- package.json
- index.html
- vite.config.js
- src/
- public/

Ignore or delete ExcelUpload.jsx.txt if src/pages/ExcelUpload.jsx already exists.

## 2. Install and run locally
```bash
npm install
npm run dev
```
Open http://localhost:5173

## 3. Connect Supabase
Create a Supabase project in the browser. Then go to:
Project Settings > API Keys

Copy:
- Project URL
- anon public key / publishable key

Copy `.env.example` and rename the copy to `.env`.
Fill it like this:

```env
VITE_SUPABASE_URL=https://YOUR-PROJECT-ID.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_ANON_OR_PUBLISHABLE_KEY
```

Stop the server and run again:
```bash
control + c
npm run dev
```

## 4. Create the Supabase database
Open `supabase-database.sql`, copy all SQL, then run it in:
Supabase > SQL Editor > New query

Default admin login:
- Username: admin
- Password: 123456

## 5. Excel file format
The Excel file must have these exact headers in row 1:

student_id | student_name | degree

Allowed degree values must match the dropdown, such as:
BSc, MSc, PhD
