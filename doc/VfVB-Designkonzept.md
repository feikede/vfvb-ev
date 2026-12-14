# VfVB – Visuelles Konzept

**Designvorgabe für alle Formate des Vereins für Volkswirtschaftliche Bildung (in Gründung)**
Version 1.0 · Dezember 2026 · Referenz: Webseiten-Entwurf „Wissen statt Werbung“

---

## 1. Leitidee

> **Wissen statt Werbung.**

Das Erscheinungsbild verbindet zwei Anforderungen, die sich nur scheinbar widersprechen:

| Seriös | Mit Elan |
|---|---|
| Dunkles, ruhiges Blau als Grundton | Ein einziger, kräftiger Signalton (Orange) |
| Klare Raster, viel Weißraum | Große, kompakte Headlines mit Haltung |
| Belegbare Aussagen, keine Werbesprache | Kurze, zugespitzte Sätze und Zahlen |

**Drei Gestaltungsprinzipien**

1. **Klarheit vor Dekoration.** Jedes Element trägt Information. Keine Verläufe, keine Stockfotos, keine Emojis.
2. **Ein Akzent, gezielt gesetzt.** Orange markiert, was zählt: Handlungsaufforderung, Kernaussage, aktueller Status. Nie flächig als Dekor.
3. **Transparenz sichtbar machen.** Regeln, Fortschritt und Finanzierung werden als Struktur gezeigt (nummerierte Regeln, Zeitleiste, Plätze), nicht als Behauptung.

---

## 2. Farben

### 2.1 Palette

| Rolle | Name | Hex | Verwendung |
|---|---|---|---|
| Grundton | **Tinte** | `#0B1F33` | Dunkle Flächen, Headlines auf Hell, Primärbuttons auf Hell |
| Grundton, Ebene 2 | Tinte hell | `#12293F` | Karten und Widgets auf dunklem Grund |
| Linie dunkel | Tinte Linie | `#2C4560` | Trennlinien, Rahmen auf dunklem Grund |
| Akzent | **Signal-Orange** | `#FF7A3D` | Buttons, Hervorhebungen, Kennzahlen-Band, Diagrammlinien – **nur auf Dunkel oder als Fläche** |
| Akzent für Text | Orange dunkel | `#B8410F` | Kleine Akzenttexte, Eyebrows, Icons, Links **auf Hell** |
| Hintergrund | Weiß | `#FFFFFF` | Standardfläche |
| Hintergrund 2 | Nebel | `#F1F4F8` | Abgesetzte Sektionen, Karten auf Weiß |
| Linie hell | Rahmen | `#D5DEE8` | Chips, Trennlinien auf Hell, inaktive Schritte |
| Fließtext Hell | Schiefer | `#33475B` | Lauftext auf Weiß und Nebel |
| Fließtext Dunkel | Nebelgrau | `#D5DEE8` | Lauftext auf Tinte |
| Sekundärtext Dunkel | Dunst | `#A9B6C6` | Metadaten, Bildunterschriften auf Tinte |
| Status erledigt | Grün | `#1E7A4C` | Ausschließlich Status „erledigt“ |
| Status neutral | Grau | `#5B6B7C` | Status „ausstehend / geplant“ |

### 2.2 Mengenverhältnis

Richtwert pro Seite, Folie oder Post:

- **60 %** Weiß / Nebel
- **30 %** Tinte
- **max. 10 %** Signal-Orange

Ausnahme: das **Kennzahlen-Band** (vollflächig Orange, Text in Tinte) – höchstens einmal pro Format.

### 2.3 Kontraste (WCAG 2.1)

| Vordergrund | Hintergrund | Kontrast | Freigabe |
|---|---|---|---|
| Tinte `#0B1F33` | Weiß | 16,7 : 1 | ✅ alle Größen |
| Tinte `#0B1F33` | Signal-Orange | 6,4 : 1 | ✅ alle Größen (Buttons, Band) |
| Signal-Orange `#FF7A3D` | Tinte | 6,4 : 1 | ✅ alle Größen |
| Signal-Orange `#FF7A3D` | Tinte hell `#12293F` | 5,7 : 1 | ✅ alle Größen |
| Orange dunkel `#B8410F` | Weiß | 5,5 : 1 | ✅ alle Größen |
| Orange dunkel `#B8410F` | Nebel | 5,0 : 1 | ✅ alle Größen |
| Schiefer `#33475B` | Weiß | 9,6 : 1 | ✅ alle Größen |
| Nebelgrau `#D5DEE8` | Tinte | 12,3 : 1 | ✅ alle Größen |
| Dunst `#A9B6C6` | Tinte | 8,1 : 1 | ✅ alle Größen |
| Grün `#1E7A4C` | Weiß | 5,3 : 1 | ✅ alle Größen |
| **Signal-Orange `#FF7A3D`** | **Weiß** | **2,6 : 1** | ❌ **nie als Text auf Hell** |

**Regel:** Auf hellem Grund wird Orange als Text immer durch `#B8410F` ersetzt. Signal-Orange auf Weiß nur als Fläche mit Tinte-Text darin.

---

## 3. Typografie

### 3.1 Schriften

| Rolle | Schrift | Schnitte | Lizenz |
|---|---|---|---|
| Headlines, Kennzahlen, Nummern | **Bricolage Grotesque** | Bold 700 (Display bis 800) | SIL OFL 1.1 |
| Fließtext, UI, Tabellen | **Inter** | Regular 400, Medium 500, SemiBold 600 | SIL OFL 1.1 |

Ersatz, wenn die Schriften nicht verfügbar sind (z. B. Office): Headlines **Arial Black / Arial Bold**, Text **Arial / Segoe UI**.

### 3.2 Schriftgrößen (Web, Basis 16 px)

| Stufe | Schrift | Größe | Zeilenhöhe | Laufweite | Einsatz |
|---|---|---|---|---|---|
| Display | Bricolage 800 | 48–88 px (fluid) | 0,98 | −3 % | Hero-Headline, Schlusssatz |
| H2 | Bricolage 700 | 48 px (Handy 36) | 1,05 | −2 % | Sektionstitel |
| Kennzahl | Bricolage 800 | 56 px | 1,0 | 0 | Zahlen im Band |
| H3 | Bricolage 700 | 20–24 px | 1,2 | 0 | Karten, Regeln, Schritte |
| Lead | Inter 400 | 18–21 px | 1,55–1,6 | 0 | Einleitungstexte |
| Body | Inter 400 | 16 px | 1,55 | 0 | Fließtext |
| Eyebrow | Inter 600 | 14 px, VERSALIEN | – | +8 % | Rubrik über H2 |
| Meta | Inter 400–600 | 13 px | 1,5 | 0 | Status, Rollen, Hinweise |

### 3.3 Regeln

- Headlines kurz, maximal zwei Zeilen; ein Schlüsselwort darf in Orange stehen („Wissen statt **Werbung.**“).
- **Eyebrow + H2** ist die Standardkombination für jeden Abschnitt.
- Silbentrennung aktivieren (`hyphens: auto`, `lang="de"`) – lange Komposita wie „Gründungsversammlung“.
- Keine Kursivschrift für Hervorhebungen; Hervorhebung über Farbe oder Gewicht.

---

## 4. Raster, Abstände, Formen

| Token | Wert | Einsatz |
|---|---|---|
| Containerbreite | 1200 px | Inhalt, zentriert |
| Seitenrand | 32 px (Handy 20 px) | Innenabstand Container |
| Sektionsabstand | 112 px (Handy 72 px) | oben / unten je Sektion |
| Abstand Spalten | 56–64 px | zweispaltige Layouts |
| Abstand Karten | 16–20 px | Raster aus Karten |
| Radius Pill | 999 px | Buttons, Chips, Badges |
| Radius groß | 24–32 px | Hero-Widget, Mitgliedschafts-Box |
| Radius mittel | 16–20 px | Karten, Plätze |
| Radius klein | 10 px | Logo-Marke |

**Layout-Muster:** zweispaltig mit schmaler Titelspalte (ca. 40 %) und breiter Inhaltsspalte (ca. 60 %); auf dem Handy untereinander.

**Rhythmus der Sektionen:** Hell und Dunkel wechseln sich ab – Tinte (Hero) → Orange (Band) → Weiß → Nebel → Tinte → Weiß → Tinte (Footer).

---

## 5. Bildsprache und Icons

- **Keine Fotos von Geld, Münzen, Börsenkursen oder Handschlägen.** Keine Stockfotos.
- **Diagramme statt Bilder:** schematische Linien- oder Balkendiagramme, die ein Prinzip zeigen (Zinseszins, Inflation, Zyklus). Keine echten Kurse, keine Produktbezüge.
  - Achsen: `#2C4560`, 1,5 px
  - Hauptlinie: Signal-Orange, 4 px, runde Enden, Endpunkt als Kreis
  - Vergleichslinie: `#A9B6C6`, 2,5 px, gestrichelt (6/6)
  - Beschriftung direkt an der Linie, Inter 13 px – keine Legende
- **Icons:** Linien-Icons, 24er-Raster, Strichstärke 2, runde Enden, eine Farbe (`#B8410F` auf Hell, Orange auf Dunkel).
- **Logo-Marke:** orangefarbenes Quadrat (Radius 10) mit steigendem Pfeil in Tinte; daneben „VfVB“ (Bricolage 700) und der ausgeschriebene Vereinsname (Inter 12 px).

---

## 6. Komponenten (Widgets)

### 6.1 Buttons

| Variante | Fläche | Text | Einsatz |
|---|---|---|---|
| Primär | Signal-Orange | Tinte, Inter 600 | Wichtigste Aktion (max. 1 pro Abschnitt) |
| Sekundär dunkel | transparent, 1,5 px Weiß | Weiß | Zweite Aktion auf Tinte |
| Primär hell | Tinte | Weiß | Hauptaktion auf Nebel/Weiß, wenn Orange schon vergeben |

Immer Pill-Form, Innenabstand 16 × 28 px, Mindesthöhe 44 px. Download-Buttons mit Pfeil-Icon links.

### 6.2 Badge „Status“

Pill mit 1 px Rahmen `#2C4560`, orangefarbener Punkt (8 px), Text 14 px. Für Status-Aussagen wie „Verein in Gründung · gemeinnützig“.

### 6.3 Kennzahlen-Band

Vollflächig Signal-Orange, drei Spalten. Pro Spalte **Zahl** (Bricolage 800, 56 px) + **Erläuterung** (Inter 500, 17 px), alles in Tinte.
Nur belegbare Aussagen: *0 Produktempfehlungen · 100 % gemeinnützig · 1× jährlich Geldgeber offengelegt.*

### 6.4 Erklär-Widget (Diagrammkarte)

Karte in Tinte hell `#12293F`, Rahmen `#2C4560`, Radius 24. Kopfzeile: Kontext links (Dunst), Thema rechts (Orange, 600). Darunter Diagramm (siehe 5), darunter ein Satz Erläuterung.

### 6.5 Inhaltskarte

Weiß auf Nebel (oder Nebel auf Weiß), Radius 20, Innenabstand 28. Aufbau: Icon 36 px → H3 → zwei Zeilen Text. Raster aus 3–4 Karten.

### 6.6 Nummerierte Regel

Für Grundsätze und Selbstverpflichtungen. Trennlinie oben, Nummer „01“ in Bricolage 800, 28 px, Orange; daneben H3 und ein Satz. Immer auf Tinte.

### 6.7 Fortschritts-Zeitleiste

Schritte nebeneinander, je 6 px Balken oben:

| Status | Balken | Statuszeile |
|---|---|---|
| Erledigt | Tinte | „✓ Erledigt“ in Grün |
| Als Nächstes | Signal-Orange | „Als Nächstes“ in `#B8410F` |
| Ausstehend / geplant | Rahmen `#D5DEE8` | Grau `#5B6B7C` |

Genau **ein** Schritt ist „Als Nächstes“.

### 6.8 Plätze (Mitgliedschaft)

Raster gleich großer Kacheln (Radius 18, min. 130 px hoch).
- **Besetzt:** Tinte, Initialen im orangefarbenen Kreis (44 px), Name, Rolle.
- **Frei:** 2 px gestrichelter Rahmen `#A9B6C6`, „+“ in `#B8410F`, „Ihr Platz?“ – klickbar.

Visualisiert Fortschritt und lädt zum Mitmachen ein, ohne Werbesprache.

### 6.9 Chips

Weiß, 1 px Rahmen `#D5DEE8`, Pill, 15 px. Für Kanäle, Themen, Schlagworte. Nicht klickbar gestaltet, sofern sie es nicht sind.

### 6.10 Vorbehaltshinweis

Inter 13 px, Dunst `#A9B6C6` auf Tinte, max. 820 px breit, am Ende jedes Formats mit rechtlichem Bezug.

---

## 7. Sprache und Ton

- **Sachlich, direkt, ohne Superlative.** Kurze Sätze. Aktive Formulierungen.
- **Ansprache:** „Sie“.
- **Zahlen nur, wenn belegt.** Keine erfundenen Reichweiten oder Teilnehmerzahlen.
- **Nie:** Anlagetipps, Produkt- oder Anbieternamen in empfehlendem Kontext, „jetzt investieren“, „Rendite sichern“.
- **Muster für Headlines:** Gegensatz oder Feststellung – „Wissen statt Werbung.“ · „Unsere Inhalte sind nicht käuflich.“ · „So weit sind wir.“

---

## 8. Übertragung auf weitere Formate

| Format | Vorgaben |
|---|---|
| **Präsentation (16:9)** | Titelfolie in Tinte mit Display-Headline und Orange-Schlüsselwort. Inhaltsfolien weiß, Eyebrow + H2 oben links. Max. eine Kennzahlen-Folie in Orange. Diagramme im Stil von Abschnitt 5. Fußzeile: Logo-Marke klein, Seitenzahl in Dunst. |
| **Social Media (1:1, 4:5)** | Tinte als Grund, eine Aussage pro Post, Headline ≥ 8 % der Bildhöhe, ein Wort in Orange. Erklär-Posts mit Diagramm-Widget. Logo-Marke unten links. |
| **Kurzvideo / Thumbnail** | Erster Frame = Headline auf Tinte. Untertitel Inter 600 weiß auf Tinte-Balken. Akzent nur für das Schlüsselwort. |
| **Newsletter** | Weißer Grund, Kopf in Tinte mit Logo-Marke. Abschnitte mit Eyebrow + H3. Ein orangefarbener Primärbutton pro Mail. Vorbehaltshinweis im Fuß. |
| **Briefpapier / Dokumente (A4)** | Weiß, Tinte für Text, Orange nur als schmaler Balken (4 mm) oben oder in der Logo-Marke. Headlines Bricolage bzw. Arial Bold, Text Inter bzw. Arial 11 pt. |
| **Flyer / Plakat** | Oberes Drittel Tinte mit Display-Headline, Mitte weiß mit drei Inhaltskarten oder nummerierten Regeln, unten Kennzahlen-Band in Orange plus Kontakt. |

---

## 9. Do & Don’t

| ✅ Do | ❌ Don’t |
|---|---|
| Ein Akzent pro Blickfeld | Orange als Hintergrund großer Textflächen |
| Orange-Text auf Hell als `#B8410F` | `#FF7A3D` als Text auf Weiß |
| Prinzip-Diagramme | Echte Kurscharts, Produktlogos, Geldfotos |
| Nummerierte Regeln, Zeitleisten | Behauptungen ohne Beleg |
| Großzügiger Weißraum | Mehr als drei Farben pro Element |
| Flache Flächen | Verläufe, Schatten, Glanz, Emojis |

---

## 10. Technische Referenz (CSS-Tokens)

```css
:root {
  /* Farben */
  --ink: #0B1F33;
  --ink-2: #12293F;
  --line-dark: #2C4560;
  --accent: #FF7A3D;
  --accent-text: #B8410F;
  --bg: #FFFFFF;
  --bg-soft: #F1F4F8;
  --border: #D5DEE8;
  --text: #33475B;
  --text-light: #D5DEE8;
  --text-faint: #A9B6C6;
  --ok: #1E7A4C;
  --muted: #5B6B7C;

  /* Schriften */
  --font-head: 'Bricolage Grotesque', 'Arial Black', system-ui, sans-serif;
  --font-body: Inter, Arial, system-ui, sans-serif;

  /* Maße */
  --container: 1200px;
  --space-section: 112px;
  --radius-pill: 999px;
  --radius-lg: 24px;
  --radius-md: 18px;
}
```

Implementierung: `style.css` der Webseite. Schriftdateien und Lizenzen: `assets/fonts/`.
