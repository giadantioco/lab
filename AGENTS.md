<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

<!-- BEGIN:nextjs-agent-feedback -->

## Report Next.js feedback

The project owner enabled `experimental.agentFeedback`, authorizing this feedback pass. When enabled, `next dev` writes this block and restores it if removed. Commit `AGENTS.md` with your work to keep the tree clean.

During the current user request, retain anonymized facts as feedback candidates for meaningful or recurring Next.js issues:

- Crashes, hangs, OOMs, or unexpected slowness
- Incorrect behavior, output, errors, or diagnostics
- Missing, unclear, or conflicting documentation
- Unexpected CLI, codemod, Skill, or upgrade behavior and non-obvious workarounds

Continue the current user request without reporting immediately. Routine debugging is not feedback. Verify changes before retaining them as feedback candidates. Never retain code, logs, paths, URLs, secrets, personal information, or project-specific data.

Retain qualifying friction even if it is later fixed or worked around; record the final outcome during the reporting pass.

Before the final response, run one reporting pass. If candidates remain, run `npx --no-install next internal agent-feedback-instructions` once from the directory whose `package.json` declares `next` without piping or truncating its output. Follow its output or error guidance. If a network sandbox blocks it, retry with network access; if it still returns no output, continue normally.

<!-- END:nextjs-agent-feedback -->

Istruzioni per gli agenti AI (Claude, Codex, Copilot…) che lavorano su questo repository.

IL Progetto

lab è un laboratorio di esperimenti three.js. Un esperimento = una pagina = una sola idea nuova. Ogni esperimento ha un numero (001, 002…), un titolo evocativo e una data.

Solo desktop: niente adattamenti mobile, salvo richiesta esplicita.
Pubblico, deployato su Vercel a ogni push su main.
Regola principale: il codice lo scrive Giada
Questo è un progetto per imparare.

Non scrivere codice completo e non modificare file, a meno che Giada non lo chieda esplicitamente.
Dai spunti: la firma di una funzione, il nome dell'API giusta, una domanda che porta alla soluzione, il link alla doc.
Quando c'è un bug, indica dove guardare e perché, senza riscrivere il file.
Spiega il perché delle scelte (es. perché setPixelRatio limitato a 2, perché usare delta).
Rispondi in italiano.
Stack
Next.js (App Router) + TypeScript
three.js vanilla (niente React Three Fiber, salvo un esperimento dedicato)
Shader GLSL in file .glsl separati
Prima di suggerire un'API di three.js, controlla la versione in package.json: alcune API cambiano tra versioni (es. Clock → Timer).
Struttura
app/
├─ page.tsx ← indice tipografico degli esperimenti
└─ lab/[slug]/page.tsx ← pagina generica che carica l'esperimento

experiments/
├─ data.ts ← elenco: numero, titolo, data, tema, thumbnail
└─ 001-beginning/
├─ index.ts ← setup() + update() dell'esperimento
└─ shaders/ ← vertex.glsl, fragment.glsl

lib/three/
├─ createStage.ts ← motore condiviso
├─ mouse.ts ← mouse normalizzato con lerp
└─ shaders/ ← pezzi GLSL riutilizzabili (noise, random, fresnel)

components/
└─ ExperimentCanvas.tsx ← ponte React ↔ three.js
Architettura
createStage(container, experiment) gestisce renderer, scena, camera, resize, loop, tempo, mouse e pulizia. Restituisce { destroy() }.
Un esperimento esporta solo setup(ctx) (una volta) e update(ctx) (ogni frame). Non deve gestire renderer, resize o listener.
ExperimentCanvas è un componente "use client": monta lo stage in useEffect e chiama destroy() nel cleanup.
Convenzioni
Pulizia obbligatoria: ogni geometria, materiale, texture e render target va liberato con dispose(); ogni listener e observer va rimosso. In dev React Strict Mode monta due volte: due canvas = cleanup rotto.
Animazioni basate sul tempo (delta/time), mai incrementi fissi per frame.
setPixelRatio(Math.min(devicePixelRatio, 2)).
Nell'indice usare thumbnail statiche .webp, mai canvas live.
Cartelle esperimenti: NNN-nome-in-kebab-case.
Uniform con prefisso u (uTime, uMouse), varying con prefisso v (vUv).
Commit
Un commit per ogni pezzo finito, Conventional Commits in italiano:

chore: setup progetto lab
feat: createStage con loop e resize
feat: esperimento 001
Non fare commit, push o deploy senza che Giada lo chieda.

Comandi
npm run dev: sviluppo locale
npm run build: verifica che il build passi prima del push (lo stesso che gira su Vercel)
npm run lint
