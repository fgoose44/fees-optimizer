# Lessons Learned

## Phase 14 Session B Pitfall (12.05.2026)
Claude Code meldete "Implementierung abgeschlossen ✅" mit
"TypeScript: Zero Errors", aber Commit und Push fehlten.
Konsequenz: alter Code auf Prod, Tests scheiterten unerklärlich.

Lehre: "Fertig" bedeutet nicht "Build grün". Fertig bedeutet:
1. Build grün
2. Committed
3. Gepusht
4. Vercel-Deploy Ready
5. Hard-Reload + sichtbar in Browser

In zukünftigen Session-End-Prompts explizit alle 5 Schritte
verlangen.

## Next.js 15: params als Promise
In Next.js 15 müssen `params` und `searchParams` in Server Components als `Promise<{...}>` deklariert werden:
```ts
export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
}
```
Client Components mit `useParams()` / `useSearchParams()` sind nicht betroffen.

## Tailwind mit Design-System-Tokens
Alle custom Farbnamen (z.B. `surface-container-low`, `on-surface-variant`) müssen in `tailwind.config.ts` unter `theme.extend.colors` eingetragen sein. Sonst werden die Klassen nicht generiert.

## UPSERT-Strategie für Befunddaten
`native_findings` hat UNIQUE auf `examination_id` → UPSERT mit `onConflict: 'examination_id'` erlaubt wiederholtes Speichern (Korrekturen möglich).
`swallow_tests` hat UNIQUE auf `(examination_id, consistency)` → UPSERT alle 7 Zeilen auf einmal.

## Material Symbols in Next.js
Google Material Symbols über `globals.css` als `@import url(...)` einbinden, nicht als next/font (kein Variable Font-Support für Icon-Fonts). `font-variation-settings` für `FILL` direkt per inline style setzen.

## ESLint: eslint-disable für nicht konfigurierte Regeln
`// eslint-disable-next-line @typescript-eslint/no-explicit-any` bricht den Next.js-Build mit "Definition for rule ... was not found." ab, wenn `@typescript-eslint` nicht als Plugin in `.eslintrc.json` registriert ist.
Lösung: `/* eslint-disable */` (file-level, ohne Regelname) nutzen, oder den Kommentar ganz weglassen.

## Vorlage-Dateien für Claude-Prompt (Node.js Runtime)
`fs.readFileSync` in API Routes funktioniert nur in Node.js Runtime, NICHT in Edge Runtime.

## DB-Spalten vor erstem Produktionsaufruf migrieren
Neue DB-Spalten müssen VOR dem ersten Aufruf der neuen Seite in Supabase ausgeführt werden. Ohne sie schlagen PATCH-Aufrufe lautlos fehl oder werfen Fehler.

## DB-Daten beim Öffnen laden
Alle Examination-Seiten (befund, schlucktest, export) laden per useEffect alle relevanten DB-Felder beim Mount. Bei neuen Seiten immer prüfen ob ein Lade-useEffect benötigt wird.

## Supabase RLS: profiles-Tabelle für Team-Reads
`auth.uid() IS NOT NULL` statt `auth.uid() = id` — erlaubt allen eingeloggten Nutzern alle Profile zu lesen. Nur sinnvoll für kleine, geschlossene Teams.

## patient_nr: immer aus DB laden, nie als URL-Param
patient_nr wird in jeder Examination-Seite direkt aus `examinations` geladen. Neue Seiten müssen das ebenfalls tun. Nur `new/page.tsx` hat noch keinen patient_nr vor dem ersten Speichern → zeigt patientName als Fallback.

## BODS I + II: Skala ist 1–8 (Quelle: Bartolome & Schröter-Morasch, 2006)
BODS I (Speichelbewältigung) und BODS II (Ernährungsstatus) sind beide 1–8 Skalen, Gesamtscore 2–16. Stufen 1–3 von BODS I sind nur ohne TK relevant, Stufen 4–8 nur mit TK. Slider-Range in `befund/page.tsx` (BODS I) und `schlucktest/page.tsx` (BODS II) immer `min=1 max=8`.

## Langmore-Autovorschlag: beide Retentions-Blöcke auslesen
`suggestLangmore()` in `befund/page.tsx` liest `valleculae.selected` UND `sinus_piriformes.selected`. Wenn Valleculae und Sinus getrennte Blöcke sind, müssen Änderungen an der Retention-Logik immer beide Blöcke berücksichtigen.

## Bedingte Blöcke: has_tracheostomy aus examinations in befund laden
Die `befund`-Seite lädt `has_tracheostomy` aus der `examinations`-Tabelle, um den transstomatal-Block bedingt anzuzeigen. Neue Seiten, die patientenspezifische Felder brauchen, müssen ähnlich vorgehen.

## DOCX Tab-Stop-Zeilen mit docx-js
Tab-Stop-Zeilen (Label + Wert in zwei Spalten) in docx-js: `tabStops: [{ type: TabStopType.LEFT, position: 3500 }]` im Paragraph, dann `children: [TextRun(label), TextRun({ children: [new Tab()] }), TextRun(value)]`. Position 3500 DXA ≈ 6 cm.

## DOCX-Seitenkopf auf jeder Seite (docx-js)
`Header` aus `docx` importieren. Im `Document`-Konstruktor: `sections: [{ properties: {}, headers: { default: pageHeader }, children: [...] }]`. Der Header muss VOR dem Body-Content als Section-Property gesetzt werden, nicht danach.

## router.refresh() vor router.push() bei Navigation
Nach `handleSave` in Examination-Seiten: `router.refresh()` vor `router.push()` aufrufen, damit Next.js den App-Router-Cache invalidiert und die nächste Seite frische Daten lädt. Ohne `refresh()` kann es passieren, dass beim Zurücknavigieren veraltete (leere) Daten angezeigt werden.

## Fehlende Route als Ursache für Navigations-Bug
Wenn eine Route in `ExaminationNav` verlinkt wird (z.B. `/stammdaten`), aber keine `page.tsx` existiert, führt das zu einem 404 und kann den App-Router-Cache korrumpieren. Neue Nav-Links immer sofort mit einer Seite hinterlegen.

## ShaderGradient / Three.js in Next.js App Router
`@shadergradient/react` braucht zwingend `ssr: false` via `next/dynamic`. Die Komponente selbst mit `// @ts-nocheck` und `/* eslint-disable */` markieren, da die Props-Typen unvollständig sind (z.B. `axesHelper` fehlt). Struktur: `ShaderBackgroundInner.tsx` (Client Component mit den Props) + `ShaderBackground.tsx` (dynamic wrapper).

## ShaderGradient: Canvas-Kanten bei animierten Planes — radikaler Fix
`type="plane"` rendert eine endliche 3D-Ebene — bei Animation rotiert sie aus dem sichtbaren Bereich und zeigt harte Kanten. Kamera-Props allein (`cameraZoom`, `fov`, `cDistance`) reichen nicht aus, um die Kanten vollständig zu eliminieren.

**Robuste Lösung:** `type="sphere"` verwenden (keine Ecken-Geometrie), plus CSS `transform: scale(1.4)` auf dem Container-Div, kombiniert mit `overflow: hidden` auf Container UND übergeordnetem Element. Props: `cDistance={5}`, `cameraZoom={10}`, `positionX={0}`.

Tailwind-`scale-150` als Klasse funktioniert ebenfalls, Inline-Style `scale(1.4)` ist minimal genug ohne Überschneidung mit anderen Elementen.

## ShaderGradient: CSS-Fallback farblich an WebGL angleichen
Den CSS-Fallback-Gradient (der vor/ohne WebGL sichtbar ist) auf Farben setzen, die dem ShaderGradient ähneln (`from-primary-fixed via-primary-fixed-dim`). Sonst blitzt bei durchscheinenden Kanten ein andersfarbiger Hintergrund durch.

## Claude Code Preview Tool: Node.js nicht im PATH
Das Preview-Tool führt `runtimeExecutable` ohne Shell-PATH aus. `npm` und `node` aus nvm sind daher nicht verfügbar. In `.claude/launch.json` den vollen Pfad angeben: `"runtimeExecutable": "/usr/local/bin/node"` + `"runtimeArgs": ["node_modules/.bin/next", "dev"]`.

## Claude Code Preview Tool: Viewport-Breakpoints
Das Preview-Tool startet standardmäßig mit ~650px Viewport-Breite — unter dem Tailwind `md`-Breakpoint (768px). Für Komponenten mit `hidden md:block` muss der Viewport explizit auf ≥768px gesetzt werden: `preview_resize` mit `width: 1280`.

## Design-System-Konsistenz: Tailwind-Token statt Hex-Werte
Landing Pages und nicht-protected Seiten sollten dieselben Tailwind-Token verwenden wie der geschützte Bereich (`font-headline`, `text-primary`, `bg-surface-container-low`, `rounded-card`). Hex-Werte direkt im JSX sind ein Signal für fehlende Token-Nutzung. `primary-container` = `#106ba3`, nicht `#0369a1`.

## BODS I: korrekte Wortlaute (Bartolome & Schröter-Morasch 2006)
Stufe 1: "Keine Störung: normale Speichelbewältigung"
Stufe 2: "Leichte Störung: gelegentlich gurgelnde Stimmqualität oder gelegentliches Husten/Räuspern durch Speichel (>1 × pro Stunde)"
Stufe 3: "Mäßige Störung: häufig gurgelnde Stimmqualität oder häufiges Husten/Räuspern durch Speichel (<1 × pro Stunde)"
Stufe 5: "Mittelschwere Störung: TK vorwiegend entblockt (>12–24 Std./Tag)"
Stufe 6: "Schwere Störung: TK zeitweise entblockt (>1–12 Std./Tag)"
Häufige Fehler: "Expektoration" ist nicht im Original, "Stimmklang" statt "Stimmqualität", Zeitangaben als Stundenintervalle statt Frequenz.

## Langmore: neue korrekte Wortlaute (Clara-Feedback Runde 2)
Grad 0: "Normal (feucht)" — früher: "Keine sichtbaren Sekrete..."
Grad 1: "Ansammlung in Valleculae/Sinus piriformes" — früher: "Beidseits oder tief gepoolt..."

## Speichel: keine prädeglutitive Phase dokumentieren
Bei Konsistenz "speichel" wird der Prädeglutitiv-Block UI-seitig, im DOCX und im KI-Prompt ausgeblendet/übersprungen.
Klinisch korrekt: Speichelschlucken hat keine boluspräparative Phase.

## KI-Prompt: Umlaut-Fehler
"prädeglutitiver Übertritt" wurde zu "praedeglutitiv uebertritt" — Ursache: Claude API schreibt gelegentlich ae/oe/ue.
Fix: Explizite Anweisung im Prompt: "Verwende deutsche Umlaute korrekt: ä, ö, ü — niemals ae, oe, ue, ss."
Kein Encoding-Problem im DB/JSON-Layer (Next.js + Supabase verwenden UTF-8 durchgehend).

## Kostformempfehlung: Drei-Wege-Radio (npo / adaption / vollkost)
Beim Wechsel des Modus alle Sub-Felder zurücksetzen: `nutrition_route: null, nutrition_notes: null, dys_stufe: null, iddsi_food_level: null, iddsi_drink_level: null, tablets: null`. Verhindert inkonsistente DB-Daten wenn Nutzer Modus wechselt.
DB: `nutrition_mode` mit CHECK-Constraint; `iddsi_level` bleibt bestehen (kein breaking change für Altdaten).

## TK Kanülenlage: bedingte Felder nur bei cannula_changed = true
`cannula_changed` ist boolean, steuert ob Lage-vor/nach Felder gerendert werden.
DOCX und Prompt zeigen Kanüle-Abschnitt nur wenn `n.cannula_changed` truthy ist.
CHECK-Constraints auf `cannula_position_before/after` IN ('mittig','nicht_mittig').

## DOCX-Footer: Telefonnummer nur wenn vorhanden
`if (authorPhone) children.push(body(`Tel.: ${authorPhone}`))` — Tel.-Zeile erscheint nur wenn in profiles.phone eingetragen.

## Debounce Auto-Save = 1500ms (Stand Phase 14B)
Gewählt zur Reduktion der Supabase-Last bei langer Tipp-Sequenz.
Nach Clara-Test mit echter Klinik-Latenz validieren.
Falls "Speichert..."-Anzeige zu langsam erscheint: auf 800ms reduzieren.

## flushSync vor saveNow() nach setState in async Funktionen
Wenn nach `setState(...)` sofort `saveNow()` aufgerufen werden soll (z.B. nach KI-Generate),
muss `flushSync(() => setState(...))` aus `react-dom` verwendet werden.
Ohne `flushSync` hat React den State noch nicht re-gerendert → `saveFnRef.current` referenziert
noch den alten `saveFn` mit altem State → falscher/veralteter Inhalt wird gespeichert.
`flushSync` erzwingt synchronen Re-Render, sodann hat `saveFnRef.current` den neuen State.
Gilt nur für den Fall: `setState` + sofortiges `saveNow()` in derselben async Funktion.
Normaler debounce-Pfad (scheduleAutoSave) ist nicht betroffen, da der Timer nach Re-Render feuert.

## Modell-IDs nie hardcoden — Deprecation-Risiko (01.12.2026)
`claude-sonnet-4-5` wurde am 30.11.2026 abgeschaltet (API 404). Hardcodierte Modell-IDs brechen die KI-Generierung ohne rechtzeitigen Hinweis.
Fix: Modell-ID immer per Env-Variable + Fallback: `process.env.ANTHROPIC_MODEL ?? "claude-sonnet-5-5"`.
Deprecation-Daten für eingesetzte Modelle im Blick behalten (Anthropic-Changelog).

## Modellwechsel ändert Antwortstruktur — immer end-to-end testen
Content-Blöcke immer per `.find(b => b.type === "text")` suchen, nie per Index `[0]` annehmen.
Nach jedem Modellwechsel einen echten Bericht end-to-end testen, bevor Clara damit arbeitet.

## Bei Modellwechsel Migrations-/What's-new-Seite lesen
Sonnet 5.5 hatte 5 Breaking Changes, zwei davon betreffen diese App direkt:
1. Thinking ist standardmäßig aktiviert — `thinking: disabled` liefert 400, niedrigste Stufe ist `between_tools`.
2. Erzwungener Tool-Use (`tool_choice: { type: "tool" | "any" }`) liefert 400 — Structured Outputs statt erzwungenem Tool-Use verwenden.
Vor Nutzung eines neuen Modells immer Anthropic-Changelog + Migrations-Guide lesen.

## MCP-Setup: Stitch + Claude Desktop
MCP-Server in `~/Library/Application Support/Claude/claude_desktop_config.json` unter `mcpServers` eintragen (`command`, `args`, ggf. `env`). npx-basierte MCPs brauchen Node.js im PATH — bei nvm: sicherstellen dass `~/.zshrc` den nvm-Pfad setzt und Claude Desktop nach Shell-Login startet. Stitch MCP: Design-System vor Screen-Generierung anlegen (`create_design_system`), damit Farben mit `tailwind.config.ts` übereinstimmen.
