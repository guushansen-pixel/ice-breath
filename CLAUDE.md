# Ice Breath

> **Auslaufend:** Wim Hof lebt seit 2026-11-29 in [breathe-well](../breathe-well)
> (v2.0). v1.9 ist die letzte Version und dient nur noch dem Datenumzug.
> Neue Funktionen nur noch in breathe-well. Nach Daniels Geraetetest
> (Import geklappt) wird dieses Projekt stillgelegt.

Offline Android-App fuer die Wim-Hof-Atemmethode, reine Web-App in einer
Datei, die per [apk-builder](../apk-builder) zur APK wird. Details zu
Datenmodell, Leaderboards/Streak-Logik, Timer-Engine stehen in
[README.md](README.md) - dort nachlesen statt hier duplizieren.

## Build & Test

Kein Bundler, kein Build-Step fuer die Web-App selbst - `web/index.html`
ist direkt per `file://` im Browser lauffaehig und dort auch primaer zu
testen (Session-Ablauf, Settings, Verlauf/Bestenliste, Persistenz nach
Reload). `?fast=1` an die URL anhaengen, um alle Zeit-Konstanten durch 10
zu teilen und schnell durchzuklicken.

APK bauen - **nicht** direkt `apk-builder\new-app.ps1`/`build-apk.ps1`
aufrufen, sondern immer ueber den eigenen Wrapper, der Portrait-Lock und
Keep-Screen-On nachpatcht (apk-builder unterstuetzt beides nicht nativ,
und `apps\IceBreath` wird bei jedem `-Force`-Lauf komplett neu generiert):

```powershell
cd "D:\claude code projects\ice-breath"
.\build.ps1                              # Debug-APK
.\build.ps1 -Release                     # signierte Release-APK
.\build.ps1 -Release -Install            # + adb install auf verbundenes Geraet
.\build.ps1 -VersionName "1.1" -VersionCode 2 -Release   # bei jedem Release hochzaehlen
```

Die fertige Release-APK (`apk-builder\out\IceBreath-release-*.apk`) als
`dist\ice-breath-<version>.apk` ins Repo kopieren, die alte APK aus `dist\`
entfernen und den Download-Link oben im README.md umstellen.

Was sich nur auf dem echten Geraet (Pixel 11 Pro) verifizieren laesst,
nicht im Desktop-Browser: Vibrationsgefuehl, ob der Bildschirm waehrend
einer echten Session wach bleibt, WebView-Force-Dark-Verhalten, Portrait-
Lock, Android-Back waehrend einer aktiven Session (muss den Abbrechen-
Dialog oeffnen statt die App zu schliessen).

## Konventionen

- Alles in `web/index.html` (HTML+CSS+JS inline), kein Framework, keine
  externen Abhaengigkeiten - muss offline funktionieren.
- `icon.xml` liegt bewusst **neben** `web/`, nicht darin.
- localStorage-Keys sind versioniert und namespaced (`wimhof.settings.v1`,
  `wimhof.sessions.v1`, ...) - bei einer Schemaaenderung neue
  Versionsnummer statt stillschweigender Migration.
- Nur `finishSession()` schreibt einen Session-Record nach `sessions` -
  `cancelSession()` nie. Das ist absichtlich so, weil die Streak-Logik
  genau darauf aufbaut (siehe README).
- Harter Anspruch: kein Netzwerkzugriff, keine Geraetedaten ausser dem, was
  die App selbst braucht (Vibration). `new-app.ps1` wird ohne `-Online`
  aufgerufen; einzige Permission im Manifest ist VIBRATE.

## Aktueller Stand

Erste Version fertig: WHM-Session (konfigurierbare Atemzuege/Runden/Tempo/
Erholungsatem-Dauer), Leaderboards (Durchschnitts-Hold pro Session + pro Monat,
laengste Session, laengster Einzel-Hold, Daily-Streak), Achievement-Badges,
Kaelte-Timer, Sicherheitshinweise. Im Browser durchgetestet (Session-Ablauf,
Persistenz nach Reload unter echter http-Origin, Leaderboard-/Streak-Mathe
mit synthetischen Mehrtages-Daten). Debug- und signierte Release-APK bauen
erfolgreich durch `build.ps1`; per `aapt2 dump badging`/`xmltree` verifiziert:
nur VIBRATE-Permission (kein INTERNET), Portrait-Lock gesetzt.

Erster echter Geraetetest auf dem Pixel 11 Pro erfolgreich (Session lief
durch, Summary/Badge korrekt). Daraus resultierendes Feedback bereits
eingebaut: Vibration jetzt default aus, groesserer Pacer-Kreis, Kreis
wechselt beim Ein-/Ausatmen die Farbe, kurzer Ausatmen-Uebergang zwischen
den Runden (sonst startet die naechste Runde mitten in der gehaltenen
Einatmung), sowie optionales vorzeitiges Antippen ab der Haelfte der
Atemzuege, um direkt in den Atem-Halt zu wechseln. Naechster Schritt: diese
Aenderungen nochmal auf dem Geraet gegenpruefen.

Zusaetzlich behoben (2026-09-14, bei breathe-well entdeckt): die
Zurueck-Wischgeste schloss waehrend einer aktiven Session die App direkt,
statt den Abbrechen-Dialog zu zeigen (targetSdk 36 aktiviert Predictive
Back, `onKeyDown` allein faengt die Geste nicht mehr ab). Zunaechst hatte
`build.ps1` dafuer selbst einen `OnBackInvokedCallback` nachgepatcht; seit
apk-builder das ab 2026-09-24 im WebView-Template selbst mitbringt, ist der
Patch aus `build.ps1` raus (siehe apk-builder\CLAUDE.md). Noch nicht auf
dem Geraet gegengeprueft.

Review 2026-09-15 (v1.3), im Browser verifiziert: Session-Screen ist jetzt
wie in breathe-well theme-unabhaengig immer dunkel (im hellen Design waren
Retention-Uhr/Abbrechen-Knopf dunkel auf fast Schwarz); Android-Zurueck auf
dem Kaelte-Timer stoppt ihn und speichert die Bestzeit; Holds-Chart wird erst
nach dem Anzeigen gemessen (war verzerrt); `breathsCompleted` speichert die
tatsaechlich geatmeten Zuege; hoechstens ein Verlaufseintrag "weg vom Home"
(`goHome()` baut ihn per `history.back()` ab), sonst musste man auf dem Home
mehrfach Zurueck druecken, bis die App schliesst.

v1.4 (2026-09-17), im Browser verifiziert: Waehrend des Atem-Halts stehen
unter dem Hinweistext die Holds der bereits abgeschlossenen Runden dieser
Session als kompakte Chips ("1 · 1:34"). Kein neuer State und keine neue
Persistenz - `session.rounds` enthaelt sie schon, `renderRetentionHistory()`
rendert sie einmal pro Phasenwechsel aus `beginRetention()`. Der reservierte
Platz (`min-height` auf `.retention-history`) haelt die Uhr in Runde 1 an
derselben Stelle wie in den Folgerunden. Bei 6 Runden und sehr schmalen
Displays (375px) brechen die Chips in Runde 6 in eine zweite Zeile um; auf
Pixel-Breite (412px) passen alle fuenf in eine Zeile.

v1.6 (2026-10-13): Breath-Hold-Kennzahl ist jetzt der Durchschnitt statt
des Medians (Commit 533e0a5). Signierte Release-APK (versionCode 6) liegt
unter `dist/ice-breath-1.6.apk` und ist im README verlinkt; per `aapt2`
verifiziert: nur VIBRATE-Permission. Noch nicht auf dem Geraet getestet.

v1.7 (code 7, 2026-10-25): Edge-to-Edge - `.screen` und `.session-top`
polstern mit `var(--sat)` / `var(--sab)` statt `env(safe-area-inset-*)`
(liefert im WebView 0); die Werte setzt seit diesem Tag das
apk-builder-Template. APK unter `dist/ice-breath-1.7.apk`.


v1.9 (code 9, 2026-11-29): Einstellungen → "Daten fuer Breathe Well
kopieren" legt `ICEBREATH-EXPORT` + JSON aller `wimhof.*`-Daten in die
Zwischenablage (Format siehe breathe-well README "Import aus Ice Breath");
klappt das Kopieren nicht, erscheint der Text in einem markierbaren Feld.
Aendert nichts an den Daten. Im Browser geprueft (beide Wege) und in
Breathe Well erfolgreich importiert. APK unter `dist/ice-breath-1.9.apk`
(Update ueber 1.8, gleiches Paket und gleicher Schluessel, die Daten
bleiben). Testserver `ice-breath`, Port 8280.

v1.8 (code 8, 2026-11-10), Ergebnis der Code-Durchsicht: Der AudioContext wird beim Zurueckkehren in die App geweckt (nach Anruf/App-Wechsel blieben die Toene sonst stumm). APK unter `dist/ice-breath-1.8.apk`. Neu gebaut mit dem
apk-builder-Template vom selben Tag (Renderer-Absturz beendet die App nicht mehr).
Am Geraet noch nicht getestet.
