# Repo Doctor

AI-assisted repository workspace. Features in this branch: Supabase email authentication, GitHub OAuth, repository selection, file tree and file editor, explicit commit to a new branch, AI analysis and AI chat through server-side OpenRouter endpoints, and saved analysis records.

## Vercel environment
- `OPENROUTER_API_KEY` (server-side secret; never expose it in browser code)
- `OPENROUTER_MODEL` (optional; defaults to `openrouter/auto`)
- `APP_URL` (optional; deployed app URL)

## Supabase
Project ref: `gaunehnjuumwjgyguejv`. The schema migration is tracked under `supabase/migrations/`. Configure Email auth and GitHub OAuth in Supabase Auth. Add the deployed URL to the Supabase redirect allow-list. The browser uses the Supabase publishable key only.

## Limitations
GitHub is the implemented repository provider. GitLab, Bitbucket and Azure DevOps adapters are not yet implemented. AI analysis is advisory, not a test runner. File edits are committed to a new branch; automated PR creation, sandbox execution, and merge approval are not yet implemented. Review all changes before merging.
