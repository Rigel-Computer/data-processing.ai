# data-processing.ai

Landingpage für **Data Processing as a Service**, ein Projekt von [Rigel-Computer](https://www.rigel-computer.com).

Live unter: https://data-processing.ai

## Inhalt

| Datei                    | Zweck                                                                |
| ------------------------ | -------------------------------------------------------------------- |
| `index.html`             | Landingpage (statisch, ohne Build-Schritt)                           |
| `html-canvas-video.html` | Hero-Animation (HTML-Canvas), per iframe in `index.html` eingebunden |
| `Schuhe_16_9.jpg`        | Schuster-Bild, Desktop                                               |
| `Schuhe_4_3.jpg`         | Schuster-Bild, Smartphone (per `<picture>`)                          |
| `impressum.html`         | Impressum                                                            |
| `dsgvo.html`             | Datenschutzerklärung                                                 |
| `CNAME`                  | Eigene Domain für GitHub Pages                                       |

## Hosting

- Veröffentlicht über **GitHub Pages** aus dem Branch `main`, Ordner `/docs`.
- Alle Dateien der Webseite (siehe Tabelle) liegen in `docs/`. Die README bleibt im Hauptverzeichnis.
- Eigene Domain `data-processing.ai` über die Datei `docs/CNAME` und die DNS-Einträge beim Domain-Anbieter.
- „Enforce HTTPS“ in den Pages-Einstellungen aktivieren.

## Hinweise zur Pflege

**Hero-Animation**

- `html-canvas-video.html` entspricht dem TYPO3-Content-Element auf rigel-computer.com. Änderungen in beiden Fassungen nachziehen.
- Die Animation startet beim ersten Besuch automatisch. Ob sie schon gesehen wurde, merkt sie sich im Local Storage (`app_interaction_seen`). Zum erneuten Testen diesen Eintrag löschen.
- Bei „Bewegung reduzieren“ (`prefers-reduced-motion`) läuft sie als ruhige Diashow ohne Bewegung.
- Wenn sie beim Laden nicht sichtbar ist, startet sie erst beim Hinscrollen. Beim Wegscrollen pausiert sie und läuft danach weiter.
- Das Hintergrundbild von Slide 1 wird von rigel-computer.com geladen.

**Kontakt**

- GitHub Pages hat kein Formular-Backend. Der Kontakt-Button führt deshalb auf die Kontaktseite von rigel-computer.com.

**Quellen**

- Die Studienzahlen sind in `index.html` mit Fußnoten belegt. Die Quellenliste steht zugeklappt im Footer.
