# 居家維護計畫

A cute, mobile-first static page (Traditional Chinese) that lays out the home maintenance plan: weekly schedule, December Saturday zone-rotation cleaning, Sunday tidying, YKK screen-window repair progress, electric toothbrush storage options (Yamazaki tower 1881/1882), and quarterly home checks.

- Live: https://home-care-plan.web.app
- Firebase project: `fukoka-travel`
- Hosting site id: `home-care-plan`

## Layout

```
public/index.html   # the whole site: one HTML file with inline CSS, no JS, no webfonts
firebase.json       # Hosting config (site: home-care-plan, public: public)
.firebaserc         # default project: fukoka-travel
```

## Update and redeploy

1. Edit `public/index.html` (all content and styles are in this one file).
2. Preview locally (optional):
   ```bash
   npx -y firebase-tools serve --only hosting
   ```
3. Deploy:
   ```bash
   npx -y firebase-tools deploy --only hosting:home-care-plan --project fukoka-travel
   ```
4. Commit and push:
   ```bash
   git add -A && git commit -m "Update home care plan" && git push
   ```

If the CLI isn't logged in: `npx -y firebase-tools login`.
