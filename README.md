# Smart Attendance 702211 | Business Finance 1

Responsive static frontend prototype for **GitHub Pages**. Thai teacher dashboard, projector view, rotating QR every 30 seconds, sample roster CSV import, and student verification/check-in interaction. It uses **demonstration data only**, and **does not implement secure student authentication, PIN storage, QR verification, or Supabase persistence**. Do not use it to record actual student attendance until a secured backend is implemented.

## Deploy on GitHub Pages

1. Sign in to GitHub and create a new **private** repository named `smart-attendance-702211` (subject to your GitHub Pages plan's visibility rules).
2. Upload all files and the `.github/workflows/pages.yml` workflow to the repository `main` branch. Include hidden `.github` directory.
3. Under **Settings > Pages**, choose **GitHub Actions** as the Build and deployment source.
4. Open **Actions > Deploy GitHub Pages** and verify a successful run.
5. The URL should be `https://wisuttorn-dee.github.io/smart-attendance-702211/` once GitHub reports successful deployment. This URL is **not live until deployment is completed**.

## CSV format

```csv
id,name,section
65010001,กิตติพงษ์ วัฒนชัย,001
65010002,พิมพ์ชนก สุขใจ,001
```

Import is local to the browser session and not persistent. Do not upload real personal data to this demo.

## Architecture for production

GitHub Pages serves frontend only. Supabase must securely implement course roster, teacher access, student activation with individual one-use codes, PIN hashing and rate-limiting, server-issued QR token rotating every 30 seconds with token expiry up to 60 seconds, check-in challenge (90 seconds after QR redemption), server clock attendance, attendance uniqueness constraint, Realtime projector subscription and access policies. None of these protections can be enforced with client-side JavaScript alone. All credentials and server secrets must stay outside the public GitHub Pages bundle.

Latest update: successful check-ins display newest first on both the teacher dashboard and projector screen. The list automatically returns to the top when a new check-in arrives. No pending check-ins, late category, or attendance percentages are displayed.

**Version note:** This ZIP contains the GitHub Pages static demonstration, NOT the separate Lovable/React application source. The production Supabase integration is not contained in this ZIP.
