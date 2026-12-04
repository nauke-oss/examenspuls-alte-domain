# Weiterleitung der alten Domain

Diese Seite läuft über GitHub Pages unter der alten Domain und leitet jeden Aufruf auf
**https://examenspuls.de** weiter – Pfad, Suche und Anker werden mitgenommen
(z. B. `/download` → `https://examenspuls.de/download`).

- `index.html` und `404.html` sind identisch (404 fängt alle Unterseiten ab).
- `CNAME` enthält die alte Domain. HTTPS kommt kostenlos von GitHub Pages.
- Kann gelöscht werden, sobald die alte Domain gekündigt ist (vorher die DNS-Einträge bei IONOS entfernen).
