# Preisrechner für Handwerksbetriebe

> **Schaufenster-Repository.** Hier zeige ich, was das Projekt kann, wie es aufgebaut ist und wie viel
> Arbeit darin steckt. Der Quellcode liegt in einem privaten Repository.
> **Für Bewerbungen zeige ich den Code gern auf Anfrage** (z. B. als Live-Durchgang oder Lesezugriff).

**Online-Preisrechner für Boden-, Fliesen- und Badbetriebe.** Endkunden beantworten auf der Website
des Betriebs sieben kurze Fragen und bekommen in etwa einer Minute eine realistische Preisspanne.
Der Betrieb erhält dafür eine vorqualifizierte Anfrage mit Fläche, Ausführung, Zeitrahmen und Fotos.
Dazu gehört ein **Preis-Studio**, in dem der Betrieb seine Preise einstellt und mit echten
Altaufträgen abgleicht, bevor der Rechner online geht.

## Auf einen Blick

| | |
|---|---|
| **Art** | Produkt aus drei Teilen: Rechner für Endkunden, Preis-Studio für Betriebe, Mail-Schnittstelle |
| **Umfang** | rund 4.400 Zeilen Code (HTML/CSS/JavaScript, PHP, Python) |
| **Gewerke** | Boden verlegen, Fliesenarbeiten, Komplett-Badsanierung, je mit eigenen Preisen und Spannen |
| **Abhängigkeiten** | Keine. Kein Framework, keine externen Skripte, Schriften oder Tracker |
| **Einbau beim Betrieb** | Link oder `<iframe>`, der Rechner meldet seine Höhe selbst an die Seite |
| **Stand** | Dezember 2026, Mail-Versand live getestet, Demo-Betrieb mit Musterpreisen |

## Screenshots

**Der Rechner (Handy):** Projekt wählen, Ausstattung wählen, Preisspanne erhalten

<p>
  <img src="screenshots/rechner-start.png" width="260" alt="Rechner: Projekt wählen">
  <img src="screenshots/rechner-ausstattung.png" width="260" alt="Rechner: Ausstattung">
  <img src="screenshots/rechner-ergebnis.png" width="260" alt="Rechner: Ergebnis mit Preisspanne">
</p>

**Preis-Studio:** Betrieb, Logo und Markenfarbe einstellen (mit Kontrastprüfung), rechts die Live-Vorschau

![Preis-Studio: Betrieb](screenshots/studio-betrieb.png)

**Preis-Studio:** Preise pro Gewerk und Ausführung

![Preis-Studio: Gewerke und Preise](screenshots/studio-preise.png)

**Preis-Studio:** Abgleich mit echten Altaufträgen. Liegt der echte Preis in der Spanne, die der Rechner zeigen würde?

![Preis-Studio: Abgleich](screenshots/studio-abgleich.png)

## Das Problem

Handwerksbetriebe bekommen viele Anfragen von Leuten, die „nur mal wissen wollen, was es kostet“.
Jede davon kostet einen Anruf oder einen Termin vor Ort, und viele passen am Ende nicht zum Budget.
Endkunden wiederum finden fast nie einen Preis auf der Website und fragen deshalb gar nicht erst an.

## Die Lösung

```
Endkunde auf der Website des Betriebs
  → 7 Schritte: Gewerk, Fläche, Vorarbeiten, Ausführung, Extras, Zeitrahmen, Kontakt (+ Fotos)
  → Preisspanne mit Richtwert, berechnet nur aus den Preisen des Betriebs
  → passende Hinweise (z. B. Zuschuss der Pflegekasse bei bodengleicher Dusche)
  → Anfrage per Mail an den Betrieb, Bestätigung an den Endkunden
```

**Preise setzt nie eine KI.** Sie kommen ausschließlich aus der Konfiguration des Betriebs und werden
im Studio mit echten Aufträgen geprüft.

## Architektur

```mermaid
flowchart LR
    S["🛠️ Preis-Studio<br/>Preise, Logo, Farben,<br/>Einsatzgebiet, Abgleich"] -->|kunde.json| B["Bau-Werkzeug<br/>(Python)"]
    B --> R["📱 Rechner<br/>eine HTML-Datei"]
    B --> A["Mail-Schnittstelle<br/>(PHP)"]
    E["Endkunde"] --> R
    R -->|Anfrage + Fotos| A
    A -->|Mail| BT["Betrieb"]
    A -->|Bestätigung| E
    K["Rechen-Kern<br/>PriceEngine"] -.gleich in.-> R
    K -.gleich in.-> S
```

| Baustein | Aufgabe |
|---|---|
| **Rechner** | Eine einzige HTML-Datei ohne externe Ressourcen (Schrift eingebettet), mobil zuerst, barrierearm (ARIA, reduzierte Bewegung) |
| **Rechen-Kern** | Grundpauschale, Mindestauftrag, Preis pro m² je Ausführung, Vorarbeiten, Extras, eigene Spanne pro Gewerk |
| **Preis-Studio** | Betriebe anlegen, alles einstellen, Live-Vorschau mit dem echten Rechner, Abgleich mit Altaufträgen, Export als `kunde.json` |
| **Sync-Werkzeug** | Hält den Rechen-Kern und das CSS in Rechner und Studio identisch und prüft Abweichungen |
| **Bau-Werkzeug** | Baut aus dem Studio-Export den fertigen Ordner für einen Betrieb (Rechner, Konfiguration, Mail-Skript) |
| **Mail-Schnittstelle** | Prüft jede Anfrage gegen die Konfiguration, schickt sie mit Fotos an den Betrieb und eine Bestätigung an den Endkunden |

## Funktionen

**Für Endkunden**
- Sieben kurze Schritte mit Fortschritt als Maßband, große Auswahlflächen, Fotos hochladen
- Preisspanne mit Richtwert und Preis pro m², dazu „So geht es weiter“ und eine Zusammenfassung
- Einsatzgebiet per PLZ (ganze Bereiche oder einzelne Postleitzahlen)
- Hinweise, die nur bei passenden Extras erscheinen (z. B. Pflegekassen-Zuschuss)

**Für Betriebe (Preis-Studio)**
- Eigenes Logo und Markenfarbe, mit automatischer Kontrastprüfung für gute Lesbarkeit
- Preise pro Gewerk, Ausführung, Vorarbeiten und Extras, eigene Preisspanne pro Gewerk
- Abgleich: fünf echte Altaufträge eintragen, das Studio zeigt, ob sie in der Spanne liegen
- Live-Vorschau: rechts läuft der echte Rechner mit den Preisen von links

**Sicherheit und Datenschutz**
- Empfänger der Mail kommt nur aus der Konfiguration, nie aus der Anfrage
- Spam-Schutz: verstecktes Feld, Mindestzeit, Anfragen pro Stunde (nur gehashte Zähler)
- Keine Anfragen gespeichert, keine Gesundheitsdaten abgefragt, keine Tracker, keine fremden Server

## Technik

| | |
|---|---|
| **Frontend** | HTML, CSS, Vanilla JavaScript, ohne Framework und ohne Build-Schritt |
| **Backend** | PHP (läuft auf günstigem Shared Hosting), Mailversand mit Anhängen |
| **Werkzeuge** | Python-Skripte für Bauen, Synchronisieren und Prüfen |
| **Gestaltung** | Markenfarbe des Betriebs, sonst neutrale Grautöne; der Rahmen zeigt das Material des Gewerks (Parkett, Fliesen, Wasserlinien) |
| **Qualität** | Prüfskripte für Kern-Gleichheit und Website-Build, Mail-Versand live getestet (beide Mails im Posteingang, nicht im Spam) |

---

Entwickelt von [@noahkr1337](https://github.com/noahkr1337): Idee, Konzept, Produktentscheidungen und
Praxistests – **mit** Claude (Anthropic) als KI-Pair-Programmer · Dezember 2026

© 2026 noahkr1337. Alle Rechte vorbehalten. Die Bilder und Texte in diesem Repository dürfen nicht
ohne Erlaubnis weiterverwendet werden.
