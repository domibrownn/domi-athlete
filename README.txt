DOMI ATHLETE 1.0 — Testversion für iPhone / iPad

INSTALLATION (kostenlose PWA, kein App Store)
1. ZIP in Dateien entpacken.
2. Separates GitHub-Repository anlegen, NICHT TOMIC SERVICE verwenden. GitHub Pages im kostenlosen Tarif erfordert ein öffentliches Repository; die enthaltenen Standardpläne, Ziele und der App-Code sind dann öffentlich. Persönliche Backups, Fotos und echte Trainingsprotokolle NICHT hochladen. Bei Bedarf privates, HTTPS-geschütztes Hosting verwenden.
3. Inhalt des ZIP ins Repository-Stammverzeichnis laden: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, README.txt und optional .nojekyll.
4. Settings > Pages > Deploy from a branch > main > / (root) > Save. Die von GitHub angezeigte HTTPS-Adresse in Safari auf dem iPhone öffnen. Teilen > Zum Home-Bildschirm > Als Web-App öffnen (falls angezeigt) > Hinzufügen.
5. Nach erfolgreicher Erstinstallation mit Netz laden; Offline-Funktion mit Flugmodus testen.

NEU IN 1.0
- Plan > 6-Monats-Kalender: rollierender Zeitraum heute bis in sechs Monate, Monatsraster, Tagesauswahl, Trainingsarten, Erledigt-Markierung; Randmonate teilweise sichtbar.
- Trainingsblöcke, Ruhetage, Entlastungszeiträume; keine automatisch aktivierte Entlastung. Bestehende individuelle/plangefrorene Tage haben Vorrang.
- Training pausieren und fortsetzen; periodische Sicherung, Wiederaufnahme pausiert, nicht als Hintergrundalarm. Zusätzliche Sätze und angepasste Pausen.
- Historische Satzeinträge pro Training/Satz eindeutig, Plan-Snapshot beim Start.
- Abschlussübersicht, subjektive Bewertung und Notiz; verstrichene Zeit inkl. Unterbrechungen.
- Suchbare Übungsbibliothek mit Planhinweisen, schematischen Bewegungsgruppen und Varianten für viele Kraft-/Mobilityübungen. Keine exakten Technikfotos für jede Übung.
- IndexedDB als Hauptspeicher, bisheriges LocalStorage als Migrationsquelle/Fallback. Export/Import als JSON inklusive Fotos, Ziele und Trainingsdaten. Backup regelmäßig extern sichern; Browserdaten können gelöscht werden. Beim Update gleiche HTTPS-Adresse beibehalten.
- Signalton, Standardpause, Vorlaufzeit für Kalenderexport, Backup-Hinweis und Anzeigename einstellbar.
- ICS-Export für die nächsten sechs Monate; Import/Alarme hängen von der Kalender-App ab, erneuter Import kann Duplikate verursachen.

TESTSTATUS
JavaScript-Syntax geprüft. Chromium mit simulierter lokaler Speicherung: Kalender, Satzeingabe, Zusatzsatz, Pause, Wiederaufnahme aus gespeicherten Daten, Training abschließen, Historie, Blockplanung und Laufeintrag geprüft. Zugriff auf echten lokalen Testserver blockiert. IndexedDB, Service Worker, Installation, iOS-Sprachansagen und Kalenderimport am iPhone noch testen. Keine Apple-Health/Watch-Anbindung, Cloud-Sync, echte Push-Alarme oder KI-API.
