# my-musicemotion.org – Landing Page

Statische Seite (eine `index.html`, keine Build-Schritte) für Azure Static Web Apps.

## Noch einzufügen
- `assets/hero.jpg` – Hintergrundbild Handpan + Querflöte (ca. 2400 px breit)
- `assets/visitenkarte-vorne.jpg`, `assets/visitenkarte-hinten.jpg` – Olegs Visitenkarte
- Social-Links (Facebook, Instagram, TikTok, Homepage Oleg) in `index.html` (`href="#"`)
- Vita und Angebot Oleg (Platzhalter in DE und im Übersetzungsblock `T.en` / `T.uk`)
- Umfrage-Link: beim Button `href` setzen, `aria-disabled` und `onclick` entfernen
- Impressum / Datenschutz verlinken

## Deployment
```powershell
cd C:\GitHub\my-musicemotion
git init -b main
git add . ; git commit -m "Initial landing page"
gh repo create MarcelKIvolution/my-musicemotion --private --source . --push
```
Azure-Portal → Static Web App erstellen → Quelle GitHub, Repo `my-musicemotion`, Branch `main`,
Build-Preset **Custom**, App location `/`, Output location leer.
Azure legt den GitHub-Actions-Workflow automatisch im Repo an.
Danach unter „Custom domains“ `my-musicemotion.org` hinzufügen (TXT/CNAME beim DNS-Anbieter).
