# Forager

**Type in a crypto project's name and get a research report built from live web results.**

Forager searches the web, checks that the name really is a crypto project, then streams a structured report to the page as it is written. You can save reports to a shared Vault and reopen them later.

[![Open in Bolt](https://bolt.new/static/open-in-bolt.svg)](https://bolt.new/~/sb1-zkjzs1kr)

## What's in a report

Every report has the same seven sections:

1. Project overview
2. Tokenomics
3. Team and backers
4. Strengths
5. Red flags
6. Bear case: the argument for why the project could fail
7. Verdict, with a 1 to 10 score for how much could be verified

The prompt tells the model never to shill, and to say when information is missing instead of guessing.

## How it works

```mermaid
flowchart TD
  A[You enter a project name] --> B[Supabase Edge Function]
  B --> C[Two web searches in parallel: general and crypto-specific]
  C --> D{Is this a crypto project?}
  D -- No --> E[Stop and explain why]
  D -- Not sure --> F[Write the report with a limited-data notice]
  D -- Yes --> G[Write the report]
  F --> H[Stream to the page]
  G --> H
  H --> I[Save to the Vault]
```

| Part | Built with |
| --- | --- |
| Website | React 18, TypeScript, Vite, Tailwind CSS, React Router |
| Backend | One Supabase Edge Function, running on Deno |
| Web search | Serper, a Google Search API |
| AI model | Llama 3.3 70B, hosted on Groq |
| Database | Supabase Postgres with row-level security |

## How it was built

**1. The first version.** The project started in Bolt from its Vite, React and TypeScript template. That version already had three pages (search, report and Vault), a `reports` table and one Edge Function that searched the web and then wrote a report.

**2. Keeping the API keys off the page.** The browser never talks to Groq or Serper. It calls the Edge Function, which holds both keys as secrets. The function passes the report back piece by piece as server-sent events, so you can start reading before it finishes.

**3. Tightening database access.** At first, anyone could insert any row. The next two migrations replaced that rule: a saved report must now either have no owner or belong to the signed-in user who saved it.

**4. Working out what counts as a crypto project.** This took three attempts, all in [`supabase/functions/research/index.ts`](supabase/functions/research/index.ts):

| Attempt | How it decided | What changed next |
| --- | --- | --- |
| 1 | Looked for crypto and sports keywords in the search results | Replaced the word lists with an AI check |
| 2 | Asked the AI about the name *before* searching | Moved the check after the search, so it could use live results |
| 3, current | Searches first, then has the AI judge the name from those results | |

The current version has three answers instead of two: confirmed, uncertain and not crypto. Only a clear "not crypto" stops the report. New or obscure projects still get one, with a notice that data is limited. If the check itself fails, Forager treats the project as uncertain instead of blocking it.

## Run it yourself

You need Node.js, a [Supabase](https://supabase.com) project, a [Groq](https://console.groq.com) API key and a [Serper](https://serper.dev) API key.

**1. Get the code**

```bash
git clone https://github.com/Emediong-Etuk/Forager-AI.git
cd Forager-AI
npm install
```

**2. Add your Supabase details** in a new file named `.env`:

```bash
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

**3. Set up the backend.** This creates the table, stores your keys and deploys the function:

```bash
npx supabase init
npx supabase login
npx supabase link --project-ref your-project-ref
npx supabase db push
npx supabase secrets set GROQ_API_KEY=your-groq-key SERPER_API_KEY=your-serper-key
npx supabase functions deploy research
```

**4. Start the site**

```bash
npm run dev
```

Other commands: `npm run build`, `npm run typecheck` and `npm run lint`.

## Project layout

```
src/pages/HomePage.tsx               Search box
src/pages/ReportPage.tsx             Streams and saves a report
src/pages/VaultPage.tsx              Lists saved reports
supabase/functions/research/         Search, crypto check and report writing
supabase/migrations/                 Database table and access rules
```

## Good to know

- **The Vault is shared.** There is no sign-in yet, so everyone using the same deployment sees every saved report.
- **Reports are stored in Supabase, not on a blockchain.** Some text in the app says "on-chain", but this repository has no on-chain storage.
- **Reports can be wrong.** They are written by an AI from a handful of search results. Check the facts yourself. This is not financial advice.
- There are no automated tests yet.
