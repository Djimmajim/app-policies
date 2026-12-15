# Google Play privacy disclosures (Legacy GitHub Pages Redirects)

**`$employ-google-play-guy` (Google Play Guy) is the sole authority for policy content; `$employ-network-guy` hosts canonical static HTML under `https://<game>.qwazt.com/`.**

Canonical policy hosting moved on `2026-12-15` to game subdomains under `qwazt.com`. [GitHub Pages (`Djimmajim/app-policies`)](https://djimmajim.github.io/app-policies/) is retained strictly as a legacy redirect + static fallback so previously shipped `internal` builds never hit a `404`.

| Legacy GitHub Pages URL | Canonical `qwazt.com` Target | Disclosure |
|---|---|---|
| [Policy index](https://djimmajim.github.io/app-policies/) | `https://qwazt.com/` | Studio hub (`Kreateey AB` / `Kresln`) |
| [Typer Trainer Privacy Policy](https://djimmajim.github.io/app-policies/typer-trainer/privacy-policy.html) | `https://typertrainer.qwazt.com/privacy-policy.html` | Child-directed AdMob, non-personalized ads (`npa=1`), G rating |
| [Typer Trainer Terms of Service](https://djimmajim.github.io/app-policies/typer-trainer/terms-of-service.html) | `https://typertrainer.qwazt.com/terms-of-service.html` | EEA/UK Trader Terms of Service (`Kreateey AB`, Org.nr `559580-3411`) |
| [Obstinatus Privacy Policy](https://djimmajim.github.io/app-policies/obstinatus/privacy-policy.html) | `https://obstinatus.qwazt.com/privacy-policy.html` | Offline and ad-free |
| [Obstinatus Terms of Service](https://djimmajim.github.io/app-policies/obstinatus/terms-of-service.html) | `https://obstinatus.qwazt.com/terms-of-service.html` | EEA/UK Trader Terms of Service (`Kreateey AB`, Org.nr `559580-3411`) |

## Publication rules

- Host canonical policies as 100% ad-free static HTML at `https://<game>.qwazt.com/privacy-policy.html` and `https://<game>.qwazt.com/terms-of-service.html` (no AdSense or commercial web ads on legal disclosure pages).
- Never break legacy `<slug>/privacy-policy.html` paths shipped in historical `.aab`s — redirect cleanly to `https://<game>.qwazt.com/...` while keeping the fallback body intact.
- Name the app, `Kreateey AB (Kresln)`, and `KreateeySolutions@gmail.com` on each policy page.

```mermaid
flowchart LR
  A["Play Console & current .aab"] --> Q["https://&lt;game&gt;.qwazt.com/privacy-policy.html"]
  L["Historical internal .aab"] --> G["djimmajim.github.io/app-policies/&lt;slug&gt;/"]
  G -->|"meta + JS redirect"| Q
```
