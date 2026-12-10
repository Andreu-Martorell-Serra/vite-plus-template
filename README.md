# Vite+ web template

A reusable starting point for web applications built with Vite+, JavaScript,
and Tailwind CSS. Vite+ brings Vite, Oxlint, Oxfmt, and type checking together
behind one project toolchain.

## Requirements

- Node.js `22.18+`, `24.11+`, or `26+`
- npm

## Getting started

1. Use this folder as a template or copy its files into your new project.
2. Change the `name` field in `package.json` to your project name (lowercase,
   hyphen-separated, with no spaces).
3. Update the page title and description in `index.html`.
4. Install dependencies and start the development server:

   ```bash
   npm install
   npm run dev
   ```

5. Open the URL shown in the terminal (by default,
   [http://localhost:5173](http://localhost:5173)).

Vite+ is installed locally and pinned in `package.json` and the lockfile. You
can run its commands through the npm scripts without installing a global CLI.
Tailwind CSS is configured with the official Vite plugin. Use utility classes
in `src/main.js` and add custom styles in `src/style.css`.

## Code quality

- On commit, Vite+ runs `vp staged` to format staged files with Prettier.
- `npm run format` formats the project with Prettier. `npm run check` verifies
  Prettier formatting and runs Vite+ lint and type checks.
- On every push and pull request, GitHub Actions runs Vite+ checks and a
  production build.

The commit hook is configured by `npm run prepare` when dependencies are
installed in a Git repository. If you run `npm install` before `git init`, run
`npm run prepare` after initializing the repository.

## Push to GitHub

1. Create an empty GitHub repository and use `main` as its default branch.
2. If this folder is not already a Git repository, run these commands from the
   project folder (replace `<USERNAME>` and `<REPOSITORY>`):

   ```bash
   git init
   npm install
   npm run prepare
   git add .
   git commit -m "Initial project setup"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/<REPOSITORY>.git
   git push -u origin main
   ```

To build the production site locally, run `npm run build`. The generated files
are written to `dist/`.

## Available commands

| Command                | Description                               |
| ---------------------- | ----------------------------------------- |
| `npm run dev`          | Starts the Vite+ development server.      |
| `npm run lint`         | Runs Oxlint through Vite+.                |
| `npm run format`       | Formats files with Prettier.              |
| `npm run format:check` | Checks formatting without changing files. |
| `npm run build`        | Creates the production files in `dist/`.  |
| `npm run preview`      | Serves the production build locally.      |
| `npm run check`        | Runs formatting, lint, and type checks.   |

## Project structure

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml
├── .vite-hooks/
│   └── pre-commit
├── index.html
├── public/
│   └── favicon.svg
├── src/
│   ├── main.js
│   └── style.css
├── vite.config.js
├── package.json
└── package-lock.json
```

To add local environment variables, create a `.env.local` file (already ignored
by Git). Variables exposed to the browser must start with `VITE_`. Never put
secrets in them: their values are included in the code sent to the browser.
