# Map Presenter: Aufbau eines Kampagnenordners

Diese Anleitung beschreibt vollständig, wie ein Kampagnenordner für den Map Presenter aufgebaut sein muss. Sie richtet sich an Menschen und an KI-Assistenten, die solche Ordner anlegen oder befüllen. Alles, was hier als **Pflicht** markiert ist, prüft die App beim Laden. Ein Verstoß führt zu einer Fehlermeldung statt zur Karte.

## 1. Überblick

Eine Kampagne besteht aus:

- **Karten (Regionen):** je ein Kartenbild, z. B. eine Weltkarte oder eine Dungeon-Ebene.
- **Präsentationen (POIs):** ein Ort mit einer Folge von Bildern (Slides), die bildschirmfüllend gezeigt werden.
- **Markern (Locations):** die Position eines POIs auf einer Karte. Ein Klick auf den Marker öffnet die Präsentation.

Alle Inhalte liegen als Dateien in einem Ordner. Die App liest sie nur, Bilder werden nicht hochgeladen.

## 2. Ordnerstruktur

```text
Kampagnen/                              ← Kampagnen-Ordner (wird in der App gewählt)
└── pr-dungeon/                         ← eine Kampagne; Ordnername = Kampagnen-ID
    ├── campaign.json                   ← optional: Anzeigename und Beschreibung
    ├── data/
    │   ├── regions.json                ← Karten
    │   ├── presentations.json          ← POIs und ihre Slides
    │   └── locations.json              ← Marker-Positionen
    └── assets/
        ├── maps/
        │   ├── ebene-1.webp
        │   └── ebene-2.webp
        └── presentations/
            ├── eingang/
            │   ├── 001.webp
            │   └── 002.webp
            └── thronsaal/
                ├── 001.webp
                ├── 002.webp
                └── 003.webp
```

Regeln:

- Der Kampagnen-Ordner kann beliebig viele Kampagnen enthalten, je ein Unterordner. Alternativ kann in der App direkt der Ordner einer einzelnen Kampagne gewählt werden.
- **Pflicht:** Der Name des Kampagnenordners ist die Kampagnen-ID. Erlaubt sind nur Kleinbuchstaben `a–z`, Ziffern und Bindestriche, beginnend mit Buchstabe oder Ziffer (Regex `^[a-z0-9][a-z0-9-]*$`). Ordner mit anderen Namen werden ignoriert.
- Reservierte Namen, die nicht als Kampagnen-ID verwendet werden dürfen: `assets`, `campaign-files`, `src`, `node_modules`, `public`.
- Fehlt eine Datei unter `data/`, gilt sie als leere Liste. Eine Kampagne darf also mit nur `regions.json` starten.
- Die Ordner `assets/maps/` und `assets/presentations/<poi-id>/` sind eine Konvention, keine Pflicht. Entscheidend ist, dass die Pfade in den JSON-Dateien stimmen. Die Konvention wird dringend empfohlen.

## 3. Bilder

- **Formate:** alles, was ein Browser anzeigen kann: WebP (empfohlen, kleine Dateien), PNG, JPEG, AVIF, GIF, SVG.
- **Kartenbilder:** ein Bild pro Region. Die Auflösung ist frei; die Karte wird ohne Verzerrung eingepasst. Typisch sind 2000–4000 px Breite.
- **Slides:** beliebiges Seitenverhältnis, werden vollständig und unverzerrt angezeigt (`object-fit: contain`). Typisch sind Screenshots in 1920×1080.
- **Dateinamen der Slides:** dreistellig mit führenden Nullen (`001.webp`, `002.webp`, …). Die Reihenfolge bestimmt aber allein das `slides`-Array in `presentations.json`, nicht der Dateiname.
- **Dateinamen allgemein:** am besten nur Kleinbuchstaben, Ziffern, Bindestriche und Punkte, ohne Leerzeichen und Umlaute. Leerzeichen funktionieren, machen Pfade aber fehleranfällig.

## 4. Pfadregeln

Alle Bildpfade in den JSON-Dateien sind **relativ zum Kampagnenordner** und verwenden `/` als Trenner:

| Schreibweise | Bedeutung |
|---|---|
| `assets/maps/ebene-1.webp` | empfohlen |
| `/assets/maps/ebene-1.webp` | ältere Schreibweise, zeigt auf dieselbe Datei |
| `./assets/maps/ebene-1.webp` | ebenfalls gleichwertig |
| `https://example.com/karte.webp` | vollständige URL, wird unverändert geladen |

- Groß- und Kleinschreibung wird toleriert, wenn kein exakter Treffer existiert.
- Pfade mit `..` (aus dem Kampagnenordner heraus) sind nicht erlaubt.
- Keine Windows-Pfade (`C:\…`) und keine Backslashes verwenden.

## 5. Dateiformate

Alle Dateien sind UTF-8-kodiertes JSON. Zusätzliche, unbekannte Felder werden ignoriert. IDs sollten im Slug-Format sein (Kleinbuchstaben, Ziffern, Bindestriche, z. B. `alte-ruinen`) und müssen innerhalb ihrer Datei eindeutig sein.

### 5.1 `campaign.json` (optional)

```json
{
  "name": "PR Dungeon",
  "description": "Kurze Beschreibung für die Kampagnenauswahl"
}
```

| Feld | Typ | Pflicht | Bedeutung |
|---|---|---|---|
| `name` | String | nein | Anzeigename. Standard ist der Ordnername. |
| `description` | String | nein | Untertitel auf der Startseite. |

### 5.2 `data/regions.json`: Karten

Ein Array. Die erste Region ist die Startkarte. Ab zwei Regionen erscheint eine Kartenauswahl.

```json
[
  {
    "id": "ebene-1",
    "name": "Ebene 1",
    "map": "assets/maps/ebene-1.webp",
    "featuredPresentationId": "eingang",
    "featuredLabel": "Eingang"
  },
  {
    "id": "ebene-2",
    "name": "Ebene 2",
    "map": "assets/maps/ebene-2.webp"
  }
]
```

| Feld | Typ | Pflicht | Bedeutung |
|---|---|---|---|
| `id` | String, nicht leer | ja | Eindeutige ID der Region. |
| `name` | String, nicht leer | ja | Anzeigename. |
| `map` | String, nicht leer | ja | Pfad zum Kartenbild. |
| `featuredPresentationId` | String | nein | ID einer Präsentation, die über einen hervorgehobenen Knopf oben rechts geöffnet wird. Sie erscheint dann nicht in der POI-Liste. |
| `featuredLabel` | String | nein | Beschriftung dieses Knopfs (Standard: „Treffpunkt“). |

### 5.3 `data/presentations.json`: POIs und Slides

Ein Array. Jede Präsentation gehört zu genau einer Region und erscheint in deren POI-Liste (alphabetisch sortiert), auch ohne Marker.

```json
[
  {
    "id": "eingang",
    "title": "Eingang",
    "region": "ebene-1",
    "slides": [
      "assets/presentations/eingang/001.webp",
      "assets/presentations/eingang/002.webp"
    ]
  },
  {
    "id": "thronsaal",
    "title": "Thronsaal",
    "region": "ebene-2",
    "slides": [
      "assets/presentations/thronsaal/001.webp",
      "assets/presentations/thronsaal/002.webp",
      "assets/presentations/thronsaal/003.webp"
    ]
  }
]
```

| Feld | Typ | Pflicht | Bedeutung |
|---|---|---|---|
| `id` | String, nicht leer | ja | Eindeutige ID, erscheint in der URL (`/<kampagne>/location/<id>`). |
| `title` | String, nicht leer | ja | Anzeigename in Liste und Präsentation. |
| `region` | String, nicht leer | ja | `id` einer Region aus `regions.json`. |
| `slides` | Array von Strings, mindestens 1 Eintrag | ja | Bildpfade in Anzeigereihenfolge. |
| `source` | String | nein | Freie Herkunftsangabe (z. B. Pfad der Obsidian-Notiz), wird nicht angezeigt. |

Die ID `intro` ist besonders: Eine Präsentation mit dieser ID wird nicht in der POI-Liste gezeigt.

### 5.4 `data/locations.json`: Marker

Ein Array. Jeder Eintrag setzt einen Marker auf eine Karte, der eine Präsentation öffnet.

```json
[
  {
    "id": "eingang",
    "name": "Eingang",
    "region": "ebene-1",
    "x": 12.5,
    "y": 80,
    "presentationId": "eingang",
    "visible": true,
    "category": "other"
  },
  {
    "id": "thronsaal",
    "name": "Thronsaal",
    "region": "ebene-2",
    "x": 50.25,
    "y": 33.1,
    "presentationId": "thronsaal",
    "visible": true
  }
]
```

| Feld | Typ | Pflicht | Bedeutung |
|---|---|---|---|
| `id` | String, nicht leer | ja | Eindeutige ID. Konvention: gleich der `presentationId`. |
| `name` | String, nicht leer | ja | Beschriftung des Markers. |
| `region` | String, nicht leer | ja | `id` der Region, auf deren Karte der Marker liegt. |
| `x` | Zahl von 0 bis 100 | ja | Horizontale Position in Prozent der Kartenbreite, gemessen vom linken Rand. |
| `y` | Zahl von 0 bis 100 | ja | Vertikale Position in Prozent der Kartenhöhe, gemessen vom oberen Rand. |
| `presentationId` | String, nicht leer | ja | `id` der Präsentation, die der Marker öffnet. |
| `visible` | Boolean | ja | `false` blendet den Marker aus, ohne ihn zu löschen. |
| `category` | String | nein | Freie Kategorie (z. B. `ruins`, `landmark`, `other`). |
| `description` | String | nein | Freier Beschreibungstext. |

**Koordinaten umrechnen:** Bei einem Kartenbild von 4000 × 2500 px liegt ein Punkt bei Pixel (500, 2000) auf `x = 500 / 4000 × 100 = 12.5` und `y = 2000 / 2500 × 100 = 80`. Zwei Nachkommastellen genügen. Weil die Werte relativ sind, bleiben sie gültig, wenn das Kartenbild später in anderer Auflösung, aber gleichem Ausschnitt ersetzt wird.

Marker müssen nicht von Hand gesetzt werden. In der App: **Marker bearbeiten**, POI in der Liste wählen, auf die Karte klicken, dann **Im Ordner speichern** (schreibt `data/locations.json`) oder **JSON exportieren**.

## 6. Querverweise, die stimmen müssen

1. Jede `presentations[].region` und jede `locations[].region` verweist auf eine vorhandene `regions[].id`.
2. Jede `locations[].presentationId` und jede `regions[].featuredPresentationId` verweist auf eine vorhandene `presentations[].id`.
3. Ein Marker sollte in derselben Region liegen wie seine Präsentation.
4. Jeder Bildpfad in `map` und `slides` zeigt auf eine existierende Datei im Kampagnenordner.

Verstöße gegen 1 bis 3 führen nicht zu einer Fehlermeldung, sondern zu unsichtbaren oder ins Leere führenden Einträgen. Ein fehlendes Bild erscheint als nicht geladen.

## 7. Checkliste für das Erzeugen eines Kampagnenordners

- [ ] Ordnername der Kampagne entspricht `^[a-z0-9][a-z0-9-]*$` und ist nicht reserviert.
- [ ] `data/regions.json` enthält mindestens eine Region mit gültigem `map`-Pfad.
- [ ] Jede Präsentation hat `id`, `title`, `region` und mindestens einen Slide.
- [ ] Slides liegen unter `assets/presentations/<presentation-id>/` und sind `001`, `002`, … nummeriert.
- [ ] Marker haben `x` und `y` zwischen 0 und 100 sowie `visible: true`.
- [ ] Alle IDs sind Slugs und innerhalb ihrer Datei eindeutig.
- [ ] Alle Querverweise aus Abschnitt 6 stimmen.
- [ ] Alle JSON-Dateien sind gültiges JSON (keine Kommentare, keine abschließenden Kommas), UTF-8.

## 8. Minimalbeispiel

```text
mini/
├── data/
│   ├── regions.json         [{"id":"welt","name":"Welt","map":"assets/maps/welt.webp"}]
│   └── presentations.json   [{"id":"hafen","title":"Hafen","region":"welt","slides":["assets/presentations/hafen/001.webp"]}]
└── assets/
    ├── maps/welt.webp
    └── presentations/hafen/001.webp
```

Ohne `locations.json` erscheint „Hafen“ in der POI-Liste und lässt sich von dort öffnen. Ein Marker kann später in der App gesetzt werden.
