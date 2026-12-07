# CI

**CI-Läufe auf `main` werden nie abgebrochen** (Baba 07.12.2026: „keine abgebrochenen“): in `.github/workflows/ci.yml` steht `cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}`. Ein neuer Push wartet, bis der laufende Lauf fertig ist; GitHub hält je Gruppe nur einen wartenden Lauf, Zwischenstände werden übersprungen. Auf anderen Refs bricht der neuere Lauf den veralteten weiter ab.
