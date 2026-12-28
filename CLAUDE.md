# Corbin's Corner

A daily news site for kids. Real news rewritten so a kid understands it, styled as a spaceship's computer. The top of the page is a sliding carousel of the day's 5 most important stories (`lead` in the issue file).

## How it works

Plain static site. No framework, no build step, no database.

```
public/index.html              The whole site: HTML, CSS, JS. Design is approved.
public/editions/index.json     Array of issue dates. The page sorts it, newest first.
public/editions/YYYY-MM-DD.json  One file per issue. Never delete or rewrite old ones.
public/img/                    Photos, named YYYY-MM-DD-<story id>.jpg for new issues.
docs/daily-issue.md            Editorial rules and the issue format. Follow exactly.
```

- The page loads `editions/index.json`, opens the newest issue, and shows "Past issues" (Older / date list / Newer) once there are two or more issues. `?date=YYYY-MM-DD` opens a past issue.
- Publishing an issue = add its JSON and photos, and add its date to `index.json`.
- Quiz answers are kept in the browser's localStorage per issue. No accounts, no tracking. Keep it that way.
- Rank builds across days: 32 ranks (Cadet, Navigator, Pilot, Commander, Captain, Commodore, General, Admiral, four levels each), set by the total of first-try right answers over all issues (`R` in the script). Each question counts once; practice runs don't. It is saved in the browser's localStorage under `corner-first-tries`: never rename that key or the story ids, or readers lose their rank. The header shows a small, subtle meter with a tall tick per major rank and a quiet "How to rank up" link. Keep it small.
- Every rank-up plays a celebration (`party`): a rocket, confetti and the new rank. It's calmer when the visitor's device asks for reduced motion. `?preview=rankup` or `?preview=level` plays it without changing a rank.
- The menu and story order are fixed in `index.html` (`MENU`, `ORDER`): Big News, Science, World, Local, Tech, Animals, Sports (tennis, then supercross).
- `chess` and `scout` are extra sections, not stories: no quiz, no menu link. `scout` is optional and the page hides it when the key is missing.
- A story with no `img` shows a colored globe instead of a photo.

Run locally: `npx serve public` (opening the file directly won't work, because the page fetches JSON).

## How it goes live

1. **GitHub and Vercel.** Public repo. Vercel project with no framework and no build, serving `public/`. Every push to `main` deploys. Live at https://corbins-corner.vercel.app, no custom domain for now, no login for readers.
2. **Daily issues.** A scheduled Claude task writes each issue and commits it to `main` before 7:00 a.m. Central. It adds one file in `public/editions/`, updates `public/editions/index.json`, and adds photos to `public/img/`. It changes nothing else. There is no news generator and no API key in this repo.
3. **If Vercel won't deploy those commits** because of who the author is, use a deploy hook called from a GitHub Action, with the URL stored as a secret.

## Rules

- No secrets in the code or commits. A deploy hook URL counts as a secret.
- Never add personal details about any reader or family: names, ages, schools, photos or locations. This repo is public.
- A Vercel address is public. `vercel.json` asks search engines not to list the site, but that is not a lock. The address is open on purpose, with no login.
- Don't redesign the page unless the owner asks. It is inspired by space games but uses no game's logo, name, screens or characters. Keep it original.
- Photos: freely licensed only, credited in the footer. No agency or press photos. No recognizable public figures.
- After any change, check the page at phone width (390px) and desktop.
