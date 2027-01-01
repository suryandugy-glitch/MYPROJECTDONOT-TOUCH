# SurDix

SurDix is a React + Vite frontend archive containing the source and production build for the SurDix project. This repository stores release archives rather than the extracted application source.

## Archive contents

- `SurDix_final.zip` — complete source/build archive.
- `SurDix_small.tar.gz` — smaller equivalent archive.
- The archive contains React/TypeScript source, Vite configuration, Supabase integration, authentication screens, upload flows, dashboard routes, static assets, and a prebuilt `dist/` directory.

## Run on another computer

1. Install Node.js 20 LTS or newer.
2. Extract `SurDix_final.zip` (or `SurDix_small.tar.gz`) into a new folder.
3. Open a terminal in the extracted project root.
4. Remove any copied `.env` file and create a local `.env` from `.env.example`.
5. Add only rotated, least-privilege credentials to the local `.env`.
6. Install and run:

```bash
npm install
npm run dev
```

For a production check:

```bash
npm run lint
npm run build
npm run preview
```

## Deployment

The generated `dist/` directory is suitable for Vercel, Netlify, Cloudflare Pages, or GitHub Pages. Configure environment variables in the host dashboard; never commit them into an archive or repository.

## Current status

This repository is a handoff/archive package. It does not contain the extracted source tree needed for direct development in GitHub. The next maintainable step is to restore the source files to a normal repository layout, remove generated logs/backups, add automated checks, and connect deployment from that source repository.

## Security warning

The historical archives contain a checked-in `.env` file. Treat those credentials as compromised, rotate them immediately, and do not redistribute the existing archives. See [SECURITY.md](SECURITY.md).

## License

See [LICENSE](LICENSE).
