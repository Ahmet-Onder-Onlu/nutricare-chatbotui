# NutriCare

A chat assistant for nutrition and food–drug interactions that answers from database records and cites its sources. Developed as a TÜBİTAK 2209-A research project.

**Live application:** [www.nutricaretek.com](https://www.nutricaretek.com)

![NutriCare chat and database search](public/readme/nutricare-demo.gif)

## How it works

NutriCare extracts food and drug names from a question, looks them up in a Supabase/PostgreSQL database through the Model Context Protocol (MCP), and writes an answer based on the matching records and their sources.

```mermaid
flowchart LR
    U[Question] --> E[Gemini: extract food and drug names]
    E --> V[Schema validation]
    V --> M[MCP: read-only clinical search]
    M --> D[(Supabase / PostgreSQL + RLS)]
    D --> R[Matching source records]
    R --> A[Gemini: answer with sources]
```

- States clearly when no matching record exists.
- Recommends consulting a physician when the clinical situation is unclear.
- Provides direct food and drug search alongside chat.
- The initial dataset contains 159 records.

> NutriCare is for information only. It does not diagnose, prescribe or replace professional medical advice.

## Technology

Next.js, React, TypeScript, Tailwind CSS, Supabase (Auth and PostgreSQL), Google Gemini and the Model Context Protocol SDK.

## Local development

Requires Node.js 20, Docker and the Supabase CLI.

```bash
npm install
supabase start
cp .env.local.example .env.local   # add the Supabase values and GOOGLE_GEMINI_API_KEY
npm run db-types
npm run dev
```

Run the unit tests with `npm test` and the type check with `npm run type-check`.

## Acknowledgements and license

NutriCare is built on [Chatbot UI](https://github.com/mckaywrigley/chatbot-ui) by Mckay Wrigley. Released under the [MIT License](license).
