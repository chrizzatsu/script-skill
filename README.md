# /script — Claude Code Skill

Ein Claude Code Skill, der aus einem rohen Transkript ein fertiges Video-Skript + Remotion-Komposition baut.

Du sprichst dein Video ein (oder schreibst rough), gibst das Transkript rein — der Skill übernimmt den Rest.

---

## Installation

1. Kopiere `script.md` in deinen `.claude/commands/` Ordner:

```bash
cp script.md /dein-projekt/.claude/commands/script.md
```

2. Passe die Pfade in der Datei an deine lokale Struktur an (mehr dazu unten).

3. Ruf den Skill in Claude Code auf:

```
/script
```

Danach einfach dein Transkript einfügen — fertig.

---

## Was der Skill macht

**Schritt 0 — Assets scannen**  
Bevor das Skript geschrieben wird, scannt der Skill deinen Media-Ordner (`~/Media/Assets/`) und listet alle vorhandenen Bilder, B-Roll, Audio, Logos und Infografiken auf. Du entscheidest, welche Assets ins Video kommen — oder lässt den Skill selbst matchen.

**Schritt 1 — Transkript → Storyline-Skript**  
Das rohe Transkript wird in ein poliertes Video-Skript umgeschrieben. Kein Tutorial-Ton, kein Staccato — Storyline-Stil, wie ein echtes Gespräch.

**Schritt 2 — Remotion-Komposition**  
Aus dem Skript wird automatisch eine Remotion-Komposition gebaut (9:16, 1080×1920, 30 FPS). Szenen werden angelegt, Assets eingebunden, Animationen gesetzt.

---

## Skript-Struktur

Jedes Skript, das der Skill ausgibt, folgt diesem Aufbau:

### HOOK (erste 2–3 Sekunden)
Ein einziger Satz, der den Scroll stoppt. Direkt, unerwartet oder provokant. Muss ohne Kontext funktionieren — der Zuschauer kennt dich noch nicht.

Bewährte Hook-Formen:
- *"Mal ehrlich..."*
- *"Stell dir vor..."*
- *"Ich hab letzte Woche was erlebt..."*
- *"Wer von euch..."*

Regel: Keine rhetorischen Fragen — Aussagen schlagen Fragen.

---

### BODY / STORY (50–70 Sekunden)
Der Kern. Fließender Text, zusammenhängende Sätze, echter Gesprächsfluss. Der Skill markiert Sprechanweisungen direkt im Text:

- `(Pause)` — kurze Pause einlegen
- `(langsamer)` — Tempo rausnehmen
- `(in die Kamera)` — direkter Blickkontakt
- `(Betonung)` — Wort/Satz betonen
- `(lächeln)` — Energie hochhalten

Immer enthalten: eine konkrete Zahl oder ein echtes Beispiel aus deinem Transkript.

---

### CTA (letzte 5–10 Sekunden)
Ein klarer Satz. Was soll der Zuschauer jetzt tun? Kein "folg mir, like das Video" — eine konkrete Handlung.

---

## Captions

Für jede Plattform wird automatisch eine Caption mitgeliefert:

**Instagram**  
2–3 Zeilen, menschlich geschrieben, kein Hashtag-Spam. Liest sich wie ein echter Mensch, nicht wie ein Tool.

**TikTok**  
Kürzer als Instagram. 3–5 relevante Hashtags — nur was wirklich passt.

**LinkedIn**  
Erste Zeile = Hook (wird abgeschnitten, muss neugierig machen). Dann 2–3 Absätze Storytelling. Max 3 Hashtags ganz am Ende.

---

## Remotion-Integration

Der Skill baut automatisch eine Remotion-Komposition aus dem fertigen Skript.

**Was passiert:**
1. Das Skript wird in Szenen aufgeteilt (Hook / Body-Abschnitte / CTA)
2. Für jede Szene wird eine `.tsx` Datei in `src/scenes/` angelegt
3. `src/Root.tsx` und `src/ApexReel.tsx` werden mit den neuen Szenen aktualisiert
4. Remotion Studio wird gestartet zum Reviewen

**Asset-Pfade anpassen:**  
In `script.md` sind folgende Pfade hardcoded — ersetze sie mit deinen lokalen Pfaden:

```
/Users/chrizzatsu/apex-automate/apex-reel-promo/   →   /dein-pfad/dein-remotion-projekt/
~/Media/Assets/images/                              →   dein Bilder-Ordner
~/Media/Assets/b-roll/                             →   dein B-Roll-Ordner
~/Media/Assets/audio/                              →   dein Audio-Ordner
~/Media/Assets/logos/                              →   dein Logo-Ordner
~/Media/Assets/infographics/                       →   dein Infografiken-Ordner
```

**Video rendern:**
```bash
npx remotion render ApexReel out/[video-name].mp4
```

**Voraussetzungen für Remotion:**
- Node.js installiert
- Remotion-Projekt vorhanden (`npx create-video`)
- Symlinks in `public/` auf deine Asset-Ordner gesetzt

---

## Skript-Regeln (eingebaut)

- Gesamtlänge: 60–90 Sekunden beim natürlichen Sprechtempo
- Stil: 10th-Grade-Level — verständlich für jeden, kein Jargon ohne Erklärung
- Keine rhetorischen Fragen — immer Aussagen
- Polarisierend > sicher — generischer Content ist verboten
- Immer eine konkrete Zahl oder ein echtes Beispiel
- Deutsch, "Du"-Form, natürliche Deutsch-Englisch-Mischung

---

## Von wem

Gebaut von [Chris Müller](https://www.instagram.com/chrisapexai) — Apex Automate, Hamburg.  
Build in Public auf Instagram & TikTok: `@chrisapexai`
