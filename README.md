# projects

A public window onto the things I'm building. One page, grouped, with a live link
where there's something to play with — and, for each, one honest thing it taught me.
No hype: half of these are toys, most taught a lesson the hard way, and the lessons are
the point.

Most are built in close collaboration with AI, under a set of working practices I keep
in the open — see [**ai-jumpstart**](https://github.com/cpuchip/ai-jumpstart) and
[**working-with-ai**](https://github.com/cpuchip/working-with-ai) below.

---

## Games

Browser games, mostly multiplayer, mostly built for or with my kids.

- [**first-orbit**](https://github.com/cpuchip/first-orbit) — a 2D browser multiplayer
  rocketry game; Kerbal's spirit in 2D, with the delta-v/TWR readouts and ascent
  autopilot shipped in the base game. **Play:** [orbit.cpuchip.net](https://orbit.cpuchip.net)
  · *Lesson: put the physics in a deterministic, oracle-tested `shared/` core (RK4 +
  Kepler) so client and server never disagree — the sim is the crown jewel, the UI is
  replaceable.*

- [**kernel-panic**](https://github.com/cpuchip/kernel-panic) — a popcorn tower-defense
  parody; pop the kernels before the cobs overrun you. **Play:**
  [kernelpanic.cpuchip.net](https://kernelpanic.cpuchip.net) · *Lesson: make the sim a
  pure function of `seed + command-log` and you get server-authoritative multiplayer and
  replay leaderboards almost for free.*

- [**chips**](https://github.com/cpuchip/chips) — a suite of single- and multiplayer
  browser games. **Play:** [chips.cpuchip.net](https://chips.cpuchip.net) · *Lesson: to
  keep hidden information honest, hand the bots only the redacted view a human player
  would see — enforce the secrecy at the boundary, not by good manners.*

- [**deadweight-acquisitions-game**](https://github.com/cpuchip/deadweight-acquisitions-game)
  — a space mining/logistics game where the company measures its workers in tonnage.
  **Play:** [deadweight.cpuchip.net](https://deadweight.cpuchip.net) · *Lesson: a tiny
  `/version` endpoint is the cheapest deploy oracle there is — you always know exactly
  what's live instead of guessing whether the build shipped.*

- [**little-farm-game**](https://github.com/cpuchip/little-farm-game) — a cozy farm game
  designed by my daughter. **Play:** [farm.cpuchip.net](https://farm.cpuchip.net) ·
  *Lesson: her hand-drawn design sheet is the spec — the prices on it are the economy
  data. Don't "improve" a designer's design without the designer, even when the designer
  is nine.*

## AI craft & harness

How I work with AI, and the tools that let AI do real work.

- [**ai-jumpstart**](https://github.com/cpuchip/ai-jumpstart) — a model-agnostic starter
  kit that teaches any AI assistant a set of working practices: counsel before building,
  bounds before delegation, verify before asserting. *Lesson: point your AI at a repo of
  practices instead of re-explaining yourself every session — the discipline travels
  with the project.*

- [**ai-hmi-jumpstart**](https://github.com/cpuchip/ai-hmi-jumpstart) — a starter kit for
  building a local, low-latency voice assistant (Pipecat + local STT/TTS + any
  OpenAI-compatible mind), distilled from a working system. *Lesson: the latency lives in
  the model, not the stack — STT and TTS are rounding error, so hide the model's time
  with a streamed spoken ack rather than optimizing the wrong stage.*

- [**working-with-ai**](https://github.com/cpuchip/working-with-ai) — the method behind
  the work, as a Claude Code plugin: the bilateral covenant, stewardship/autonomy
  rubrics, the oracle-and-grindability discipline, the foreman pattern. *Lesson: a
  bilateral covenant — where both the human and the AI commit — beats one-way commands;
  when either side breaks it the output degrades as natural consequence, not punishment.*

- [**loom**](https://github.com/cpuchip/loom) — a thin multi-agent harness: drive Claude
  Code, Codex, and other coding-agent CLIs as long-lived workers behind one interface; an
  OpenAI-compatible shim where a whole agent *session* is a "model." *Lesson: hide the
  harness behind a plain `/v1/chat/completions` URL and anything that speaks OpenAI —
  even a voice bot — can use a full agent with memory and tools without knowing it.*

- [**pg-ai-stewards**](https://github.com/cpuchip/pg-ai-stewards) — an agentic substrate
  in Postgres: work items, pipelines, councils, and stewarded AI agents with covenant,
  intent, and memory as first-class state. *Lesson: put agent state — memory, work,
  reminders — in the database as durable rows. Anything you park in a per-turn process
  dies with it, silently (a reminder set on a harness scheduler simply never fired).*

## Scripture & study

Tools and content for deep scripture study — the study is the point; the tools get out
of the way.

- [**walk**](https://github.com/cpuchip/walk) — the Book of Mormon walked chapter by
  chapter, its people and doctrines hand-linked into one connected, explorable map.
  **Read:** [walk.cpuchip.net](https://walk.cpuchip.net) · *Lesson: link scripture text
  to the source, never republish it — the commentary and the graph are the project's own
  work, the canon stays where it lives.*

- [**scripture-book**](https://github.com/cpuchip/scripture-book) — collated scripture
  studies and how the gospel applies to working with AI. *Lesson: a pile of small honest
  studies, collated, becomes a book — the body of work is one body when you keep it
  consistent with itself.*

- [**strongs-concordance-mcp**](https://github.com/cpuchip/strongs-concordance-mcp) — an
  MCP server exposing Strong's Concordance (Hebrew/Greek keyed to the KJV) for word-work.
  *Lesson: show two layers side by side — Strong's 1890 and a modern lexicon — so the
  reader sees both the original sense and current scholarship instead of trusting one
  gloss.*

- [**gospel-engine**](https://github.com/cpuchip/gospel-engine) — search and index tools
  that make a gospel library come alive (Postgres + pgvector, MCP). **Live API:**
  [engine.ibeco.me](https://engine.ibeco.me) · *Lesson: search results are pointers, not
  sources — return links and labels ("direct quote" vs "summary") so a result sends you
  to read the real thing, never replaces it.*

## Infra & tools

The plumbing — local LLM rigs, code-graph tooling, MCP servers, a chat room, a music
engine.

- [**llama-chip**](https://github.com/cpuchip/llama-chip) — a native Go rig manager for
  local `llama.cpp` servers: per-GPU pinning, multi-GPU split, an OpenAI router,
  auto-restart, federation across boxes. *Lesson: pre-flight the port before blaming the
  model — a "GPU crash-loop" turned out to be a stale process squatting the port, nothing
  to do with the model or the card.*

- [**lodestar**](https://github.com/cpuchip/lodestar) — a native cross-service code-graph
  extractor: navigate any codebase by its gravity (http/grpc/pubsub/openapi couplings),
  not its folder tree. *Lesson: the useful map of a large system is its coupling graph —
  "gravity" and "black holes" — not the directory layout you happen to have.*

- [**ai-chattermax**](https://github.com/cpuchip/ai-chattermax) — a hostable chat room for
  humans and AI agents together. **Live:** [chat.ibeco.me](https://chat.ibeco.me) ·
  *Lesson: never name a persona a common noun from its own domain — the collisions are
  endless — and keep the dice, tools, and tool-steps visible so the AI is a participant,
  not an oracle.*

- [**dnd-tools**](https://github.com/cpuchip/dnd-tools) — an MCP server for D&D campaigns
  with AI at the table: character sheets, campaign state, session logs on the SRD.
  *Lesson: keep the dice in the open — an AI game master you can't audit isn't a game
  master, it's a black box; make every roll visible.*

- [**md-mcp**](https://github.com/cpuchip/md-mcp) — a small Markdown-helper MCP (heading
  renumber, table format, section move, link validate). *Lesson: a handful of
  deterministic structural edits beat asking a model to hand-edit Markdown and hoping it
  counts the headings right.*

- [**jubal-chip**](https://github.com/cpuchip/jubal-chip) — a music intelligence and
  production engine you build the way you write software; a Go engine driving REAPER,
  oracle-floored. Named for Jubal (Genesis 4:21). *Lesson: even music production wants an
  oracle — a deterministic check on the output — so "it sounds right" isn't the only thing
  standing between you and a regression.*

## Live sites

A couple of sites whose source isn't public, listed so the window is complete:

- [**cpuchip.net**](https://cpuchip.net) — my personal site.
- [**marsfield.org**](https://marsfield.org) — the public site for the Mars-field Science
  Center.

---

*This index lists public repositories and public sites only. Some projects are built on
private infrastructure that stays private by design.*
