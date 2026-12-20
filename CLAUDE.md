# CLAUDE.md - shogi

> **Die CLAUDE.md ist das Gedächtnis dieses Projekts.** Alles, was ich mir merken soll (neue Regeln, Entscheidungen, Pläne, neuer Stand, Feedback vom User), schreibst du sofort hier hinein und pushst es mit, nicht in eine lokale Memory. Veraltetes änderst oder löschst du.

**Deployen** heißt: committen und nach `main` pushen. Cloudflare Workers Builds baut und veröffentlicht selbst (siehe unten). Du darfst immer selbst deployen, ohne zu fragen.

## SHOGI – Shogi-Seite

Link: https://shogi.hexchaos.workers.dev. **ÖFFENTLICHES** Repo Saibrix/shogi (wegen YaneuraOu = GPL): nichts Privates hineinschreiben. Commits nutzen die noreply-Adresse (lokale git config), nicht die echte. `README.md` beschreibt Aufbau und Tests.

- **Build:** `npm run build` (= `node build.mjs` → `dist/`), Deploy-Befehl `npx wrangler deploy --config server/wrangler.toml` (Worker `shogi`, Durable Object `Lobby` – Klassen/Migrationen nie umbenennen oder löschen).
- Commit-Nachrichten wie bisher mit Modell vorne: `[Opus 5.5] ...`.
- **Entscheidungen:** nur Englisch; online nur mit Name (Geräte-ID in localStorage), Liste + offene Spiele + Herausforderungen, Server-Uhren (Minuten + Inkrement + Byoyomi), Reconnect, Niederlage nach 90 s weg, Elo auf dem Server; eigene Farbe + Schlag-Effekt (16 Hex-Chaos-Effekte + Zufall) je Steinart; Einstellung Effekte: alle / nur meine / einfach / aus.
- **Steine:** lishogi-Sets Ryoko_1Kanji (Standard), kanji_light, 2kanji_3d, international (CC BY / BY-SA, Credits in CREDITS.md + About-Seite). Nicht erlaubt: Portella (NC), dobutsu. kanji_red_wood gestrichen (4,6 MB).
- **Engine:** npm `@mizarjp/yaneuraou.k-p` (NNUE K-P eingebaut) im Browser; braucht COOP/COEP (`dist/_headers`). Das halfkp-Paket enthielt nicht wirklich Suisho5.
- **Tsume:** eigener Löser (`src/tsume.ts`), 1220 erzeugte Aufgaben (Matt in 1/3/5/7) in `src/gen/tsume.json`, Aufgaben-Elo in localStorage.
- **Tests:** `npm test` (= `node tools/run.mjs test_rules`, perft ok), `node tools/online_test.mjs` gegen `npx wrangler dev --port 8788 --local` (braucht puppeteer, lokal mit Edge-Pfad).
- Das Lishogi-FX-Userscript liegt im eigenen Repo Saibrix/lishogi-fx.
## Allgemein (gilt für alle Projekte des Users)

- **Sprache:** Deutsch, einfache Worte.
- **Kurze Antworten:** 1 Satz „fertig + wo“, dann nur eine sehr knappe Stichwortliste des Bearbeiteten (wenige Wörter je Punkt, keine Details). Was du SELBST entschieden hast (Werte, Grenzen, Regeln, Verhalten, das der User nicht vorgegeben hat), dagegen ausführlich mit Grund. Höchstens eine offene Frage. Länger nur bei Fragen an den User oder sehr großen Änderungen.
- **Keine Dauer im Chat:** nie sagen, wie lange etwas gedauert hat.
- **Kein Handy-Hinweis:** nie sagen „am Handy nicht getestet“. Echte Fehler und Unsicherheiten trotzdem ehrlich nennen.
- **Immer selbst deployen** (= nach main pushen), nicht vorher fragen. In Cloud-Sitzungen NIE nur auf einen eigenen Zweig (claude/...) pushen: Änderungen immer auf `main` bringen, sonst baut Cloudflare nichts. Am Ende JEDER Antwort mit Änderungen eine Zeile: „✅ Auf main gepusht – in ca. 1–2 Min. live: <Link>“ oder „⚠️ NICHT live, weil …“ (z. B. nur auf Zweig X). Der User kennt sich mit Git nicht aus und verlässt sich auf diese Zeile.
- **Animationen sofort:** linear oder ease-out, kein langes Anlaufen (kein ease-in-out), kurz (~0,7–1,5 s). Teile, die vorher und nachher da sind, bewegen sich statt aus- und wieder einzublenden. Vorwärts und rückwärts gleich anfühlen lassen.
- **Vibration:** „ganz leicht vibrieren“ = `navigator.vibrate(35)` (10 ms spürt man nicht, 25 ms kaum). Stärker nur auf Wunsch. iPhone hat keine echte Web-Vibration.
- **Tests:** sinnlose Wartezeiten (Countdown usw.) in eigenen Tests überspringen, aber nur im Test (Skript/localhost), nie im echten Spiel. Vor jedem Deploy prüfen, dass kein Test-Schalter live wirkt.
- **Eigene Prozesse** (Test-Server usw.) nach Tests beenden.
- **FPS-/Lag-Probleme:** nicht raten. Den echten Ablauf des Spielers als Messskript nachbauen, alle Varianten testen (auch verlieren, schnell/langsam klicken), wachsende Listen/Maps zählen, nur A/B in derselben Runde glauben. Dinge suchen, die gezeichnet werden, obwohl man sie nicht sieht, oder pro Bild neu gebaut werden.
