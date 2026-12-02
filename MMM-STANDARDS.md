# MMM Standards

Alle Regeln, Lehren und Erkenntnisse zu den Apps an einem Ort. Stand 02.12.2026, `main` = `4ad0a6b`.

Dieses Dokument fasst zusammen. Die Quellen bleiben gültig und stehen bei jedem Abschnitt dabei.
Bei Widerspruch gilt: `CLAUDE.md` vor `MMM-HANDOVER.md` vor diesem Dokument.

Herkunft der Sätze:
- Regel: steht so in `CLAUDE.md`, `MMM-HANDOVER.md` oder `MMM-SESSIONS.md`.
- Lehre: aus einem echten Fehler entstanden, der Fall steht dabei.

Inhalt:
1. Was eine MMM-App ist
2. Namen, Versionen, Hub
3. Oberfläche und Handy
4. Ton
5. Kamera-Effekte (Live FX)
6. MIDI-Editoren
7. Speicher und Dateien
8. Sicherheit
9. Fremder Code und Netz
10. Prüfen und Messen
11. Veröffentlichen
12. Zusammenarbeit der Sessions
13. Native Projekte
14. Checkliste neue App
15. Checkliste Änderung an einer App
16. Bekannte Ausnahmen und offene Punkte

## 1. Was eine MMM-App ist

Quelle: `MMM-HANDOVER.md` Abschnitt 1.

- Eine Datei. CSS und JavaScript stehen in der HTML-Datei. Kein Build-Schritt, keine Importe.
- Kein Netz zur Laufzeit. Kein CDN, keine Web-Schrift, keine Statistik.
- Kein Login, kein Konto, kein Server. Nichts verlässt das Gerät.
- Handy zuerst. Ziel sind 390 px Breite, Desktop ist die Zugabe.
- Still bis zur Berührung. Keine Kamera, kein Ton, keine Rechte-Abfrage vor einem Tipp des Nutzers.
- Zustand nur im `localStorage`, unter `mmm.<slug>.*`.
- Lizenz: GPL-3.0-or-later (`LICENSE`, `README.md`, Link in der Fußzeile des Hubs).

Das Repo ist öffentlich. Keine Zugangsdaten, keine echten Namen, nichts Persönliches in Dateien, Berichte oder Commits.

## 2. Namen, Versionen, Hub

Quellen: `MMM-HANDOVER.md` Abschnitt 3, `CLAUDE.md`, `MMM-SESSIONS.md`.

Dateiname:
- `<slug>-v<haupt>_<neben>.html`, zum Beispiel `trk4-v1_27.html`.
- Der Dateiname ändert sich mit jeder Version. Das ist zugleich der Schutz vor altem Browser-Cache.

Jede Änderung an einer App braucht vier Dinge:
1. Version hochzählen: Datei mit `git mv` umbenennen, Versionsnummer in der Datei anpassen.
2. Hub-Kachel in `index.html`: `ziel:`, `ver:` und `date:` (Format `TT.MM.JJJJ`).
3. Weiterleitung `<app>/index.html`: der alte Dateiname steht dort zweimal.
4. Eintrag in `MMM-SESSIONS.md` unter "Log", neueste oben.

Hub-Kacheln:
- Eine Kachel pro Zeile. Nicht umbrechen, nicht neu einrücken. Mehrere Sessions ändern die Zeilen per Suchmuster.
- Nur die eigene Kachelzeile ändern, vorher frisch holen.
- `sym`: ein Zeichen, eindeutig, nur aus Latin-1 oder Block Elements. Vorher prüfen:

```
grep -o 'sym: "[^"]*"' index.html | sort | uniq -d
```

- Reihenfolge in einer Gruppe ist Absicht des Owners. Neue Apps ans Ende der Gruppe.
- `ICON_OF` nicht ändern.
- Der Hub selbst lädt nichts von außen. Seine Schriften sind eingebettet.

Tabs und Gruppen (die Liste `GROUPS` in `index.html` ist maßgeblich):
- Audio: Drums, Synths, Experimental Sound, Sample/FX, Editors.
- IMG/Video (Tab-ID `visual`): Images, Video, Videosynth, Live Cam FX, Offline FX.
- Div (ID `utility`): Mental, Tools.

Hub-Gestaltung:
- Dichtes Raster ist Pflicht: 2 Spalten schon am Handy, 3 ab 560 px, 4 ab 860, 5 ab 1100.
- Eine Farbe pro Tab: Audio rot, IMG/Video grün, Div blau. Grund neutral.
- Auf- und zugeklappte Gruppen merkt sich der Hub unter `mmm.hub.groups`.

## 3. Oberfläche und Handy

Quellen: `MMM-HANDOVER.md` Abschnitte 3, 6 und 10, `MMM-AUDIT-AUDIO.md`, `tests/smoke/README.md`.

Lesbarkeit:
- Kontrast ist Pflicht, kein Geschmack. Text mindestens 12:1, Beschreibungen 8:1, kleinste Angaben 5:1.
- Kontrast vor dem Push ausrechnen. Lehre: eine Meta-Zeile ging einmal mit 1,98:1 raus.
- Text unter 12 px gilt im Smoke-Test als Warnung, unter 10 px als Mangel.
- Kein seitliches Scrollen bei 320 px.

Rückmeldungen des Owners zur Gestaltung:
- Dunkle Themen wirken schnell "ultra dunkel". Flächen im mittleren Ton halten.
- Jede Gruppe von Reglern bekommt ihren eigenen Farbton.
- Seite schmal halten, etwa 1040 px.
- Häufiges nach oben, Seltenes in einklappbare Bereiche.
- Die Regler einer Aufgabe nie an zwei Orten verstecken.

Fallen am Handy, alle wirklich passiert:
- Unicode-Symbole erscheinen als leeres Kästchen. `⏻` fehlt in der Android-Schrift. Symbole als eingebettetes SVG.
- `MediaRecorder`: `audio/webm` fest einzutragen bricht auf iOS. Liste mit `isTypeSupported` durchgehen, Konstruktor absichern, Dateiendung aus dem ausgehandelten Typ ableiten.
- Ein Popover in einem kleinen Feld wird abgeschnitten. An `document.body` hängen, `position:fixed`, in den Bildschirm klemmen, Außen-Klick erst im nächsten Takt anmelden.
- `clip-path` schneidet auch den Rand ab. Die schräge Kante muss neu gezeichnet werden.
- Bildschirm-Drehung nicht doppelt rechnen. Die Zeichenfläche dreht sich schon mit der Seite.

## 4. Ton

Quellen: `MMM-UEBERGABE-cybersynth.md`, `MMM-SESSIONS.md`, Sicherheitsprüfung 29.11. bis 30.11.2026.

- Kein Ton vor der ersten Berührung. Der Smoke-Test wertet einen laufenden Ton-Kontext vor dem Tipp als harten Fehler.
- Lautstärke aus dem Speicher oder aus einer Datei immer begrenzen. Lehre: ungeprüfte Master-Werte ergaben im Test eine Verstärkung von 2500. Betroffen waren chop.4, vink.loop, homoeo, serge, lattice, knot, lichen, creak, entropy und V·12.
- Jeder Wert bleibt im Bereich seines Reglers. Ist er keine endliche Zahl, gilt der Standardwert.
- `decodeAudioData` immer absichern. Lehre: bei einer Datei ohne Ton blieb die Anzeige für immer auf "Decoding..." stehen (GRAN.2, Disk.rot).
- Feedback-Apps brauchen einen Schutz am Ausgang. cybersynth hat zwei Wächter: Kantenschutz je Kanal und Ausgangsschutz am Master (Anzeige "SCHUTZ").
- Abschaltbare Stufen am Ausgang trennen, nicht am Eingang. Lehre: ein Filter blieb sonst auf null hängen.
- Gemeinsame Hülle der Feedback-Familie: `feedbacks/shell.js`, eingesetzt von `feedbacks/build.py`. Die Hülle nur dort ändern, nie in einer einzelnen App.

Richtwerte cybersynth (Chromium-Messung, nicht gehört):
- Ausgangs-rms 0,22 bis 0,31, Spitzen höchstens 0,9, keine ungültigen Werte.
- Audio-Last im Leerlauf etwa 0,10 der Echtzeit.

## 5. Kamera-Effekte (Live FX)

Quelle: `MMM-HANDOVER.md` Abschnitte 4 und 5.

- Vorlage für neue Effekte ist `roto5`. Geändert werden nur Namensschild, `:root`, `CONTROLS`, `S` und die Zeichenfunktion.
- Regler werden in `CONTROLS` erklärt, nicht von Hand ins HTML geschrieben.
- Vier feste Plätze in jeder App: Bildrate und Blend unten links, Helligkeit und Kontrast unten rechts. Beide Seitenspalten sind 74 px breit.
- Es gibt genau drei Bedien-Elemente: Drehknopf 56 px, Umschalt-Chip 26 px (lang drücken öffnet die Auswahl), Symbol-Knopf 34 px im Bild-Overlay. Kein viertes erfinden.
- Transport liegt über dem Bild, nicht im Bedienfeld.
- chrom.3 und bu.FFer sind älter und haben eigenes HTML. Ihre alten Schalter liegen versteckt, ein Chip klickt sie an.
- Der Starter FX·Cam liest die Versionen aus dem Hub. Jeder neue Live-Effekt wird dort eingetragen.
- Gespeichert wird unter `mmm.<slug>.settings`. Beim Laden zählt nur eine endliche Zahl, und nur im Bereich des Reglers.

## 6. MIDI-Editoren

Quelle: `MMM-HANDOVER.md` Abschnitt 10.

- Aufbau: schmale MIDI-Kopfzeile mit Protokoll-Fenster, Patch-Bereich, farbige Reglergruppen.
- SysEx nur anfordern, wenn das Gerät es braucht. Der PRO-800-Editor arbeitet nur mit Controllern und fragt ohne SysEx an.
- LIVE sendet jede Änderung einzeln und gedrosselt, der neueste Wert gewinnt. Beim Verbinden wird nichts gesendet.
- Nie ganze Stimmen bei jeder Änderung als Dump schicken. Das überschreibt einen Speicherplatz.
- Nie Firmware- oder Hersteller-Befehle senden.
- Immer fragen, welche Firmware auf dem Gerät läuft. Lehre: beim FM-1 verhielten sich Einzelwerte je nach Firmware verschieden.
- Bluetooth-MIDI: der Port-Zustand flattert. Ausgang ausdrücklich öffnen, "listening" nur einmal melden.
- Namen von MIDI-Geräten kommen von außen. Immer als Text einsetzen (siehe Abschnitt 8).
- Rechen- und Tabellenteil in einen reinen CORE-Block legen und testen (`tests/<app>/`).

## 7. Speicher und Dateien

Quelle: Sicherheitsprüfung 29.11. bis 30.11.2026, Einträge in `MMM-SESSIONS.md`.

Grundsatz: Alles, was aus dem Browser-Speicher, aus einer Datei oder aus einem Link kommt, ist fremd. Es wird geprüft, bevor es wirkt.

- Nie `Object.assign(zustand, JSON.parse(...))` ohne Prüfung.
- Eine Datei wird als Ganzes geprüft, bevor etwas übernommen wird. Sonst bleibt nach einem Fehler ein halber Stand zurück (V·12, rec.4D).
- Nur bekannte Felder übernehmen. Unbekanntes fällt weg. Ausnahme FOCUS: dort bleiben unbekannte Felder erhalten, damit keine Daten des Nutzers verloren gehen.
- Zahlen: endlich und im Bereich des Reglers, sonst Standardwert.
- Wörter: nur aus der Liste der erlaubten Werte.
- Listen: nur echte Einträge behalten. Ein `null` in einer Liste darf die App nicht anhalten.
- Schlüssel mit `Object.prototype.hasOwnProperty.call` prüfen. Lehre: `'constructor'` besteht die Prüfung `OBJ[key]`.
- Kennungen, die in HTML oder in einen Klick-Befehl wandern: nur Buchstaben, Ziffern, Punkt, Bindestrich, Unterstrich.
- Werte aus einem Link zählen genauso. Lehre: `1e999` im Link ließ Foundry einfrieren.
- Ein kaputter Speicher darf die App nie dauerhaft blockieren. Lehre: Chords stürzte nach einem kaputten Wert bei jedem Start wieder ab.
- Gültige Daten müssen nach der Prüfung Zeichen für Zeichen gleich bleiben. Das wird getestet.

## 8. Sicherheit

Quelle: Sicherheitsprüfung 29.11. bis 30.11.2026 (60 Kacheln).

Wichtig zum Verständnis: Alle Apps liegen unter derselben Adresse. Fremder Code in einer App kann den Speicher aller Apps lesen. Jede Lücke zählt deshalb für alle.

Text von außen nie als HTML einsetzen:
- Von außen kommen: Namen von MIDI-Geräten und Herstellern, Namen der Sprach-Stimmen, Dateinamen, Inhalte importierter Dateien, Werte aus Links, selbst getippter Text.
- Erste Wahl: `createElement` und `textContent`.
- Zweite Wahl: eine `esc()`-Funktion, die auch Anführungszeichen entschärft. Lehre: in FOCUS fehlten sie, ein Text schlug in ein Attribut durch.
- Kein `innerHTML +=` und kein `insertAdjacentHTML` mit fremdem Text.

Gefundene und geschlossene Lücken (im Test nachgestellt):
- MIDI-Gerätename als HTML: rb.88, Volca Drum, μFREAK, FM-1.
- Stimmenname als HTML: Sp&Sp.
- Import-Datei führte Code aus oder veränderte Grundobjekte: RS-505, Volca Drum.
- Programmcode von fremden Servern ohne Prüfung: VizSynth, trk.4, trk.4V, therm.3, therm.3V.

Weitere Regeln:
- Kein `eval`, kein `new Function`, kein `document.write`.
- Rechte (Kamera, Mikrofon, MIDI, Bildschirm) nur nach einem Tipp des Nutzers.
- Wo es geht, eine strenge CSP setzen. Vorbild ist StageSync: `default-src 'none'`, `connect-src 'none'`.
- Sicherheitsberichte gehören nicht ins öffentliche Repo.

## 9. Fremder Code und Netz

Quellen: `MMM-HANDOVER.md` Abschnitt 1, Sicherheitsprüfung.

- Regel: kein Netz zur Laufzeit. Fremde Bibliotheken und Schriften werden eingebettet.
- Schriften: als base64-woff2 in die Datei, mit Lizenzhinweis (OFL). So gemacht im Hub, in PinHole und in VizSynth.
- Bibliotheken: aus dem npm-Paket bauen und einbetten, mit Lizenzhinweis. So gemacht bei VizSynth (three.js r160, Tailwind-Klassen).
- Tailwind nie über das CDN-Skript laden. Die benutzten Klassen werden als CSS erzeugt und eingebettet.

Lässt sich etwas nicht einbetten (große KI-Modelle), gilt:
- Feste Version in der Adresse, nie "latest".
- Prüfsumme für jede Datei. Bei Skript-Tags `integrity` und `crossorigin="anonymous"`.
- Im Worker und bei WebAssembly: mit `fetch(url, {integrity})` holen, dann aus einem Blob laden.
- Die Prüfsumme mit einer zweiten Quelle vergleichen (CDN-Datei gegen npm-Paket).
- Die Ausnahme steht auf der Kachel und in Abschnitt 16.

Baut ein Skript eine App aus einer Quelle (Foundry: `tools/foundry-bundle.py`), dann gehört jede Korrektur auch in dieses Skript. Sonst geht sie beim nächsten Bau verloren.

## 10. Prüfen und Messen

Quellen: `CLAUDE.md` ("Was gilt als wahr und geprüft"), `MMM-HANDOVER.md` Abschnitt 7.

Grundsatz: Du weißt nur, was du selbst geprüft hast, und nur für den Zeitpunkt der Prüfung.

- Nie behaupten, etwas sei gehört oder am Gerät getestet. Messungen sind Chromium-Messungen: "nicht gehört".
- Berichte anderer Sessions, eigene Notizen und ein "OK" eines Skripts sind kein Beweis.
- "Geprüft" bei Webseiten und Programmen heißt: Ergebnis selbst gesehen. Nur Code lesen zählt nicht.
- Immer sagen, was nicht geprüft wurde.
- Eigene Fehler klar melden, sofort, nicht erst am Ende.

Prüfstufen für Daten und Sicherungen:
- Stufe 0: nicht geprüft. Stufe 1: vorhanden. Stufe 2: gleich groß.
- Stufe 3: lesbar. Stufe 4: Byte für Byte gleich (SHA-256 auf beiden Seiten).
- Vor Löschen oder Überschreiben: Stufe 4 für jede Datei.

Arbeitsweise:
- Erst den echten Code lesen. Fast jede Durchsicht fand eine App, die anders ist als die anderen.
- Messen statt schauen: Höhen, Spalten, Kontrast als Zahl prüfen.
- Die Funktion bedienen, nicht nur die Seite laden. Laden beweist nur, dass der Code lesbar ist.
- Jedes eingebettete Skript mit `node --check` prüfen.
- Vor großen Änderungen an vielen Apps fragen, dann in einem Commit ausführen.

Lehren aus der Sicherheitsprüfung:
- Nur Skriptfehler zählen reicht nicht. Lehre: so wurde die ungeprüfte Lautstärke in 8 Apps zuerst übersehen. Auch das Ergebnis messen.
- Kaputte Daten auf jeder Ebene testen, auch ganz oben (Liste statt Objekt, Zahl statt Liste).
- Ein früher Absturz verdeckt spätere Fehler. Nach jeder Korrektur noch einmal testen.
- Alt gegen neu vergleichen, mit denselben Testfällen.
- Manche Apps laufen nicht als `file://` (Worklet). Dann über einen lokalen Webserver testen.
- Ein flacher Git-Klon zählt Commits falsch. Erst vervollständigen, dann zählen.

Testwerkzeuge im Repo:
- `tests/smoke/`: jede Kachel lädt, kein Netz, kein Ton vor Berührung, kein seitliches Scrollen, Weiterleitung stimmt.
- `tests/<app>/`: eigene Tests größerer Apps (Node und Playwright, nichts wird der App hinzugefügt).
- `tests/cybersynth-audit/`: Messwerkzeug für cybersynth.

## 11. Veröffentlichen

Quelle: `CLAUDE.md`.

- Auf `main` nur nach ausdrücklichem "Push" des Owners.
- Ablauf: holen, `origin/main` mergen, nach `main` pushen, Arbeits-Branch mitpushen (auch `claude/affectionate-davinci-1febxv`).
- Kein Pull Request ohne Auftrag.
- Live-Seite erst prüfen, wenn der Owner "Ja" sagt. Die ersten Anfragen nach einem Push liefern oft noch den alten Stand.
- Nichts endgültig löschen. Vorher eine Sicherung, dann löscht nur der Owner.
- Nichts Dauerhaftes (Zugänge, Schlüssel, Berechtigungen, Automatik) ohne ausdrückliches Ja im selben Gespräch.
- Commit-Text endet mit `Co-Authored-By` und `Claude-Session`. Keine Modell-Kennung im Repo.

## 12. Zusammenarbeit der Sessions

Quellen: `CLAUDE.md`, `MMM-SESSIONS.md`, `MMM-ORCHESTRIERUNG.md`.

- Session Audio: Tab `audio`. Branch `claude/affectionate-davinci-1febxv`.
- Session Tools: Tab `utility` (FOCUS, mind[S|H]cape, desk.8). Eigener Branch.
- Session Native: alles unter `native/`. Eigener Branch.
- Tab `visual` gehört keiner Session fest. Vor der Arbeit beim Owner klären.
- Master-Session: Überblick und Aufträge über alle Bereiche. Branch `claude/upbeat-ptolemy-mrefn1`.

Regeln:
- Jede Session ändert nur die Dateien ihrer eigenen Apps.
- Gemeinsame Dateien (`index.html`, `MMM-SESSIONS.md`) nur minimal ändern.
- Vor jedem Push `origin/main` mergen. Bei Konflikten beide Seiten behalten.
- Betrifft die Arbeit einen fremden Bereich: Notiz unter "Offene Absprachen" in `MMM-SESSIONS.md`, nicht selbst ändern.
- Klangmaterial gehört ins Repo `MMM-sounds`, nicht hierher.
- Binärdateien nicht über den Drive-Anschluss schreiben (Kopierfehler). Als Download an den Owner.

## 13. Native Projekte

Quellen: `MMM-HANDOVER.md` Abschnitt 10, `native/README.md`.

- Alles unter `native/` gehört nicht in den Hub.
- Neue Max-for-Live-Geräte kommen nach `native/max-for-live/`.
- Der Status bleibt ehrlich: "nicht getestet", bis der Owner es in Live gehört hat.
- Max for Live: jeden gen~-Parameter begrenzen, nur ASCII in GenExpr, die Prüf-Geräte zum Eingrenzen eines stummen Patches behalten.
- Swift lässt sich im Cloud-Container nicht bauen. Das macht die CI auf einem macOS-Rechner, der Owner testet am Mac.

## 14. Checkliste neue App

1. Gruppe wählen. Bei Kamera gilt Abschnitt 5.
2. Code lesen: eine Datei, kein Netz, keine Rechte vor Berührung, Speicher unter `mmm.<slug>.*`.
3. Dateiname `<slug>-v<haupt>_<neben>.html`, freies `sym` prüfen.
4. Lizenzhinweise für eingebetteten fremden Code und Schriften.
5. Alles von außen prüfen (Abschnitte 7 und 8).
6. Ordner `<slug>/index.html` als Weiterleitung anlegen.
7. Kachel ans Ende der Gruppe, eine Zeile.
8. In Chromium testen: keine Fehler, keine Anfragen nach außen, Regler wirken, 390 px ohne seitliches Scrollen.
9. Eintrag in `MMM-SESSIONS.md`.
10. Auf "Push" warten.

## 15. Checkliste Änderung an einer App

1. `origin/main` holen und mergen.
2. Ändern, nur in der eigenen App.
3. Version hochzählen: Datei, Kachel, Weiterleitung (Abschnitt 2).
4. Alt gegen neu testen, mit denselben Fällen. Gültige Daten bleiben gleich.
5. Eintrag in `MMM-SESSIONS.md`, mit dem Satz "nicht am Gerät, nicht gehört".
6. Branch pushen. Auf "Push" für `main` warten.
7. Abschluss in 3 Zeilen: Stand, Geprüft, Offen.

## 16. Bekannte Ausnahmen und offene Punkte

Ausnahmen von "kein Netz":
- trk.4, trk.4V: TensorFlow.js von jsDelivr (mit Prüfsumme), Modelldaten von `storage.googleapis.com` (ohne Prüfsumme).
- therm.3, therm.3V: MediaPipe von jsDelivr (mit Prüfsumme), Modelldaten von `storage.googleapis.com` (ohne Prüfsumme).
- PinHole: der KI-Knopf schickt auf Wunsch ein Foto mit dem selbst eingegebenen Schlüssel an Google. Der Schlüssel bleibt nur im Tab.
- FOCUS: ein Service Worker für den Betrieb ohne Netz. Er fasst nur FOCUS-Dateien an.

Offen:
- Modelldaten für trk.4 und therm.3 könnten ins Repo (etwa 10 bis 20 MB). Entscheidung des Owners.
- DENKI: die wasm-Datei ist nicht gegen den Quelltext geprüft.
- StageSync auf Samsung und einigen Android-Geräten: Ursache nicht bestätigt (`stagesync/NOTIZEN-SAMSUNG.md`).
- Kontrast und Schriftgrößen sind nicht für alle Audio-Apps gemessen (`MMM-AUDIT-AUDIO.md`).
- Fünf Oberflächen-Familien im Audio-Tab sind noch nicht vereinheitlicht (`MMM-AUDIT-AUDIO.md`).
- Nichts in diesem Dokument ist am echten Gerät geprüft oder gehört. Das macht der Owner.
