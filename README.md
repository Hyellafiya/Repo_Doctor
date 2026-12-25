# Repo Doctor

Repo Doctor is an AI-assisted repository workspace with Supabase authentication, GitHub/GitLab/Bitbucket connections, repository browsing, code editing, AI analysis, proposed patch review, and explicit approval before repository writes.

## Vercel environment variables

- `NEXT_PUBLIC_SUPABASE_URL` (or `SUPABASE_URL`)
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` (or `SUPABASE_PUBLISHABLE_KEY`)
- `OPENROUTER_API_KEY`
- `OPENROUTER_MODEL` (optional; defaults to `openrouter/free`)
- `REPO_TOKEN_ENCRYPTION_KEY` (base64-encoded 32-byte key; generate with `openssl rand -base64 32`)
- `NEXT_PUBLIC_SITE_URL=https://repodoctor-five.vercel.app`
- `GITLAB_CLIENT_ID` and `GITLAB_CLIENT_SECRET` for GitLab OAuth
- `BITBUCKET_CLIENT_ID` and `BITBUCKET_CLIENT_SECRET` for Bitbucket OAuth

See [Provider setup](docs/PROVIDER_SETUP.md) for OAuth application setup and exact callback URLs.

## Capabilities

- Email/password authentication through Supabase.
- Connect GitHub through the Supabase GitHub OAuth provider; connect GitLab and Bitbucket through direct OAuth authorization-code flows.
- List repositories, branches, and repository files across all three providers.
- Read and edit text files in the workspace.
- Ask, analyse, plan, and request AI-generated edits through OpenRouter.
- Run the three-stage engineering agent: create a plan, inspect additional repository files, draft a patch, and independently review it.
- View line-level changes and approve individual file writes.
- Save and restore AI sessions.
- Dispatch the included GitHub Actions validation workflow for GitHub repositories.

## Security model

Provider access tokens are sealed server-side and are never returned to browser code. All provider API routes require an authenticated Supabase session. AI proposals are not committed automatically; users approve each file write. The agent does not execute arbitrary shell commands or claim that suggested tests have run.

## Current limitations

- GitHub Actions dispatch and CI status reporting are GitHub-only.
- GitLab and Bitbucket CI status integrations are not yet included.
- Directory APIs currently read the first provider page; very large repositories may need pagination.
- The agent proposes reviewed changes; it does not autonomously execute untrusted code or tests.
