# Teddy Traum — Kuschel-Krieg im Schlafzimmer

Ein kleines Canvas-2D-Arcade-Spiel in **einer** HTML-Datei: zwei Bären, ein Creeper, ein Boss („Samt-Muffin“) und sechs wählbare Upgrades. Kein Build-Schritt, kein Server, keine externen Abhängigkeiten — Datei im Browser öffnen und spielen, auch offline.

## Dateien

| Datei | Inhalt |
| --- | --- |
| `Teddy-Traum.html` | Aktuelle Fassung: Desktop **und** Touch-Steuerung fürs Handy (Tag `v1.1-mobil`) |
| `Teddy-Traum_v1.html` | Originalfassung (Tag `v1`): nur Tastatur und Maus |

## Starten

`Teddy-Traum.html` im Browser öffnen (Chrome, Firefox, Safari, Android-WebView). Fertig.

## Steuerung

| Aktion | Desktop | Mobil |
| --- | --- | --- |
| Goldenen Bären bewegen | `WASD` / Pfeiltasten, oder mit der Maus ins Spielfeld klicken/ziehen (Ziel antippen) | Mit dem Daumen irgendwo halten und ziehen — schwebender Joystick; loslassen stoppt |
| Gruppenknuddel | `Leertaste` | Runder Knopf **KNUDDEL** unten rechts (BEREIT-Anzeige bei 100 %) |
| Traum-Wurf | `F` | Runder Knopf **WURF** (nur im Bosskampf aktiv) |
| Pause | `P` oder `Esc` | Knopf **Ⅱ** oben rechts |
| Ton | Knopf „Ton“ | Knopf „Ton“ oben rechts |
| Upgrade wählen | Klick oder `1` / `2` / `3` | Antippen |

Der cremefarbene Bär ist der Begleiter (KI), gesteuert wird nur der goldene Bär.

## Spielprinzip

- **Sterne sammeln** bringt `100 × Kette` Punkte (Kette wächst bis ×8, 3,2 s Zeitfenster) und lädt die Knuddel-Energie auf (+14 % pro Stern).
- **Creeper** jagen Sterne, klauen sie (Kette zurück auf ×1, −6 % Energie) und kosten ein Herz bei Kontakt.
- **Gruppenknuddel** bei 100 % Energie: Schockwelle, die Creeper in der Nähe für 3,8 s betäubt und wegschleudert (+250 Punkte je Creeper) und Sterne im Umkreis einsammelt. Erwischt die Welle den Boss, nimmt er Schaden und ist kurz betäubt.
- **Upgrade-Karte**: Erreicht der Punktestand das Raumziel (500 + 400 pro Raum + 600 pro Runde), wählt man eines von drei zufälligen Upgrades:
  - Flug-Fell (+25 Tempo für beide Bären)
  - Traum-Schlag (+5 Schaden pro Traum-Wurf)
  - Kuschel-Herz (+1 maximales Herz und eine Heilung)
  - Sternen-Magnet (+18 Einsammelradius)
  - Doppelte Kuschel (+4 Energie pro Stern)
  - Fliegen-Schild (+0,5 s Unverwundbarkeit)
- **Boss Samt-Muffin** erscheint nach fünf Upgrades (Raum 6) mit 900 + 400 Leben pro Runde und drei Phasen: Nase-Sturm (Sturmangriff), Fell-Sturm (Radialsalve), Holz-Wut (Salve + zusätzlicher Creeper).
- **Besiegter Boss**: +1000 Punkte, die nächste Runde startet mit stärkeren Gegnern und mehr Boss-Leben.
- Insgesamt 3 Herzen (bis 5 per Upgrade); der Bestwert liegt im `localStorage` unter `teddy-trauma-best`.

## Mobile-Umsetzung (seit „v1.1-mobil“)

Die Touch-Fassung steckt in denselben zwei Commits wie das Layout:

**Layout & Touch-UI** (`Layout & Touch-UI: responsive HUD, Knuddel-Button, Joystick-Markup`)

- `viewport-fit=cover`, `100dvh`, `env(safe-area-inset-*)`-Abstände, kein Tap-Highlight, kein Doppel-Tap-Zoom, kein Long-Press-Kontextmenü.
- Touch-Styles nur mit `body.touch`: schwebender Joystick (`#joystick` / `#joy-knob`), runder **KNUDDEL**-Button (`#hug-btn`) mit Puls-Animation im Zustand `ready`, runder **WURF**-Button, kompakte HUD-Karten, kleinere Statuspanels.
- Menü: Steuerungshinweise werden in Desktop- und Touch-Varianten getrennt; Panels sind in Querformat kompakt und scrollbar (`max-height: 560px`), in Hochformat ein Bottom-Sheet (`max-width: 700px`).
- Dezenter Dreh-Hinweis (`#rotate-hint`) nur im Hochformat, nur während des Spiels.

**Touch-Steuerung** (`Touch-Steuerung: Joystick, Knuddel-/Wurf-Buttons, Input-Handling`)

- **Joystick**: Pointer Events auf dem Canvas, an eine `pointerId` gebunden (mehrere Finger stören sich nicht). Deadzone 7 px, Vollgas ab 58 px Zug, der Vektor landet in `touchUI.joy` und wird in `updatePlayer` vor der Maus-Zielsteuerung ausgewertet. Optik: Ring am Startpunkt, Knopf folgt dem Finger.
- **Buttons**: `#hug-btn` löst `activateHug()` aus und zeigt Ladung bzw. `BEREIT`; `#throw-btn` heißt auf Touch `WURF` und bleibt bis zum Bosskampf deaktiviert; Pause/Ton sitzen oben rechts.
- **Erkennung**: `body.touch` wird bei `(pointer: coarse)` oder beim ersten `touchstart` gesetzt. Maus und Tastatur funktionieren weiter wie in v1 — ein Touchscreen-Laptop verliert die Maussteuerung also nicht.
- **Aufräumen**: `resetTouchInput()` bei Pause, Menü-/Panel-Wechsel, `blur` und `visibilitychange`; Joystick und gehaltene Tasten werden gelöst, damit der Bär nach dem Weiter nicht weiterläuft.
- **Viewport**: `view.w/h` kommen aus `canvas.clientWidth/-Height`, `resize` läuft auch bei `orientationchange` und `visualViewport`-Resize. Pixel-Budget 2,6 Megapixel (mobil zusätzlich DPR-Deckel 1,75), damit kein 4K-Backbuffer auf dem Handy entsteht.
- **Vollbild/Querformat**: `resetGame()` versucht beim Start `requestFullscreen()` und danach `screen.orientation.lock('landscape')`; schlägt etwas davon fehl, läuft das Spiel normal weiter.
- Die logische Welt bleibt 1200 × 750 (16:10) und wird über `view.scale/ox/oy` eingepasst — in Querformat landen HUD und Buttons in den schwarzen Seitenbalken, in Hochformat in den freien Flächen über und unter der Arena.

## QA-Hook

Das Spiel bringt einen kleinen Debug-Hook `window.__teddy` mit (im Browser-DevTools):

```js
__teddy.start();        // neue Runde starten
__teddy.boss();         // Bosskampf starten
__teddy.reward();       // Upgrade-Auswahl öffnen
__teddy.charge(100);    // Knuddel-Energie setzen
__teddy.tick(2);        // 2 Sekunden simulieren (nützlich, wenn der Tab im Hintergrund ist)
__teddy.steer(1, 0);    // Joystick-Vektor: nach rechts; steer(0, 0) stoppt
__teddy.touch();        // Touch-UI erzwingen (body.touch)
__teddy.snapshot();     // Zustand: Punkte, Herzen, Bär-Positionen, Boss-LP, ...
```

`tick()` gibt es, weil `requestAnimationFrame` in versteckten Tabs pausiert — so lässt sich der Spielverlauf auch skriptgesteuert testen.

## Projektstruktur

```text
teddy-traum/
├── Teddy-Traum.html      aktuelle Fassung (Desktop + Touch)
├── Teddy-Traum_v1.html   Originalfassung (Desktop)
└── README.md
```

## Versionen

- **v1** (`Teddy-Traum_v1.html`) — Original: 1200×750-Welt, Tastatursteuerung („WASD“/Pfeile, Leertaste, F) und Maus-Ziel („antippen oder ziehen“).
- **v1.1-mobil** (`Teddy-Traum.html`) — ergänzt Joystick, KNUDDEL-/WURF-Buttons, responsives HUD, Safe-Area, Quer-/Hochformat-Layout, Vollbild-Versuch und DPR-Budget. Alle Spielregeln, Gegner, Upgrades und die Optik sind unverändert.

## Bekannte Einschränkungen

- **Hochformat** ist vollständig spielbar, die Arena ist dort aber deutlich kleiner (Hinweis zum Drehen erscheint). Querformat ist empfohlen; der Automatik-Versuch auf Querformat klappt nur im Vollbild und nur, wenn der Browser die Orientation-Lock-API erlaubt.
- **WURF** ist laut Spielregel nur im Bosskampf möglich; der Button ist vorher ausgegraut.
- Der Joystick ist reine Touch-Bedienung; Maus/Tastatur bleiben unverändert.
- Alles ist in eine Datei eingebettet (keine externen Bilder, Schriften oder Bibliotheken).
- Eine Lizenz ist bisher nicht festgelegt — vor Weitergabe klären.
