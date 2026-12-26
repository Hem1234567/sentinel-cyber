# Sentinel Cyber

A student project for reviewing application logs and alerts in a React dashboard. The project groups events by project so that a reviewer can inspect a log table and an alert feed in one place.

## How the components fit together

- [React client](Finalyear_Project/client/src/) contains authentication, project settings, a log table and an alerts feed.
- [Database schema](Finalyear_Project/schema.sql) describes the Supabase storage layer.
- [Ingestion function](Finalyear_Project/supabase/functions/ingest-log/) handles incoming events.

## Local development

Use Node.js with npm and an isolated Supabase development project. Review the [architecture](Finalyear_Project/ARCHITECTURE.md) and schema before applying it to an empty development database. Configure the ingest-log function in that environment if testing ingestion.

From the repository root, run these commands.

```sh
cd Finalyear_Project/client
npm ci

```

Create an untracked `.env.local` in the client directory. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to the development project URL and browser-safe anonymous key. The API URL in the example file alone is insufficient. Keep privileged keys out of the browser and version control. Run `npm run dev` and open the local URL printed by Vite.

For a manual check, sign in with a test account, select a test project and check the log table with synthetic events. Check the empty state separately. Use synthetic data in screenshots.
