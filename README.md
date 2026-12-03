<div align="center">

# 🚗 L-Plate

### 🥇 1st Place Winner, Noetic × Nebius Open-Models Hackathon
**Imperial College London · 24 October 2026**

![1st Place](https://img.shields.io/badge/🥇_1st_Place-Noetic_×_Nebius_Hackathon-gold)
![Imperial College London](https://img.shields.io/badge/Imperial_College-London-003E74)
![Nebius](https://img.shields.io/badge/Nebius-Token_Factory-6E3CF5)
![Three.js](https://img.shields.io/badge/three.js-react--three--fiber-black)

</div>

> 🏆 **Won 1st place** at the Noetic × Nebius open-models hackathon at Imperial College London, built in one day by a team of 5.
>
> *Team project. Original repository: [christopherwhite06/Nebius-Hack](https://github.com/christopherwhite06/Nebius-Hack)*

Practise driving on real UK streets, with an AI driving instructor in the passenger seat.
Built in one day for the Noetic x Nebius hackathon (2026-10-24).

Open the game on a laptop, scan the QR code with a phone, and the phone becomes the steering wheel (tilt to steer,
on-screen pedals). You drive a real DVSA-style test route rebuilt in 3D from OpenStreetMap: real roads, junctions, traffic lights,
zebra crossings, parked cars and buildings. Sam, the instructor (Nebius Token Factory, `Qwen/Qwen3-30B-A3B-Instruct-2507`),
reads out sat-nav directions and comments on your driving. At the end, an examiner model (`Qwen/Qwen3-235B-A22B-Instruct-2507`,
strict JSON schema) writes a mock-test debrief: driving, serious and dangerous faults, PASS/FAIL, and advice tied to Highway Code rules
retrieved from `Qwen/Qwen3-Embedding-8B` embeddings.

- **Brief and demo plan:** [`docs/PROJECT.md`](docs/PROJECT.md). **Who does what:** [`TEAM-PLAN.md`](TEAM-PLAN.md). **Live status:** [`HANDOFF.md`](HANDOFF.md).
- **Where the models struggle:** [`docs/MODEL-NOTES.md`](docs/MODEL-NOTES.md) and [`docs/MODEL_FAILURES.md`](docs/MODEL_FAILURES.md).

## My part (@HeinHtet-Phyo)

I was one of five on the team. These are the pieces I built, taken from my own commits:

- **Model referee.** [`POST /api/referee`](apps/server/src/index.ts) ([`apps/server/src/referee.ts`](apps/server/src/referee.ts)) sends the same drive log to
  **3 examiner models in parallel** by default (`deepseek-ai/DeepSeek-V4.1-Flash-1017`, `Qwen/Qwen3-235B-A22B-Instruct-2507`, `moonshotai/Kimi-K3`;
  up to 4 through the request or `NEBIUS_REFEREE_MODELS`). Each raw debrief gets **5 checks**, scored out of 100: valid JSON (30), verdict matches
  the DVSA rule-based verdict (30), verdict consistent with the model's own faults (15), fault count matches the log (10, or 5 if off by one) and
  no invented Highway Code rule numbers (15). The results show in a side-by-side panel ("Compare examiner models" on the lesson summary,
  [`apps/web/src/app/Hud.tsx`](apps/web/src/app/Hud.tsx)) and on a standalone `/referee` demo page with a sample drive
  ([`apps/web/src/referee/Referee.tsx`](apps/web/src/referee/Referee.tsx)). Tests are in [`apps/server/test/referee.test.ts`](apps/server/test/referee.test.ts).
  The same commit capped the Highway Code lookup at 4 s and cached it, so a slow embeddings call can't hold up a debrief (measured during the hackathon: the referee went from about 22 s to 7.8 s).
- **Phone fault buzz and report card.** The phone vibrates and shows a banner on each fault (longer and red for serious ones), then shows a
  PASS/FAIL report card after the debrief ([`apps/web/src/phone/PhonePage.tsx`](apps/web/src/phone/PhonePage.tsx),
  relay messages in [`apps/server/src/relay.ts`](apps/server/src/relay.ts)).
- **Phone controller.** Tilt steering, analogue pedals, stalks and handbrake ([`apps/web/src/phone/PhonePage.tsx`](apps/web/src/phone/PhonePage.tsx),
  [`apps/web/src/phone/link.ts`](apps/web/src/phone/link.ts), [`apps/web/src/phone/phone.css`](apps/web/src/phone/phone.css)).
- **3D cabin.** Interior, instrument cluster, sat-nav screen, mirrors and windscreen rain ([`apps/web/src/render/cabin/`](apps/web/src/render/cabin/):
  [`interior.ts`](apps/web/src/render/cabin/interior.ts), [`cluster.ts`](apps/web/src/render/cabin/cluster.ts), [`satnav.ts`](apps/web/src/render/cabin/satnav.ts),
  [`mirrors.ts`](apps/web/src/render/cabin/mirrors.ts), [`rain.ts`](apps/web/src/render/cabin/rain.ts)).
- **Elephant & Castle Gaussian-splat street.** A Spark splat loader that replaces the OSM city once the splat loads and falls back to the city
  if it's missing ([`apps/web/src/app/splat.ts`](apps/web/src/app/splat.ts), scene in
  [`apps/web/public/splats/elephant-splat/`](apps/web/public/splats/elephant-splat/), Panoramax imagery, CC BY-SA 4.0). It comes with a sat-nav
  route (Westminster Bridge Rd → London Rd → Elephant & Castle, [`apps/web/src/routes/splat-routes.json`](apps/web/src/routes/splat-routes.json))
  and an OSM street map on the in-car sat nav ([`apps/web/src/render/cabin/satnav.ts`](apps/web/src/render/cabin/satnav.ts)).
- **Nebius reasoning-effort option.** An optional `NEBIUS_REASONING_EFFORT` setting, sent as `reasoning_effort` on chat calls, so reasoning
  models such as DeepSeek V4.1 Flash don't spend short replies thinking ([`apps/server/src/nebius.ts`](apps/server/src/nebius.ts),
  [`apps/server/.env.example`](apps/server/.env.example)).
- **QR/IPv6 and phone HTTPS fixes.** The QR code works on IPv6-only Wi-Fi: `lanUrls()` prefers a private IPv4 address, otherwise a global IPv6
  one, and skips the 192.0.0.x CLAT address ([`apps/server/src/index.ts`](apps/server/src/index.ts)). `pnpm dev:phone` serves HTTPS with a
  self-signed certificate so iOS allows tilt ([`apps/web/vite.config.ts`](apps/web/vite.config.ts)). I also added a `pnpm tunnel` that needs no ngrok
  (a Pinggy tunnel over SSH that the QR code picks up, [`scripts/tunnel.ts`](scripts/tunnel.ts)).

## Quick start

Needs Node 22.18 or newer (for TypeScript type stripping) and pnpm (via corepack).

```bash
git clone https://github.com/christopherwhite06/Nebius-Hack && cd Nebius-Hack
corepack enable && pnpm install
cp apps/server/.env.example apps/server/.env   # add NEBIUS_API_KEY; never commit it
pnpm --filter @lplate/server dev                # API + phone relay on :8080 (PORT=8090 to change)
pnpm --filter @lplate/web dev                   # game on http://localhost:5173 (SERVER_PORT=8090 if you moved the server)
```

Open <http://localhost:5173/?route=goodmayes> to jump straight into the Goodmayes test route.
Without a Nebius key the game still runs: Sam is silent and the debrief is rule-based (`source: "offline"`).

For a phone on another network, run `pnpm tunnel` (a free Pinggy HTTPS tunnel over SSH to :5173 that the QR code picks up; ngrok is still available as `pnpm tunnel:ngrok`) or set `PUBLIC_URL`. On the same Wi-Fi the QR code uses the laptop's LAN address.

### Environment

| Variable | Where | What |
|---|---|---|
| `NEBIUS_API_KEY` | `apps/server/.env` | Token Factory key (tokenfactory.nebius.com → API Keys). Enables Sam, the examiner and rule search |
| `NEBIUS_MODEL_INSTRUCTOR` / `_EXAMINER` / `_EMBED` | `apps/server/.env` | Model overrides; defaults are the three Qwen models above |
| `NEBIUS_MODEL_RERANK` | `apps/server/.env` | Optional rerank model for Highway Code search (cosine order otherwise) |
| `PUBLIC_URL` | `apps/server/.env` | Public https URL for the phone QR code (otherwise ngrok's local API is asked) |
| `OSRM_URL` | `apps/server/.env` | Routing server for off-route rerouting (default: the public OSRM demo) |
| `PORT`, `LOG_LEVEL` | shell | Server port (8080) and log level |
| `VITE_GOOGLE_MAPS_BROWSER_KEY`, `VITE_GOOGLE_MAPS_MAP_ID` | `apps/web/.env` | Optional Google map overlay on the sat nav |
| `TAVILY_API_KEY` | root `.env` | Only for the agents' web-search skills |

### URL shortcuts

`?route=<id>` (goodmayes, mill-hill, isleworth, morden, belvedere) · `?start=<free-drive id>` · `&weather=sunny|cloudy|rain|fog|night|night-rain`
· `&voice=0` · `&mirrors=0` · `&map=0`

## Scripts

| Command | What it does |
|---|---|
| `pnpm typecheck` | `tsc --noEmit` in every package |
| `pnpm test` | Vitest: `apps/web/test` (sim core) and `apps/server/test` (relay, instructor, Nebius client, routes) |
| `pnpm build` | Production build of the web app; typecheck of the server (it runs from TS source) |
| `pnpm osm:fetch <area> [--force]` | Download an area from Overpass into `apps/web/public/osm/<area>.json` (local metres) |
| `node scripts/osm-stats.ts` | Element counts per extract, with warnings for empty or suspicious areas |
| `pnpm build:routes` | Rebuild `apps/web/src/routes/test-routes.json` from the route waypoints via OSRM |
| `pnpm build:rules` | Highway Code → embeddings at `apps/server/data/highway-code.json` (needs `NEBIUS_API_KEY`) |
| `pnpm scan-secrets [--staged]` | Scan the git index and history for leaked keys; exits 1 if any are found |
| `pnpm tunnel` | ngrok tunnel to the web app for phones off the LAN |

## Layout

```
apps/web/            React + Vite + three.js (react-three-fiber) game
  src/sim/           pure simulation, no three.js: geo, OSM roads, rasters, signals, city layout, vehicle, world,
                     traffic (IDM), sat nav, conditions (sun, weather), faults, coach, session
  src/render/        three.js parts: city, atmosphere, traffic, cabin (see render/types.ts for the contract)
  src/app/           menu, drive screen, HUD, summary
  src/phone/         phone controller page (/c/:session) and tilt maths
  src/net/           pairing and speech
  public/osm/        committed OSM extracts (9 areas)
  src/routes/        5 test routes and free-drive starts
  test/              Vitest suites
apps/server/         Fastify: /api/pair + /ws relay, /api/instructor, /api/debrief, /api/route, /api/rules/search
  data/              Highway Code embeddings
  test/              Vitest suites
packages/shared/     types shared by web and server (protocol, routes, debrief)
scripts/             data builders, OSM stats, secret scan
```

## Credits

- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, ODbL. Fetched through the Overpass API.
- Routing by [OSRM](https://project-osrm.org/) (public demo server).
- Weather from [Open-Meteo](https://open-meteo.com/) (CC BY 4.0). Sun position from the NOAA low-precision formulas.
- [The Highway Code](https://www.gov.uk/guidance/the-highway-code), © Crown copyright, used under the Open Government Licence v3.0.
- Models served by [Nebius Token Factory](https://tokenfactory.nebius.com/): Qwen3 30B-A3B Instruct, Qwen3 235B-A22B Instruct, Qwen3 Embedding 8B.
- Test routes are typical of the roads around each test centre, not official DVSA routes.
- Team: @christopherwhite06, @minthantkyaw28, @HeinHtet-Phyo, @Aryaan2303, @jai-matharu.

## Agent setup (about 5 minutes, any coding agent)

1. `git clone https://github.com/christopherwhite06/Nebius-Hack && cd Nebius-Hack`
2. `cp .env.example .env` and fill in the keys. Never commit `.env`.
   - `NEBIUS_API_KEY`: tokenfactory.nebius.com → profile → API Keys
   - `TAVILY_API_KEY`: app.tavily.com (only needed for web search)
   - Web search skills need the Tavily CLI: `uv tool install tavily-cli`, then
     `set -a; . ./.env; set +a; tvly login --api-key "$TAVILY_API_KEY"`. Don't run `tvly init` or `npx skills add tavily-ai/skills`,
     because the skills are already in the repo.
3. Open the repo in your agent:
   - **Claude Code** (`claude`): trust the folder, install the project plugins, and allow the hook when prompted.
   - **Cursor:** open the folder. It reads `AGENTS.md`, the skills in `.agents/skills/`, the hook in `.cursor/hooks.json`
     and the MCP servers in `.cursor/mcp.json`. Approve the MCP servers if asked.
   - **Codex:** reads `AGENTS.md` and `.agents/skills/`. Trust the folder, then approve the session-start hook in `/hooks`.
   - **Gemini CLI / Copilot:** they read `AGENTS.md` (Gemini through `GEMINI.md`) and `.agents/skills/`.
   - **Anything else:** point it at `AGENTS.md` (Aider: `aider --read AGENTS.md`).
4. Type **`/start`** (Codex: `$start`; other agents: *"start the session as described in AGENTS.md"*). Your agent reads where
   the team left off, syncs with git, and helps you claim a task.
5. When you stop, type **`/handoff`**.

You can switch tools mid-project, say from Claude Code to Cursor. The memory is in the repo, not in the tool.

## How the shared agent memory works

Chat history and personal agent memory never leave the laptop they're on, so the **repo** is the team's memory:

```
AGENTS.md              rules + reading order. Every agent's entry point (CLAUDE.md and GEMINI.md import it)
HANDOFF.md             live board: snapshot, unclaimed tasks, one lane per teammate, blockers
docs/PROJECT.md        the brief: idea, scope, stack, run/test commands, demo plan
docs/DECISIONS.md      append-only "why we chose X"
docs/MODEL_FAILURES.md append-only "where the model broke" (demo material for judging)
docs/sessions/         one log per agent session: done / state left in / next steps
.agents/skills/        every skill, as standard SKILL.md folders:
                         workflows: start claim sync board decision log-failure handoff
                         guides:    token-factory, nebius-* (Token Factory, fine-tuning, Sandboxes, AI Cloud), tavily-*,
                                    project-memory, demo-prep
.agents/hooks/         session-start.sh: prints the board and git status for any agent
skills-lock.json       pinned source of the third-party nebius/skills
.claude/               Claude Code adapter: settings (plugins, hook, deny rule) + skills/ symlinks into .agents/skills
.cursor/               Cursor adapter: hooks.json (session start) + mcp.json (Context7, Playwright)
.codex/                Codex adapter: hooks.json (session start)
```

**The loop:** `/start` → `/claim <task>` → build (run `/decision` and `/log-failure` as things happen) → `/handoff`.
Run `/sync` to pull teammates' work and `/board` to see the whole team at a glance.

Conflicts stay rare by design. Each person edits only their own lane in `HANDOFF.md`, session logs are separate files,
and the two append-only logs are union-merged by git (`.gitattributes`).
