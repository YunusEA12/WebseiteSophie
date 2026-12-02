# CLAUDE.md — Frontend Website Rules

## Always Do First
- **Invoke the `frontend-design` skill** before writing any frontend code, every session, no exceptions.

## Reference Images
- If a reference image is provided: match layout, spacing, typography, and color exactly. Swap in placeholder content (images via `https://placehold.co/`, generic copy). Do not improve or add to the design.
- If no reference image: design from scratch with high craft (see guardrails below).
- Screenshot your output, compare against reference, fix mismatches, re-screenshot. Do at least 2 comparison rounds. Stop only when no visible differences remain or user says so.

## Local Server
- **Always serve on localhost** — never screenshot a `file:///` URL.
- Start the dev server: `node serve.mjs` (serves the project root at `http://localhost:3000`)
- `serve.mjs` lives in the project root. Start it in the background before taking any screenshots.
- If the server is already running, do not start a second instance.

## Screenshot Workflow
- Puppeteer is installed at `C:/Users/nateh/AppData/Local/Temp/puppeteer-test/`. Chrome cache is at `C:/Users/nateh/.cache/puppeteer/`.
- **Always screenshot from localhost:** `node screenshot.mjs http://localhost:3000`
- Screenshots are saved automatically to `./temporary screenshots/screenshot-N.png` (auto-incremented, never overwritten).
- Optional label suffix: `node screenshot.mjs http://localhost:3000 label` → saves as `screenshot-N-label.png`
- `screenshot.mjs` lives in the project root. Use it as-is.
- After screenshotting, read the PNG from `temporary screenshots/` with the Read tool — Claude can see and analyze the image directly.
- When comparing, be specific: "heading is 32px but reference shows ~24px", "card gap is 16px but should be 24px"
- Check: spacing/padding, font size/weight/line-height, colors (exact hex), alignment, border-radius, shadows, image sizing

## Output Defaults
- Single `index.html` file, all styles inline, unless user says otherwise
- Tailwind CSS via CDN: `<script src="https://cdn.tailwindcss.com"></script>`
- Placeholder images: `https://placehold.co/WIDTHxHEIGHT`
- Mobile-first responsive

## Brand Assets
- Always check the `brand_assets/` folder before designing. It may contain logos, color guides, style guides, or images.
- If assets exist there, use them. Do not use placeholders where real assets are available.
- If a logo is present, use it. If a color palette is defined, use those exact values — do not invent brand colors.

## Anti-Generic Guardrails
- **Colors:** Never use default Tailwind palette (indigo-500, blue-600, etc.). Pick a custom brand color and derive from it.
- **Shadows:** Never use flat `shadow-md`. Use layered, color-tinted shadows with low opacity.
- **Typography:** Never use the same font for headings and body. Pair a display/serif with a clean sans. Apply tight tracking (`-0.03em`) on large headings, generous line-height (`1.7`) on body.
- **Gradients:** Layer multiple radial gradients. Add grain/texture via SVG noise filter for depth.
- **Animations:** Only animate `transform` and `opacity`. Never `transition-all`. Use spring-style easing.
- **Interactive states:** Every clickable element needs hover, focus-visible, and active states. No exceptions.
- **Images:** Add a gradient overlay (`bg-gradient-to-t from-black/60`) and a color treatment layer with `mix-blend-multiply`.
- **Spacing:** Use intentional, consistent spacing tokens — not random Tailwind steps.
- **Depth:** Surfaces should have a layering system (base → elevated → floating), not all sit at the same z-plane.

## Hard Rules
- Do not add sections, features, or content not in the reference
- Do not "improve" a reference design — match it
- Do not stop after one screenshot pass
- Do not use `transition-all`
- Do not use default Tailwind blue/indigo as primary color
## Projekt-Hinweise (gerberxnails)
- Tailwind ist hier vorkompiliert (`css/tailwind-utils.css`), nicht per CDN: Eine Klasse wirkt nur, wenn sie dort steht. Neue Stile kommen in `css/style.css`.
- Vor jedem Commit `node stamp.mjs`: prüft Klassen ohne CSS, fehlende Dateien und den Startpreis, dann setzt es neue Versionsnummern an CSS und JS.
- Nach Änderungen am Rechner, an der Bedienung oder an den Abschnitten: `node serve.mjs`, dann `node tests/abnahme.js` (Playwright; prüft alle Preiskombinationen, Nachrichten und die Tastaturbedienung).
- `screenshot.mjs` nutzt Playwright, wo es installiert ist (Cloud), sonst Puppeteer unter Windows (Pfade über `PUPPETEER_PATH` und `CHROME_PATH`).
- Auf die Website kommen keine Arbeitsdateien: `_config.yml` schließt `*.md`, `*.mjs` und `fuer-sophie/` aus.
- Das kleine Skript im `<head>` von `index.html` ist per Hash in der Sicherheitsregel erlaubt; ändert es sich, den Hash mitändern.
- Der Anfrageweg (Nachricht wird kopiert, Instagram öffnet sich, am Computer nach kurzer Anzeige) ist abgenommen. Ein Umbau davon wurde am 8. Oktober 2026 auf Wunsch zurückgenommen: nicht erneut umbauen, ohne zu fragen.
- Livegang, offene Fragen an Sophie, Preise und Pflege: `LIVEGANG.md`.

## Gestaltung und Inhalte (12. November 2026)
- Einstieg: klare Leistungsbeschreibung, großes Nagelbild rechts am Desktop; am Handy (Wunsch 2. Dezember 2026) nur als kleine schräge Karte rechts neben den Knöpfen, Text linksbündig, nicht groß und mittig. Kein „ab 50 €“-Werbeblock, kein zweites Profilbild.
- Das Laufband und der allgemeine „No Gatekeeping“-Abschnitt wurden zugunsten eines kürzeren Wegs zum Rechner entfernt.
- Leistungen sind erklärende Textzeilen, keine glänzenden Tags oder scheinbaren Buttons.
- Slideshow: am Handy nach den Leistungen (Wunsch 2. Dezember 2026: erster Bildschirm nur Einstieg) mit Überschrift, Pfeilen, Wischen und Pause; am Desktop im Kontaktbereich. Das Portfolio bleibt bei genau vier Design-Level-Beispielen, weitere Arbeiten gibt es auf Instagram.
- Gutschein am Handy kompakt mit kleiner Vorschau. Alle Beträge und Anfragefunktionen bleiben erhalten.
- Verfügbarkeit anfragen, keine Wunschtage versprechen. Wenige Termine, Stammkundinnen bevorzugt, Neukundinnen nach Kapazität.
- Texte in Sophies Ton (Wunsch 2. Dezember 2026): locker, Ich-Form, kurze Sätze, wie in ihren DMs; keine glatten Werbefloskeln. Rechtstexte (AGB-Dialog ab Punkt 1, Impressum, Datenschutz, Widerruf) bleiben förmlich.
- Schriften (Dezember 2026): Einstieg-Titel „Fühl dich wie zu Hause.“ in Pinyon Script (Wunsch: wie „I make your nails look amazing.“), Unterzeile und Terminhinweis Bodoni Moda kursiv, übrige Überschriften Instrument Serif (beide OFL, fonts/), Schriftzug Pinyon Script, Knöpfe/Preise Space Grotesk, Text Inter. Nur Schriften mit SIL Open Font License, immer selbst gehostet, nie von Google Fonts laden.
