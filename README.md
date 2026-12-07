# Aditya React Portfolio

A responsive single-page portfolio built with React and Vite.

## Features
- About, Skills, Projects, Resume, and Contact sections
- Responsive navigation for mobile and desktop
- Projects section loaded with `React.lazy()` and `Suspense`
- Lazy loading for the projects component; project cards are rendered only when that module loads
- Contact form opens the visitor's default email app
- Production build minifies and bundles JavaScript and CSS with Vite

## Run locally

1. Install Node.js (LTS) from https://nodejs.org/
2. Extract this ZIP and open the `react-portfolio` folder in VS Code.
3. Open Terminal in VS Code.
4. Run:

   ```bash
   npm install
   npm run dev
   ```

5. Open the local URL shown in the terminal (usually `http://localhost:5173`).

## Create and test a production build

```bash
npm run build
npm run preview
```

Vite creates the optimized production site in the `dist` folder. The preview command serves that production build locally.

## Personalize before publishing

Search the project for `hello@example.com` and replace it with your real contact email. Update:
- LinkedIn and GitHub profile links in `src/main.jsx`
- Resume button with a link to your PDF resume
- Project names, descriptions and technologies in `src/projects.jsx`
- Education and profile text in `src/main.jsx`

The project currently uses illustrative project preview artwork made with CSS. Replace these with screenshots of your own projects when available.

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. Sign in at https://vercel.com/ and import the repository.
3. Framework preset: **Vite**.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Deploy. Vercel provides an HTTPS URL automatically.

## Deploy to Netlify

1. Push this folder to GitHub and import it at https://app.netlify.com/.
2. Build command: `npm run build`.
3. Publish directory: `dist`.
4. Deploy. Netlify provides an HTTPS URL automatically.

## Troubleshooting
- If `npm` is not recognized, install Node.js LTS and restart VS Code.
- If the page does not open, check that the terminal is in the folder containing `package.json`.
- If a port is already in use, Vite will offer another local port.
- Replace all placeholder links and email addresses before sharing the portfolio publicly.
