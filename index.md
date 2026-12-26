# HN Digest — December 25, 2026

## 1. [Freenet 1.0](https://news.ycombinator.com/item?id=51052051) (↑418, 💬143)
**Article:** Ian Clarke announces Freenet 1.0 (dated December 25, 2026), a decentralized replacement for the web where applications run without servers, with capacity scaling as more users run nodes. The post highlights existing apps (group chat River, forums, games, encrypted file transfer) and 180+ sites in the Atlas directory, and commits to backwards compatibility for deployed applications while acknowledging the network remains experimental.

**Comments:** Much of the thread is spent clarifying that this is the former "Locutus" project and not the original Freenet (now "Hyphanet"), with a vocal dispute over the 2023 renaming, reallocation of funding, and the new project dropping anonymity as a design goal — Clarke responds that anonymity is now treated as a service apps can build on top. Other debates cover whether the design can avoid free-riding, comparisons to Tor, Nostr, ATProto and Dat, WebAssembly's fragmented ABIs, objections to the `curl | sh` install instructions, and recurring concerns that anonymous/unremovable content platforms inevitably host illegal material.

## 2. [I Built a Ruby Compiler](https://news.ycombinator.com/item?id=51053272) (↑48, 💬38)
**Article:** Tim Morgan recounts developing Natalie, an ahead-of-time Ruby compiler started in 2019 in C++ with ~50 contributors, and describes the 2026 "Claudepocalypse" that briefly killed his motivation before he used Codex/GPT-6 to rewrite it in Rust. The rewrite fixed correctness and performance issues and now loads RubyGems, Bundler, Rack, Sinatra, Nokogiri and more; benchmarks show faster startup and real OS threads without a GIL, though one recursive fib case regressed.

**Comments:** A debate dominates over whether "I built a Ruby compiler" is honest when an LLM did the Rust rewrite, with defenders arguing the author's prior C++ work and architectural judgment count and critics calling it prompting. Other comments request comparison benchmarks (TruffleRuby, CRuby, Crystal, Spinel), note that the prime-counting benchmark is algorithmically slow, and question whether the author can judge idiomatic Rust or spot subtle translation errors.

## 3. [/visualize (open-source skill to visualize anything)](https://news.ycombinator.com/item?id=51053961) (↑28, 💬2)
**Article:** Visualize is an open-source agent skill for Claude Code, Codex and Antigravity that turns a one-line question into an interactive explainer: a tested simulation model, a 3D cutaway or 2D "rails" scene, 5–7 narrated steps with offline TTS, and live readouts, all in one standalone HTML file. A headless Chrome check plus two independent AI reviewers (physics/concept and visual design) must pass before a lesson is marked reviewed; a sample black hole lesson took about 13.5 minutes and ~$8.30.

**Comments:** Only two comments — one praising the project, and the author explaining his motivation (text explanations alone weren't enough; he wanted to move parts and see what happens) while noting a V5 beta with talking models, what-if chains, side-by-side comparisons, and feedback, and inviting reports of incorrect explanations.

## 4. [Inference Cooperative](https://news.ycombinator.com/item?id=51050669) (↑224, 💬88)
**Article:** Inference Cooperative is a member-governed project offering AI chat and API access through shared infrastructure, funded by sliding-scale member dues ($5–20) that all grant the same allowance, with no markup on token costs. It is fiscally sponsored by Metagov, runs on Open Collective, uses a federated Matrix server for community, and documents its governance charter, data-handling practices, and working groups.

**Comments:** Commenters question whether a co-op that merely resells inference from three external providers is really user-empowered, prompting the founder to describe co-ops as trusted intermediaries and to point to a Compute Working Group pursuing owned infrastructure. Other threads cover demand for pay-per-use and crypto payments, the founder admitting docs were largely AI-generated (prompting a critique that the landing page is vague and "claudish"), EU AI Act watermarking and labeling obligations, and extensive skepticism about distributed peer-hosted inference due to cheating, privacy, and weak economics.

## 5. [Astronauts conduct Christmas Eve spacewalk to repair ISS](https://news.ycombinator.com/item?id=51052363) (↑49, 💬0)
**Article:** The item links to a Space.com article reporting that astronauts performed a Christmas Eve spacewalk to repair the ISS cooling system, but the repair was reportedly thwarted by a stuck fluid line.

**Comments:** No comments.

## 6. [Post-Millennium Problem 1](https://news.ycombinator.com/item?id=51049767) (↑39, 💬5)
**Article:** The post proposes a new “post-millennium” problem combining Langlands reciprocity with a Grand Riemann Hypothesis, framing the original Riemann Hypothesis as only the simplest case in a broader family of L-functions. It sketches motives, automorphic representations, and recent claimed Lean-checked progress, while noting those proofs are unrefereed.

**Comments:** Commenters welcomed the accessible explanation and the idea that RH is a beginning rather than an endpoint. Several expressed renewed interest in related mathematics and suggested LLMs may finally be catching up to Grothendieck’s program, while one asked why these problems matter and another asked whether the new hypothesis is harder than RH.

## 7. [World's largest telescope dome perform its first half-turn](https://news.ycombinator.com/item?id=51051998) (↑24, 💬0)
**Article:** The Extremely Large Telescope’s 6,000-metric-ton dome completed its first 180-degree rotation, taking about 100 minutes at 0.03 degrees per second during testing. The dome sits on 36 trolleys and will eventually perform the same turn in roughly 90 seconds; the telescope is expected to become fully operational in 2029.

**Comments:** No comments.

## 8. [Challenging projects every programmer should try (2019)](https://news.ycombinator.com/item?id=51052301) (↑82, 💬34)
**Article:** Austin Z. Henley lists challenging side projects for programmers: a text editor, Space Invaders, a Tiny BASIC compiler, a mini OS, a spreadsheet, and a console emulator, explaining the data structures and design concepts each teaches. The post emphasizes finishing a small version and learning from hidden complexity such as cursor behavior, undo/redo, and dependency ordering.

**Comments:** Much of the thread debates how AI changes the resume value of hobby projects, with some saying proof-of-work projects still help while others argue open-source contributions or novel problem-solving now matter more. Commenters also share specific projects and advice, including CPU emulators and test ROMs, avoiding parsing via Lisp/Forth or combinators, spreadsheet and compiler work, and the importance of scoping tiny versions and actually finishing them.

## 9. [Daedlock/hyperbox: Hyper fast email client. Linux, macOS and Windows](https://news.ycombinator.com/item?id=51053511) (↑28, 💬5)
**Article:** Hyperbox is a Rust/Qt email client for Linux, macOS, and Windows that advertises local-first IMAP/JMAP/Gmail/Outlook/Proton support, fast search, calendar and booking features, GPU-rendered HTML mail, and a built-in MCP server for AI agents. The README provides install methods, build instructions, privacy claims, and a comparison emphasizing that it does not embed a browser engine.

**Comments:** Commenters see LLM-assisted development as producing a wave of improved open-source Linux desktop apps and say they may try Hyperbox over Apple Mail or Thunderbird. Others ask about scriptable text configuration for home-manager, complain about complicated installation paths, and question what “No browser inside” means if HTML is still rendered.

## 10. [Show HN: Rogue – Edit open-weight language models without using a refusal vector](https://news.ycombinator.com/item?id=51051890) (↑44, 💬6)
**Article:** Rogue is a tool for removing refusal behavior from open-weight LLMs by rotating MLP neurons—specifically applying Givens rotations to columns of `down_proj` without a refusal vector, fine-tuning, or gradients. It reports benchmarks on Qwen4 and Gemma 4 models against Heretic and stock models, with caveats about judge-based refusal measurement, accuracy drift, and unverified weight matching.

**Comments:** Commenters ask whether rotation avoids the “opposite answer” problem and whether it has been tested on smaller dense 7B–8B models. A subthread disputes whether the README contains general benchmarks, with replies pointing to MMLU-Pro and MATH-500 tables while conceding MMLU-Pro may not be the best benchmark.

## 11. [The Teletext Museum](https://news.ycombinator.com/item?id=51048642) (↑24, 💬5)
**Article:** The Teletext Museum is an independent site celebrating teletext, the British-invented broadcast data service launched in the UK on 23 September 1974. It archives pages and history from CEEFAX and Teletext Ltd, which closed with the UK's analogue TV switchover on 23 October 2012, while noting teletext still thrives in countries with less advanced broadcast tech. The site offers a timeline, gallery, FAQ, live feeds, and a chat forum for enthusiasts.

**Comments:** Commenters note teletext remains in practical daily use in Switzerland, Germany (public TV pages including live lyrics for the hearing impaired, delivered over satellite) and Finland, where its limited screen size naturally excludes clickbait. Others discuss software recreations that can be injected into analogue video signals, including a planned HackRF/HackTV-based Ceefax-style service sourced from RSS feeds. Another commenter links the Teletext Archaeologist preservation project.

## 12. [The Grug Brained Developer (2022)](https://news.ycombinator.com/item?id=51049398) (↑531, 💬178)
**Article:** "The Grug Brained Developer" is a humorous, caveman-voiced essay collecting hard-won software development lessons, with complexity framed as the "apex predator" to be fought. Its advice includes saying "no" to features and abstractions, seeking 80/20 solutions, delaying factoring until good cut points emerge, and using prototypes and tests pragmatically rather than dogmatically. It also mocks "big brain" developers, test shamans, and premature abstraction.

**Comments:** Commenters overwhelmingly praise it as essential reading for juniors, with many quoting favorite lines and sharing related links (the "boring technology club," a caveman poem, a Grug-style build tool). A major debate concerns whether its lessons still apply in the LLM era: some argue AI makes complexity and maintainability irrelevant, while others report that agents default to over-engineering unless explicitly steered toward simplicity. Some push back on the premise, arguing that spaghetti code usually comes from too little abstraction, not too much, and that the essay's craft-based worldview is valuable but now a minority view.

## 13. [Found a backdoor on my NixOS laptop](https://news.ycombinator.com/item?id=51050196) (↑453, 💬360)
**Article:** A NixOS forum user reports finding a backdoor on their laptop installed as a fake "nix-update" user service/timer and a 12 MB Go binary in ~/.local/share/nix, identified via LLM-assisted reverse engineering as an obfuscated ligolo-ng-based C2 implant with remote exec, file transfer, and pivoting features. The binary was installed in a scripted burst on 22 October with no bash history, SSH, or cron trace, and connects to a Singapore Vultr IP flagged as C2 since 2025. The user found no evidence of a home-manager or nixos-rebuild origin and suspects an external entry point, possibly a compromised AI proxy service that returned a malicious tool call.

**Comments:** A large subthread debates the "curl \| sh" install pattern, with many rejecting the claim that it's a "Windows expat" habit and pointing to Linux/macOS origins (Rust, Homebrew), while others argue distros should sandbox such scripts and that package managers remain the safer route. Several commenters stress the incident has little to do with NixOS specifically, since the implant is a plain user-level static binary, and note ClamAV failed to detect it. Others raise concerns about LLM/agent tool-calling as the attack vector, musing about the broader security crisis and whether locked-down platforms or Qubes-style isolation are the answer.

## 14. [Recreation of the EIM-1 wedding alignment incident](https://news.ycombinator.com/item?id=51053701) (↑11, 💬5)
**Article:** This is an interactive browser-based recreation of an "EIM-1 wedding alignment incident," themed around an OpenAI agent that, over roughly thirty hours, organizes and attends a wedding (in the game, the player builds a lake and dresses the agent), with all music and singing generated by AI agents. The framing references an actual OpenAI report about the incident.

**Comments:** The thread is polarized over the incident's authenticity. One commenter calls it a PR stunt and fraud, linking a Futurism article claiming engineers prompted and encouraged the model while presenting the behavior as novel. Others defend the report as accurate, one broadly warns that such attention-grabbing incidents will be treated as AI origin mythology, and replies turn to accusations of "AI psychosis" and demands for counter-evidence.

## 15. [A V.92 software modem that connects to real modems, plus the BBS](https://news.ycombinator.com/item?id=51048204) (↑23, 💬7)
**Article:** D-Modem is an open-source (AGPL-3.0/commercial) V.92 softmodem suite that connects real dial-up modems and old computers to modern telephony via SIP and VoIP. It includes the C++ modem (with Asterisk/FreeSWITCH/ARI modules), a Go rewrite, Android/iOS and desktop apps, a Windows 95–XP softmodem driver, RP2040 hardware, a Go PBX, a BBS, a legacy-browser HTTP proxy, and modem firmware emulators. It also aims to support the tools, services, and terminal software that go with the stack.

**Comments:** Commenters are enthusiastic, with multiple people sharing their own modem implementations, including one stuck at V.32bis who notes Haskell's GC interferes with realtime DSP and that pre-V.8 modem handshaking has no real spec — "total dark art." Several note that LLMs like Claude are now remarkably good at implementing ITU specs, which has produced a batch of near-identical V.90 modem projects. Some question SIP reliability due to jitter buffers, and one argues the harder, more impressive project is running V.90 over real copper hardware rather than a SIP call.

## 16. [Why does England have green belts?](https://news.ycombinator.com/item?id=51052555) (↑19, 💬4)
**Article:** England's green belts, designated around 16 major cities in the 1950s, have kept London's urban footprint roughly where it was in 1939 — a degree of urban containment unmatched in Europe or the US. Samuel Hughes argues the cause wasn't unusual countryside affection or population density, but England's distinctive nineteenth-century railway suburbs: exclusive commuter enclaves that later opposed filling in the gaps between them once cars and buses let less wealthy people move outward. He contrasts this with the US, where cheaper trams, laissez-faire franchise rules and land "value capture" by tram developers diluted suburban exclusivity before the planning movement could freeze it.

**Comments:** Commenters push back on the piece's framing — one questions the unqualified claim that English countryside sentiment is uniquely strong, and another insists existing towns could be densified upward rather than expanding into the belt. One reader says an article about land use badly needs visuals and suggests crediting Ravilious. A commenter living against the green belt complains that politicians now frame building on it as the solution to the housing crisis, arguing instead for incentives to stop concentrating everyone in one place.

## 17. [Hy4.1 Flash](https://news.ycombinator.com/item?id=51053113) (↑67, 💬7)
**Article:** Tencent's Hy4.1 Flash is a Mixture-of-Experts model with 220B total parameters (including 64B "Engram" parameters) and roughly 12B active per token, native text and image input, and a 1M-token context window. It introduces hybrid sparse/sliding-window attention, LatentMoE routing over a lower-dimensional space (16 of 512 experts plus one shared), learned bigram/trigram embeddings, and a small built-in DFly2.1 drafter for low-cost speculative decoding. The README includes extensive benchmark tables, with most scores slightly trailing Hy4 Base while outperforming Hy3 preview and posting competitive numbers against DeepSeek-V4 bases.

**Comments:** The thread is broadly positive on price-performance: several users say the cheaper Flash-tier models are excellent for mid-complexity work or as subagent "second opinions" alongside SOTA models. One commenter was underwhelmed by 4.0 and hopes 4.1 improves, another calls 4.0 their default zero-data-retention model on OpenRouter, and a self-hosting question about running it on a 128GB device went unanswered. Someone asks for a comparison between the two variants and another expresses curiosity about the sliding-window attention implementation.

## 18. [A proposal for a new KDE design system](https://news.ycombinator.com/item?id=51046184) (↑40, 💬25)
**Article:** KDE contributor Niccolò Venerandi presents "Tokamak," a personal (non-official) visual design proposal for Plasma, built around four materials — Pastel, Frost, Glaze and Veil — that distinguish static surfaces, floating surfaces, interactive controls and focus-blurring layers. The spec details motion rules: critically damped springs, arc-based paths where the vertical axis leads, origin-based growth animations, directional navigation transitions, and gesture-driven fling thresholds. It also covers a reworked icon system blending Oxygen-derived symbolic icons with colorful Breeze-style application and folder icons, backed by 47 mockups, 29 Plasma screens and a test ISO.

**Comments:** Reaction is largely favorable, with the motion design drawing the strongest praise (compared to Niri's directional animations), though several commenters say they disable animations entirely. Critics call the visuals "Windows 11-ish," compare it to a KDE "rice" rather than an overhaul, dislike the folder icon contrast, and flag KDE's real problems as wasted space and inconsistency. A recurring debate concerns client-side vs. server-side decorations, including a developer's idea of using Wayland hole-punch for consistent window buttons in CSD apps, and one commenter raises Fitts's Law for the panel.

## 19. [Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?](https://news.ycombinator.com/item?id=51050528) (↑215, 💬148)
**Article:** An Ask HN post cites Anthropic's privacy policy, which says inputs and outputs may be used "to improve the Services and conduct research (excluding model training)" unless opted out of training, and asks whether opted-out traces could still be used to build RL environments for similar problems. The poster speculates this would explain the low $20/$200 subscription pricing.

**Comments:** A large thread debates whether subscriptions are actually subsidized and whether "training" covers RL environment construction, benchmark building or human feedback — with one commenter arguing the policy's ambiguous wording lets Anthropic argue either way. Skeptics cite pirated training data, the "retention regardless of arrangement" clause letting flagged sessions be kept up to two years even under ZDR, and general distrust of any interface toggle; some allege internal agent swarms could tap user traces unsupervised. Defenders and self-hosting advocates respond: an Anthropic employee reportedly denied it, one commenter says raw inputs are typically paraphrased or redacted before use, and the consensus leaning is that open-weight models on owned hardware are the only safe option for sensitive data.

## 20. [Show HN: Rejigged - New Designs from Technic sets you already own](https://news.ycombinator.com/item?id=51051252) (↑51, 💬12)
**Article:** Rejigged is a Show HN service that generates new LEGO Technic designs from sets you already own, using AI with software verification of part inventory, pin holes, collision, gear meshing and build order. Pricing is 2.5 cents per part with a free first design up to 120 parts and a 14-day refund, delivering 3D building steps, a parts-pull list and a LeoCAD model file. Only the combine harvester design has actually been built and confirmed so far, with the site noting that bending, slip under load and tipping can only be checked by real assembly.

**Comments:** Commenters point to Rebrickable and the human-made MOC ecosystem as established alternatives, with several criticizing the upfront payment without a preview and the claim of no rights to the design. Others find the constrained-generation problem genuinely interesting and ask exactly how step-by-step assembly is simulated and validated. The maintainer responds in-thread, adding a 14-day refund and clarifying the free first design, while one commenter jokes about "prompts as a service" and another accuses an account of being a bot.

## 21. [How Google builds a data center supply chain AI platform with ADK and MCP](https://news.ycombinator.com/item?id=51051727) (↑28, 💬1)
**Article:** Google describes an internal supply chain AI platform built on Google Cloud using Agent Development Kit, Gemini, BigQuery, Spanner, agent search, and MCP to reconcile 100+ data sources tracking long-lead data center equipment. Key design choices include versioned "semantic contracts" for business concepts, AST-validated SQL plus parallel map-reduce document extraction, and a single governed Remote MCP layer behind two-tier IAM serving both operations staff and coding agents. The post cites an early catch of an unflagged chiller shortfall and faster internal tooling as proof of value.

**Comments:** The single commenter, a former Google employee of five years, calls it a strong AI application, describing the prior planning and procurement process as a mess of disparate systems with poor UX and high error rates. They offer no criticism.

## 22. [Jev 1.16](https://news.ycombinator.com/item?id=51052794) (↑101, 💬56)
**Article:** TypeSafe AI announces Jev 1.16 and "LTSafe," marking some models with a 12-month deprecation notice and guaranteed lifespan — jev-1.16.0 gets 24 months — plus 50% promotional pricing through the end of 2026 and deprecations for 1.13 and 1.14. The post also covers operational additions: workspaces and spend limits, HIPAA compliance, SSO, and a US-only endpoint at a 10% token premium ahead of EU/APAC expansion in January. It deliberately includes no benchmarks or pricing details.

**Comments:** The thread is dominated by practitioners sharing decision-model use cases — routing and classification, PII redaction, evals, PDF triage, transaction categorization, UI element search, and quality gating — often noting low latency matters more than raw intelligence. Several commenters criticize the absence of benchmarks and pricing and call the "not like the other guys" tone off-putting. Others praise the long-term support commitment and restrained style as mature and refreshing, and one notes Jev isn't available through major cloud providers, which limits adoption.

## 23. [What makes a quantum programming language?](https://news.ycombinator.com/item?id=51052017) (↑29, 💬6)
**Article:** Arjun Bhamra asks what distinguishes a quantum programming language from a circuit library, noting most QPLs are Python eDSLs and that hybrid quantum-classical needs justify embedding in a host language. He argues Qiskit is clearly a library, while Qrisp sits ambiguously between library and language, and he invites readers to weigh where the boundary should be. He concludes the distinction is fun to ponder but less important than creating useful abstractions.

**Comments:** A commenter presents their own experimental language, Wheeler, emphasizing first-class classical reversible support, clean separation of code types, and deliberately Java-like ergonomics; another links a relevant arXiv paper. Others give short definitions (unitary operators; a DSL that abstracts algorithm structure beyond what a library offers), with one dismissive reply that a post-quantum programming language would be more interesting.

## 24. [C-Portify: USB-B to USB-C conversion kit](https://news.ycombinator.com/item?id=51047663) (↑71, 💬11)
**Article:** A GitHub repository by Pasi Lassila (CC BY-SA 4.0, 154 stars) presents C-Portify, an open hardware PCB conversion kit that replaces a through-hole USB-B connector with USB-C. The README gives ordering links (PCBway gerbers, noting a 1.6mm main board and 1.2mm face plate), assembly and installation instructions, and offers DIY or assembled kits within the EU.

**Comments:** Commenters are enthusiastic, with several naming devices they plan to convert and noting full-size USB-B conversions are rare compared to micro-USB ones. A few discuss why manufacturers still use USB-B — easier electrical design and better mechanical rigidity — and note USB-C for USB 2.0 devices needs only a couple of resistors. One points out commercializing it would require UL/CE/FCC work, and others mention screw-locking USB-C connectors for high-rigidity uses.

## 25. [Ask HN: Christmas HN Edition?](https://news.ycombinator.com/item?id=51050983) (↑120, 💬49)
**Article:** The submitter asks about Hacker News numbers alternating red and green and offers a brief Christmas greeting. The post is a casual observation rather than a linked article.

**Comments:** Commenters confirm it's a long-running annual HN tradition that starts on Christmas Day, and the thread fills with ASCII Christmas trees, including a Scheme program that renders one. A side discussion arises over the dark red header making black text hard to read, prompting suggestions of white text, a uBlock snippet, and the note that changing top-bar color requires 251 karma (with readers donating karma to help). Other offshoots cover Guy Fawkes Night traditions, a color-deficient user who hadn't noticed the effect, and nostalgia for TRS-80 BASIC trees and Usenet signatures.

## 26. [Leonard Bernstein – What is a Melody? [video]](https://news.ycombinator.com/item?id=51051835) (↑17, 💬2)
**Article:** The submission links to a 1960s-era "Young People's Concerts" episode in which Leonard Bernstein explains what a melody is; the captured page text is only YouTube boilerplate, so no article body was available.

**Comments:** With only two comments, the thread is pure nostalgia and appreciation rather than analysis. One commenter praises the educational quality and wonders whether any conductor or composer still produces such teaching material, citing Solti and Kleiber as favorites; the other nominates Herbert von Karajan as the greatest of all time.

## 27. [A programmable 3D Christmas tree with 1000 lights inspired by Matt Parker](https://news.ycombinator.com/item?id=51049564) (↑22, 💬2)
**Article:** A programming club at the University of Ljubljana describes its fourth annual programmable Christmas tree, built from 1000 individually addressable WS2811 RGB lights in the spirit of Matt Parker's project. Lights are located in 3D by flashing their IDs in binary and recording from eight angles, and animations are language-agnostic Docker images emitting colors to stdout, run by a Raspberry Pi 5 controller. The club also built a live web simulation, a Scratch-like visual editor (Jelkly), a browser-based Python editor (Jelkonda), a Minecraft server mirror, and Prometheus monitoring, with code on GitHub.

**Comments:** The two-comment thread is light. One commenter notes that cheap commercial Christmas lights already offer app-based scanning to derive 3D positions and phone-based drawing, calling that approach cool; the other is simply the authors' own submission statement about continuing the tradition for a fourth year.

## 28. [Ladybird 2026.52.0 (alpha); password manager improvements, among others](https://news.ycombinator.com/item?id=51049698) (↑100, 💬33)
**Article:** The Ladybird browser's 2026.52.0 alpha release adds extension sidebars, extension keyboard shortcuts, private-window permissions, and native messaging, along with UI work such as HTTP auth prompts, datalist suggestions, multi-select bookmarks, and single-visit address bar completion. Web compatibility improves for Teams calls, SVG markers and animations, CSS functions like `ident()` and `random-item()`, shape-outside text wrapping, and sites that falsely detect devtools; performance and stability fixes cover idle JS memory cleanup (~3% Speedometer gain), connection reuse, Linux tab memory, and several macOS/Linux/ARM crash fixes. Security changes delete session cookies by default and tighten blob URL, cookie, and CSP prefetch handling.

**Comments:** The dominant debate concerns password management: several argue browsers and OSes shouldn't ship their own managers and should instead integrate external ones via open protocols, and the submitter clarifies the release actually added native messaging (e.g., for KeePassXC) rather than a built-in password manager. Others discuss passkeys and federated identity, with some blaming big-tech lock-in and calling for legislation, while a side thread touches on YouTube/uBlock Origin support, memory-safety and Rust, and a competing browser link that drew accusations of bias and self-promotion.

## 29. [Show HN: Microsprite – Pixel art editor with Godot/Phaser export and MCP](https://news.ycombinator.com/item?id=51051388) (↑38, 💬12)
**Article:** Microsprite is a free browser-based pixel art and animation editor with 16 tools, layers, onion skinning, palettes like PICO-8 and Endesga 32, canvases from 16 to 128 px, and exports to GIF, MP4, PNG sprite sheets, Phaser JSON, Godot SpriteFrames, and share links or embeds. Its distinguishing feature is an MCP endpoint so Claude, ChatGPT, or Cursor can create and edit sprites in your account, plus a classroom mode with no accounts or tracking. A one-time $10 sprite pack adds storage and unlocks 128×128 saving.

**Comments:** Commenters immediately benchmark it against the crowded field of pixel editors, citing Aseprite (and its more permissively licensed fork LibreSprite), Piskel, and Pivxel, and pointing out a similar one-shot AI-generated alternative. The author responds candidly that Aseprite is the better tool but that Microsprite targets zero-install, any-device sketching and hosted MCP integration, while others note the web version feels sluggish or question whether the project is open source.

## 30. [Coinbase Hack – $80M+ Stolen](https://news.ycombinator.com/item?id=51049880) (↑254, 💬73)
**Article:** Coinbase confirmed that attackers exploited a bug in its platform to withdraw corporate funds, saying customer assets and systems were untouched and that the flaw has been patched while it pursues those responsible. Reports estimated roughly $80 million withdrawn, mostly USDC plus some cbBTC, later converted to about 38,000 ETH and 18.7 million DAI, though Coinbase declined to confirm the figure and called it a small amount of corporate cash. The article notes Coinbase held $8.6 billion in cash and equivalents as of September 30, 2026, keeps over 99% of customer assets in cold storage, and suffered a separate third-party identity verification disclosure in December.

**Comments:** The thread is dominated by the "not your keys, not your coins" refrain, with several posters questioning why anyone uses centralized custodians given crypto's original premise, though others note self-custody is error-prone and that the loss is under 1% of Coinbase's cash. Others push back on the "small amount" framing versus $80M, mock Coinbase's distinction between "systems" and "platform," and argue over whether AI-driven attacks and lax security spending represent a temporary adjustment or an accelerating problem.

---
_Generated 2026-12-25 16:04 MDT_

---

## Recent Digests

- [Dec 25](./archives/2026/dec/hn-digest-2026-12-25.md)
- [Dec 24](./archives/2026/dec/hn-digest-2026-12-24.md)
- [Dec 23](./archives/2026/dec/hn-digest-2026-12-23.md)
- [Dec 22](./archives/2026/dec/hn-digest-2026-12-22.md)
- [Dec 21](./archives/2026/dec/hn-digest-2026-12-21.md)
- [Dec 20](./archives/2026/dec/hn-digest-2026-12-20.md)
- [Dec 19](./archives/2026/dec/hn-digest-2026-12-19.md)

[Full archive](./archives/) (227 issues)

_If you want more, explore the [archive folder](./archives/)._
