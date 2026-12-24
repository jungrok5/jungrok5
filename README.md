## Jeongrok Oh · 오정록

**Technical Director · MMO Server Architect** — 20 years building game servers (since 2007), at NCSOFT since 2016.

I build MMO server frameworks from scratch — networking, lock-free concurrency, navigation, server-side
physics and virtual-actor distributed systems — and I optimize across the whole stack: server, client and
database. I prefer leading technology hands-on to leading it through management.

📄 **[Resume (English)](https://jungrok5.github.io/resume/en/)** · **[이력서 (한국어 · 전문)](https://jungrok5.github.io/resume/)** · **[3D interactive](https://jungrok5.github.io/resume/interactive.html)**
🎬 **[skills.num2323.com](https://skills.num2323.com/en/)**: films, animation and interactive pages made in code  
💼 [LinkedIn](https://www.linkedin.com/in/jungrok5) · ✉️ jungrok5@gmail.com

---

### Selected results — all measured

| | |
|---|---|
| **13M packets/sec** | 1,000-player single-view combat, scaled to 2,000 vs 2,000 · traffic −36% — *NCDP 2019 Grand Prize* |
| **50M props** | full-tick in one space with 2,000 concurrent builders (UE5) |
| **20,967 → 503** | draw calls, with FPS 16.5 → 47.4 (instancing + physics chunking) |
| **240K req/sec** | gRPC load-test ceiling · 50K TPS on EntityFramework |
| **1,000+ cursors** | synchronized in a single browser space, conflict-free |
| **2,000 → 8,000** | stable concurrent users, 3-month optimization assignment |

### skills: films and moving pictures, made in code

<a href="https://skills.num2323.com/en/works/mixed-style-film/"><img src="https://skills.num2323.com/covers/mixed-style-film.jpg" width="32%" alt="LIGHTS OUT: Forty-seven street lamps go dark. Every witness remembers it differently"></a>
<a href="https://skills.num2323.com/en/works/dragon-realm/"><img src="https://skills.num2323.com/covers/dragon-realm.jpg" width="32%" alt="The Azure Dragon: A river serpent wins the pearl and becomes the azure dragon"></a>
<a href="https://skills.num2323.com/en/works/anime-scenery-render/"><img src="https://skills.num2323.com/covers/anime-scenery-render.jpg" width="32%" alt="The Bus Stop on the Hill: Wind passes a bus stop at the top of the road"></a>
<br>
<a href="https://skills.num2323.com/en/works/ink-summoning/"><img src="https://skills.num2323.com/covers/ink-summoning.jpg" width="32%" alt="Dragon and Tiger: Strokes left in the air by a huge brush become a tiger and a dragon"></a>
<a href="https://skills.num2323.com/en/works/pixel-diorama/"><img src="https://skills.num2323.com/covers/pixel-diorama.jpg" width="32%" alt="Halloween Rain: A cottage on a floating island, on a rainy night"></a>
<a href="https://skills.num2323.com/en/works/pop-up-textbook/"><img src="https://skills.num2323.com/covers/pop-up-textbook.jpg" width="32%" alt="A Science Book on the Desk: Turn the page and circuits and moons pop up"></a>

**[▶ See the works](https://skills.num2323.com/en/)** · [한국어](https://skills.num2323.com/)

112 works made with my own Claude Code skills: films, animation, paintings, pixel art, explainers, and web pages you can
pull apart. Open one to watch it or try it on the page. New skills are added as they are finished.

### machine-wilds: a 3D world you can walk through in the browser

[![machine-wilds: a giant walking machine against the low sun, with the player's walker at its feet](https://raw.githubusercontent.com/jungrok5/machine-wilds/main/docs/og.jpg)](https://wilds.num2323.com/)

**[▶ Play it](https://wilds.num2323.com/)** · [Watch the film (2 min 47 s)](https://wilds.num2323.com/?film=1) · [Source](https://github.com/jungrok5/machine-wilds)

A deferred renderer on WebGPU, with a WebGL 2 fallback, and giant machines assembled from code. Two habits come from
server work. A patrolling machine's pose is a pure function of the world clock, so any frame can be recomputed. Nothing
is rendered until every machine passes 27 automated limits (planted feet slip 0.00 mm, against a 4 mm limit).

### Working with AI agents

Since May 2026 I have built personal projects with Claude Code. I decide what to build, set the rules and the
automated checks, and accept or reject the result. The agents write most of the code. These repositories hold the method:

| Project | What it is | Notable |
|---|---|---|
| [**motion-skills**](https://skills.num2323.com/en/) 🔒 | Claude Code skills that make films, 3D worlds and interactive pages in code | **119 skills** since October 2026: Canvas and three.js films, walkable worlds, and web pages drawn by WebGL whose text stays selectable. machine-wilds started here |
| [**ai-code-collaboration-best-practices**](https://github.com/jungrok5/ai-code-collaboration-best-practices) | GitHub template for teams that work with AI agents | Claude Code, Copilot, Cursor, Codex and Gemini read one set of rules and pass the same checks before `main`; a person approves every merge · [guide](https://jungrok5.github.io/ai-code-collaboration-best-practices/) |
| [**ai-design**](https://github.com/jungrok5/ai-design) | Claude Code plugin that checks AI-written text and UI after each edit | Rules measured on paired AI and human documents, false positives published · [page](https://jungrok5.github.io/ai-design/) |
| [**x-eo**](https://github.com/jungrok5/x-eo) | Claude Code plugin that audits, fixes and verifies a site for search and AI answers | Labels every finding by the strength of its evidence · [page](https://jungrok5.github.io/x-eo/) |

### Servers and networking

| Project | What it is | Notable |
|---|---|---|
| [**Game Lag White Paper**](https://jungrok5.github.io/mmo-lag-anatomy/en/) | 228 causes of online game lag, from the player's screen to the server database | 28 interactive experiments, 12 languages · [source](https://github.com/jungrok5/mmo-lag-anatomy) |
| [**mmo-server-explained**](https://jungrok5.github.io/mmo-server-explained/) | 12 MMO server and network topics as short films drawn in code (Korean) | Ticks, broadcast, TCP retransmission; each with a written explanation and a glossary · [source](https://github.com/jungrok5/mmo-server-explained) |
| [**Cat Plaza**](https://moolcot.com/) 🔒 | Browser plaza where everyone dances together on the hour | **10,484 concurrent connections** in a bot load test on one 2-core server, CPU at 50–60% |

### More projects

| Project | What it is | Notable |
|---|---|---|
| **Hellfarm** 🔒 | Hack-and-slash action game (Godot · C#) | **128M entities simulated concurrently**; dense-horde O(n²) cut from 2,500 ms to 38 ms per frame |
| **ZeroLlama** 🔒 | Agentic coding client for local models (TypeScript · llama.cpp) | Runs a **35B-class model on 8 GB VRAM** by offloading MoE experts to CPU RAM |
| [**one-scroll-bible**](https://github.com/jungrok5/one-scroll-bible) | The Bible as one scroll, **200+ languages** | Live at [one-scroll-bible.com](https://one-scroll-bible.com/), with a [14-minute film](https://one-scroll-bible.com/film/) drawn in code by the browser |
| [**Air Strings**](https://strings.num2323.com/) | Instrument played in the air in front of a phone camera | Hand tracking stays on the device, nothing to install · [source](https://github.com/jungrok5/air-strings) |
| [**HEADCRASH**](https://jungrok5.github.io/headcrash-public/) | Arena action game for a contest with a 1.44 MB limit | The whole game is one 927,744-byte executable |
| [**zerollama-dashboard**](https://github.com/jungrok5/zerollama-dashboard) | Live monitor for llama.cpp servers in a single HTML file | [Demo](https://jungrok5.github.io/zerollama-dashboard/?demo=1) runs without a server |
| [**ondevice-imagen**](https://github.com/jungrok5/ondevice-imagen) | On-device image generation (Kotlin · ONNX Runtime) | Stable Diffusion inference pipeline implemented natively for Android |
| [**thesauros**](https://github.com/jungrok5/thesauros) | Equity buy-timing analysis and alerting | Production: collection → analysis → backtest → alerts, with rule-based decisions and no LLM calls |

### Stack

`C++ 11–20` `C#` `TypeScript` `Python` `Lua` `GDScript` `Kotlin`
`Orleans` `gRPC/TCP` `IOCP` `ASP.NET` `Node.js` `sharding`
`MSSQL` `Redis/Garnet` `MongoDB` `EntityFramework`
`Unreal Engine 3/4/5` `Unity3D` `Godot` `Recast/Detour` `voxel navmesh`
`WebGPU` `WebGL 2` `three.js` `GLSL/WGSL`
`Claude Code skills & plugins` `MCP (own implementation)` `llama.cpp` `ONNX Runtime`

<sub>🔒 = private repository</sub>
