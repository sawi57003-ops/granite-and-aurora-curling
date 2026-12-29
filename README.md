# Granite & Aurora — Championship Curling

A complete top-down curling game in one static HTML file: 4 ends, 8 stones per
team per end, alternating deliveries against the Aurora skip AI, hammer rules,
curl control (Q/E), charge-and-release delivery (mouse or SPACE), sweeping
(S key or mouse wiggle) with a visible brush trail, elastic stone collisions,
takeouts, guards, draws, end scoring and a match result card. Synthesised
WebAudio clacks and chimes; no assets, no network requests.

Play: open `game/index.html` in desktop Chrome, or `node serve.ts` then
http://localhost:8080. Entry program: `node main.ts` (Node 22) writes the
dossier to `/output` (or `$MAKEFUN_OUTPUT_DIR`).

MIT licensed. Original art, names and code.
