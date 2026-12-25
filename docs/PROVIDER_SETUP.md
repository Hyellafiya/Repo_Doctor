# Repo Doctor provider setup

## Required existing environment
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` (or `SUPABASE_PUBLISHABLE_KEY`)
- `OPENROUTER_API_KEY`
- `REPO_TOKEN_ENCRYPTION_KEY` (used by the existing token sealing utility)

## GitHub
Configure the GitHub OAuth provider in Supabase. The GitHub OAuth App callback URL must remain:
`https://YOUR_SUPABASE_PROJECT.supabase.co/auth/v1/callback`

Add the Repo Doctor redirect URL to Supabase Auth's allowed redirect URLs:
`https://repodoctor-five.vercel.app/auth/callback`

Grant the GitHub OAuth app the repository scope. To run the included workflow dispatch, also grant the `workflow` scope.

## GitLab
Create a GitLab OAuth application with these redirect URI(s):
- Production: `https://repodoctor-five.vercel.app/api/connections/gitlab/callback`
- Preview: use the exact Vercel preview domain plus `/api/connections/gitlab/callback` when testing preview deployments.

Enable the authorization-code flow and grant `read_api`, `read_repository`, `write_repository`, and `api` (for creating pipelines). Add these Vercel environment variables:
- `GITLAB_CLIENT_ID`
- `GITLAB_CLIENT_SECRET`

## Bitbucket
Create a Bitbucket OAuth consumer. Configure callback URL:
`https://repodoctor-five.vercel.app/api/connections/bitbucket/callback`

Grant repository read and write permissions and Pipelines read/write access. Add these Vercel environment variables:
- `BITBUCKET_CLIENT_ID`
- `BITBUCKET_CLIENT_SECRET`

## Agent safety
The agent can plan, inspect additional repository files, draft changes, and run an independent review pass. It does not write to a repository automatically. Each proposed file must be approved before the workspace commits it. The agent reports suggested validation commands; it does not claim to have run those commands unless an actual CI result is returned.

## Provider notes
GitHub, GitLab, and Bitbucket are supported for repository listing, branch listing, file browsing, reading, and approved file writes. Automated workflow dispatch is currently GitHub-only. Large repositories and providers that paginate directory listings may require additional paging before every file is visible.
