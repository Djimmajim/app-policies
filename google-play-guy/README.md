# Google Play privacy disclosures

**`$employ-google-play-guy` (Google Play Guy) is the sole authority for all Google Play operations in this repository, including public privacy disclosures.**

[GitHub Pages](https://djimmajim.github.io/app-policies/) serves these files directly.

| Public page | Source | Disclosure |
|---|---|---|
| [Policy index](https://djimmajim.github.io/app-policies/) | [../index.html](../index.html) | Links to both policies |
| [Typer Trainer](https://djimmajim.github.io/app-policies/typer-trainer/privacy-policy.html) | [../typer-trainer/privacy-policy.html](../typer-trainer/privacy-policy.html) | Child-directed AdMob, non-personalized ads (`npa=1`), G rating |
| [Obstinatus](https://djimmajim.github.io/app-policies/obstinatus/privacy-policy.html) | [../obstinatus/privacy-policy.html](../obstinatus/privacy-policy.html) | Offline and ad-free |

## Publication rules

- Never move, rename or break a `<slug>/privacy-policy.html` path once registered
  in Play Console or shipped in an `.aab`. Keep the index URL stable.
- Serve static, non-editable HTML over public HTTPS.
- Name the app and include `KreateeySolutions@gmail.com` on each policy page.
- Match actual app behavior and Play Console Data Safety, Families and AdMob declarations.

```mermaid
flowchart LR
  A["Play Console"] --> P["Permanent HTTPS policy URL"]
  B["Released app"] --> P
  P --> H["GitHub Pages HTML"]
```
