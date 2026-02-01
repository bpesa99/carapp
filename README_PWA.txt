Offline-PWA Setup (iOS/Android)

Dein Projekt ist jetzt als offlinefähige PWA vorbereitet.

Enthalten:
- manifest.json
- service-worker.js (precached ALLE Dateien in diesem Ordner inkl. images/)
- App Icons: icon-192.png, icon-512.png, apple-touch-icon.png
- index.html wurde um Manifest + iOS Meta-Tags + SW-Registrierung ergänzt

Wichtig:
1) Du MUSST die Dateien per HTTPS ausliefern (z.B. GitHub Pages, Netlify), sonst funktionieren Service Worker auf iOS nicht.
2) Lege den INHALT dieses Ordners (index.html, images/, manifest.json, service-worker.js, ...) ins Webroot.

Test:
- Seite im Safari öffnen (online, einmalig)
- Teilen -> "Zum Home-Bildschirm"
- Danach: Flugmodus aktivieren -> App startet weiterhin offline

Update:
Wenn du Inhalte änderst, ersetze die Dateien auf dem Server.
Der Cache-Name ändert sich automatisch (Hash), sobald index.html sich ändert.
Wenn du nur Bilder änderst, kann iOS evtl. noch alten Cache nutzen: dann einmal App schließen/neu öffnen oder im Safari-Cache löschen.

