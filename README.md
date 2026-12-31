# KNOWLY AI

An AI learning companion: a tutor that runs in the browser, PDF study with page references, learning paths, goals and progress tracking.

**Stack:** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Supabase (PostgreSQL, Google sign-in, private file storage), Transformers.js 4, pdf.js.

---

## Get it running

You need [Node.js](https://nodejs.org) 20.9 or newer (22 is a good choice), a free [Supabase](https://supabase.com) account and a free [Google Cloud](https://console.cloud.google.com) account. Allow about 30 minutes the first time.

### 1. Install

Unzip, open a terminal in the `knowly-ai` folder, then:

```bash
npm install
```

### 2. Create the database

1. In Supabase, create a **New project**.
2. Open **SQL Editor**, **New query**. Paste all of `supabase/setup.sql` and click **Run**. Supabase may warn that the script has destructive operations. That's the `drop ... if exists` lines that make it safe to run twice.
3. Do the same with `supabase/seed.sql` (the three demo learning paths).

This creates the tables, the security rules and a private `documents` storage bucket.

### 3. Turn on Google sign-in

In **Supabase**, go to **Authentication**, **Sign In / Providers**, **Google**. Keep that page open and copy the **Callback URL** shown there. It looks like `https://YOUR-REF.supabase.co/auth/v1/callback`.

In **Google Cloud Console**:

1. Create a project.
2. Open **Google Auth Platform** and fill in the app name and your email (audience: External).
3. Under **Clients**, create a client of type **Web application**.
4. **Authorised JavaScript origins:** `http://localhost:3000`
5. **Authorised redirect URIs:** the Supabase callback URL you copied.
6. Copy the **Client ID** and **Client secret** into the Supabase Google provider, enable it and save.

Back in **Supabase**, **Authentication**, **URL Configuration**:

- **Site URL:** `http://localhost:3000`
- **Redirect URLs:** add `http://localhost:3000/**`

While the Google app is in "Testing", only the test users you add there can sign in. Publish it when you're ready for everyone.

Only name, email and profile picture are requested. No Gmail access.

**Turn Email sign-in off.** Supabase has it on by default. Go to **Authentication**, **Sign In / Providers**, **Email** and disable it, so Google is the only way in.

### 4. Add your keys

```bash
cp .env.example .env.local      # Windows: copy .env.example .env.local
```

Fill in the two values from Supabase (**Connect**, or **Settings**, **API Keys**):

| Variable | Value |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Your project URL |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | The **publishable** key (`sb_publishable_...`) |

Both are meant to be public. Your data is protected by the database rules. **Never** put the secret or `service_role` key in this project. The Google client secret lives only in Supabase.

### 5. Run

```bash
npm run dev
```

Open http://localhost:3000.

---

## Deploy to Vercel

1. Push the folder to a GitHub repository (`.env.local` is ignored by git).
2. In Vercel, **Add New**, **Project**, import it.
3. Add the two environment variables from step 4.
4. Deploy.
5. Add your live address to Supabase (**Site URL**, and `https://your-app.vercel.app/**` under Redirect URLs) and to Google's **Authorised JavaScript origins**.

If you change an environment variable later, redeploy.

---

## Check it before you share it

Automated tests can't cover real Google sign-in or the real AI model, so do this once on your live site:

- [ ] Sign up with Google, sign out, sign in again
- [ ] Open the tutor, download the model and ask a question
- [ ] Try the tutor on a phone
- [ ] Upload a PDF and ask about it
- [ ] Sign in with a second Google account and confirm it sees none of the first one's data
- [ ] With a spare account, try Settings, Delete my account

---

## The AI tutor

| Choice | Model | Download (graphics / processor) |
| --- | --- | --- |
| Lite (default) | SmolLM2 360M Instruct | 273 to 388 MB / 388 MB |
| Standard | Qwen2.5 0.5B Instruct | 483 to 786 MB / 512 MB |

- Both are open-weight (Apache 2.0). There are no AI API fees.
- WebGPU is used when available, otherwise WASM on the processor. If graphics fails, it falls back by itself, and there's a manual switch.
- Nothing downloads until the user presses the button.
- The model list is in `src/lib/ai/models.ts`. The tutor's instructions are in `src/lib/ai/prompt.ts`.

## Known limits

Read these before you put it in front of students.

- **Small models make mistakes**, especially with multi-step maths. The app says so on screen. A small model also won't always follow the "teach, don't just answer" instruction.
- **PDFs:** text-based only, up to 10 MB and 300 pages. Scans and photos aren't read (no OCR). Document answers use keyword search and only the best few passages, so whole-book summaries are rough.
- **Data:** users are limited to their own records. Activity is written by database triggers, but a determined user can still add messages to their own chats or tick their own lessons through the API. Don't use these numbers for grading.
- **Deleting a chat or document also removes its activity** from your progress numbers.
- **No per-user storage quota or rate limit.** Add one before opening to a large public audience (Supabase's free tier has limited space).
- **No admin screen yet.** Edit lessons as files (below).
- **Offline use** isn't supported.
- **Age and consent:** if your users are children, check the data protection rules that apply to you (in Nigeria, the Nigeria Data Protection Act) and edit `src/app/privacy/page.tsx` to name who runs the site and how to contact them.

## Change or add lessons

Each path is a folder in `content/`:

```
content/algebra-essentials/
  path.json               title, objectives, topics and lesson order
  linear-equations.md     one file per lesson
```

A lesson file starts with `# Title`, then `minutes: 10`, the explanation, `## Practice` and `## Answer`. Then:

```bash
npm run seed:build        # Python 3.9+, writes supabase/seed.sql
```

(On Windows, run `python tools/build_seed.py`.) Run the new `seed.sql` in the SQL Editor. It updates and adds lessons. It doesn't remove ones you deleted, so delete those rows in the Supabase table editor.

## Tests

```bash
npm test            # logic, plus the database security rules on an in-memory Postgres
npm run typecheck
npm run build
```

## Project layout

```
src/
  app/            pages and auth routes ((app) holds the signed-in pages)
  components/     UI, including components/tutor
  lib/ai/         model list, web worker, prompts
  lib/pdf/        PDF checks, text extraction, chunking
  lib/supabase/   browser and server clients
  proxy.ts        session refresh and route protection
supabase/         setup.sql (schema and security), seed.sql
content/          demo lessons
tools/            build_seed.py
tests/
```
