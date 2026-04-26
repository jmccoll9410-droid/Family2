# Family Receipts PWA

A mobile-first receipt app for iPhones. Family members open the hosted link, take a receipt photo, review the AI-extracted fields, save it, and download an Excel file sorted by date.

## Features
- iPhone camera upload
- AI extraction: date, business name, location, final amount, VAT, card last 4, category
- Manual review before saving
- Shared Supabase database
- Receipt image storage
- Excel export
- Home Screen installable PWA

## Setup
1. Create a Supabase project.
2. In Supabase SQL Editor, run `supabase/schema.sql`.
3. Copy `.env.example` to `.env.local` and fill in:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `OPENAI_API_KEY`
4. Install and run:

```bash
npm install
npm run dev
```

5. Deploy to Vercel. Add the same environment variables in Vercel.
6. Open the deployed link on iPhone Safari and choose **Share > Add to Home Screen**.

## Important note
This starter uses a server-side Supabase service role for simplicity. Before sharing widely, add proper Supabase Auth login and tighten Row Level Security policies.
