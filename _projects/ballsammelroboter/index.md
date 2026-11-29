---
layout: post
permalink: /projects/ballsammelroboter/
lang: de
alt: /en/projects/ball-collecting-robot/
title: "Autonomer Ballsammelroboter für Tischtennishallen"
description: >-
  Nach jedem Training liegen in der Halle überall Bälle, und am Ende sammeln wir sie per Hand ein.
  Deshalb arbeite ich an einem kleinen Roboter, der das selbst erledigt. Hier zeige ich, wie weit ich bisher bin:
  die Konstruktion in Fusion 360, die Ballerkennung mit Machine Learning, die Elektronik und eine Simulation,
  in der der Roboter eine ganze Halle abfährt. Gerade fertige ich die Teile und baue den ersten Prototyp.
skills:
  - Autodesk Fusion 360
  - 3D-Druck
  - Python
  - C++
  - Machine Learning
main-image: /titelbild.png
---

## Wie es dazu kam

Ich spiele seit vielen Jahren Tischtennis im Leistungssport und gebe selbst Training. Nach einer Einheit liegen die Bälle an den Banden, unter den Tischen und in den Ecken, oft weit über hundert Stück. Das Einsammeln dauert jedes Mal ein paar Minuten, und gern macht das niemand. Irgendwann habe ich angefangen zu überlegen, wie ein Gerät aussehen müsste, das diese Arbeit übernimmt.

Bevor es an die Konstruktion ging, habe ich aufgeschrieben, was der Roboter in einer echten Halle können muss. Er soll mindestens 150 Bälle fassen, und den Behälter will ich herausnehmen können, ohne den ganzen Roboter hochzuheben. Mit 170 bis 180 mm Höhe passt er unter fast alle Tische. Die Füße der Banden sind meistens bis zu 10 mm hoch, manchmal 15 mm, und stehen 5 bis 10 cm in die Box hinein. Darüber muss er fahren können.

Dann gibt es noch etwas, das man erst merkt, wenn man oft in der Halle steht. Die Bälle springen nach dem Spiel noch 10 bis 15 Sekunden lang, und auch wenn man sie anstößt, hüpfen sie wieder. Außerdem sind beim Abbau Menschen in der Halle, deshalb sollen Stoßfänger, LiDAR und ein Not-Halt auch dann funktionieren, wenn Kamera oder Software ausfallen. Wenn Sammelleistung und Baugröße sich widersprechen, hat bei mir die Sammelleistung Vorrang.

## Die Konstruktion

Am Anfang wollte ich die Bälle einsaugen. Das habe ich wieder verworfen, weil ein Sauger laut ist, einen Filter braucht und bei einem Haufen Bälle kaum noch Unterdruck aufbaut. Auch die Idee mit Banden, die die Bälle von selbst zurückrollen, habe ich gestrichen. Jetzt nimmt eine Walze mit weichen TPU-Lamellen die Bälle auf und schiebt sie über eine Einwegklappe in den Behälter.

Der Einlass ist 150 mm breit und 95 mm hoch. Ein flacher Einlass würde springende Bälle einfach wegstoßen. Davor sitzen schräge Leitwände wie ein Trichter, und an den vorderen Ecken gibt es gefederte Klappkeile. Sie reichen bis an die Bande und klappen weg, sobald der Roboter die Wand berührt. So kommt er auch an die Bälle in den Ecken, wo nach dem Training oft die meisten liegen.

Angetrieben werden alle vier Räder, auf jeder Seite zwei über einen GT2-Zahnriemen. Das gibt genug Traktion für die Bandenfüße. Der Preis dafür ist, dass die Räder beim Drehen seitlich über den Boden rutschen (dazu weiter unten mehr).

Das Modell in Fusion 360 hat einen Kern, den man wirklich bauen kann, und eine Hülle, die schon nach einem fertigen Gerät aussieht. Alle Skizzen sind vollständig bestimmt. Der Roboter misst 476 × 380 × 177 mm, mit den Klappkeilen 548 × 402 mm.

{% include image-gallery.html images="ansicht_vorne.png, ansicht_seite.png" height="300" %}
{% include image-gallery.html images="ansicht_oben.png, ansicht_iso_hinten.png" height="300" %}
{% include caption.html text="Von vorn mit Einlass und Walze, von der Seite mit dem Riemenantrieb, von oben mit den Klappkeilen in Ruhelage und von hinten mit der Einwegklappe am Behälter." %}

Alle beweglichen Teile sind als Gelenke mit Anschlägen angelegt: Klappkeile, Deckel, Tragebügel, Behälter, Walze und Räder. Damit lässt sich jede Stellung anfahren und auf Kollisionen prüfen.

{% include video.html src="bewegung.mp4" poster="bewegung_start.png" caption="Bewegungsstudie aus den Gelenken des Modells. Die Klappkeile weichen aus, der Deckel geht auf, der Bügel klappt hoch und der Behälter hebt sich um 100 mm heraus." %}

Bei dieser Prüfung über alle 263 Körper kam tatsächlich ein Fehler heraus. Beim Spiegeln hatte sich das Gelenk des rechten Klappkeils umgedreht, und der Keil ragte bis zu 232 mm³ in das Aufnahmegehäuse. Nach der Korrektur bleiben nur Überschneidungen, die so gewollt sind, zum Beispiel Gewinde, die direkt in die Druckteile geschnitten werden.

## Wie der Roboter die Bälle findet

Die Kamera sitzt nur 12 cm über dem Boden. Aus dieser Höhe liegen alle Bälle zwischen 1,3 und 8 m in einem schmalen Streifen knapp unter dem Horizont. Würde man das ganze Bild auf 640 Pixel verkleinern, wäre ein Ball in 3 m Entfernung nur noch 3,6 Pixel breit. Das Netz bekommt deshalb zwei Ausschnitte, ein Nahbild in halber Auflösung und einen Streifen für die Ferne in voller Auflösung. Wo dieser Streifen im Bild liegt, richtet sich nach der IMU.

Das Netz heißt BallNet und funktioniert nach dem CenterNet-Prinzip. Für jede Zelle des Bildes schätzt es, wie wahrscheinlich dort ein Ballmittelpunkt liegt, wie weit er von der Zellmitte verschoben ist und wie groß der Ball erscheint. Später soll es auf dem AI HAT+ des Raspberry Pi laufen. Echte Hallenbilder habe ich noch nicht, also stammen die Trainingsbilder aus einem eigenen Generator. Er variiert den Boden, das Licht, die Banden und streut Gegenstände ein, die Bällen ähnlich sehen.

{% include image-gallery.html images="synth.jpg" height="420" %}
{% include caption.html text="Erzeugte Trainingsbilder mit Markierungen. Links die Nahbilder, rechts die Streifen für die Ferne, von oben nach unten Linoleum, Sportboden und Holz." %}

Die Entfernung zu einem Ball lässt sich auf zwei Wegen schätzen, aus der Bildzeile und aus der bekannten Ballgröße von 40 mm. Gewichtet man beide nach ihrer Unsicherheit, liegt der Fehler bei 3 m Entfernung bei etwa 15 cm.

{% include image-gallery.html images="chart_recall.png" height="440" %}

Auf den erzeugten Testbildern findet BallNet bis 3 m Entfernung über 90 % der Bälle. Eine einfache Farbschwelle, die ich zum Vergleich getestet habe, kommt auf ungefähr ein Viertel. Wie gut es in einer echten Halle klappt, weiß ich erst, wenn ich dort Bilder aufgenommen und beschriftet habe.

## Eine Simulation der ganzen Halle

Bevor ich mit dem Bau angefangen habe, lief die komplette Kette in einer Simulation. Die simulierte Halle ist 18 × 10 m groß und hat zwei Boxen mit Tischen und 150 Bällen. Das Kameramodell lässt Bälle auch hinter Hindernissen verschwinden und erzeugt hin und wieder Fehlerkennungen. Der Roboter plant seine Wege mit A* und wechselt zwischen Suchen, Hinfahren, Ausrichten und Einsammeln.

{% include video.html src="mission.mp4" poster="mission_poster.png" caption="Die Simulation von oben im Zeitraffer. Grüne Kreise sind Ziele, rote Kreuze Bälle, die er nicht erreicht, die graue Linie ist der gefahrene Weg." %}

{% include image-gallery.html images="chart_mission.png" height="460" %}

In drei Durchläufen mit zufällig verteilten Bällen hat er nach knapp 13 Minuten 141 bis 144 der 150 Bälle eingesammelt und ist dabei nirgends angestoßen oder hängen geblieben. Liegen bleiben fast nur Bälle direkt an der Bande oder tief in einer Ecke.

Die Simulation hat außerdem zwei Fehler im Verhalten gezeigt, die am echten Roboter ärgerlich gewesen wären. Manchmal hat er sich endlos auf einen Ball in der Ecke ausgerichtet, und wegen seiner unsymmetrischen Grundfläche ist er an Hindernissen hängen geblieben. Jetzt bricht er nach 4 Sekunden ohne Fortschritt ab, und Ziele direkt neben unerreichbaren Bällen werden gesperrt.

## Gewicht, Stabilität und Akku

Masse und Schwerpunkt sind aus den Volumen der CAD-Teile berechnet, mit realistischen Dichten und Füllgraden für die Druckteile. Leer wiegt der Roboter etwa 4,3 kg, mit 150 Bällen 4,7 kg. Kippen würde er erst ab über 55°, egal in welche Richtung. Der Akku besteht aus vier 21700-Zellen (4S, 60 Wh) und reicht bei 20 W mittlerer Leistung für ungefähr 2,4 Stunden.

{% include image-gallery.html images="schwerpunkt.png" height="320" %}
{% include caption.html text="Schwerpunkt leer (blau) und mit 150 Bällen (orange), gestrichelt die Kipplinien zu den Rädern." %}

Am meisten Kraft braucht der Antrieb beim Drehen auf der Stelle, weil die gekoppelten Räder dabei seitlich rutschen. Bei einem Reibwert von 0,6 sind das ein Drittel des Blockiermoments der Motoren. Für einen 15 mm hohen Bandenfuß reicht etwa ein Viertel.

## Elektronik und Steuerung

Im Roboter arbeiten zwei Rechner. Ein Raspberry Pi 5 ist für Kamera, Erkennung und Wegplanung zuständig, ein Raspberry Pi Pico 2 für alles, was in Echtzeit passieren muss, also Motoren, Encoder, Stoßfänger und die Abschaltung. Der Not-Halt trennt die Motoren direkt in der Hardware.

{% include image-gallery.html images="elektrik.png" height="460" %}
{% include caption.html text="Blockschaltbild von Energie und Signalen." %}

Die Raddrehzahl wird mit 500 Hz geregelt. Der PI-Regler ist über Polkompensation ausgelegt. Mit dem Streckenmodell K/(τs + 1) aus den Datenblattwerten und Tᵢ = τ verhält sich der geschlossene Kreis wie ein Glied erster Ordnung mit 30 ms Zeitkonstante. Eine Vorsteuerung aus dem inversen Modell nimmt dem Regler den Großteil der Arbeit ab, und eine Rückrechnung verhindert, dass der Integrator aufläuft.

Pi und Pico sprechen über UART miteinander, mit COBS-Rahmen und einer CRC16-Prüfsumme. Kommt 250 ms lang nichts vom Pi, hält der Roboter kontrolliert an. Damit sich die Firmware ohne Hardware testen lässt, läuft ihr Kern zusammen mit einem physikalischen Modell als eigenes Programm, das dasselbe Protokoll spricht wie der echte Pico. Ein Quadrat mit 1 m Kantenlänge fährt der simulierte Roboter so genau ab, dass die Odometrie am Ende nur 3,9 cm und 3,9° neben der wahren Position liegt, obwohl er an jeder Ecke rutscht.

{% include image-gallery.html images="drehzahlregelung.png, drehen_strom.png" height="280" %}
{% include caption.html text="Links die Sprungantwort der Raddrehzahl, rechts der Motorstrom beim Drehen abhängig vom Reibwert." %}

## Wie es weitergeht

Inzwischen habe ich angefangen, die Teile im Student Project House der ETH zu fertigen und den Prototyp aufzubauen. Sobald er fährt, nehme ich in mehreren Hallen Bilder auf und trainiere BallNet damit neu. Am echten Roboter will ich auch messen, wie gut meine Annahmen zu Reibung und Motoren stimmen, und ihn dann nach einem richtigen Training ausprobieren. Später soll noch eine App dazukommen, in der man für jede Halle hinterlegt, wo die Tische und Durchgänge stehen.
