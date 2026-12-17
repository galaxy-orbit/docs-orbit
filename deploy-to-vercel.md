# Deploying the Docs to Vercel

This guide deploys the `docs-orbit` VitePress site (English at `/`, Vietnamese at `/vi/`) to Vercel. The project already ships the required configuration.

## How `docs-orbit` is deployed today

The site is live at **[galaxy-orbit-framework.vercel.app](https://galaxy-orbit-framework.vercel.app/)** and is connected to the `galaxy-orbit/docs-orbit` repository: **Vercel rebuilds and deploys it automatically on every push to `main`** (production branch), using the `vercel.json` in the repository root. No manual `vercel` command is needed for normal documentation updates.

`docs-orbit` is versioned and released independently of the npm packages: it is a private workspace-style docs project (not published to npm), and the framework release flow (`changeset version` + `scripts/sync-repo.sh <pkg> push` for the standalone `orbit-<name>` repositories) does not deploy it — pushing docs changes to `main` is the deploy. See [Release & publishing](/guide/architecture#release-publishing) for the package release flow.

The rest of this page keeps the from-scratch dashboard/CLI instructions (useful for a fork, a new Vercel project, or the first-time setup) plus troubleshooting for failed builds.

## Current configuration

### `package.json`

```json
{
  "name": "orbit-docs",
  "version": "1.0.0",
  "type": "module",
  "private": true,
  "scripts": {
    "dev": "vitepress dev",
    "build": "vitepress build",
    "docs:build": "vitepress build",
    "preview": "vitepress preview"
  },
  "devDependencies": {
    "vitepress": "^1.0.0",
    "vue": "^3.4.0"
  }
}
```

### `vercel.json`

```json
{
  "buildCommand": "npm run docs:build",
  "outputDirectory": ".vitepress/dist",
  "installCommand": "npm install",
  "framework": "vitepress",
  "cleanUrls": true
}
```

VitePress is installed as a devDependency; install with `bun install` / `npm install` before building. Always verify locally with `bun run build` (the build fails on dead internal links) before deploying.

## Option 1: Deploy via the Vercel dashboard (recommended)

1. Go to [vercel.com](https://vercel.com) and sign in.
2. Click **New Project**.
3. Import the repository containing `docs-orbit`:
   - If GitHub is connected, pick the repository from the list.
   - Otherwise connect GitHub and select it.
4. Under **Configure Project**:
   - Framework Preset: **Other**
   - Build Command: `npm run docs:build`
   - Output Directory: `.vitepress/dist`
   - Install Command: `npm install`
5. Click **Deploy**. When the build finishes you get a public URL for the documentation site.

## Option 2: Deploy with the Vercel CLI

### Install the Vercel CLI

```bash
npm install -g vercel
```

### Sign in

```bash
vercel login
```

### Deploy the project

Run from the docs project directory:

```bash
cd docs-orbit
vercel
```

Answer the prompts:
- "Set up and deploy?" → `Y`
- "Which scope do you want to deploy to?" → pick the appropriate scope
- "Found project \"orbit-docs\". Link to it?" → `Y` on subsequent deploys
- Configuration values:
  - Build Command: `npm run docs:build`
  - Output Directory: `.vitepress/dist`
  - Install Command: `npm install`

## Custom domain (optional)

After a successful deploy:

1. Open the Vercel dashboard.
2. Select the project.
3. Go to **Settings → Domains**.
4. Add the desired domain and follow the DNS instructions.

## Auto-deploy

With `vercel.json` in place and the Vercel project connected to `galaxy-orbit/docs-orbit`, Vercel rebuilds and deploys the site on every push to `main` (the production branch). Pull requests from the same repository get preview deployments; every push to `main` updates production. Only the committed `docs-orbit/` tree is deployed — run `bun run docs:build` locally before pushing so dead links fail in review rather than in the Vercel build log.

## Troubleshooting

If a deploy fails:

1. Re-check the scripts in `package.json`.
2. Confirm `vercel.json` is present and valid.
3. Inspect the build log in the Vercel dashboard for the specific error.
4. Run `bun run build` locally — dead links, missing pages or invalid sidebar entries surface as build errors.

## Useful links

- [Vercel documentation](https://vercel.com/docs)
- [VitePress documentation](https://vitepress.dev/)
