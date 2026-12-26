---
layout: post
permalink: /projects/ballsammelroboter/
lang: de
alt: /en/projects/ball-collecting-robot/
title: "Autonomer Ballsammelroboter für Tischtennishallen"
description: >-
  Nach jedem Training liegen in der Halle überall Bälle, und am Ende sammeln wir sie per Hand ein.
  Deshalb baue ich einen kleinen Roboter, der das selbst erledigt. In der Simulation räumt er inzwischen 95 von 100 Bällen
  meist in weniger als zwei Minuten weg. Hier erzähle ich, wie er aufgebaut ist, was am Anfang nicht funktioniert hat
  und was ich daran geändert habe.
skills:
  - Autodesk Fusion 360
  - 3D-Druck
  - Python
  - C++
  - Machine Learning
  - Simulation
main-image: /titelbild.png
---

## Wie es dazu kam

Ich spiele seit vielen Jahren Tischtennis im Leistungssport und gebe selbst Training. Nach einer Einheit liegen die Bälle an den Banden, unter den Tischen und in den Ecken, oft weit über hundert Stück. Das Einsammeln dauert jedes Mal ein paar Minuten, und gern macht das niemand. Irgendwann habe ich angefangen zu überlegen, wie ein Gerät aussehen müsste, das diese Arbeit übernimmt.

Bevor es an die Konstruktion ging, habe ich aufgeschrieben, was der Roboter in einer echten Halle können muss. Er soll unter die Tische passen, also höchstens 180 mm hoch sein. Den Behälter will ich herausnehmen können, ohne den ganzen Roboter hochzuheben. Und weil beim Abbau immer Leute durch die Halle laufen, muss er auch dann sicher anhalten, wenn die Kamera oder die Software ausfällt.

Die erste Version, die hier zu sehen war, konnte das auf dem Papier alles. Dann habe ich eine viel genauere Simulation gebaut, und dort hat sie keinen einzigen Ball in den Behälter bekommen. Seitdem hat sich fast alles am Roboter verändert.

## Die Konstruktion

Bei der Idee mit der Walze bin ich geblieben. Eine Walze mit weichen Lamellen nimmt die Bälle auf und schiebt sie über eine Klappe in den Behälter. Neu ist, dass davor noch eine zweite, breitere Walze sitzt. Vorher lagen die Bälle lose vor dem Einlass, und in Kurven sind 30 bis 65 % davon wieder weggerollt. Die Vorwalze zieht sie jetzt schon bei der ersten Berührung nach innen.

{% include image-gallery.html images="ansicht_vorne.png, ansicht_seite.png" height="300" %}
{% include image-gallery.html images="ansicht_oben.png, ansicht_iso_hinten.png" height="300" %}
{% include caption.html text="Der aktuelle Stand von vorn, von der Seite, von oben und von hinten. Blau sind die weichen Teile: die Lamellen der Vorwalze, die Lippen an den Seiten und die Rollen der Hinterräder." %}

Links und rechts stehen zwei biegsame Lippen aus TPU ab. Sie haben die Klappkeile aus der ersten Version ersetzt und streifen auch die Bälle ab, die direkt an der Wand liegen. Fährt der Roboter geradeaus, nimmt er alles mit, was bis zu 27 cm neben seiner Mitte liegt.

{% include image-gallery.html images="aufnahme.jpg, aufnahme_unten.jpg" height="300" %}
{% include caption.html text="Links die neue Aufnahme mit dem Schutzbügel davor. Rechts der Blick von unten auf beide Walzen, noch mit den kürzeren Lippen und ohne Bügel." %}

Der graue Bügel vor der Walze ist wegen einer Flasche dazugekommen. In der Simulation ist der Roboter manchmal auf eine liegende Trinkflasche hinaufgefahren und saß dann mit den Vorderrädern in der Luft fest. Ohne den Abstandssensor vorn ist das in 11 von 24 Versuchen passiert, mit dem Bügel gar nicht mehr.

Auch der Antrieb ist einfacher geworden. Früher waren alle vier Räder über Zahnriemen verbunden und sind beim Drehen seitlich über den Boden gerutscht. Das hat viel Strom gekostet, und nach etwa 20 Minuten wären die Motoren zu heiß geworden. Jetzt treiben nur noch die Vorderräder an. Hinten laufen Allseitenräder mit kleinen Rollen, die beim Drehen einfach mitgehen. Die Riemen zwischen den Rädern konnte ich dadurch weglassen.

## Wie der Roboter die Bälle findet

Die Kamera sitzt nur 12 cm über dem Boden, deshalb sind weit entfernte Bälle im Bild winzig. In 6 m Entfernung ist ein Ball noch etwa 7 Pixel breit. Mein erstes Netz hat zwei Bälle, die dort nebeneinander lagen, oft für einen gehalten. Das neue schaut sich das Bild feiner an und kommt damit viel besser zurecht.

Trainiert ist es weiterhin mit Bildern, die ich selbst berechnen lasse. Der Generator baut jetzt ganze Hallen mit spiegelnden Böden, Bänken, Tischen und Beinen im Bild. Dazu habe ich ihm alles mitgegeben, was eine echte Kamera schlechter macht, zum Beispiel wenig Licht, Bewegungsunschärfe und Rauschen. Bei schlechtem Licht findet das Netz dadurch bis 3,5 m Entfernung 92 % der Bälle, vorher waren es 61 %.

{% include image-gallery.html images="erkennung.jpg" height="420" %}
{% include caption.html text="Vier berechnete Hallen aus der Sicht des Roboters. Grün eingekreist ist, was das neue Netz für einen Ball hält. Unten rechts springen einige Bälle noch, auch die hat es erkannt. Ganz hinten markiert es dort aber auch ein paar Stellen, an denen keiner liegt." %}

{% include image-gallery.html images="chart_erkennung.png" height="440" %}

Bälle, die noch rollen, erkennt er inzwischen auch. Er schätzt, wie schnell sie sind und wo sie liegen bleiben, und fährt gleich dorthin.

Echte Hallenbilder hat das Netz noch nie gesehen, und das bleibt die größte offene Frage. Darauf habe ich mich aber vorbereitet. Der Roboter kann bei einer normalen Fahrt seine Bilder speichern und daraus selbst lernen. Einen Ball, den er aus vier Metern übersehen hat, erkennt er spätestens aus der Nähe. Dann weiß man, wo er lag, und kann ihn in den früheren Bildern nachträglich markieren.

## Eine Simulation der ganzen Halle

Die alte Simulation hat nur von oben auf die Halle geschaut und angenommen, dass die Aufnahme schon funktioniert. Die neue rechnet die Physik mit, also jede Lamelle, jeden Ball und die Reibung der Räder. Darin läuft dieselbe Software, die später auf dem echten Roboter laufen soll.

Gleich beim ersten Versuch kamen 0 von 45 Bällen im Behälter an. Auf dem Weg von der Walze in den Behälter waren an der engsten Stelle nur 35,6 mm Platz, und ein Tischtennisball ist 40 mm groß. Im CAD hatte ich das übersehen. Nach dem Umbau der Aufnahme landeten in 200 Testläufen 97,5 % der Bälle im Behälter.

{% include video.html src="rennen.mp4" poster="rennen_poster.jpg" caption="Eine Fahrt mit 100 Bällen in vierfacher Geschwindigkeit. Unten rechts die Karte, die sich der Roboter mit dem LiDAR selbst zeichnet, unten links die Bälle im Behälter, orange die neue Version und grau die vorherige." %}

Danach ging es ums Tempo. Früher hat der Roboter einen Ball nach dem anderen angefahren und vor jedem neu ausgerichtet. Jetzt plant er eine durchgehende Tour durch alle Bälle und fährt sie in einem Zug, mit bis zu 0,95 m/s. Am meisten gebracht hat eine einfache Überlegung: Jede Sekunde zählt umso mehr, je mehr Bälle noch liegen. Er fährt also zuerst dorthin, wo viele Bälle liegen, und holt die einzelnen zum Schluss.

{% include image-gallery.html images="chart_rennen.png" height="460" %}

Gemessen habe ich das in sieben Hallen, die ich beim Entwickeln nie benutzt hatte, mit jeweils vier verschiedenen Verteilungen von 100 Bällen. Nach 1:48 Minuten sind im Median 95 Bälle eingesammelt. Mit der vorherigen Version waren es 2:31 Minuten, und mit der allerersten hätte es über 5 Minuten gedauert.

{% include image-gallery.html images="wege.png" height="560" %}
{% include caption.html text="Zwei Fahrten in derselben Halle, oben die vorherige Version, unten die jetzige. Der schwarze Punkt ist der Start." %}

Am schwersten sind immer noch die Bälle an der Wand. Liegen dort die meisten, braucht er 2:46 Minuten. Alle 100 Bälle hat er in 11 von 28 Fahrten geschafft, sonst blieben ein bis drei liegen.

Mit dem höheren Tempo kam ein neues Problem dazu. In den Läufen mit gehenden Menschen in der Halle ist er zuerst mit bis zu 0,85 m/s gegen Beine gefahren. Jetzt wird er langsamer, je näher er jemandem kommt, und bei den verbliebenen Berührungen war er höchstens mit 0,21 m/s unterwegs. Außerdem bremsen die Motoren jetzt aktiv, wenn ein Sensor ausfällt oder jemand auf Stopp drückt. Vorher ist er einfach ausgerollt. Der Anhalteweg ist dadurch von 69 auf 9 cm geschrumpft.

## Gewicht, Stabilität und Akku

Mit der neuen Aufnahme ist der Roboter 643 mm lang, 571 mm breit und weiterhin 177 mm hoch. Leer wiegt er rechnerisch etwa 4,6 kg, mit 100 Bällen 4,9 kg. Kippen würde er erst ab ungefähr 50°. In den Behälter gingen in der Simulation bis zu 136 Bälle, ab 105 fährt er aber zum Leeren, damit nichts klemmt. Der Akku hat 60 Wh. Eine ganze Aufräumfahrt hat in der Simulation 4 bis 6 Wh gebraucht, eine Ladung sollte also für etwa zehn Fahrten reichen.

Neu ist, dass ich die gedruckten Teile auch auf Festigkeit gerechnet habe. Lässt man den Roboter aus 5 cm Höhe auf ein Vorderrad fallen, bleibt fast das ganze Gehäuse unter 9 MPa, und das hält PETG gut aus. Bei den Seitenwangen der Vorwalze war die Rechnung nützlicher. Der erste Entwurf hätte sich unter Last um fast 7 mm verbogen, mit einer Verstärkung sind es noch 0,7 mm.

{% include image-gallery.html images="festigkeit.png" height="380" %}
{% include caption.html text="Das Gehäuse beim Sturz auf das linke Vorderrad, die Verformung ist achtfach übertrieben. Dunkel heißt wenig Spannung, gelb sind 9 MPa." %}

## Elektronik und Steuerung

Im Roboter arbeiten zwei Rechner. Ein Raspberry Pi 5 ist für Kamera, Karte und Wegplanung zuständig, ein Raspberry Pi Pico 2 für alles, was in Echtzeit passieren muss, also Motoren, Encoder, Stoßfänger und die Abschaltung. Der Not-Halt trennt die Motoren direkt in der Hardware.

{% include image-gallery.html images="elektrik.png" height="460" %}
{% include caption.html text="Blockschaltbild von Energie und Signalen. Der kleine Motor der neuen Vorwalze fehlt darin noch." %}

Dafür habe ich eine eigene Platine entworfen, 100 × 55 mm groß, auf der die Motortreiber, die Strommessung und der Pico sitzen. Bestellt ist sie noch nicht. Auch alle Kabel sind jetzt im CAD verlegt. Dabei habe ich gemerkt, dass man die Stecker meiner ersten Platine im eingebauten Zustand gar nicht hätte einstecken können. Jetzt zeigen sie nach oben.

{% include image-gallery.html images="kabel_oben.jpg, kabel_schraeg.jpg" height="300" %}
{% include caption.html text="Die Elektronik mit allen Kabeln, von oben und schräg von vorn." %}

Die Raddrehzahl wird 500-mal pro Sekunde geregelt. Der PI-Regler ist über Polkompensation ausgelegt, und eine Vorsteuerung aus dem Motormodell nimmt ihm den Großteil der Arbeit ab. Pi und Pico sprechen über eine serielle Verbindung mit Prüfsumme. Kommt 250 ms lang nichts vom Pi, hält der Roboter an.

{% include image-gallery.html images="drehzahlregelung.png" height="380" %}
{% include caption.html text="Oben beschleunigt ein Rad auf 0,3 m/s, unten der Strom im Motor dazu." %}

## Wie es weitergeht

Alle Zahlen auf dieser Seite kommen aus Rechnungen und Simulationen. Auf echter Hardware ist die Software noch nicht gelaufen. Die Teile für den Prototyp fertige ich im Student Project House der ETH.

Sobald er fährt, messe ich zuerst nach, wie gut meine Annahmen zu Reibung, Gummi und Motoren stimmen. Danach nehme ich in mehreren Hallen Bilder auf und trainiere das Netz damit weiter. Und dann soll er endlich nach einem richtigen Training zeigen, was er kann.
