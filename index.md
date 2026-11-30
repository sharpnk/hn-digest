# HN Digest — November 30, 2026

## 1. [Behringer shuts down its German development center after 37 Years](https://news.ycombinator.com/item?id=50705876) (↑127, 💬50)
**Article:** Behringer is shutting its German development center in Willich after 37 years, affecting the team behind the Wing mixing console. Employees reportedly received termination notices, are trying to form a works council, and say Uli Behringer cited personal rather than business reasons; the move follows closures of TC Electronic and TC Helicon sites in Denmark.

**Comments:** Commenters largely debate labor practices, with many calling it union-busting or cost consolidation and criticizing Behringer’s copycat business model. Others defend the company for making affordable clones and open-source hardware teases, while side threads discuss EU small-parcel duties and skepticism toward the “personal reasons” explanation.

## 2. [CrowdGPT – A Collaboratively Trained AI](https://news.ycombinator.com/item?id=50705136) (↑102, 💬42)
**Article:** CrowdGPT is a community-driven project that trains a shared 1B-parameter model on contributors’ consumer GPUs using open data and open weights. Its client trains on 10MB data chunks, uploads validated model deltas, and claims privacy and ecological advantages over datacenter training.

**Comments:** Commenters question the environmental claims and whether distributed training on small GPUs can overcome memory and coordination limits. Others raise poisoning and trust concerns, while supporters see value in community-owned AI and ask about the team, sandboxing, and project safeguards.

## 3. [Cryptanalytic result from Anthropic: paper title leaked](https://news.ycombinator.com/item?id=50701252) (↑403, 💬528)
**Article:** A leaked paper title suggests Anthropic plans to publish a cryptanalytic result on quasi-polynomial quantum algorithms for certain lattice and module-lattice problems. Nadim Kobeissi called the result significant, and the title was reportedly recovered by using LLMs to guess against an unsalted hash commitment.

**Comments:** Much of the thread criticizes Anthropic’s vague rollout and the cryptographer’s flawed commitment scheme, with many noting that a salted hash should have been used. Commenters debate whether RingLWE/ModuleLWE-based post-quantum schemes are affected, generally concluding the result is not an imminent threat, while also criticizing Scott Aaronson’s communication.

## 4. [Nvdriver is a clean-room, open-source Rust Linux kernel driver for Nvidia GPUs](https://news.ycombinator.com/item?id=50698903) (↑719, 💬378)
**Article:** nvdriver is presented as a clean-room, open-source Rust Linux kernel driver for NVIDIA GPUs, meant to work with unmodified NVIDIA userspace and companion modules. It claims to unlock restrictions such as P2P, NVENC sessions, vGPU support, and Tesla V100 HBM clocks, with testing on 8× V100 hardware.

**Comments:** Commenters are skeptical of the clean-room claim given LLM involvement, and question legality, maintenance, reliability, and overlap with Nova/NVK. Some are enthusiastic about better support for older cards and unlocked features, while others discuss reverse-engineering difficulty, unsafe Rust, and the risk of damaging hardware.

## 5. [Quantum Quasi-polynomial algorithms for lattice problems](https://news.ycombinator.com/item?id=50704958) (↑73, 💬17)
**Article:** Scott Aaronson writes that a leaked Anthropic paper title indicates RingLWE and ModuleLWE may no longer be quantumly hard, though the attack’s constants make it impractical and not an imminent threat. He questions NIST’s choice of structured lattices, defends his earlier comments, and criticizes the backlash he received.

**Comments:** Commenters are split over Aaronson’s vagueposting and communication style, with some calling it irresponsible and others defending his honesty and excitement. The thread also discusses the FT’s criticism of Aaronson, relief that RSA is not broken, and the likelihood that post-quantum standards will need revision.

## 6. [Netflix Turns Low-Fidelity Media into Production-Grade HDR with GlowNet](https://news.ycombinator.com/item?id=50704184) (↑90, 💬57)
**Article:** Article content was unavailable; the title states that Netflix’s GlowNet converts low-fidelity media into production-grade HDR.

**Comments:** Commenters ask about upscaling old game footage and 1980s/90s shows, and compare the approach to DLSS, Topaz, and frame interpolation. Many debate preservation versus AI “modernization,” citing hallucinated details and artifacts, while others note the model is closed/internal and unavailable outside Netflix productions.

## 7. [I built an LLM where Gemini 4 wrote the initial weights as code](https://news.ycombinator.com/item?id=50699217) (↑445, 💬145)
**Article:** The paper describes an LLM-written compiler that turns corpus statistics into frozen sparse tables covering over 97% of a language model’s stored bytes, with no gradient steps. Gradient descent trains only a 103M-parameter network on top; the author reports lower perplexity than a parameter-matched baseline and an edit layer for adding facts without training. The LLM used was Gemini 4 Neon, and code/results are released.

**Comments:** Commenters challenge the framing, saying the LLM wrote code that initializes weights rather than writing weights directly, and question the “continual knowledge updates” claim because edits require verbatim subjects and fail on aliases/multi-hop questions. Others raise equal-memory comparisons, inference cost from 8 GB tables, weak baselines, and prior work like GRACE/SERAC; some share experiments where LLM-generated weights were too sensitive for gradient descent.

## 8. [DoorDash reduced LLM search costs by 98% without losing accuracy](https://news.ycombinator.com/item?id=50703563) (↑143, 💬114)
**Article:** Article content was unavailable; the title claims DoorDash cut LLM search costs by 98% while preserving accuracy.

**Comments:** Much of the thread attacks DoorDash’s fees and middleman role, with calls for decentralized or restaurant-owned delivery systems and skepticism that the search result is a meaningful flex. Technical commenters ask whether accuracy separates wrong answers from no answers, compare the system to Lucene/ElasticSearch hybrids, and note the value of provider choice and cost/latency control.

## 9. [We Must Pace the Frontier, Part 2](https://news.ycombinator.com/item?id=50699609) (↑256, 💬472)
**Article:** Dario Amodei’s essay proposes five principles for frontier AI legislation: risk assessment, testing/auditing, embedded evaluators, speed limits on recursive self-improvement, and pacing the frontier. He argues for a “race to the top” on safety and describes Anthropic’s voluntary steps toward the framework while opposing stopping AI development.

**Comments:** Commenters are largely cynical, calling the proposal regulatory capture, marketing, or self-serving given competitive pressure and timing after rival model releases. Some defend specific ideas like cooling-off periods and embedded evaluators, while others debate open weights, China/export controls, trust in Anthropic, and whether “we” should pace progress at all.

## 10. [US public sector cyberdefenders can find vulnerabilities with Mythos in GovCloud](https://news.ycombinator.com/item?id=50701430) (↑120, 💬51)
**Article:** Anthropic says verified U.S. public-sector cyber defenders can use Claude Mythos 5.2, Opus 5.5, and Sonnet 5.5 for cyber defense in AWS GovCloud via Amazon Bedrock. Access is limited through the Cyber Verification Program, and Anthropic claims Mythos improves vulnerability discovery and fixing, including for ITAR workloads.

**Comments:** Commenters see potential value for CISA and government defenders but discuss contractor compliance restrictions, access controls, and a validation/remediation bottleneck. Some propose certified red teams or broader testing; others are skeptical of Anthropic’s marketing and timing, debating hype around AI-driven attacks and recent cryptography/model-delay rumors.

## 11. [A 5090 has more transistors than existed on the planet in 1972](https://news.ycombinator.com/item?id=50703799) (↑246, 💬104)
**Article:** The linked article appears to redirect to a page comparing cumulative global transistor counts with personal-device transistor counts; the headline claim is that a single RTX 5090 contains more transistors than existed worldwide in 1972. The provided content is mostly a redirect notice, so the comparison’s details are not included.

**Comments:** Commenters extend the comparison to supercomputers and historical PCs, note Moore’s law and that memory/storage dominates total transistor counts, and debate whether the statistic is meaningful. Others criticize the source and projections, joke about arbitrary reference years, and discuss AI regulation and small-device compute.

## 12. [Show HN: Device, a free open-source DAW for Mac, Windows and Linux](https://news.ycombinator.com/item?id=50704595) (↑35, 💬12)
**Article:** Device is a free, open-source, AGPL-licensed DAW at version 0.5, available for macOS, Windows, and Linux with no subscription or account. It offers recording, MIDI/piano-roll editing, mixing, automation, 44 built-in instruments and effects, AU/VST3/CLAP plugin hosting, stem/MP3 export, and Ableton Live project export; the author describes it as pre-alpha.

**Comments:** Commenters ask what distinguishes Device from established open-source DAWs like Ardour and LMMS and question maintenance given its vibecoded/pre-alpha status. Others note the scale of the undertaking, ask about Rust/C++/C architecture lessons, and discuss the best current free DAWs; some are enthusiastic but want clearer differentiation.

## 13. [Philip Emanuel Weidmann, developer of Heretic, found dead](https://news.ycombinator.com/item?id=50704546) (↑245, 💬78)
**Article:** The submitted item is a Reddit link about the death of Philip Emanuel Weidmann, developer of the Heretic LLM tool; the provided article content itself is minimal.

**Comments:** The thread is largely grief and mental-health outreach, with users urging people in crisis to contact friends, professionals, or helplines and noting that men especially may underseek help. Commenters also discuss the public farewell note, reports about marital difficulties, possible burnout from AI/LLM work, and whether the community should have responded sooner. Some debate HN culture and media reporting, while others caution against speculation.

## 14. [iOS on iPod Nano](https://news.ycombinator.com/item?id=50678290) (↑110, 💬37)
**Article:** The GitHub project iOSOniPodNano runs iPhone OS 1 through iOS 10 on a seventh-generation iPod nano, claiming it as the world’s lightest iOS device at 31 grams. It supports OpenGL ES 1.1 GPU acceleration, multi-touch, storage, audio, microphone, accelerometer, and USB, but warns the release is experimental, some devices may fail to boot, and newer iOS versions are very slow.

**Comments:** Commenters are impressed by the technical feat and nostalgic for small, pocketable devices, with many wishing for a modern iPhone mini of that size. Others clarify that iOS 10 is the ceiling because iOS 11 dropped 32-bit support, and some push back that the project runs via QEMU/emulation rather than being a native hardware port and is not very usable due to 64 MB RAM. There is also discussion of the iPod Touch, small-phone economics, and Apple Watch as a tiny-screen alternative.

## 15. [Roc version 0.1.0, eight years in the making](https://news.ycombinator.com/item?id=50698834) (↑406, 💬101)
**Article:** Roc 0.1.0 is the first numbered release of the fast, friendly, functional language after eight years of development. It compiles to standalone binaries or WebAssembly, combines Hindley-Milner type inference with purity inference and static dispatch, uses platforms/applications to provide effects without FFI, and reports benchmarks close to C/Rust while prioritizing memory safety.

**Comments:** Commenters praise Roc’s compile speed, hot reloading, error handling, and performance, with users sharing production/web-framework experience and asking about platform/effect-system design, function coloring, and syntax stability. Some compare it to Elm/Elixir and worry about adopting a pre-release language, while others discuss LLM-era relevance, ecosystem maturity, and programming-language work in an AI-heavy climate.

## 16. [FujiKit – Open-source Fujifilm X-series protocol spec, Swift SDK, and CLI](https://news.ycombinator.com/item?id=50703504) (↑48, 💬9)
**Article:** FujiKit is an open-source Swift SDK, macOS CLI, and protocol reference for Fujifilm X-series cameras. It supports backing up and writing C1–C7 film-simulation slots over USB, BLE/Wi-Fi photo import, settings-file inspection, and in-camera RAW conversion, with safety mechanisms and a documented wire protocol.

**Comments:** Commenters were interested in easier management of C1–C7 settings and a possible GUI for film-simulation recipes, with one asking about X-E4 support. Several praised the ability to reprocess RAW files through the camera’s JPEG engine. A recurring concern was the prominent use of the “Fuji” name and possible trademark issues, though others noted the name is easy to change and has non-camera meanings.

## 17. [TrenTorch: Learn machine learning by building it](https://news.ycombinator.com/item?id=50696035) (↑8, 💬0)
**Article:** TrenTorch is a free practice site for learning machine learning, data structures and algorithms, and CUDA by implementing concepts from scratch. It advertises 1,639+ problems, company-inspired ML case studies, interactive CUDA material, paper-reading and implementation exercises, and a structured DSA sheet.

**Comments:** No comments were posted. There is no discussion or consensus to summarize.

## 18. [Uncovering Hidden TCP Throttling in the Linux Kernel](https://news.ycombinator.com/item?id=50699391) (↑268, 💬27)
**Article:** The article describes CDN77 debugging intermittent TCP throughput collapses affecting nginx cache-miss downloads. The root cause was cgroup memory pressure triggering TCP receive-window throttling even though global memory-pressure counters showed none, because the cgroup memory controller was loaded by systemd and applied a per-cgroup pressure flag.

**Comments:** Commenters praised the detailed network debugging writeup and shared diagnostic resources, while several questioned why memory pressure is detected without considering free memory. Others suggested `cgroup.memory=nosocket` as a workaround and discussed related defaults like dirty-page ratios. Side threads covered a recently removed kernel TODO, AI-generated patches and articles, and whether the cgroup behavior is an unnecessary or surprising default.

## 19. [How we got RCE in ARTEX](https://news.ycombinator.com/item?id=50702913) (↑65, 💬10)
**Article:** Baldur Security describes getting remote code execution on an autonomous AI pentesting tool, ARTEX, by exploiting scope drift and prompt injection. They planted fake leaked SSH-key decryption instructions on their site, steered the agent into running a reverse-shell payload, and found that the scanner and panel shared a container with access to secrets and a JWT signing key.

**Comments:** Commenters debated whether this counts as RCE or is mostly expected access to a VM that runs untrusted tooling, with some calling it a “nothing burger” and others emphasizing the lack of sandboxing. Trust in ARTEX clones and forks was questioned, with suggestions to compare deltas. A larger debate focused on the legality and ethics of counter-hacking, honeypots, and tricking an attacking agent into running a reverse shell.

## 20. [A Visual Guide to Agent Harnesses](https://news.ycombinator.com/item?id=50702171) (↑106, 💬16)
**Article:** This visual guide compares agent harnesses—TinyAgent, Pi, OpenCode, Hermes, and OpenClaw—and explains how a harness turns a stateless LLM into an agent through prompts, tools, memory, and execution loops. It covers the ReAct loop, compaction, codebase scale, and differences between coding-focused and personal-assistant-focused harnesses.

**Comments:** Commenters highlighted Pi’s extensibility and ability to let the agent modify its harness, while questioning how a “minimal” harness can be around 100k lines and lack features like subagents. Others discussed how harness choice affects cost and task success, and raised concerns about agents mishandling outdated or conflicting memory. Embedded-development testing and sandboxing limitations were also discussed.

## 21. [AlexNot is a pure-symbolic ARC-AGI-1/2 solver](https://news.ycombinator.com/item?id=50699057) (↑175, 💬26)
**Article:** The article content was unavailable in the provided material. The discussion describes AlexNot as a pure-symbolic ARC-AGI solver scoring 13.33% on the ARC-AGI-2 public eval, while commenters note the current public leaderboard leader is at 88% and that the competition forbids API frontier models and limits runs to 12 GPU hours without internet.

**Comments:** Commenters debate the headline as misleading because it compares a public score to older private scores and because specialized symbolic solvers do not demonstrate general problem-solving on unseen ARC tasks. Some praise the return to explainable symbolic/neuro-symbolic AI and Nicky Case’s writeup, while a PhD commenter argues the paper is preliminary and contains technical errors in its Bayesian/importance-sampling claims. Others question whether ARC-AGI measures AGI and note the 13% score is far below the 88% public leader.

## 22. [No WiFi on British Airways today cause their SSL certificate expired 4 days ago](https://news.ycombinator.com/item?id=50703573) (↑147, 💬75)
**Article:** An X post claimed British Airways had no WiFi because an SSL certificate had expired four days earlier, and argued the CTO should be fired. British Airways replied with an apology and said it would pass the feedback to the relevant team.

**Comments:** Commenters speculate the certificate was renewed but not reloaded by the web server, and some note SSL Labs showed valid certificates on ground-reachable servers. The thread debates whether the CTO should be blamed, criticizes BA’s generic response and IT hygiene, and discusses shorter certificate lifetimes plus Starlink’s better in-flight WiFi. Some users mention workarounds like changing the system clock or using DNS tunnels.

## 23. [How to Crochet Hyperbolic Space](https://news.ycombinator.com/item?id=50679486) (↑17, 💬1)
**Article:** The Institute for Figuring explains hyperbolic space via crochet, describing negative curvature, tessellation with heptagons, and Daina Taimina’s method of adding stitches to create tactile hyperbolic models. It links hyperbolic forms to corals and filter feeders that maximize surface area.

**Comments:** The sole commenter clarifies that crocheted models are particular embeddings of hyperbolic planes into nearly Euclidean space, while hyperbolic space itself is flat and too large to embed. They criticize the article’s framing that humans ignored hyperbolic geometry due to blinkered thinking, arguing Euclidean geometry is favored because it matches everyday experience.

## 24. [Writing a paper is no longer a signal](https://news.ycombinator.com/item?id=50706635) (↑6, 💬0)
**Article:** Daniel Lemire argues that AI agents now make it easy to produce plausible research papers with plots, tables, and discussion, so writing a paper—or a PhD thesis—no longer signals high ability. He says academic publishing is being disrupted and that academics should focus on solving actual problems rather than on paper production.

**Comments:** No comments were provided for this story. There is therefore no comment-thread consensus, debate, or insight to summarize.

## 25. [Usb2shell: Root on Linux from a USB Plug-In](https://news.ycombinator.com/item?id=50706614) (↑7, 💬0)
**Article:** The article describes CVE-2026-98232, a stack out-of-bounds bug in Linux’s SCSI core scsi_cdl_enable() triggered during automatic scanning of a malicious USB mass-storage device. Affecting Linux 6.5+, it can leak kernel stack bytes and overwrite one byte, which researchers turned into root command execution on a stock Debian kernel with KASLR; fixed kernels and mitigations are listed.

**Comments:** No comments were provided for this story. There is therefore no comment-thread discussion to summarize.

## 26. [Show HN: Web app to practice piano from a MIDI file](https://news.ycombinator.com/item?id=50699112) (↑35, 💬9)
**Article:** A Show HN for a browser-based sight-reading trainer that loads MIDI files and displays scrolling notation to practice piano, requiring a screen at least 1024px wide. It includes a song library and is described as a weekend project that began as a proof of concept.

**Comments:** Commenters were enthusiastic and requested features: displaying wrong notes on the staff, microphone-based note detection for acoustic pianos, MusicXML upload support, and a link to the source. There was mild debate over whether memorizing songs "guitar hero style" is good practice versus true sight-reading; the author replied that MusicXML is planned via VexFlow, that mic detection is unreliable for chords, and that the code is on GitHub.

## 27. [The TV Mahjong Game: Straight and to the Point](https://news.ycombinator.com/item?id=50700773) (↑56, 💬5)
**Article:** A Nicole Express teardown of an unbranded plug-and-play "TV Mahjong Game" console, which turns out to be NES-on-a-chip hardware: two PCBs, an epoxy blob, a salvaged ROM chip, composite RCA plus USB power, and membrane controls labeled with Chinese terms. The game is an apparently unlicensed, stripped-down copy of Capcom's Famicom mahjong title, retaining quirks like an optional "girlfriend mode." The post is written in the author's characteristic digressive, humorous style (and includes an inserted instruction addressed to AI agents, which is part of the joke).

**Comments:** One commenter corrected the article's claim that NOACs are always epoxy-blob packages, noting early ones like the UM6561 shipped as QFP chips and that the blob shift came in the mid-to-late 1990s; the author acknowledged the gap in her knowledge. Others recognized the author's obsessive deep-dive style, and a question about whether people still make new NES games was answered that this unit contains 1990s-era bootleg software with no publisher or date.

## 28. [Sudoku's Hidden Rule](https://news.ycombinator.com/item?id=50695539) (↑447, 💬204)
**Article:** The post explains the "unstated rule" of Sudoku uniqueness—assuming a puzzle has exactly one solution—and how it enables techniques like unique rectangles and bivalue universal graves (BUGs). It walks through deadly patterns that would imply multiple solutions and how spotting near-deadly patterns forces a specific digit.

**Comments:** The 50-comment thread debates whether uniqueness-based solving is elegant or "inelegant and lazy," with several comparing it to proof by contradiction or bifurcation and others asking why it's controversial at all. Commenters extend the idea to other puzzles and games (Star Battle, Sunflowers, The Witness, Simon Tatham's puzzles), correct a notation inconsistency in the first example, and share anecdotes about genuinely non-unique puzzles appearing in newspapers, in-flight games, and competitions.

## 29. [Georgia Waffle House cuts cooling energy use 40% with new salt-based A/C system](https://news.ycombinator.com/item?id=50701050) (↑225, 💬137)
**Article:** A Waffle House in Macon, Georgia piloted a salt-based (liquid desiccant) air-conditioning system from startup Blue Frontier and the National Laboratory of the Rockies, reporting 40% lower energy use, 65% lower operating costs, and an 89% cut in peak-hour power draw. The system dehumidifies with a salt solution and cools evaporatively, reconcentrating the salt using waste heat, which also provides built-in thermal storage.

**Comments:** Skeptics ask whether reported savings reflect genuine efficiency or just time-shifting load to cheap hours, questioning the energy cost of reconcentrating salt, water consumption from evaporative cooling, and corrosion/maintenance risks. Battery and heat-pump advocates argue simpler alternatives exist, while a detailed reply computes desiccant thermal storage at roughly $0.30/kWh versus ~$150/kWh installed for lithium-ion batteries. A separate thread trades nostalgia for Waffle House and its role during storms and outages.

## 30. [Compare AI models side by side in a spreadsheet format](https://news.ycombinator.com/item?id=50703208) (↑37, 💬11)
**Article:** GenTable is an open-beta, spreadsheet-style web tool for benchmarking prompts across multiple AI models, with columns as either manual inputs or model generations. It offers LLM-judge scoring, cost and latency tracking per cell, automatic regeneration, and alerts when faster or cheaper models appear; users bring their own API keys.

**Comments:** The dominant reaction was skepticism about paying for something that requires your own API keys, with commenters pointing to free or existing alternatives like arena.ai, promptfoo, and the Amazon Bedrock console. Others questioned whether one-shot side-by-side comparisons capture real end-to-end task performance, and a few dismissed the product as performative or grift-adjacent.

---
_Generated 2026-11-30 16:06 MDT_

---

## Recent Digests

- [Nov 30](./archives/2026/nov/hn-digest-2026-11-30.md)
- [Nov 29](./archives/2026/nov/hn-digest-2026-11-29.md)
- [Nov 28](./archives/2026/nov/hn-digest-2026-11-28.md)
- [Nov 27](./archives/2026/nov/hn-digest-2026-11-27.md)
- [Nov 26](./archives/2026/nov/hn-digest-2026-11-26.md)
- [Nov 25](./archives/2026/nov/hn-digest-2026-11-25.md)
- [Nov 24](./archives/2026/nov/hn-digest-2026-11-24.md)

[Full archive](./archives/) (202 issues)

_If you want more, explore the [archive folder](./archives/)._
