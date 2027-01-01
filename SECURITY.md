# Security notice

The historical SurDix archives include a `.env` file. Any credential that appeared in those archives must be considered exposed.

Before deploying SurDix:

1. Revoke and replace the Cloudflare API token.
2. Review and rotate any Supabase credentials according to project policy.
3. Create a new local `.env` from `.env.example`; never put secrets in ZIP/TAR artifacts.
4. Configure secrets in the deployment provider's encrypted environment settings.
5. Rebuild and redistribute only a sanitized archive.

The public Supabase URL and browser anon key may still require project-level review, but the Cloudflare token is especially sensitive and must not be reused.
