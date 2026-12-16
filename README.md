# Razvan Pelinari — Selected Themes

A React + Vite portfolio presenting a selection of interface themes and development projects.

## Themes
- **Atelier** — commerce / retail interface
- **Haven** — hospitality website
- **Fieldnotes** — editorial publishing platform
- **PeopleOS** — HR and employee operations dashboard

Theme names are the primary presentation. Original project references and public source links appear inside each case study where appropriate.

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

## Deployment
GitHub Actions builds the Vite application and deploys `dist/` to GitHub Pages. The Vite base path is configured for `/design-portofolio/`.

## Contact form
The contact form forwards submissions to the portfolio owner's email through FormSubmit. The recipient must confirm the initial activation email before messages can be delivered. No email password or private API key is stored in this repository.