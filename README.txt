
GTA VI Countdown — Shareable Link (PWA)
======================================

This folder is a tiny web app you can host anywhere. When friends open the link,
everyone sees the same live countdown (synced to May 26, 2026 00:00 UTC).

Optional background trailer video:
- Add `?video=<DIRECT_MP4_URL>` to the link you share.
  Example: https://yourdomain.com/index.html?video=https%3A%2F%2Fcdn.yourhost.com%2Fgta6.mp4
- iOS only autoplays muted video, which this app does automatically.

Quick Deploy Options
--------------------
1) GitHub Pages (free)
   - Create a new repo named `gta6-countdown`.
   - Upload all files in this folder.
   - Settings → Pages → Deploy from branch → Select `main` and `/ (root)`.
   - Your link will look like: https://<your-username>.github.io/gta6-countdown/

2) Netlify (easiest drag & drop)
   - Go to https://app.netlify.com/drop and drop this folder.
   - It gives you a public URL immediately. Share that link.

3) Vercel
   - Install Vercel CLI, run `vercel` in this folder, follow prompts.

4) Any static host (S3/CloudFront, Firebase Hosting, etc.)
   - Serve `index.html` as a static file at some URL; make sure the other files are reachable.

iPhone Tip
----------
- In Safari, tap Share → Add to Home Screen to install as an app.
- Fullscreen button inside the app hides the browser UI during viewing.

Customization
-------------
- Accent color: add `?accent=%23ff00aa` (use hex color with %23 for '#').
- You can combine: `?video=<url>&accent=%23ff00aa`

Enjoy!
