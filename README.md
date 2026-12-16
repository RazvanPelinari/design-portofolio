# Razvan Pelinari — Selected Themes

A React + Vite portfolio presenting original, independently implemented interface themes.

## Themes
- **Atelier** — commerce / retail interface
- **Haven** — hospitality website
- **Fieldnotes** — editorial publishing platform
- **PeopleOS** — HR and employee operations dashboard

The original applications are used only as visual references. Their source code is not imported into this portfolio.

## Stack
React 19, Vite, JavaScript and CSS. The public portfolio is self-contained and does not require a database or Supabase connection.

## Local development
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
```

## Deploy to Netlify
1. Import this GitHub repository into Netlify.
2. Use the build command `npm run build` and publish directory `dist`. These settings are also defined in `netlify.toml`.
3. In the Netlify site dashboard, open **Forms** and enable form detection.
4. Trigger a new deploy after enabling form detection.
5. Under **Forms → Submission notifications**, add an email notification to `pelinarirazvan@icloud.com`.

The contact form uses Netlify Forms. It is registered through the static `public/__forms.html` skeleton because the visible form is rendered by React. No FormSubmit endpoint, email password, or private API key is used.

## Hosting
The Vite build uses a root-relative base path for Netlify hosting.