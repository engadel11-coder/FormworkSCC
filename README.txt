Adel form-calc — ACI 347R Formwork Pressure (with SCC mode)
===========================================================

Files:
  index.html            main app
  manifest.json         PWA manifest
  sw.js                 service worker (offline)
  favicon-32.png / apple-touch-icon.png / icon-192/512(.maskable).png   icons

INSTALL AS AN APP (recommended):
  Host the folder over HTTPS (GitHub Pages / Netlify), open it in the phone
  browser, then "Add to Home screen" / "Install app".
  (Service worker + install need https or localhost — not file://.)

QUICK OPEN (no install):
  Just open index.html in any browser. Calculator works fully; only the
  offline service worker won't register from file://.

NEW: "Concrete type" selector
  - Conventional  -> ACI 347R equations A/B (Cw, Cc)
  - Self-consolidating (SCC) -> full hydrostatic P = rho*g*h
    (Cc is disabled; ACI 347R A/B do not apply to SCC)
