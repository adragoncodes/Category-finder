# Dealership Category Finder

A single-page static site. Pick an OEM/make and a department (Sales, Service, Parts, Body Shop) to see the matching business categories.

## Files
- `index.html` — the whole app (HTML/CSS/JS, no build step, no dependencies)
- `netlify.toml` — tells Netlify how to publish the site

## Deploy steps

1. Create a new GitHub repo and push these files:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```
2. In Netlify: **Add new site → Import an existing project → GitHub**, select the repo.
3. Build settings: leave the build command blank, publish directory `.` (already set in `netlify.toml`).
4. Deploy. Netlify will give you a live URL right away.

## Updating categories
All category data lives in the `DATA` array near the top of the `<script>` tag in `index.html`. Edit, add, or remove entries there — each entry is `{ "category": "...", "oem": "...", "department": "..." }`. Use `"Any"` for OEM if a category applies to every make.
