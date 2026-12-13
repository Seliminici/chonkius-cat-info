# Chonkius Cat · Webseite

Öffentliche Webseite zum iPhone-Spiel Chonkius Cat (GitHub Pages): Startseite mit Bildern aus dem Spiel, Anleitung mit Hilfe/Kontakt und Hinweisen für Eltern, Impressum und Datenschutzerklärung – Startseite und Anleitung zusätzlich auf Französisch, Italienisch und Spanisch (`index-fr/-it/-es.html`, `anleitung-fr/-it/-es.html`); die Rechtsseiten gibt es nur auf Deutsch und Englisch, die fr/it/es-Seiten verlinken dorthin (englische Fassung).

- Reines HTML/CSS, kein Build-Schritt, kein JavaScript, keine externen Server (Schriften lokal, keine Cookies, kein Tracking).
- Seiten: `index.html` / `index-en.html`, `anleitung.html` / `anleitung-en.html` (mit `#eltern` und `#hilfe`), `impressum.html` / `impressum-en.html`, `datenschutz.html` / `datenschutz-en.html`.
- Bilder und Grafiken stammen aus dem Spiel und sind nicht zur Weiterverwendung freigegeben.
- Schriften: Lilita One und Nunito, SIL Open Font License 1.1 (siehe `fonts/`).
- Die Anbieterangaben im Impressum sind 1:1 von der Worth-a-Star-Seite übernommen.

## Veröffentlichen

Wie bei Worth a Star wird die normale github.io-Adresse genutzt (keine eigene Domain, keine `CNAME`-Datei).

1. Auf GitHub (Konto **Seliminici**) ein neues **öffentliches** Repository `chonkius-cat-info` anlegen (ohne README).
2. Im Ordner dieser Webseite:
   ```
   git init -b main
   git add .
   git commit -m "Webseite Chonkius Cat"
   git remote add origin https://github.com/Seliminici/chonkius-cat-info.git
   git push -u origin main
   ```
3. Auf GitHub: Settings › Pages › „Deploy from a branch“ › `main` / `(root)` › Save.
4. Nach ein bis zwei Minuten ist die Seite erreichbar unter
   **https://seliminici.github.io/chonkius-cat-info/**
   - Datenschutz: https://seliminici.github.io/chonkius-cat-info/datenschutz.html (EN: …/datenschutz-en.html)
   - Impressum: https://seliminici.github.io/chonkius-cat-info/impressum.html
   - Hilfe/Support: https://seliminici.github.io/chonkius-cat-info/anleitung.html#hilfe

Diese Adressen sind bereits im Spiel (`js/app-config.js`, LEGAL_CONFIG) und in den App-Store-Notizen eingetragen. Die Seite muss **live** sein, bevor die App an externe TestFlight-Tester oder ins App Review geht.

Die Datei `.nojekyll` muss mit hochgeladen werden.

## Werbung und app-ads.txt

Das Spiel zeigt ab der ersten öffentlichen Version **nur nicht-personalisierte Werbung** (Google AdMob). Datenschutzerklärung (Abschnitt „Werbung (Google AdMob)“), Startseite („Entspannt für die ganze Familie“) und Anleitung („Für Eltern“) sagen das in DE/EN.

`app-ads.txt` liegt im Wurzelverzeichnis dieses Projekts (gleiche Zeile wie bei Worth a Star, gleiches AdMob-Konto `pub-4898795059566776`):

    google.com, pub-4898795059566776, DIRECT, f08c47fec0942fa0

**Wichtig – wo der Crawler sucht:** Google liest `app-ads.txt` im **Stammverzeichnis der Domain** der „Entwickler-Website“ aus dem App Store (nicht im Unterordner einer Projektseite). Für `https://seliminici.github.io/chonkius-cat-info/` sucht er also unter **`https://seliminici.github.io/app-ads.txt`**. Diese Datei gibt es bereits (Nutzerseiten-Repo `seliminici.github.io`, eingerichtet für Worth a Star, am 05.12.2026 abgerufen: genau die Zeile oben). Weil beide Apps dasselbe AdMob-Konto nutzen, deckt sie Chonkius Cat mit ab – **nichts weiter hochladen nötig**, die Datei hier im Projekt ist nur eine Kopie/Absicherung.

In App Store Connect als **Marketing-/Entwickler-Website** (bzw. Support-URL, falls keine Marketing-URL) `https://seliminici.github.io/chonkius-cat-info/` eintragen. Kommt ein weiteres AdMob-Konto dazu, dessen Zeile in `seliminici.github.io/app-ads.txt` ergänzen (nicht ersetzen). Status prüfen: AdMob › Apps › Chonkius Cat › app-ads.txt (kann nach Release bis zu 24 h dauern; die App muss im App Store verknüpft sein).

## Bilder austauschen

Bildschirmfotos liegen in `img/screens/de/` und `img/screens/en/` (480×1040, WebP): home, feed, picker, shop, photo, whack, flappy, pinball, cannon, knock. Gleiche Dateinamen behalten, dann muss am HTML nichts geändert werden.

- Minispiel-Titelbilder: `img/art/mg-<id>.webp` (560×420, aus `assets/mg/…/cover_*.webp` des Spiels).
- Titelbild im Hero: `img/key/keyart-720.webp` / `keyart-1200.webp` (textloses Key-Art aus dem App-Store-Material).
- Vorschaubilder für geteilte Links (Open Graph): `img/og/og-de.jpg`, `img/og/og-en.jpg` (1200×630).
