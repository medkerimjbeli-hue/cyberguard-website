# CyberGuard Website

The official website for CyberGuard, a free, local-first defensive security toolkit.

## Stack
- Vite + React
- React Router
- Lucide icons
- Netlify static hosting and Netlify Forms

## Local development
```bash
npm install
npm run dev
``

Production build:
```bash
npm run build
npm run preview
``

## Deployment
Connect this repository to Netlify. Build command: `npm run build`. Publish directory: `dist`. The included `netlify.toml` configures both and provides SPA routing.

## Feedback email notifications
The feedback form is configured for Netlify Forms and includes a honeypot field. After the first successful deployment:
1. Open the site in the Netlify dashboard.
2. Go to Forms and confirm that `cyberguard-feedback` is detected.
3. Open Site configuration / Notifications (or Forms notifications, depending on the dashboard UI).
4. Add an email notification for new form submissions and set the recipient to `medkerimjbeli@gmail.com`.
5. Submit a test message and verify delivery.

The frontend does not contain email credentials. Email notifications are **not configured automatically** by this repository; the dashboard step above is required.

## GitHub release integration
The Download page queries the public latest-release API and only displays a direct download when an asset named exactly `CyberGuard.exe` exists. Otherwise, it links to the Releases page. The known Windows GUI version is shown as v1.1; the latest release is not assumed to match that version.

## Screenshots and branding
The current logo and four product screenshots are loaded from the public CyberGuard application repository:
- `assets/cyberguard-icon.png`
- `design_reference/03_Screens_Dark/01_Dashboard_Dark.png`
- `02_Password_Analyzer_Dark.png`
- `03_Password_Generator_Dark.png`
- `04_File_Integrity_Dark.png`

To self-host assets later, add files under `public/assets/logo` and `public/assets/screenshots`, then update the asset constants in `src/App.jsx`.

## Product accuracy
The code excerpts in Code in Motion are based on real files from the application repository. Product descriptions and limitations should be kept aligned with its README and source. Do not describe CyberGuard as an antivirus, full SIEM, AI-powered product, or enterprise security suite.

## Languages and themes
English and French translations live in the `T` object in `src/App.jsx`. Theme and language preferences are persisted in localStorage. Dark is the default.
