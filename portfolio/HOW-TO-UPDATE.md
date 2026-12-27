# How to update your portfolio

Your site rebuilds itself every time you save a change to `portfolio/index.html` on GitHub. No other steps are needed.

1. Open https://github.com/akashsubbu/notes-site/blob/main/portfolio/index.html
2. Click the pencil icon (Edit this file).
3. Near the top of the `<script>` section:
   - `PROFILE` holds your name, role, summary, LinkedIn and GitHub links, skills, education and contact text.
   - `PROJECTS` holds each project card.
   - `LEARNING` holds the list of what you are studying.
4. Click "Commit changes". The live site updates in about a minute.

Optional buttons: fill in `email` and `resume` in `PROFILE` to show "Email me" and "Download CV".
For the CV, upload a PDF to the `portfolio` folder and set `resume: "cv.pdf"`.

LinkedIn cannot be synced automatically, because LinkedIn does not offer public access to profile data.
When you change your LinkedIn headline, skills or education, update `PROFILE` to match.
