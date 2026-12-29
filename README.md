# Darshak Alapati — Portfolio

Personal portfolio website for **Darshak Alapati**, Data Scientist & Software Engineer.
Live at: https://darshakalapati.com

A single-file, dependency-light site (`index.html`) with a Three.js 3D background,
animated hero, and responsive layout. No build step required.

## Local preview
Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Deploy
This repo is set up for **continuous deployment**. Any push to the `main`
branch automatically rebuilds and publishes the live site.

- Hosting: Vercel (see `vercel.json`)

## Making changes
1. Edit `index.html`.
2. Commit and push:
   ```bash
   git add .
   git commit -m "Update portfolio content"
   git push
   ```
3. The live site updates automatically within ~1 minute.

## Structure
```
.
├── index.html                    # the entire site
├── vercel.json                   # Vercel config (clean URLs + headers)
├── Darshak_Alapati_Resume.pdf    # resume linked from the site
├── *.png, *.jpg                  # photos, icons and the link preview
└── README.md
```
