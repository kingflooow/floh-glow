# FLOH Glow installieren

*[English](INSTALL.md) · Deutsch*

Dauert beim ersten Mal etwa 15 Minuten.

## Was du brauchst

- Einen Samsung-Fernseher ab Baujahr 2022. Für 2020 und 2021 gibt es ein experimentelles Paket. Siehe
  [Unterstützte Fernseher](SUPPORTED-TVS.md) (englisch).
- Eine **Hue Bridge v2** (die eckige) mit farbigen Lampen, im selben Netz wie der Fernseher.
- Einen Computer oder ein Android-Handy im selben Netz, nur zum Installieren.
- Ein kostenloses Samsung-Konto. Damit erstellt das Installationsprogramm das Zertifikat, das dein Fernseher verlangt.

## 1. Lampen in der Hue-App einrichten

Öffne in der Hue-App **Einstellungen → Entertainment-Bereiche** und lege einen an: Wähle die Lampen rund um den
Fernseher und ziehe sie dorthin, wo sie wirklich stehen. FLOH Glow nutzt diese Positionen, eine Lampe links bekommt
also die linke Seite des Bildes.

## 2. Entwicklermodus am Fernseher einschalten

1. Öffne **Apps** auf dem Fernseher.
2. Drücke auf der Fernbedienung **1 2 3 4 5**. Ohne Zifferntasten nimmst du den Ziffernblock auf dem Bildschirm.
3. Stelle **Developer mode** auf **On**.
4. Trage unter **Host PC IP** die Adresse des Computers oder Handys ein, von dem du installierst.
5. Starte den Fernseher neu: Einschalttaste halten, bis er wieder angeht.

## 3. Die zwei Dateien installieren

Lade sie von der [neuesten Version](../../../releases/latest):

| Datei | Was sie ist |
|---|---|
| `FLOH-Glow-service.tpk` | arbeitet im Hintergrund. Für Geräte von 2020 und 2021 nimmst du stattdessen `FLOH-Glow-service-2020-2021.tpk`. |
| `FLOH-Glow.wgt` | die App, die du auf dem Fernseher siehst |

1. Hol dir [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases) (Windows, Mac, Linux, Android) und
   wähle deinen Fernseher.
2. Installiere die `.tpk` als eigene Datei. Beim ersten Mal meldest du dich mit deinem Samsung-Konto an.
3. Installiere die `.wgt` genauso.

Direkt auf den Fernseher kopieren geht nicht: Samsung-Fernseher nehmen nur Apps, die für genau dieses Gerät signiert
sind. Das erledigt Apps2Samsung.

## 4. Bridge verbinden

1. Öffne **FLOH Glow** auf dem Fernseher. Du findest es unter **Apps**.
2. Die Adresse deiner Hue Bridge sollte schon dastehen. Wenn nicht, trag sie ein. In der Hue-App steht sie unter
   **Einstellungen → Bridge-Einstellungen**.
3. Wähle **Connect** und drücke dann den runden Knopf auf der Bridge. Du hast 60 Sekunden Zeit.
4. Wähle deinen Entertainment-Bereich.

![Bridge verbinden](images/connect.png)

Solange die App offen ist, zeigen die Lampen Probefarben, damit du die Regler ausprobieren kannst. Mit **Zurück**
verlässt du sie, und die Lampen folgen dem Bild.

## Bedienung

| Taste | Wirkung |
|---|---|
| Hoch / Runter | Regler wählen |
| Links / Rechts | ändern |
| OK | an- und ausschalten |
| Zurück | verlassen, die Lampen folgen weiter |

Dieselbe Seite öffnest du am Handy unter `http://<Adresse deines Fernsehers>:8770`. Die Adresse steht am Fernseher
unter *Einstellungen → Verbindung → Netzwerk → Netzwerkstatus*.

<img src="images/phone.png" alt="Die Bedienseite auf dem Handy" width="280">

| Regler | Wirkung |
|---|---|
| Mode | *Film* bleibt nah am Bild, *Sport* ist schnell, bei *Music* wandern die Farben durch den Raum. Jeder Modus merkt sich eigene Farbkraft und eigenes Tempo. |
| Brightness | wie hell die Lampen werden dürfen |
| Colour strength | 100 % ist die Farbe vom Bildschirm, mehr ist bunter |
| Speed | von *Calm* (ruhig) bis *Instant* (sofort) |

## Aktualisieren und entfernen

**Schalte vorher „Lamps follow the TV“ aus.** Wird der Dienst beendet, während er ein Bild liest, gibt der Fernseher
unter Umständen keine Bilder mehr heraus, bis du ihn eine Minute vom Strom nimmst.

Danach installierst du die neuen Dateien über die alten oder entfernst **FLOH Glow** (es ist zweimal da: App und
Dienst).

## Wenn etwas nicht geht

**Die Lampen bleiben nach dem Einschalten dunkel.** Öffne FLOH Glow einmal, das startet den Dienst. Manche Fernseher
starten installierte Dienste nicht von selbst.

**Die App meldet, dass der Hintergrunddienst nicht startet.** Prüfe, ob beide Dateien installiert sind und ob die
`.tpk` zum Alter deines Fernsehers passt.

**Die Lampen folgen nur Menüs, keinen Filmen.** Öffne `http://<Adresse deines Fernsehers>:8770/log`. Steht dort
*no picture capture* oder *implementation not loaded*, will dein Fernseher ein **Partner**-Zertifikat: Erstelle es in
Apps2Samsung und installiere beide Dateien neu.

**Die Lampen folgen Filmen, aber nicht Netflix.** Deinem Fernseher fehlt die Farbmessung, die geschützte Streams
brauchen. Daran lässt sich nichts ändern.

**„Stopped from the Hue app“.** Eine andere App hat die Lampen übernommen, zum Beispiel Hue Sync. Schalte FLOH Glow aus
und wieder ein.

Hilft alles nichts? [Schreib ein Issue](../../../issues) mit dem Modell deines Fernsehers und dem Text aus `/log`.
Darin steht der Name deines Entertainment-Bereichs, aber kein Schlüssel.
