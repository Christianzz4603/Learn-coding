# CodeLearn

A small, plain-text site for learning to code in Python, C++, Java, and
JavaScript — one page per language, each covering: Hello World, variables,
control flow, functions, and a worked example. No build step, no
framework — just HTML, CSS, and a tiny bit of JS for the mobile menu.

## File structure

```
codelearn/
├── index.html        Home page / language picker
├── python.html
├── cpp.html
├── java.html
├── javascript.html
├── css/style.css      Shared styling
├── js/main.js          Mobile nav toggle
└── render.yaml         Optional Render Blueprint config
```

## Run it locally

No build tools needed. Either:

- Open `index.html` directly in a browser, or
- Serve it locally so relative links behave exactly like production:
  ```
  cd codelearn
  python3 -m http.server 8000
  ```
  then visit `http://localhost:8000`.

## Deploy to Render (onrender.com)

**Option A — Dashboard (no render.yaml needed)**
1. Push this folder to a GitHub or GitLab repository.
2. In the Render dashboard, click **New +** → **Static Site**.
3. Connect the repository.
4. Leave **Build Command** empty.
5. Set **Publish Directory** to `.` (the repo root, since these files sit at the top level).
6. Click **Create Static Site**. Render gives you a `https://<your-app>.onrender.com` URL.

**Option B — Blueprint (uses the included render.yaml)**
1. Push this folder to a repository, with `render.yaml` at the root.
2. In the Render dashboard, click **New +** → **Blueprint**.
3. Connect the repository — Render reads `render.yaml` and creates the static
   site automatically.

Either way, every push to your connected branch redeploys the site
automatically.

## Adding another language

1. Copy `python.html` to `<language>.html`.
2. Update the `<title>`, headings, and code examples.
3. Update the sidebar `<nav>` block in **every** HTML file to add the new
   link (there's no shared template — it's plain HTML, so the sidebar is
   repeated on each page).
4. Update the "Where to go next" links at the bottom of the new page and
   adjust the prev/next links on the pages next to it.
