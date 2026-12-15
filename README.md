# Memecoin-Simulation – Read-only Dashboard (SPIELGELD)

Nur-Lese-Ansicht einer **Papier-Trading-Simulation** mit Spielgeld auf echten Solana-Live-Kursen
(Datenquellen: DexScreener, GeckoTerminal, RugCheck). Keine echten Trades, kein Wallet, keine Anlageberatung.
Die Daten kommen etwa jede Minute aus einem Gist, den die Simulation aktualisiert.

## Redesign 15.12.2026
Neues Front-End (dunkles Terminal-Design, mobile-first). Nur HTML/CSS/JS, gleiche Datenquelle (Gist), nur lesen.
Backup: Branch `backup-1215` (alter Stand) und Kopie unter `old/index.html` (Seite: /old/).
Rollback: `git revert` des Redesign-Commits oder `git checkout backup-1215 -- index.html`.
