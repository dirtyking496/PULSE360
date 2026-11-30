# Deployment guide
## Vercel
1. Import the Git repository and select branch `main` after the pull request has been reviewed and merged.
2. Framework preset: Vite; build command `npm run build`; output directory `dist`.
3. Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Preview/Production environments only after creating the Supabase project.
4. Redeploy and test auth, CRUD, RLS, and app routes.

## Supabase setup
1. Create a project, set authentication redirect URLs, and configure providers.
2. Apply the SQL migration in `supabase/migrations` using Supabase migration workflow.
3. Use the publishable/anon client key only in browser app. Keep service role and provider OAuth secrets server-side.
4. Test policies with multiple users before storing real data.

## Social integrations
Meta and TikTok OAuth flows require developer app registrations, reviewed permissions where required, callback URLs, and server-side token storage. This repository does not contain tokens or pretend integrations are active.

## CI
GitHub Actions runs typecheck and build on pushes to main and pull requests.
