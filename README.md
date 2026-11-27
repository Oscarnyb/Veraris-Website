# veraris.eu

Statische Website der Veraris GmbH. Kein Build-Schritt.

| Pfad | Inhalt |
|---|---|
| `index.html` | Deutsche Fassung (Hauptsprache) |
| `en/index.html` | Englische Fassung |
| `robots.txt`, `sitemap.xml` | Suchmaschinen |
| `.github/workflows/deploy.yml` | Automatischer Upload auf den Webspace |

Impressum, Datenschutz und AGB liegen in der jeweiligen Seite (`/#impressum`, `/#datenschutz`, `/#agb`).

## Upload

Jeder Push auf `main` lädt die Seite per FTPS auf den Webspace, sobald die Secrets
`FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD` und `FTP_DIR` gesetzt sind
(Settings → Secrets and variables → Actions). Zugangsdaten nur dort eintragen, nie in Dateien.

## Status: Entwurf

Die Seiten sind per `noindex` und `robots.txt` für Suchmaschinen gesperrt.

Vor dem Livegang:

- [ ] HRB-Nummer, USt-IdNr., Telefon im Impressum
- [ ] Hosting-Anbieter in der Datenschutzerklärung
- [ ] Datenschutzbeauftragte/r: ja oder nein
- [ ] Liefertoleranz und Stornosätze in den AGB
- [ ] Freigabe der Rechtstexte durch die Kanzlei
- [ ] Kontaktformular an ein Backend anbinden
- [ ] `noindex` aus beiden Seiten entfernen, `robots.txt` freigeben
