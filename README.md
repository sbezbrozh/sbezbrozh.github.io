# Portfolio Serafim Bezbrozh

Persönliche Portfolio Website auf Basis des [free-to-engineer portfolio template](https://github.com/lowinertia/free-to-engineer-portfolio-template) von lowinertia.com (CC BY 4.0). Die Seite ist eine **Jekyll** Website, die **GitHub Pages** kostenlos baut und hostet. Du lädst nur die Quelldateien hoch, GitHub erzeugt daraus die fertige Seite.

Inhalt: Startseite mit Kurzprofil, das Roboterprojekt, Abschnitt „Über mich“ aus dem Lebenslauf, Skills, Kontakt, Lebenslauf als PDF. Alles gibt es auf Deutsch (`/`) und Englisch (`/en/`), oben rechts schaltet **EN / DE** zwischen den Sprachen um.

---

## 1. Online stellen (einmalig, etwa 15 Minuten)

### 1.1 GitHub Account
Auf [github.com](https://github.com) registrieren. Der Benutzername wird Teil der Adresse: `https://BENUTZERNAME.github.io`. Ein seriöser Name wie `serafim-bezbrozh` oder `sbezbrozh` ist sinnvoll, denn die Adresse steht später in Bewerbungen.

### 1.2 Repository anlegen (wichtigster Schritt)
1. Oben rechts **+** → **New repository**.
2. **Repository name exakt:** `BENUTZERNAME.github.io` (dein Benutzername, alles klein). Nur mit genau diesem Namen liegt die Seite direkt unter `https://BENUTZERNAME.github.io`.
3. **Public** auswählen (GitHub Pages ist im kostenlosen Plan nur für öffentliche Repositories verfügbar).
4. Kein README, keine .gitignore, keine Lizenz anhaken. **Create repository**.

> Warum der Name so wichtig ist: Das Template verlinkt CSS, Bilder und Seiten mit absoluten Pfaden wie `/css/styles.css`. Die funktionieren nur, wenn die Seite im Wurzelverzeichnis einer Domain liegt. Bei einem Repository mit anderem Namen läge die Seite unter `BENUTZERNAME.github.io/REPONAME/`, und das Layout wäre kaputt. Das ist der häufigste Fehler mit diesem Template.

### 1.3 Dateien hochladen
**Variante A, im Browser (am einfachsten):**
1. Im leeren Repository auf **uploading an existing file** klicken.
2. Den Ordner `portfolio` entpacken, **seinen Inhalt** markieren (nicht den Ordner selbst) und ins Browserfenster ziehen. Es sind rund 60 Dateien in mehreren Unterordnern; der Upload über den Browser übernimmt die Ordnerstruktur.
3. Unten **Commit changes**.

Danach müssen im Repository direkt `_config.yml`, `index.html`, `_projects`, `_includes` usw. liegen, nicht ein Unterordner `portfolio`.

**Variante B, mit Git im Terminal:**
```bash
cd portfolio
git init -b main
git add .
git commit -m "Portfolio"
git remote add origin https://github.com/BENUTZERNAME/BENUTZERNAME.github.io.git
git push -u origin main
```

### 1.4 GitHub Pages einschalten
1. Im Repository **Settings** → links **Pages**.
2. **Source:** *Deploy from a branch*. **Branch:** `main`, Ordner `/ (root)`. **Save**.
3. Im Reiter **Actions** läuft jetzt „pages build and deployment“. Nach etwa einer Minute ist der Haken grün und die Seite unter `https://BENUTZERNAME.github.io` erreichbar.

Bei einem roten Kreuz in **Actions**: auf den fehlgeschlagenen Lauf klicken, die Fehlermeldung nennt Datei und Zeile (meist ein YAML Einrückungsfehler, siehe Abschnitt 4).

---

## 2. Vor dem Veröffentlichen anpassen

| Was | Wo | Warum |
|:--|:--|:--|
| **Profilfoto** | Foto als `assets/images/profile-image/avatar.jpg` hochladen, in `_config.yml` bei `profile_image` den Dateinamen anpassen | aktuell ist ein Platzhalter mit Initialen drin; quadratisch, mindestens 600 × 600 px |
| **Telefonnummer im PDF** | `assets/resume/Lebenslauf_Serafim_Bezbrozh.pdf` | die Seite ist öffentlich; überleg dir, ob die Nummer im öffentlichen PDF stehen soll, sonst eine Version ohne Nummer exportieren und gleichnamig ersetzen |
| **GitHub Name** | `_config.yml`, `external-links: github:` | dann erscheint neben LinkedIn ein GitHub Icon |
| **Abschnitt Arbeitsweise** | `_projects/ballsammelroboter/index.md`, Abschnitt 8 | beschreibt offen, wie das Projekt mit Claude entsteht; formuliere ihn so, dass er genau deiner Rolle entspricht |

Optional: **Kontaktformular**. Auf [formspree.io](https://formspree.io) kostenlos registrieren, ein Formular anlegen und den Schlüssel aus der Formular URL (`https://formspree.io/f/xyzabcde` → `xyzabcde`) in `_config.yml` bei `formspree-key:` eintragen. Ohne Schlüssel zeigt die Seite stattdessen E Mail, LinkedIn und Lebenslauf als Links. (Hinweis: Im Original Template steht in der Anleitung, man solle die ganze URL eintragen; das erzeugt eine doppelte URL. Hier ist das korrigiert, also nur den Schlüssel.)

---

## 3. Inhalte bearbeiten

Änderungen direkt auf GitHub: Datei öffnen → Stift Symbol → ändern → **Commit changes**. Nach ungefähr einer Minute ist die Seite aktualisiert (im Browser eventuell mit Cmd + Shift + R neu laden).

### Wo steht was?
| Datei | Inhalt |
|:--|:--|
| `_config.yml` | Name, Überschrift, Kurzprofil, Links, „Über mich“ (Ausbildung, Erfahrung, Auszeichnungen), Skills, Farben |
| `_projects/ballsammelroboter/index.md` | die komplette Projektseite des Roboters (Deutsch) |
| `_projects/ballsammelroboter/en.md` | die englische Projektseite |
| `_config.yml`, Block `en:` | englische Fassung von Kurzprofil, „About me“ und Skills |
| `_data/i18n.yml` | Texte der Oberfläche (Buttons, Navigation) in beiden Sprachen |
| `_projects/ballsammelroboter/` | Bilder und Videos der Projektseite |
| `assets/resume/` | Lebenslauf PDF |
| `css/styles.css` | Gestaltung; eigene Ergänzungen stehen am Dateiende |
| `_includes/`, `_layouts/` | HTML Bausteine (nur für Änderungen am Aufbau) |

### Bausteine auf der Projektseite
```markdown
## Überschrift eines Abschnitts
### Unterüberschrift

{% include image-gallery.html images="bild1.png, bild2.png" height="300" %}
{% include caption.html text="Bildunterschrift" %}
{% include video.html src="film.mp4" poster="film_poster.png" caption="Videounterschrift" %}

> Hervorgehobener Kasten

| Spalte 1 | Spalte 2 |
|:--|:--|
| Wert | Wert |
```
Mehrere Bilder in einer `image-gallery` stehen nebeneinander auf gleicher Höhe (`height` in Pixeln), auf dem Handy untereinander. `video.html` habe ich ergänzt: Es spielt ein MP4 aus dem Projektordner stumm in Schleife ab wie ein GIF. Bilder und Videos immer in denselben Ordner wie die `index.md` legen.

### Neues Projekt hinzufügen
1. Ordner `_projects/projektname/` mit einer Datei `index.md` anlegen (auf GitHub: **Add file → Create new file**, als Name `_projects/projektname/index.md` eintippen, der Schrägstrich legt den Ordner an).
2. Ganz oben einfügen, **ohne Leerzeichen oder Leerzeile vor dem ersten `---`**:
   ```yaml
   ---
   layout: post
   permalink: /projects/projektname/
   title: Titel des Projekts
   description: >-
     Zwei bis vier Sätze, die auf der Startseite und oben auf der Projektseite erscheinen.
   skills:
     - Skill 1
     - Skill 2
   main-image: /titelbild.png
   ---
   ```
3. Titelbild in denselben Ordner hochladen. Es wird im Format 3 : 1 angezeigt (breit und flach), am besten ein Bild in etwa 1800 × 600 px.
4. Darunter den Inhalt mit den Bausteinen oben schreiben.

Die Zeile `permalink` ist eine Ergänzung gegenüber dem Original: Ohne sie lautet die Adresse `/projects/projektname/index/`, mit ihr `/projects/projektname/`.

---

### Zweisprachigkeit
Jede Seite hat im Kopf `lang: de` oder `lang: en` und mit `alt:` die Adresse ihrer Übersetzung (dorthin führt der EN / DE Knopf). Auf der Startseite erscheinen nur Projekte mit derselben Sprache. Für ein neues Projekt also zwei Dateien anlegen, z. B. `_projects/projektname/index.md` (`lang: de`, `permalink: /projects/projektname/`, `alt: /en/projects/projektname/`) und `_projects/projektname/en.md` (`lang: en`, `permalink: /en/projects/projektname/`, `alt: /projects/projektname/`, dazu `assets: /projects/projektname/`, damit die englische Seite die Bilder aus demselben Ordner findet).

## 4. Typische Fehler

- **YAML Einrückung** in `_config.yml` und im Kopf der Projektseiten: nur Leerzeichen, nie Tabs, jede Ebene genau zwei Leerzeichen tiefer. Listenpunkte `- ` exakt untereinander.
- **Doppelpunkt im Text** (z. B. im Titel): den ganzen Wert in Anführungszeichen setzen, `title: "Roboter: ..."`.
- **Groß und Kleinschreibung**: GitHub unterscheidet `Bild.PNG` und `bild.png`. Der Name in der Markdown Datei muss exakt passen.
- **Leerzeichen vor `---`** am Dateianfang: Dann wird die Seite nicht gebaut.
- **Dateigröße**: Einzelne Dateien über 100 MB lehnt GitHub ab, über 25 MB geht der Browser Upload nicht; Videos vorher komprimieren.

---

## 5. Lokal anschauen (optional)

Voraussetzung: Ruby mit Bundler.
```bash
cd portfolio
bundle install
LC_ALL=en_US.UTF-8 bundle exec jekyll serve
```
Dann `http://localhost:4000` öffnen. Die Angabe `LC_ALL=...UTF-8` verhindert einen Fehler wegen Umlauten.

---

## Änderungen gegenüber dem Original Template
- Oberfläche auf Deutsch (Navigation, Buttons, Überschriften, 404 Seite), `lang: de`
- neuer Abschnitt „Über mich“ (`_includes/about.html`), gespeist aus `about:` in `_config.yml`
- neuer Baustein `video.html` für eigene MP4 Videos, `caption.html` für Bildunterschriften
- Kontaktformular mit korrekten Feldnamen; ohne Formspree Schlüssel automatisch E Mail und LinkedIn Links
- Seitentitel und Meta Beschreibung pro Seite, saubere Projekt URL über `permalink`
- Farben angepasst, Projektbilder werden nicht mehr beschnitten, lesbarere Tabellen und Listen

Lizenz des Templates: CC BY 4.0, lowinertia.com. Der Hinweis im Footer muss deshalb stehen bleiben.
