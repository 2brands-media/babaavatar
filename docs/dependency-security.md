# Sicherheitsupdates 11.10.2026

Electron 43.9.1 (seit 07.12.2026, vorher 41.10.6) und Electron-Builder 26.17.0 ersetzen die betroffenen alten Hauptversionen. Der installierte Builder benutzt den gepflegten @electron/get-Downloader 5.1.0, dessen Checksum-Prüfung mit einem echten lokalen Download und einem manipulierten Prüfsummenfall getestet wird. Builder-/Updater- und Vite-Abhängigkeiten wurden gezielt aktualisiert.

Typprüfung für Main/Preload/Renderer, ESLint ohne Codewarnungen und alle drei Produktionsbundles gehören zum Gate. Zusätzlich prüft die Linux-CI das paketierte Verzeichnis ausdrücklich ohne Veröffentlichung. Das belegt weder Windows-/macOS-Signing noch Webcam-/GPU-/OBS-Tracking auf echter Hardware. Bestehende installierte Desktopprogramme erhalten durch einen Quellcommit allein kein Update.

Die CI und der tägliche Abhängigkeitscheck vergleichen das Lockfile offline mit der frisch geladenen öffentlichen OSV-Datenbank. Kritische/hohe Befunde, unbekannte Schweregrade, fehlende Reports und Scannerfehler blockieren. Kein privates Lockfile wird an einen Online-Scanner übertragen. Ein moderater Befund bleibt sichtbar; im aktuellen Lockfile gibt es keine kritischen/hohen Befunde (Stand 07.12.2026).

## Nachtrag 07.12.2026

Der Offline-Scan war seit dem Herbst rot (zuletzt `{"critical":1,"high":31,"findings":57}`). Behoben durch: Electron 41.10.6 auf 43.9.1 (Linie 41 ist ohne Support, acht GHSAs nur ab 42.11.16/43.8.1 behoben), cross-spawn 7.0.6 per Override auf ^7.1.2 (GHSA-ghv9-86vm-4v8m, CVSS 9.2), tar per Override auf ^8.1.4 (fast alle tar-GHSAs nur in 8.x behoben; app-builder-lib und node-gyp nutzen nur `tar.extract`, tar 8 verlangt Node 22+), undici 6/7 auf ^6.29.2/^7.30.5, ws auf ^8.23.1, fast-uri auf ^3.1.9, vite auf ^6.4.5 und @babel/core im Lockfile. Offen bleiben nur mittlere Befunde (glob 7, minimatch 9/10), die das Gate nicht blockieren. Das Lockfile wird mit aktuellem npm 11 erzeugt (`npx -y npm@11 install --package-lock-only`).
