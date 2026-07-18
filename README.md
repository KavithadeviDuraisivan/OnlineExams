# Field exam — standalone version

A single-page exam app that stores questions and results in a free
Supabase (hosted Postgres) database. No build step — it's plain
HTML/CSS/JS, so you can host it almost anywhere for free.

## 1. Create the database (Supabase, free tier)

1. Go to https://supabase.com, sign up, and create a new project (pick any name/region; the free tier is enough).
2. Open **SQL Editor** → **New query**, paste in the contents of `schema.sql`, and run it. This creates the `questions` and `results` tables with the right permissions.
3. Open **Authentication → Providers** and turn on **Anonymous sign-ins**. This lets test-takers use the app without creating an account, while still keeping each person's results private to them.
4. Open **Authentication → Users → Add user** and create one account for yourself with an email and password — this is your admin login for managing questions. You can toggle "Auto confirm user" so you don't need to click an email link.
5. Open **Project Settings → API** and copy two values: the **Project URL** and the **anon public** key.

## 2. Connect the app to your database

Open `index.html` and near the top of the `<script>` block, replace:

```js
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
```

with the values you copied.

## 3. Host it

Since it's a single static file, any static host works, for example:

- **Netlify / Vercel**: drag-and-drop the folder in their dashboard, or connect a GitHub repo.
- **GitHub Pages**: push this folder to a repo and enable Pages on it.
- **Locally**: just double-click `index.html` to try it in a browser (some browsers restrict local file scripts — if it doesn't load, run a simple local server, e.g. `python3 -m http.server`, and open `http://localhost:8000`).

## How it works

- **Test-takers** get an anonymous, no-signup session automatically. Their results are saved under that session, so only they can see their own history (enforced by database rules, not just the UI).
- **You (the admin)** sign in from the "Manage questions" screen with the email and password you created in step 4. Only that signed-in account can add, edit, or delete questions — anonymous sessions are blocked from writing to the question bank at the database level.
- All data lives in your Supabase project permanently, independent of any browser or device.

## Bulk-uploading questions

From "Manage questions", the admin screen has an **Upload from file** button that accepts an Excel spreadsheet or a PDF. Everything is parsed in your browser (no server involved), shown to you as a preview, and only added to the database once you click **Import**.

**Excel format** — one question per row:

| Type | Question | OptionA | OptionB | OptionC | OptionD | Answer |
|---|---|---|---|---|---|---|
| mcq | What is the capital of France? | London | Paris | Berlin | Madrid | B |
| truefalse | The sun rises in the east. | | | | | True |
| text | Name the largest planet in the solar system. | | | | | Jupiter; Jupiter Planet |

- `Type` is `mcq`, `truefalse`, or `text`.
- `Answer` for mcq can be a letter (A–F) or the exact option text.
- `Answer` for text can list multiple accepted answers separated by semicolons.
- A ready-to-fill template is one click away on the upload page ("Download Excel template").

**PDF format** — each question starts with a number, options are lettered, and the answer is on its own line:

```
1. What is the capital of France?
A) London
B) Paris
C) Berlin
D) Madrid
Answer: B

2. The sun rises in the east.
Answer: True

3. Name the largest planet in the solar system.
Answer: Jupiter; Jupiter Planet
```

PDF parsing works by reading the text layer of the PDF, so it needs to be a real text-based PDF (not a scanned image) and needs to roughly follow this layout. Anything it can't confidently match is skipped and listed as an error in the preview instead of being guessed at, so check the preview before importing.

## Limits to know about (free tier)

Supabase's free tier currently includes a generous amount of database storage and a fixed number of monthly active users, which is more than enough for personal or small-team use. Free projects can also pause after a week of inactivity — logging into the Supabase dashboard resumes them instantly. Check https://supabase.com/pricing for the current limits, since they can change.
