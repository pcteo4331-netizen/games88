# Claude Mastery: Who Wants to Be a Millionaire?

A classroom icebreaker quiz game covering AI agents, Cowork, Automation, Projects,
Artifacts, Skills, Plugins, and Vibe Coding — built for non-coder adult learners.

This is a static site (plain HTML/CSS/JS, no build step, no dependencies).

## Deploy via GitHub → Vercel

1. **Create a new GitHub repo** and push these files to it:
   ```bash
   git init
   git add .
   git commit -m "Add Claude Mastery millionaire game"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

2. **Import into Vercel**
   - Go to https://vercel.com/new
   - Select "Import Git Repository" and choose the repo you just pushed
   - Framework Preset: choose **"Other"** (it's a static site — no build command needed)
   - Leave Build Command and Output Directory blank
   - Click **Deploy**

3. Vercel will serve `index.html` at your project's root URL automatically.

## Run locally

Just open `index.html` in any browser — no server required.

## Files

- `index.html` — the full game (HTML, CSS, and JavaScript in one file)
- `vercel.json` — minimal Vercel config (clean URLs)
