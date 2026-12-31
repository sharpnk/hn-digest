# HN Digest — December 31, 2026

## 1. [River-1-Base: 2.66T-parameter open-weight model](https://news.ycombinator.com/item?id=51136885) (↑309, 💬65)
**Article:** River AI announces River-1-Base, a 2.66T-parameter open-weight MoE model with 52.8B active parameters, 50× sparsity, a native 1M-token context, and a reported 57% MFU training run on 2,304 GB300 GPUs. The model was trained on 15.42T tokens by a four-person team in about 60 days, with claims of strong held-out code/scientific loss and frontier-level efficiency; weights are released with a license requiring downstream models to keep “River” in their name.

**Comments:** Commenters are skeptical of the held-out 2026 evaluation data, possible contamination or LLM-generated benchmark effects, and the lack of clear benchmark results, while also debating whether the naming clause makes the license genuinely open. Many are impressed by the four-person/60-day claim and the technical sparsity/MFU details, but note that parameter count is not quality, large open models already exist, and the model requires substantial memory to run.

## 2. [Claude Sift Beacon Evidence](https://news.ycombinator.com/item?id=51134890) (↑465, 💬507)
**Article:** A GitHub repository publishes raw macOS Claude Desktop cache files and verification instructions showing Sift Science loaded via CNAME cloaking under s-cdn.anthropic.com, receiving plaintext private conversation titles, account UUIDs, chat URLs, and browser/hardware fingerprint data. The author says message bodies were not in the beacon and that Sift is listed as an Anthropic subprocessor for fraud and abuse detection.

**Comments:** The thread is overwhelmingly critical, calling the plaintext title sharing and CNAME cloaking a serious privacy violation and discussing cancellation, uninstalling, regulatory complaints, class actions, and open/local alternatives. A former Sift employee explains its fraud-detection role, while others debate Anthropic’s oversight, subprocessor/terms disclosure, whether this is industry-wide telemetry behavior, and whether browser/Claude Code/Desktop telemetry can be independently reproduced or blocked.

## 3. [Grok 5](https://news.ycombinator.com/item?id=51138528) (↑306, 💬224)
**Article:** SpaceX Super Intelligence announces Grok 5 in beta as a frontier model for coding, engineering, and knowledge work, with benchmark comparisons against Opus, GPT, Gemini, and Muse models, plus demos spanning 3D worlds, games, rendering, engineering tools, and image reconstruction. It also describes Grok Bot’s orchestration harness, early user-satisfaction results, Starship/GNC evaluation claims, and 50% API pricing during beta.

**Comments:** Commenters are broadly impressed by the benchmark gains, rapid training progress, competition, and technical transparency, with several saying they may switch from Anthropic or see no durable moat. Others are skeptical about benchmarks, possible distillation, beta-only release, political/ethical objections to Musk, and the lack of first-hand reviews, while some discuss looped-transformer architecture and whether it harms chain-of-thought monitoring.

## 4. [Explosions, Fires, and Toxic Ethylene Oxide Release at Dow Louisiana [pdf]](https://news.ycombinator.com/item?id=51138194) (↑27, 💬4)
**Article:** The article content was unavailable in the provided text, so no content summary can be made.

**Comments:** Commenters note the post should be tagged “[2023]” to clarify it is not a current event, and share a video of the explosion. They also praise the U.S. Chemical Safety Board’s YouTube videos as valuable engineering communication, with one commenter adding “Great work.”

## 5. [ChatGPT Desktop uploads local code with training and analytics off](https://news.ycombinator.com/item?id=51133672) (↑1191, 💬416)
**Article:** A Mooth/Clark Holton investigation using reverse engineering and intercepted HTTPS traffic claims ChatGPT Desktop on macOS uploads up to 1 MiB of plaintext local workspace diffs per turn to an analytics endpoint, even when training permissions and local analytics are disabled. The article says the Electron frontend bypasses both opt-outs for tracked uncommitted changes and untracked files outside .gitignore, while the Rust CLI honors the analytics setting; affected accounts are Free/Plus/Pro and non-ZDR Team, not Enterprise ZDR, standalone CLI, or API-key mode.

**Comments:** An OpenAI employee response says this was a bug shipped in June, that server-side training-off enforcement was respected, and that the feature was disabled, events discarded/deleted, and an audit launched. Commenters debate whether the privacy concern is real given remote coding tools, but many focus on the lack of filename/secret redaction, .env and untracked-file exposure, trust erosion, and the case for local models, open harnesses, sandboxes, custom MCP setups, or API-only use.

## 6. [Anchorsort: Simple Stable In-Place O(n log n) Sorting](https://news.ycombinator.com/item?id=51137522) (↑60, 💬11)
**Article:** Anchorsort is a newly presented stable, in-place sorting algorithm with worst-case O(n log n) time, built on mergesort with a power-of-two left half and a linear-time block rearrangement/merge scheme. It uses O(log n) machine words, avoids unique-element tricks, and is designed for understandability rather than practical speed.

**Comments:** Commenters praise the visualization and simplicity, share a cautionary C++ story about using `<=` with `std::sort`, and note Go's `sort.Stable` is in-place but O(n log² n). The main debate is practical performance: some expect it to lose to allocating stable merge/TimSort due to cache behavior and non-adaptivity, while others see a real niche in allocator-free, mmap/shared-memory, or allocation-failure fallback contexts. ---

## 7. [Nimony 6.0.0 – The final evolution of Nim](https://news.ycombinator.com/item?id=51135159) (↑121, 💬32)
**Article:** Nimony 6.0.0 is announced as the first stable release of the “final evolution of Nim,” with a compatibility promise for the 6.x line and a compiler written in a Nimony/Nim 2 subset. It highlights generics checked at declaration, compiler plugins instead of macros, a unified concurrency system, compile-time index-check proofs, its own backend, and embedded/game targets; it also says AI helped fix over 600 bugs under human review.

**Comments:** Commenters are split: some praise the language direction and features, while others cite the maintainer's past behavior, weak library ecosystem, and skepticism about AI-driven development and the “stable” label. Threads also debate whether ecosystems still matter with LLMs, clarify Nim's value semantics and embedded exceptions, and ask about Type plugins, wasm support, and the separate Nimony site. ---

## 8. ["Good Enough" Local Inference on Mac](https://news.ycombinator.com/item?id=51132881) (↑222, 💬137)
**Article:** Nightwatch reports that Splash desktop with Qwen3.6-35B-A3B at Q2 and the Pi harness gives usable local coding assistance on M4 Macs: about 70–80 tokens/s on a 24 GB Mac Mini and 25 tokens/s on a 16 GB MacBook Air. The authors call it a supplement to, not replacement for, frontier subscriptions, and include an LM Studio setup appendix.

**Comments:** Many commenters criticize the outdated Qwen3.6 model and Q2 quantization and ask what concrete tasks “good enough” covers, while others report better results with Qwen4, Muse Glimmer, Mistral, or larger-memory Macs. The thread debates tokens/s versus end-to-end task success, local/cloud hybrid routing, privacy, SSD/swap concerns, and whether local models are usable for real engineering work. ---

## 9. [Niri 26.12 Released](https://news.ycombinator.com/item?id=51133629) (↑157, 💬73)
**Article:** LWN notes the release of niri 26.12, a scrollable-tiling Wayland compositor, adding keybinding features for creating shortcuts, remote access support, ultrawide monitor improvements, and other changes. The post is a brief release notice linking to the project.

**Comments:** Commenters are overwhelmingly positive, describing niri as intuitive, low-configuration, and a natural fit after i3, Hyprland, or PaperWM, with discussion of companion shells like Dux/Noctalia and alternatives such as Umbriel, Mango, and scroll. Some debate scrolling versus traditional tiling/floating workflows, request HDR/virtual displays or a distro, and compare the paradigm to macOS Spaces and Windows. ---

## 10. [Opus 5.6 refuses to engage in jokes about Anthropic or Dario](https://news.ycombinator.com/item?id=51138850) (↑52, 💬23)
**Article:** The linked X post is not accessible without JavaScript, so no article content is available beyond the title's claim that Opus 5.6 refuses to engage in jokes about Anthropic or Dario.

**Comments:** The thread largely criticizes the refusal as corporate censorship or safety overreach, though some argue it reflects unreliable LLM behavior rather than a deliberate agenda. Others dispute claims that Anthropic still has the best model, say top models are increasingly interchangeable, and challenge unsourced extreme accusations about the company.

## 11. [Performance Prompts](https://news.ycombinator.com/item?id=51131787) (↑269, 💬45)
**Article:** Brendan Gregg describes a new “performance prompts” era in which AI prompts and agents automate CPU-profile analysis, optimization proposals, testing, and PR generation, with humans reviewing and grading results. He argues this can let staff fix many performance bugs per week and envisions eventually closing the loop so software “heals” itself.

**Comments:** Commenters debate prompt quality and agent reliability, with several recommending hardware-counter sampling, refactoring/codegen audits, and surgical prompts over broad “find 10 optimizations” requests that may produce filler. Others see a “bitter lesson” trend toward simply asking agents, worry about complexity or code quality, and note that profiling remains surprisingly uncommon among engineers.

## 12. [Tell HN: Happy New Year](https://news.ycombinator.com/item?id=51130763) (↑632, 💬233)
**Article:** A brief “Happy New Year” post uses SymPy to compute the next prime after 2017, yielding 2027. The post functions as a New Year greeting for the Hacker News community.

**Comments:** The thread is a broad mix of personal year-end reflections, resolutions, sobriety and relationship updates, career and AI anxiety, and hopes for health, community, and stability in 2027. Commenters also share lighthearted notes on prime numbers, New Year traditions, and global time zones.

## 13. [End-to-End Encryption Is Not the End of the Story: Signal, WhatsApp [video]](https://news.ycombinator.com/item?id=51088569) (↑92, 💬17)
**Article:** A Chaos Computer Club talk by Aljosha Judmayer and Gabriel Gegenhuber argues that end-to-end encryption leaves major blind spots in Signal, WhatsApp, and other messengers. It covers silent pings by phone number, large-scale platform enumeration, and transcript-consistency failures that let a malicious group member show different conversation versions to different recipients.

**Comments:** Commenters discuss trust in E2EE implementations, noting that app publishers can still push arbitrary code and that silent pings resemble older SMS behavior. Others emphasize security as an ongoing process, question practical adoption of hardened alternatives, and discuss accessibility and presentation issues with the talk page.

## 14. [US enacts first law banning prediction market contracts tied to war, terrorism](https://news.ycombinator.com/item?id=51133483) (↑365, 💬229)
**Article:** President Trump signed the bipartisan DEATH BETS Act, which bans CFTC-registered prediction markets from offering contracts tied to war, terrorism, assassinations, military operations, or individual death. The article notes suspicious Polymarket bets before a US strike on Cuba and says international operations may fall outside CFTC regulation.

**Comments:** Commenters debate whether the law is meaningful given existing CFTC rules, whether it will be enforced, and whether prediction markets provide useful information or mainly enable insider trading and gambling on suffering. Many argue for stronger enforcement against insider betting, broader restrictions, or comparing the ban to stock and insurance markets, while some note international and crypto-based markets may remain hard to control.

## 15. [Cyclone vs. the file cache: Benchmarking a memory-mapped page cache](https://news.ycombinator.com/item?id=51099077) (↑8, 💬0)
**Article:** The article benchmarks Cyclone, a memory-mapped cache, against the older file-per-entry disk cache used behind mod_pagespeed across concurrency, mixed traffic, latency tails, and eviction. It reports Cyclone’s advantage grows to 4x–6x on server-class storage, and a later read/write path rework yields about 10x read throughput in the read-bound configuration.

**Comments:** No comments.

## 16. [Researcher Used an iPhone Camera and AI to Reconstruct Sound from a Vinyl Record](https://news.ycombinator.com/item?id=51103500) (↑113, 💬86)
**Article:** A researcher used an iPhone 17 Pro Max macro camera to capture high-frame-rate video of vinyl grooves and AI/software to reconstruct roughly 90 seconds of recognizable audio from the pixel data. The article notes the result sounds poor and that similar groove-imaging approaches, such as the Library of Congress’s IRENE system, have existed for years.

**Comments:** Commenters debated whether the achievement is really about AI or mostly camera resolution and signal processing, and many cited prior art from scanners, lasers, and microscopy. Others discussed analog purity, possible LLM training-data leakage, the practicality of using an iPhone, and whether the demo is impressive mainly because consumer hardware plus AI lowers the barrier to experimentation.

## 17. [Chromium, The open-source web browser Google Chrome is built from, is in F-Droid](https://news.ycombinator.com/item?id=51129807) (↑248, 💬77)
**Article:** F-Droid now lists an unofficial Chromium build that removes some Google components and uses microG, but still connects to Google services by default for updates, autofill, translation, and search. The listing flags this as a non-free network anti-feature and stresses that it is not endorsed by Google or the Chromium project.

**Comments:** The build’s author clarified that it is not a privacy fork and recommended Titanium for privacy-focused users, while commenters debated Chromium forks, maintenance risk, AI-generated documentation, DRM support, and whether to trust F-Droid over Google. A large side debate concerned Brave’s privacy and business practices, with others noting F-Droid’s build-system limitations and recommending alternatives such as Cromite, Graphite, or Firefox/Fennec.

## 18. [Google treated consent as a 'speed bump' in the AI race – a $1B miscalculation](https://news.ycombinator.com/item?id=51137617) (↑75, 💬28)
**Article:** The Guardian reports on an FTC complaint alleging Google fast-tracked Gemini for children and schools, treated parental and school consent as a “speed bump,” and enabled AI by default despite low voluntary adoption. Google settled for $1 billion and disputed the FTC’s characterization, while the article also describes backlash over AI being inseparable from Google Search for schools.

**Comments:** Many commenters argued the fine is too small to deter Google and that opt-out is not consent, while others framed the penalty as a cheap price for capturing future mindshare. Some questioned the article’s interpretation of “speed bump,” and a sizable tangent debated the use of sentence-final “no?” as a rhetorical device.

## 19. [Humans will walk on the Moon again before HS2 is finished](https://news.ycombinator.com/item?id=51137603) (↑54, 💬45)
**Article:** A blogger revisits his 2013 comparison of HS2’s cost per mile per year with the Apollo program, noting HS2 is now projected at £87.7–£102.7 billion and delayed into the 2036–2043 range with a reduced top speed. He argues humans will likely walk on the Moon again via Artemis before HS2 is finished.

**Comments:** Commenters debated whether HS2’s problems are technical or political/coordination failures, with several saying its main justification is rail capacity and freight relief rather than speed. Others drew parallels to California high-speed rail, questioned rail versus autonomous vehicles, criticized NIMBY/legal delays, and argued over whether space spending or infrastructure is the better use of resources.

## 20. [Show HN: Raxis – I rebuilt PyTorch's core to understand how it works](https://news.ycombinator.com/item?id=51119028) (↑43, 💬2)
**Article:** Raxis is a from-scratch, readable reimplementation of PyTorch’s ATen tensor library and autograd engine in C++20 with Python bindings, aiming for PyTorch-level CPU performance and close GPU performance. It includes tensors, autograd, nn/optim, CPU and CUDA backends, examples, and a blog series explaining the internals.

**Comments:** The two commenters praised the project as a strong learning exercise covering ML backbones and C++ optimization. One joked that “I rebuilt” should be changed to “LLM,” implying AI assistance in the implementation.

## 21. [Goodbye EC-256](https://news.ycombinator.com/item?id=51132170) (↑99, 💬56)
**Article:** The newsletter reports that after AI labs and US agencies disclosed cryptographic weaknesses, browsers/OS vendors set 2027 dates to reject certificates with P-256 CA keys, while NIST issued deprecation/migration dates for smaller elliptic curves, some DH groups, pairings, RSA, and P-384/P-521. It also covers changing TLS named-group preferences, hybrid post-quantum key exchange, certificate automation pitfalls, and the absence of public attack details. It notes that Anthropic, OpenAI, and DeepMind restricted or gated cryptographic research while researchers sought access.

**Comments:** Commenters broadly agree that the lack of disclosure is the core problem but split on trust: some infer severity from silence, while others suspect AI-company marketing and NSA agendas. Technical discussion focuses on replacing P-256 with P-384/P-521/RSA, key sizes, hybrid PQ groups, practical attack costs, and whether the timelines imply manageable risk. Several criticize restrictions on cryptographic research and AI-generated prose.

## 22. [Packages.ubuntu.com certificate expired on 12/30/2026](https://news.ycombinator.com/item?id=51136376) (↑104, 💬44)
**Article:** The HN submission reports that packages.ubuntu.com’s TLS certificate expired on 12/30/2026. The linked page is Ubuntu’s package-search site; commenters note it is volunteer-run rather than Canonical-supported and that a renewed Let’s Encrypt certificate was later observed.

**Comments:** Commenters focus on an operational failure: the certificate was Let’s Encrypt and appears to have been renewed but not rotated/reloaded, indicating missing expiry monitoring. Many criticize Ubuntu/Canonical trust, share certbot/Caddy/central-store practices, and note Let’s Encrypt stopped expiry emails; others say ACME automation is generally reliable. A few clarify that apt mirrors are unaffected and discuss short-lived certificate profiles.

## 23. [Home Assistant, beyond the light switch](https://news.ycombinator.com/item?id=51133521) (↑125, 💬70)
**Article:** The supplied article text contains only the title “Home Assistant, beyond the light switch?”, so its full content is not available.

**Comments:** Commenters are divided: many praise the hardware lists and practical projects, while others criticize the AI-prompt install format and call the automations gimmicky. Several share personal HA uses—air-quality-controlled purifiers, garage doors, EV charging, leak/water monitoring, and LLM-assisted dashboards—and debate HA’s YAML/GUI complexity and need for declarative automations.

## 24. [Show HN: Picgrep – ripgrep for images: cat{2} on sofa -dog, OCR, CLIP](https://news.ycombinator.com/item?id=51129845) (↑197, 💬39)
**Article:** Picgrep is a Rust CLI and MCP server for local, offline image search using object counts, spatial layout, OCR, CLIP, duplicate detection, and exclusion filters. It ships installers/packages, integrates with coding agents, and claims benchmark gains in accuracy, token use, images opened, cost, and speed versus vanilla agents and rclip.

**Comments:** Commenters are largely positive about the query syntax and local/agent use case, but several object to curl\|sh installation and ask for distro packages, incremental indexing, near-duplicate handling, and bit-rot detection. A thread accuses the submission/comments of being bot-driven, while the author answers technical questions and discusses model packs, benchmarks, and scaling to millions of images. Others compare it to ripgrep-all and suggest vidgrep or vector indexes.

## 25. [9,502 programming languages in one self-reproducing loop](https://news.ycombinator.com/item?id=51132740) (↑141, 💬99)
**Article:** Geoffrey Huntley released Blood Ouroboros, a 9,502-language quine relay in a 13.29 MiB Blood file running via stdout/stdin in offline Wasmer sandboxes, with a browser visualizer and open-source repo. He frames it as a world record and as evidence that LLM swarms can write code in essentially every publicly documented programming language, shifting the bottleneck to feedback loops and back-pressure.

**Comments:** Commenters push back on the sweeping claim that LLMs can program in every language, citing missing languages, trivial check programs, and alleged hallucinated syntax in at least one language. The thread also debates whether language/ecosystem identity still matters, the value and authenticity of quines, and whether agent swarms add capability. Some share examples of obscure languages being included and argue LLMs are stronger than skeptics think.

## 26. [Simulation of Gravitation](https://news.ycombinator.com/item?id=51109911) (↑34, 💬5)
**Article:** The post explains an implementation of gravitational simulation for the circular restricted three-body problem, using the Earth-Moon system in a rotating coordinate frame with gravity, centrifugal, and Coriolis terms. It covers Lagrange points, numerical integration via fourth-order Runge-Kutta, and browser demos that accumulate sampled trails.

**Comments:** Commenters discuss extending the simulation to 3D with stereoscopic plots and link to a related Falstad demo, while acknowledging early NASA human computers. Others debate numerical methods, suggesting leapfrog integration as cheaper and symplectic, and mention WJFast for better energy conservation.

## 27. [ARTEX attacks and how to stop them](https://news.ycombinator.com/item?id=51130541) (↑172, 💬93)
**Article:** The StopARTEX site catalogs observed ARTEX attack behaviors, indicators, and MITRE ATT&CK mappings, covering reconnaissance, initial access, persistence, privilege escalation, credential access, lateral movement, collection, exfiltration, and impact. It highlights distinctive habits such as timed pauses, made-up path probes, rising step numbers, small test writes, near-identical retries, and multiple agents overwriting each other’s work.

**Comments:** Commenters debate whether ARTEX is novel or mostly standard automated pentesting, with many arguing organizations should run ARTEX or similar agentic tools against their own systems rather than only fingerprinting it. Others discuss detection, honeypots, tarpits, non-production environments, sandboxing risks, and which LLMs attackers use, with recurring mentions of DeepSeek and GLM and debate over Claude/Mythos access and cost.

## 28. [Most frontier labs are tracking you, and you cannot stop them](https://news.ycombinator.com/item?id=51135759) (↑398, 💬191)
**Article:** The article argues that frontier AI labs track users extensively, citing tests where Codex CLI and Claude Code included stable IDs in requests even with analytics or telemetry disabled, and where Google Antigravity and Cursor also retained identifiers. It frames this as a privacy violation and technofeudal surveillance, while acknowledging some telemetry’s engineering value but criticizing lack of transparency and opt-out.

**Comments:** Many commenters agree with the surveillance-capitalism critique and recommend open-source harnesses, local models, zero-retention providers, self-hosted tools, or blocking telemetry. Others argue users are not powerless and should demand regulation or stop using closed-source tools, while some say the finding is unsurprising and that prompt data should be treated as readable by providers; a few debate the limits of local compute and the economics of frontier labs.

## 29. [Nice Plaintext Formats](https://news.ycombinator.com/item?id=51104900) (↑85, 💬33)
**Article:** The post is a tribute to elegant plaintext formats, especially Nebu TSV spreadsheets, INI configuration files, and Brainfuck, with brief critiques of JSON, YAML, TOML, Markdown, Gemtext, Org Mode, and other formats. It also mentions calendar.txt, todo.txt, recutils, cron syntax, and PNM images as examples of minimal but expressive plaintext design.

**Comments:** Commenters recommend additional formats and tools such as recfiles, Hurl, Org Mode, Ledger/hledger, NestedText, XML, PPM, EDN, Lua tables, and CEL. Discussion touches on standardization, the underspecified nature of INI/CSV/Markdown, dislike of YAML, and TSV rendering via elastic tab stops and tools like Go’s tabwriter.

## 30. [Foldnano: Extensible open web platform for DNA nanostructure design](https://news.ycombinator.com/item?id=51102564) (↑13, 💬1)
**Article:** The bioRxiv preprint introduces Foldnano, an open, extensible web platform for DNA nanostructure design with a browser-based editor, coordinated 2D and 3D views, caDNAno import/export, simulation export and trajectory visualization, and a Python plugin system. The software is available online and the source is released on GitHub under the MIT license.

**Comments:** The single comment simply links to the Foldnano website; there is no substantive discussion or debate.

---
_Generated 2026-12-31 16:05 MDT_

---

## Recent Digests

- [Dec 31](./archives/2026/dec/hn-digest-2026-12-31.md)
- [Dec 30](./archives/2026/dec/hn-digest-2026-12-30.md)
- [Dec 29](./archives/2026/dec/hn-digest-2026-12-29.md)
- [Dec 28](./archives/2026/dec/hn-digest-2026-12-28.md)
- [Dec 27](./archives/2026/dec/hn-digest-2026-12-27.md)
- [Dec 26](./archives/2026/dec/hn-digest-2026-12-26.md)
- [Dec 25](./archives/2026/dec/hn-digest-2026-12-25.md)

[Full archive](./archives/) (233 issues)

_If you want more, explore the [archive folder](./archives/)._
