# Repo Doctor

Repo Doctor is an AI-assisted repository workspace with Supabase email authentication, GitHub OAuth, a repository file explorer, code viewer/editor, AI ask/analyse/plan/edit modes, proposed change review and explicit GitHub commits.

## Vercel environment variables

- `NEXT_PUBLIC_SUPABASE_URL` (or `SUPABASE_URL`)
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` (or `SUPABASE_PUBLISHABLE_KEY`)
- `OPENROUTER_API_KEY`
- `OPENROUTER_MODEL` (optional; defaults to `openrouter/free`)
- `REPO_TOKEN_ENCRYPTION_KEY` (base64-encoded 32-byte key; generate with `openssl rand -base64 32`)
- `NEXT_PUBLIC_SITE_URL=https://repodoctor-five.vercel.app`

Enable GitHub as a Supabase Auth provider and request the `repo` scope. Keep the GitHub OAuth App callback URL pointed at the Supabase Auth callback. Add `https://repodoctor-five.vercel.app/auth/callback` to Supabase Auth redirect URLs. The callback stores the provider token encrypted in `repository_connections`; never expose repository tokens or provider keys to browser code.

The existing Supabase schema migration defines `repository_connections.encrypted_access_token` and a unique constraint on user/provider/account. Apply the existing migrations before using the workspace.

## Current feature scope

- Email/password registration and login
- GitHub OAuth connection and repository listing
- Repository tree and text-file viewer/editor
- AI ask, analyse, plan and edit requests through OpenRouter
- Review proposed file content and explicitly approve individual commits

GitHub is the first supported provider. Other Git hosting platforms, durable saved chat/session UI, multi-file diff visualization, branch selection, and automated test execution remain follow-on work. AI output must be reviewed before applying, especially for security-sensitive files.


## Deployment note

The Vercel project is configured for Next.js. Supabase public URL/key and the AES token-encryption key have been configured as Vercel environment variables for production, preview and development. Trigger a fresh deployment after environment changes.
