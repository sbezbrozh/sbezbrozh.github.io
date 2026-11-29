---
layout: post
permalink: /projects/gnomo/
lang: de
alt: /en/projects/gnomo/
title: "Gnomo: autonomer Ballsammelroboter für Tischtennishallen"
description: >-
  Nach jedem Training liegen hunderte Bälle in der Halle: an den Banden, unter den Tischen, in Haufen in den Ecken.
  Gnomo sammelt sie selbstständig ein. Das Projekt verbindet meinen Tischtennishintergrund mit Maschinenbau:
  ein vollständiges Fusion Modell mit 263 Körpern, Gelenken und Kollisionsprüfung, eine eigene Ballerkennung
  mit neuronalem Netz, Echtzeitfirmware für einen Mikrocontroller und eine Simulation der ganzen Mission,
  die 94 bis 96 % der Bälle einsammelt. Alles ist am Rechner ausgelegt und geprüft, bevor ein einziges Teil gekauft ist.
skills:
  - Autodesk Fusion
  - Mechanismen und Bewegungsstudien
  - Konstruktion für 3D Druck
  - Massenbilanz und Antriebsauslegung
  - Machine Learning (Objekterkennung)
  - Python
  - Embedded C++
  - Regelungstechnik
  - Elektronikentwurf
  - Simulation
main-image: /gnomo_banner.png
---

| 150 Bälle | 95 mm | 4,7 kg | 94 bis 96 % | 0 |
|:--|:--|:--|:--|:--|
| passen in den herausnehmbaren Behälter | hoher Einlass für noch springende Bälle | Gesamtmasse mit vollem Behälter | der Bälle eingesammelt (Simulation, je ca. 13 min) | ungewollte Kollisionen in fünf Gelenkstellungen |

> **Projektstand November 2026:** Konstruktion, Auslegung, Ballerkennung, Firmware und Missionssimulation sind fertig und am Rechner getestet. Teile sind noch nicht gekauft; der Prototyp entsteht im Student Project House der ETH Zürich (3D Druck, Werkstatt, Elektronik).

---

## 1. Aufgabe und Anforderungen

Ich spiele seit Jahren Tischtennis im Leistungssport und trainiere über 50 Spieler. Das Einsammeln der Bälle nach dem Training kostet jedes Mal Zeit, die niemand gern investiert. Die Anforderungen an Gnomo stammen deshalb direkt aus dem Hallenalltag:

| Anforderung | Wert | Warum |
|:--|:--|:--|
| Fassungsvermögen | mindestens 150 Bälle | Vorgabe aus dem Trainingsalltag |
| Bauhöhe | 170 bis 180 mm | damit der Roboter unter praktisch allen Tischen durchfährt |
| Hindernisse | Bandenfüße bis 15 mm hoch | meist höchstens 10 mm, sie ragen 5 bis 10 cm in die Box |
| Ballverhalten | Bälle springen noch 10 bis 15 s | nach dem Spiel und bei Berührung, deshalb ein hoher Einlass |
| Bedienung | Behälter allein entnehmbar | Leeren, ohne den Roboter anzuheben; transparenter Deckel zeigt den Füllstand |
| Energie | Laden über USB C | kein eigenes Netzteil nötig |
| Sicherheit | Menschen in der Halle | LiDAR, Stoßfänger und Not Halt wirken unabhängig von Kamera und Software |

Wenn Sammelrate und Baugröße kollidieren, hat die Sammelrate Vorrang.

---

## 2. Mechanik

Das Fusion Modell ist ein baubarer Kern mit produktnaher Hülle: Chassiswanne, Aufnahmegehäuse mit Walze und Leitschalen, Seitenholme mit Akkufach, Behälter, Deckel und Räder mit GT2 Verzahnung. Alle **582 Skizzen sind vollständig bestimmt**.

{% include image-gallery.html images="ansicht_vorne.png, ansicht_seite.png" height="300" %}
{% include image-gallery.html images="ansicht_oben.png, ansicht_iso_hinten.png" height="300" %}
{% include caption.html text="Vorderansicht mit Einlass und TPU Lamellen der Walze · Seitenansicht mit Allrad über GT2 Riemen · Draufsicht mit Klappkeilen als Trichter · Ansicht von hinten mit Einwegklappe am Behältereingang. Abmessungen 476 × 380 × 177 mm, mit Klappkeilen 548 × 402 mm." %}

### Konzeptentscheidungen

| Entscheidung | Begründung | Verworfene Alternative |
|:--|:--|:--|
| Mechanische Aufnahme mit Walze und TPU Lamellen | leise, sparsam, kein Filter und kein Unterdruck, der bei Bällen in Haufen zusammenbricht | Saugen; „intelligente“ Banden |
| Einlass 150 mm breit, 95 mm hoch | Bälle springen nach dem Spiel noch; ein flacher Einlass würde sie wegstoßen statt fassen | niedriger Einlass |
| Leitwände als Trichter vor dem Maul | Bälle werden beim Anfahren nach innen gelenkt statt weggeschoben, besonders in Haufen und Ecken | gerade Front |
| Gefederte Klappkeile an den vorderen Ecken | erreichen Bälle direkt an der Bande und in Ecken, weichen bei Wandkontakt aus | verkürzte Front; aktiver Eckenbesen |
| Behälter mit Tragebügel, von oben entnehmbar | Leeren, ohne den Roboter anzuheben oder zu kippen | ganzen Roboter auskippen |
| Allrad über einen GT2 Riemen je Seite | Traktion an beiden Achsen für Bandenfüße bis 15 mm; der Preis ist Schlupflenkung beim Drehen (Abschnitt 5) | Lenkrollen hinten |

### Gelenke, Bewegungsstudie und Kollisionsprüfung

Im Modell sind alle beweglichen Teile als Gelenke mit Grenzen angelegt: Klappkeile (Drehgelenk 0 bis 30° mit Drehfeder), Deckel (0 bis 105°), Tragebügel (0 bis 90°), Behälter (Schiebegelenk nach oben), Walze und vier Räder.

{% include video.html src="bewegung.mp4" poster="bewegung_start.png" caption="Bewegungsstudie aus den Gelenken des Fusion Modells: Klappkeile weichen aus, Deckel öffnet, Tragebügel klappt hoch, Behälter hebt sich 100 mm heraus." %}

Mit den Gelenken lässt sich jede Stellung anfahren und auf Durchdringungen prüfen. Die Prüfung lief über **alle 263 Körper** in der Ruhelage und in vier Stellungen bis an die Gelenkgrenzen. Sie hat einen echten Konstruktionsfehler gefunden: Das Gelenk des rechten Klappkeils drehte wegen der Spiegelung in die falsche Richtung, der Keil durchdrang das Aufnahmegehäuse mit bis zu 232 mm³. Nach der Korrektur bleiben nur gewollte Überdeckungen, etwa Gewinde, die direkt ins Druckteil geschnitten werden (M3 in 2,5 mm, M2 in 1,6 mm Kernloch).

---

## 3. Ballerkennung mit eigenem neuronalen Netz

Eine Kamera 12 cm über dem Boden, ein kleines neuronales Netz auf dem Raspberry Pi AI HAT+ (Hailo 8L) und ein Tracker, der aus einzelnen Detektionen verlässliche Fahrziele macht.

- **Zwei Ansichten statt eines verkleinerten Bildes.** Alle Bälle zwischen 1,3 und 8 m liegen in einem schmalen Streifen knapp unter dem Horizont. Auf 640 Pixel verkleinert wäre ein Ball in 3 m Entfernung nur 3,6 Pixel groß. Das Netz bekommt deshalb ein Nahbild in halber Auflösung und einen Fernstreifen in voller Auflösung, dessen Lage der IMU folgt.
- **BallNet** ist ein Wärmekartendetektor nach dem CenterNet Prinzip: Für jede Zelle sagt es die Wahrscheinlichkeit eines Ballmittelpunkts, den Versatz und die Größe vorher.
- **Synthetische Trainingsdaten.** Ein eigener Bildgenerator variiert Bodenart (Linoleum, Sportboden, Holz), Licht, Banden und Störobjekte. Echte Hallenbilder folgen mit dem Prototyp.
- **Entfernung aus zwei Quellen.** Bildzeile und bekannte Ballgröße (40 mm) liefern je eine Schätzung; nach ihren Varianzen gewichtet bleibt ein Längsfehler von etwa 0,017 · r², bei 3 m rund 15 cm.

{% include image-gallery.html images="synth.jpg" height="420" %}
{% include caption.html text="Synthetische Trainingsbilder mit Labels: links Nahbilder, rechts Fernstreifen, oben bis unten Linoleum, Sportboden und Holz." %}

{% include image-gallery.html images="chart_recall.png" height="440" %}

Auf dem synthetischen Testsatz erreicht BallNet eine Average Precision von 0,91, eine einfache Farbschwelle als Vergleich nur 0,08. Ergebnisse auf synthetischen Bildern sagen aber wenig über echte Hallen. Der nächste Schritt sind gelabelte Aufnahmen aus mehreren Hallen, wobei der Testsatz nach Halle getrennt wird, damit er misst, wie gut der Roboter in einer fremden Halle funktioniert.

---

## 4. Missionssimulation als Systemtest

Bevor Hardware existiert, testet eine Simulation die ganze Kette: eine Halle von 18 × 10 m mit zwei Boxen, Tischen und 150 Bällen, ein Kameramodell mit Verdeckung und simulierten Fehlalarmen, der echte Tracker, A* Pfadplanung und ein Verhaltensautomat aus Suchen, Fahren, Ausrichten und Einsammeln.

{% include video.html src="mission.mp4" poster="mission_poster.png" caption="Missionssimulation von oben im Zeitraffer: Ziele grün, unerreichbare rot, gefahrene Spur grau." %}

{% include image-gallery.html images="chart_mission.png" height="460" %}

| Ergebnis | Wert |
|:--|:--|
| eingesammelt | 141 bis 144 von 150 Bällen (94 bis 96 %) |
| Hälfte der Bälle | nach 5,6 bis 6,3 min |
| Fahrweg je Mission | rund 200 m |
| Kollisionen und Festfahren | keine |

Liegen bleiben 6 bis 9 Bälle, fast alle direkt an Banden oder in Ecken. Die Simulation hat zwei Fehler im Verhalten aufgedeckt, die am echten Roboter teuer gewesen wären: ein endloses Ausrichten auf Bälle in Ecken und Kollisionen durch die asymmetrische Grundfläche. Beide sind behoben (Abbruch nach 4 s ohne Fortschritt, Sperre von Zielen neben unerreichbaren Bällen).

---

## 5. Auslegung: Masse, Stabilität, Antrieb, Akku

Masse und Schwerpunkt werden aus den Volumen aller Bauteile im CAD berechnet, mit realistischen Dichten und Füllgraden der Druckteile. Darauf bauen Kippstabilität, Antriebslastfälle und Akkulaufzeit auf.

{% include image-gallery.html images="schwerpunkt.png" height="320" %}
{% include caption.html text="Schwerpunkt leer und mit 150 Bällen, gestrichelt die Kipplinien zu den Radaufstandspunkten." %}

| Größe | Wert |
|:--|:--|
| Masse | 4,3 kg leer, 4,7 kg mit 150 Bällen |
| Kippwinkel | über 55° nach vorn, hinten und seitlich |
| Akku | 4S aus vier 21700 Zellen, 60 Wh |
| Laufzeit | etwa 2,4 h bei 20 W mittlerer Leistung |

> **Der größte Lastfall ist das Drehen auf der Stelle, nicht das Überfahren eines Bandenfußes.** Weil je Seite zwei Räder über einen Riemen gekoppelt sind, rutschen sie beim Drehen quer über den Boden. Das Reibmoment µ · m · g · L / 2 verlangt bei µ = 0,6 ein Drittel des Blockiermoments der Motoren (1,47 Nm); ein 15 mm Bandenfuß braucht nur rund ein Viertel.

---

## 6. Elektronik und Firmware

Die Aufgaben sind auf zwei Rechner verteilt: ein **Raspberry Pi 5** für Wahrnehmung und Planung, ein **Raspberry Pi Pico 2** (RP2350) für alles, was harte Echtzeit oder Sicherheit braucht. Der Not Halt trennt den Motorbus hardwareseitig.

{% include image-gallery.html images="elektrik.png" height="460" %}
{% include caption.html text="Energie und Signale: Akku mit BMS, Sicherung und Strommessung, drei Motortreiber, Pi 5 mit Kamera, LiDAR, IMU und ToF Sensoren, Pico 2 mit Encodern, Stoßfänger und Lichtschranke." %}

- **Drehzahlregelung mit 500 Hz.** Der PI Regler ist durch Polkompensation ausgelegt: Mit der Strecke K / (τs + 1) aus Datenblattwerten und Tᵢ = τ wird der geschlossene Kreis ein Glied erster Ordnung mit 30 ms Zeitkonstante. Eine Vorsteuerung (r + τṙ) / K aus dem inversen Modell nimmt dem PI Anteil die Arbeit ab, eine Rückrechnung verhindert das Aufwickeln des Integrators.
- **Kommunikation.** Pi und Pico sprechen über UART mit COBS Rahmen und CRC16; die Python Seite erzeugt nachweislich bytegleiche Rahmen wie die Firmware. Kommt 250 ms lang kein Paket vom Pi, hält der Roboter kontrolliert an, dazu ein Watchdog mit 50 ms.
- **Software in the Loop.** Der Firmwarekern läuft zusammen mit einem physikalischen Modell als eigenes Programm, das dasselbe Byteprotokoll spricht wie der echte Pico. Ein Wegpunktregler fährt damit ein Quadrat mit 1 m Kantenlänge; am Ende liegt die Odometrie nur 3,9 cm und 3,9° neben der wahren Pose, obwohl der Roboter an jeder Ecke auf der Stelle dreht und dabei rutscht.
- **Tests.** 31 Tests in C++ und 21 in Python, alle grün; die Firmware für den RP2350 (53,5 kB) übersetzt ohne Warnungen.

{% include image-gallery.html images="drehzahlregelung.png, drehen_strom.png" height="280" %}
{% include caption.html text="Links: Sprungantwort der Radgeschwindigkeit auf 0,3 m/s mit Rampe. Rechts: Motorstrom beim Drehen über dem Reibwert, mit Dauerstrom des Treibers und Überstromgrenze der Firmware." %}

---

## 7. Kosten

Die Stückliste umfasst 59 Positionen, abgeglichen mit dem CAD, mit recherchierten Preisen (digitec, Galaxus, Pololu, Adafruit, DFRobot) und der Filamentmasse der Druckteile aus dem Modell.

{% include image-gallery.html images="chart_kosten.png" height="420" %}

Ein Prototyp kostet rund **1'165 CHF** an Teilen (1'340 CHF mit 15 % Reserve) und braucht etwa 192 h Druckzeit für 2,9 kg PETG und TPU. In informellen Gesprächen mit Spielern und Trainern lag die Zahlungsbereitschaft bei 600 CHF. Für diesen Verkaufspreis müssten die Materialkosten in Serie bei etwa 150 CHF liegen; die größten Hebel sind Pi 5 mit AI HAT+ (200 CHF), das LiDAR (100 CHF) und die Getriebemotoren (123 CHF).

---

## 8. Arbeitsweise

Die Anforderungen kommen aus meinem eigenen Trainingsalltag, und die Konzeptentscheidungen habe ich getroffen: mechanische Aufnahme statt Saugen, der hohe Einlass, Leitwände und gefederte Klappkeile für Ecken, der allein entnehmbare Behälter, Ballerkennung mit Machine Learning und der Vorrang der Sammelrate vor der Baugröße.

Für die Ausarbeitung arbeite ich mit **Claude als KI Agent**, der direkt in Fusion modelliert, rechnet und Code schreibt und testet. Ich gebe die Richtung vor, prüfe die Ergebnisse, hinterfrage sie und arbeite die Theorie hinter jedem Schritt nach, sodass ich die Arbeit selbst nachvollziehen und wiederholen kann. Diese Art, mit KI Werkzeugen echte Ingenieursarbeit schneller und gründlicher zu machen, ist für mich selbst ein Teil des Projekts.

---

## 9. Nächste Schritte

1. Einwegklappe und Federschenkel als bewegliche Teile modellieren
2. Teile bestellen, Druckteile im Student Project House drucken, Prototyp aufbauen
3. Kamera kalibrieren, Bilder in echten Hallen aufnehmen und labeln
4. BallNet auf echten Daten nachtrainieren und die Laufzeit auf dem Hailo messen
5. Regelstrecke, Spurfaktor und Reibwert am Roboter identifizieren
6. Feldtest nach einem echten Training
7. Später: Tischprofile in einer App, damit Gnomo weiß, wo Tische und Durchgänge in der jeweiligen Halle stehen
