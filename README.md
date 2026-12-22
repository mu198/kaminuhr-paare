# Kaminuhr Paare

Ein ruhiges Bilderpaare-Spiel für Menschen mit Demenz, für Android-Tablets und große Touchbildschirme. Es passt zur [Kaminuhr](https://github.com/mu198/kaminuhr) und zum [Kaminuhr Launcher](https://github.com/mu198/kaminuhr-launcher).

- Große Karten mit klaren Bildern und Namen: Tiere, Garten, Obst & Gemüse, Zuhause und in der Weihnachtszeit Weihnachten
- 2, 3, 4, 6 oder 8 Paare
- Allein oder zu zweit abwechselnd (Gold gegen Blau); wer ein Paar findet, ist noch einmal dran
- Kein Zeitdruck, keine Punkte, keine Töne, keine Werbung. Zwei verschiedene Bilder bleiben offen, bis jemand weitertippt.
- Sanfte Hilfe: Passiert eine Weile nichts, leuchtet das gesuchte Bild langsam auf (abschaltbar)
- Leichtere Spielart mit offenen Karten: nur die gleichen Bilder finden
- Eigene Fotos aus einem Ordner, der Dateiname steht als Name auf der Karte („Oma Erna.jpg“)
- Hoch- und Querformat. Ohne Berührung schließt sich das Spiel nach einiger Zeit von selbst.

„Personal“ unten rechts führt zu den Einstellungen. Hat das Tablet eine Bildschirmsperre, wird vorher deren PIN abgefragt.

## Berechtigungen

Keine, auch kein Internet. Fotos liest die App nur aus dem Ordner, den Sie im Android-Auswahlfenster freigeben, und sie bleiben auf dem Gerät.

Mindestens Android 7.1 (API 25).

## Selbst bauen

```sh
export ANDROID_SDK=~/Android/Sdk     # build-tools 36.0.0, platforms;android-36, cmdline-tools
./build.sh                           # -> out/kaminuhr-paare-<version>.apk
```

Das Spiel steckt in [`assets/spiel.html`](assets/spiel.html) und läuft zum Ausprobieren auch direkt im Browser.

## Lizenz

[MIT](LICENSE). Bilder: Fluent Emoji von Microsoft, ebenfalls MIT ([BILDER-LIZENZ](BILDER-LIZENZ)).
