# Razvan Pelinari — Developer Portfolio

A full React 19 + TypeScript + Vite portfolio with animated navigation, project gallery, project detail pages, responsive layouts, and an optional Supabase-backed publishing studio.

## Deployment

The site is published to GitHub Pages at:

https://razvanpelinari.github.io/design-portofolio/

The GitHub Actions workflow restores the application source, installs dependencies, builds the Vite app, and deploys the `dist/` directory. The Vite base path is configured for this repository and routing uses HashRouter for GitHub Pages compatibility.

## Local development

The full application source is stored in the repository under `.source/` as compressed archive chunks. The deployment workflow restores it automatically. To unpack locally, concatenate the chunks, decode Base64, and extract the XZ archive:

```bash
cat .source/part-* | base64 --decode | tar -xJf -
cd design-portfolio
npm install
npm run dev
```

## Optional publishing studio

The app can use Supabase for its private publishing studio and public design library. Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as environment variables / GitHub Actions secrets and run the SQL migration in `supabase/migrations/001_design_library.sql`. The public portfolio works without Supabase using its bundled project entries. Never expose a Supabase service-role key in the frontend.
