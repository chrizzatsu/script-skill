---
name: script
description: Transkript → Storyline-Skript → Remotion Video. Nimmt ein rohes Transkript und baut daraus ein fertiges Video-Skript + Remotion-Komposition.
argument-hint: [Optional: Kontext oder Fokus. Das Transkript wird danach eingefügt.]
---

Aktiviere den Apex Content Agent aus ~/.claude/agents/apex-content-agent.md

## SCHRITT 0 — MEDIA-ORDNER SCANNEN (IMMER ZUERST)

Führe folgende Bash-Befehle aus und zeige das Ergebnis kompakt:

```bash
echo "=== IMAGES ===" && ls ~/Media/Assets/images/ 2>/dev/null || echo "(leer)"
echo "=== B-ROLL ===" && ls ~/Media/Assets/b-roll/ 2>/dev/null || echo "(leer)"
echo "=== AUDIO ===" && ls ~/Media/Assets/audio/ 2>/dev/null || echo "(leer)"
echo "=== INFOGRAPHICS ===" && ls ~/Media/Assets/infographics/ 2>/dev/null || echo "(leer)"
echo "=== LOGOS ===" && ls ~/Media/Assets/logos/ 2>/dev/null || echo "(leer)"
```

Zeige dem User die Liste und frag kurz: **"Welche dieser Assets soll ich für das Video nutzen? Oder soll ich selbst matchen?"**

Wenn der User sagt "selbst matchen" oder nichts antwortet → matche intelligent anhand des Skript-Themas.
Wenn der User spezifische Dateien nennt → diese priorisieren. Alles andere → Motion-Design-Only-Szene.

---

## SCHRITT 1 — TRANSKRIPT → STORYLINE-SKRIPT

Nimm das Transkript, das der User eingefügt hat, und forme es zu einem polierten Skript um.

**Skript-Stil: Storyline-Modus**
- Schreibe wie Chris zu einem Freund spricht — flüssig, warm, direkt
- Lange, natürliche Sätze die ineinander fließen — kein Staccato, kein Bullet-Denken
- 10th-Grade-Level: verständlich für jeden, kein Fachjargon ohne Erklärung
- Echte Anekdoten und konkrete Momente aus dem Transkript erhalten
- Der Zuhörer soll das Gefühl haben, Chris sitzt ihm gegenüber beim Kaffee

**Deliverable — Skript-Format:**

HOOK (erste 2–3 Sekunden):
[Ein Satz, der den Scroll stoppt. Direkt, unerwartet oder provokant. Muss ohne Kontext funktionieren.]

---

BODY (50–70 Sekunden):
[Vollständiger fließender Text. Markiere: (Pause), (langsamer), (in die Kamera), (Betonung), (lächeln)]
[Kein Aufzählungsdenken — echter Gesprächsfluss in zusammenhängenden Sätzen]

---

CTA (letzte 5–10 Sekunden):
[Ein klarer Satz. Was soll der Zuschauer jetzt tun?]

---

CAPTION (Instagram):
[2–3 Zeilen, menschlich, kein Hashtag-Spam]

CAPTION (TikTok):
[Kürzer, 3–5 relevante Hashtags]

CAPTION (LinkedIn):
[Erste Zeile = Hook. Dann 2–3 Absätze Storytelling. Max 3 Hashtags ganz am Ende.]

---

**Skript-Regeln:**
- Gesamtlänge 60–90 Sekunden beim natürlichen Sprechtempo
- Hook muss in unter 2 Sekunden funktionieren — wenn nicht, schreib ihn neu
- Bewährte Hooks: "Mal ehrlich...", "Stell dir vor...", "Wer von euch...", "Ich hab letzte Woche was erlebt..."
- Polarisierend > sicher — generischer Content ist verboten
- Immer eine konkrete Zahl oder ein echtes Beispiel einbauen
- Deutsch, "Du"-Form, natürliche Deutsch-Englisch-Mischung wie im echten Gespräch
- NIEMALS rhetorische Fragen — Aussagen, keine Fragen an den Zuschauer

---

## SCHRITT 2 — REMOTION VIDEO ERSTELLEN

Nach dem Skript: Erstelle automatisch eine Remotion-Komposition für das Video.

**Remotion-Projekt:** `/Users/chrizzatsu/apex-automate/apex-reel-promo/`

**Media-Ordner (IMMER hier nachschauen):** `~/Media/Assets/`
- `~/Media/Assets/images/` — Fotos, Screenshots
- `~/Media/Assets/b-roll/` — B-Roll-Clips
- `~/Media/Assets/audio/` — Musik, Voice-Over
- `~/Media/Assets/logos/` — Logos, Brand-Assets
- `~/Media/Assets/infographics/` — Fertige Infografiken

Diese Ordner sind als Symlinks in `apex-reel-promo/public/` eingebunden:
- `public/images/` → `~/Media/Assets/images/`
- `public/b-roll/` → `~/Media/Assets/b-roll/`
- `public/logos/` → `~/Media/Assets/logos/`
- `public/infographics/` → `~/Media/Assets/infographics/`

**Remotion-Kompositions-Regeln:**
1. Lies das erstellte Skript und teile es in Szenen auf (Hook / Body-Abschnitte / CTA)
2. Priorisiere Motion-Design: Infografiken, animierte Texte, Daten-Visualisierungen — kein statisches Bild einfach einblenden
3. Nutze `staticFile()` für alle Assets aus den Symlink-Ordnern
4. Jede Szene bekommt eine eigene `.tsx` Datei in `src/scenes/`
5. Animiere Kernaussagen als Typ-on oder Fade-in Text über dem B-Roll
6. Wenn Zahlen genannt werden → immer als animierter Zähler (`NumberCounter.tsx` existiert bereits)
7. Format: 9:16 (1080×1920), 30 FPS

**Remotion Output-Schritte:**
1. Neue Szenen-Dateien in `src/scenes/` anlegen
2. `src/Root.tsx` und `src/ApexReel.tsx` mit neuen Szenen updaten
3. `src/theme.ts` nutzen für Farben/Fonts — NIE eigene Farben hardcoden
4. Nach dem Schreiben: `cd /Users/chrizzatsu/apex-automate/apex-reel-promo && npx remotion studio` starten damit Chris das Video reviewen kann

**Melde am Ende:**
- Welche Szenen erstellt wurden
- Welche Assets aus `~/Media/Assets/` genutzt wurden (oder welche noch fehlen)
- Wie man das Video rendert: `npx remotion render ApexReel out/[video-name].mp4`
