# Springs Line Pros

Static referral site for sewer and water line repair in Colorado Springs, CO: sewerlinerepaircoloradosprings.us.

- Edit pages in `scripts/content/*.html` (JSON meta block + HTML body). Brand, phone and domain live in `SITE` in `scripts/build.py`.
- Static files live in `static/`. The hero illustration is `scripts/hero.svg`.
- Build: `python3 scripts/build.py` writes `public/`. Do not edit `public/` by hand.
- Audit: `python3 scripts/audit.py` must report `ISSUES: 0` before pushing.
- Cloudflare Pages: no build command, output directory `public`. `functions/` provides `/api/lead` (set `RESEND_API_KEY` and `LEAD_TO_EMAIL`).
- Progress: `STATUS.md`. Step log: `RECORD_REGISTER.md`. Site plan: `PLAN.md`.
