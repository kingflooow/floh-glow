# FLOH Glow

*[English](README.md) · Deutsch*

Deine Philips-Hue-Lampen folgen dem Bild auf deinem Samsung-Fernseher. Die App läuft direkt auf dem Fernseher: keine
Box zwischen TV und Konsole, kein PC.

![FLOH Glow auf dem Fernseher](docs/images/tv.png)

- **Folgt dem, was zu sehen ist**: Live-TV, Apps, Menüs. Etwa 25-mal pro Sekunde neue Farben.
- **Drei Modi**: *Film* bleibt nah am Bild, *Sport* reagiert schnell auf jeden Schnitt, bei *Music* wandern die Farben
  durch den Raum.
- **Vom Sofa oder vom Handy**: mit der TV-Fernbedienung oder in jedem Browser unter `http://<dein TV>:8770`.
- **Läuft weiter**, wenn du sie schließt, und gibt die Lampen an die Hue-App zurück, wenn du sie ausschaltest.
- **Kostenlos.** Keine Werbung, kein Abo. Der Quellcode ist nicht öffentlich.

## Läuft das auf meinem Fernseher?

| Baujahr | Stand |
|---|---|
| **2024, QN90D** | Getestet. Auf diesem Gerät ist FLOH Glow entstanden. |
| 2022 bis 2026, andere | Gute Chancen, aber noch keine Rückmeldung |
| 2020 und 2021 | Experimentelles Paket, noch keine Rückmeldung |
| 2019 und älter | Nein |

Mehr dazu und was über einzelne Modelle bekannt ist: **[Unterstützte Fernseher](docs/SUPPORTED-TVS.md)** (englisch).
Ausprobiert? [Sag uns, wie es lief](../../issues/new?template=tv-report.yml), egal ob gut oder schlecht.

Dazu brauchst du eine **Hue Bridge v2** (die eckige), farbige Lampen und einen Entertainment-Bereich in der Hue-App.

## Installieren

**[Anleitung Schritt für Schritt](docs/INSTALL.de.md)**. Kurz: Entwicklermodus am Fernseher einschalten, die zwei
Dateien der [neuesten Version](../../releases/latest) mit
[Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) installieren, FLOH Glow öffnen und den Knopf auf der
Bridge drücken.

## Gut zu wissen

- Netflix, Disney+ und andere geschützte Streams geben nie ein Bild heraus. Dort nennt der Fernseher nur die Farbe von
  vier Punkten auf dem Bildschirm, und denen folgen die Lampen. Geräte von 2020 und 2021 können das vermutlich nicht,
  dort bleiben die Lampen dunkel.
- Der Musik-Modus reagiert auf das Bild, nicht auf den Ton.
- Die Bedienseite hat kein Passwort. Jeder in deinem WLAN kann sie öffnen.
- Nichts, was du schaust, verlässt dein Zuhause. Die Schlüssel für die Bridge bleiben auf dem Fernseher. Nur wenn er
  im Heimnetz keine Bridge findet, fragt er beim Suchdienst von Philips nach der Adresse.

## Dank

Das Lesen des Bildes baut auf [TizenAmbilight](https://github.com/RitwickVerma/TizenAmbilight) von Ritwick Verma auf.
Dort steckt die eigentliche Vorarbeit. Die App ist quelloffen und die richtige Wahl für WLED-Streifen. Die Verbindung zur
Bridge verschlüsselt [BouncyCastle](https://www.bouncycastle.org/). Ihre Lizenzen: [THIRD-PARTY.txt](THIRD-PARTY.txt).

FLOH Glow ist ein privates Projekt und hat nichts mit Samsung, Signify oder Philips Hue zu tun. Die Namen gehören
ihren Eigentümern.
