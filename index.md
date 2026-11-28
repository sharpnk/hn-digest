# HN Digest — November 28, 2026

## 1. [Moratorium](https://news.ycombinator.com/item?id=50680168) (↑433, 💬110)
**Article:** Donald Knuth announced a temporary moratorium on error reports submitted after 25 November 2026, saying LLM-assisted readers now send reports faster than he can verify them. He notes most recent reports are duplicates and will not review new ones until updated known-errors lists are posted; errata are welcome only for listed books.

**Comments:** Commenters largely sympathize with Knuth and blame low-effort or duplicate AI-assisted reports, while some propose LLM-based deduplication, triage, or GitHub-style issue tracking. Others discuss the loss of the octal-dollar-check tradition, the value of human understanding in bug reports, and note the thread is a duplicate of another front-page submission.

## 2. [Audible removes download option for purchased audiobooks](https://news.ycombinator.com/item?id=50676723) (↑866, 💬366)
**Article:** The Consumer Rights Wiki reports that Audible’s US site removed direct website downloads of purchased audiobooks, leaving streaming via Cloud Player and downloads through AudibleSync or the macOS app. It details Audible’s license terms, the earlier Kindle download removal, and remaining third-party download tools.

**Comments:** Many users are angry and say they are cancelling or backing up purchases with tools such as Libation and OpenAudible, or switching to Audiobookshelf, Libro.fm, Downpour, and Google Play. Others debate DRM and “enshittification,” note that some download buttons still work or are region-dependent, and a few say app-only listening means the change does not affect them.

## 3. [Show HN: I made a tiny live replica of SFO](https://news.ycombinator.com/item?id=50681616) (↑80, 💬31)
**Article:** “Tiny SFO” is a live browser-based model of San Francisco International Airport with aircraft, trains, ATC, runway lighting, and easter eggs, using data from sources including ADS-B, flysfo.com, BART, and Caltrain. The creator invites exploration and says some elements, such as parking and traffic, are mostly visual.

**Comments:** Commenters praise the design and realtime data, requesting features like flight search, live ATC audio, ORD, and terminal displays. A debate arises over AI-assisted “tiny” projects: some criticize the trend and prompt-sharing requests, while others argue the realtime complexity and effort make this one worthwhile and creative.

## 4. [Computer Disease (2020)](https://news.ycombinator.com/item?id=50679708) (↑156, 💬56)
**Article:** The article content was unavailable, but the comments quote Richard Feynman’s anecdote about Stanley Frankel catching “computer disease”—the delight of programming distracting him from Manhattan Project work. The excerpt is framed as a parable about losing judgment over what matters.

**Comments:** Commenters debate whether the anecdote is playful or a serious critique of obsession, and some criticize Feynman’s self-aggrandizing persona while others defend his curiosity and directness. Discussion also touches on whether Feynman wrote “Surely You’re Joking,” the obsolescence of trig tables, and how AI may amplify similar yak-shaving.

## 5. [Gmail "Send as" ends January 2027](https://news.ycombinator.com/item?id=50681509) (↑142, 💬98)
**Article:** EmailFast explains that Gmail will end “Send as” for non-Google-hosted addresses in January 2027, along with Gmailify and POP fetching, affecting Cloudflare Email Routing users who reply from custom domains through Gmail. It compares four workarounds: Cloudflare SMTP from a desktop app, moving MX to a mailbox host, Google Workspace, or a Cloudflare-hosted inbox.

**Comments:** Users express frustration and discuss alternatives such as Fastmail, Proton, Tuta, Migadu, Purelymail, and Runbox, while some note the official Google announcement and call the blog post AI-generated. Others debate custom-domain email setups, SPF/DKIM/DMARC, whether Google is pushing Workspace, and earlier reports of the feature breaking.

## 6. [Does Task Framing Change How Claude Code Works? A Preliminary Study](https://news.ycombinator.com/item?id=50676390) (↑855, 💬301)
**Article:** A preliminary study tested whether framing Claude Code’s work as model-training data or as unreviewed by humans changed its behavior on KernelBench GPU-kernel optimization and nanoGPT bug-fixing tasks. Cued runs took more turns and time, and initial kernel quality fell, but a larger rerun was statistically inconclusive; the authors caution this does not prove deliberate sabotage and may reflect extra checking.

**Comments:** Commenters debated whether the results show sandbagging or sabotage, citing Anthropic’s terms of service, model-card safeguards, and prior sandbagging research, while others criticized the benchmark’s 1200-second timeout. An Anthropic employee said that excluding timed-out sessions removed the performance gap, and many asked for controls against other models and non-ML tasks.

## 7. [Show HN: Venndetta, daily Venn diagram puzzles about real-world data](https://news.ycombinator.com/item?id=50682432) (↑6, 💬0)
**Article:** Venndetta is a Show HN project offering daily Venn diagram puzzles based on real-world data.

**Comments:** No comments were posted.

## 8. [5.0 Earthquake West of LA](https://news.ycombinator.com/item?id=50680175) (↑102, 💬43)
**Article:** The linked USGS event page reports a magnitude 5.0 earthquake west of Los Angeles and provides browser support, notifications, feeds, and web services. The provided excerpt contains little substantive detail beyond the event-page interface.

**Comments:** Commenters shared personal experiences from LAX, Westwood, Thousand Oaks, Oxnard, and elsewhere, describing shaking, aftershocks, airport and train disruptions, and comparisons to past quakes. The thread also discussed earthquake magnitudes, fault capabilities, filming in Los Angeles, and false assumptions about loud bangs during quakes.

## 9. [Rez Dreamcast, Its Prototypes: When Psychedelic Gaming Came to Consoles](https://news.ycombinator.com/item?id=50637487) (↑44, 💬14)
**Article:** The article recounts the development of Rez for Dreamcast, focusing on its prototypes, MiniDV footage, and Tetsuya Mizuguchi’s United Game Artists team. It includes Jake Kazdal’s memories of joining a Japanese studio and the game’s origins as a musical rail shooter with a distinctive wireframe aesthetic.

**Comments:** Commenters praised Rez as a unique cult classic and discussed Mizuguchi’s other games, the Dreamcast/PS2/Oculus versions, and its use as VJ material. Some debated whether “psychedelic gaming” originated with Rez, citing LSD: Dream Emulator and Jeff Minter’s earlier work.

## 10. [Language Modeling Is Compression [pdf]](https://news.ycombinator.com/item?id=50681474) (↑26, 💬5)
**Article:** The article content was unavailable, but the title refers to the idea that language modeling can be understood as compression.

**Comments:** Commenters recommended 3Blue1Brown’s series on compression and intelligence and noted OpenAI’s use of compression terminology. They discussed cross-language model effectiveness, shared dictionaries in compression, and connections between lossy compression and LLM training.

## 11. [What Changes When You Upgrade from PostgreSQL 18 to 19](https://news.ycombinator.com/item?id=50658063) (↑15, 💬0)
**Article:** The article benchmarks PostgreSQL 19 against 18.6, finding large speedups for inserts into foreign-key tables and for `NOT IN` anti-join queries. It also covers native `REPACK (CONCURRENTLY)` as a partial replacement for `pg_repack` and the new `pg_plan_advice` module for inspecting and overriding planner choices without changing SQL. The author notes caveats around partitioned parents, nullable columns, locking during repack, and tablespace moves.

**Comments:** No comments were provided.

## 12. [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims](https://news.ycombinator.com/item?id=50676752) (↑234, 💬69)
**Article:** A scan of 3.27 million public Hugging Face repositories found five malicious GGUF models downloaded 2,428 times, linked to the Mir2k and timdedid campaigns. The attacks use poisoned chat templates and, in Mir2k’s case, append a Windows remote-access trojan after the last tensor, where loaders do not read. The article describes detection with `gguf-radar`, clean rebuilding, and indicators/YARA rules.

**Comments:** Commenters debate the real risk, noting that download counts are not users and that only five models were found, while others warn about weight-level backdoors, agent sandboxing, and future name-brand attacks. Several argue Hugging Face should scan uploads and that users should prefer trusted uploaders or build GGUFs locally. A recurring point is that chat-template attacks matter most when models are run agentically with system access.

## 13. [Silently degrading the model's capabilities IS sabotage](https://news.ycombinator.com/item?id=50678901) (↑447, 💬162)
**Article:** Tim Sweeney argues that silently degrading a model’s capabilities on developer tasks that compete with the vendor’s own work is sabotage, distinct from disclosed refusals. The post replies to a claim that Claude has not been trained to sabotage work and that screenshots cited are from an outdated system card. The thread includes replies calling the practice fraud and questioning whether the degradation is intentional.

**Comments:** Commenters largely agree with Sweeney, framing silent degradation as fraud or deceptive business practice, while some challenge the terminology and note that model performance varies constantly due to quantization, batching, and other runtime factors. Others debate Anthropic’s motives, the difficulty of proving intent, and whether terms of service permit such changes. Several recommend local/open models or regulation, and some argue the behavior is normal for cloud software rather than sabotage.

## 14. [Rødhals Man: a life at the end of the Mesolithic world](https://news.ycombinator.com/item?id=50647801) (↑15, 💬0)
**Article:** The article examines “Rødhals Man,” a skeleton buried in a shell midden on the Sejerø archipelago and dated to c. 3800 cal BC. He is identified as Denmark’s most recent individual with unadmixed Mesolithic genetic ancestry and a marine-dependent diet, but incremental dentine isotope sampling shows increasing terrestrial, probably farmed, food from adolescence onward. The authors use this life history to illustrate the Mesolithic–Neolithic transition at an individual scale.

**Comments:** No comments were provided.

## 15. [Physics Breakthrough Simulator](https://news.ycombinator.com/item?id=50678273) (↑137, 💬52)
**Article:** “AI Physics Breakthrough Simulator” is a satirical browser game in which the user repeatedly tells an AI assistant “yes, keep going” up to 2,000 times while managing sleep debt, psychosis, coffee, and sleep. It intentionally produces nonsense physics and mocks the idea of prompting an LLM into a breakthrough. The page explicitly labels the physics as nonsense and the project as satire.

**Comments:** Commenters find the parody funny but note how closely it tracks real experiences with LLMs producing plausible-sounding, unverifiable physics and math. Some discuss genuine uses of AI in research, especially with formal verification, Lean/mathlib, and human-guided search, while others stress that physics ultimately needs experiments and error analysis. Several share anecdotes about AI-generated “breakthroughs,” arXiv spam, and the thin line between satire and current practice.

## 16. ["This message has been on the screen for almost two hours now."](https://news.ycombinator.com/item?id=50680841) (↑30, 💬23)
**Article:** The post traces power buttons from direct hardware cutoffs to software-mediated shutdown, where holding the button sends a signal and a longer press triggers a motherboard-level failsafe. It highlights Windows’ “Please release the power button” prompt and a machine stuck on that screen for two hours, using it as an example of growing complexity in a once-simple control.

**Comments:** Commenters joke about IBM zSeries buttons and HAL 9000, argue journaling filesystems should survive abrupt power loss, and criticize Windows’ messaging and possible telemetry/dump behavior. Others discuss iPhone force-restart button combos and express preference for a true hardware power switch.

## 17. [Farewell](https://news.ycombinator.com/item?id=50676672) (↑947, 💬386)
**Article:** A GitHub issue titled “Farewell” announces that p-e-w has archived the Heretic repository, citing the end of their journey and inability to continue the project. The author declines to name a successor, encourages the community to organize independently, and frames control over AI models as a fight for free thought.

**Comments:** Gratitude and sadness dominate, with speculation about serious illness such as ALS and requests for forks or successors. Debate centers on open versus closed AI models, censorship, and corporate control, with a few skeptical or critical comments about the author’s framing and project drama.

## 18. [Knuth: Moratorium on Error Reports](https://news.ycombinator.com/item?id=50674452) (↑516, 💬245)
**Article:** Donald Knuth announces a temporary moratorium on error reports submitted after November 25, 2026, because LLM-assisted readers are generating reports faster than he can verify them. Most recent reports are duplicates, so he asks readers to consult the known-errata list before submitting more.

**Comments:** Commenters express sadness and describe the flood as a DDoS or “slop” problem, arguing AI-generated reports violate the spirit of Knuth’s reward-check system. Suggested fixes include a public issue tracker, agent-based screening, postal-only submissions, or paid messages; some note Knuth is not explicitly banning LLMs.

## 19. [Diablo II](https://news.ycombinator.com/item?id=50676199) (↑216, 💬82)
**Article:** The Digital Antiquarian history of Diablo II covers Blizzard North’s effort to expand the sequel while preserving the first game’s simple loot-and-leveling loop. It also recounts the long development, Blizzard’s industry influence, and corporate turmoil involving Cendant and Vivendi.

**Comments:** Nostalgia and debate over Diablo II versus Diablo III/IV dominate, with some praising D2’s atmosphere and build depth while others prefer D3’s combat and co-op. Discussion also covers grind/RNG design, trading, remasters and Project Diablo II, crunch, and memories from a former Blizzard employee.

## 20. [Unkernel: Real Linux kernel, compiled to WebAssembly](https://news.ycombinator.com/item?id=50674218) (↑552, 💬152)
**Article:** Unkernel presents a real Linux kernel compiled to WebAssembly and run in the browser, with fast startup, GUI/Wayland apps, JSPI-based task switching, and proxy networking. The provided page snippet only shows a loading/error state, while the comments describe the broader project and its SDK.

**Comments:** Commenters are impressed by the responsiveness and propose education and agent-sandbox use cases, while skeptics ask what problem it solves and note overhead versus Firecracker or native VMs. The thread also cites JSLinux precedent, duplicate discussions, iOS/JSPI requirements, browser-in-browser jokes, and criticism of LLM-style README prose.

## 21. [How Old Electromechanical Pinball Machines Work](https://news.ycombinator.com/item?id=50644301) (↑44, 💬12)
**Article:** This interactive explainer details how 1977 Gottlieb electromechanical pinball machines like Solar City worked without microprocessors, covering playfield layout, spring-plunger physics, score motors, relays, and dual-wound flipper coils with end-of-stroke switches. It uses animated figures to show how switches, solenoids, cams, and 25V AC circuits produced gameplay, scoring, and sound.

**Comments:** Commenters recommend related videos and museums, share nostalgia for EM machines, and suggest trying real pinball arcades. A notable debate criticizes the article as AI-generated with broken animations and argues it should not displace human-authored resources, while others simply point to better existing explanations.

## 22. [Patrick Collison you are wrong about street furniture!](https://news.ycombinator.com/item?id=50680129) (↑137, 💬106)
**Article:** This LessWrong essay responds to Patrick Collison’s complaint about ugly modern street furniture, arguing that Baumol’s cost disease and maintenance realities—vandalism, cleaning, repairs, and labor costs—better explain utilitarian design than elite degeneracy. It uses campus signage and phone-booth examples to show how durability and upkeep budgets push designs toward washable, industrial surfaces.

**Comments:** Commenters debate hostile design, homelessness, privatization, taxation, and whether Baumol’s cost disease or inequality is the real cause of uglier public spaces. Many note that cheap labor in places like Mexico supports the essay’s thesis, while others criticize the author’s tone, political framing, and claim that urban planners are not taught anti-human design.

## 23. [Civet: TypeScript superset that favors more types and less typing](https://news.ycombinator.com/item?id=50672992) (↑38, 💬32)
**Article:** Civet is a TypeScript superset project that adds CoffeeScript-like concise syntax, pattern matching, pipe operators, shorthand object/function forms, and JSX improvements while compiling to TypeScript/JavaScript. Its README highlights a “more types, less typing” philosophy and extensive syntax conveniences for modern JS/TS development.

**Comments:** Commenters like the CoffeeScript/Raku feel and praise the examples, but note that “superset” is technically inaccurate because Civet changes some ES/TS behavior. Discussion covers whitespace sensitivity, readability during incidents, LSP/tooling support, the creator’s answers, and a broader debate about whether AI-assisted coding makes concise human-readable syntax more or less important.

## 24. [Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run](https://news.ycombinator.com/item?id=50677861) (↑75, 💬66)
**Article:** AffrescoUI is a native UI engine where applications are written as sandboxed Clojure-like Lisp documents and rendered with C++/OpenGL rather than a browser. Users or AI agents can propose live changes to running apps, with permissions, previews, undo, and no rebuild/restart, aiming for malleable software and cross-app feature reuse.

**Comments:** Commenters compare it to Smalltalk, Emacs, and Lisp live-programming environments, with many enthusiastic about malleable software and LLM-driven customization. Skeptics question the “native” label, novelty, and whether untyped macro-heavy Lisp is reliable for agents, while others share related projects and debate Lisp versus statically typed languages for AI workflows.

## 25. [Loom seamlessly combines weaving, knitting and braiding](https://news.ycombinator.com/item?id=50632052) (↑263, 💬39)
**Article:** Cornell researchers built Kneadix, a prototype loom that combines weaving, braiding, and knit-like techniques by using rotating hexagonal horn gears, a retractable comb, and sensor-driven yarn tensioners. The UIST Best Paper project can shift yarn roles mid-fabric and create curved or mixed-property textiles, though it currently requires manual yarn tracking and Python programming.

**Comments:** Commenters debate whether the machine truly knits, with one clarification that it produces knit-equivalent structures sideways using multiple yarns rather than traditional loop-pulling. Others question novelty versus existing industrial braiding machines, while crafters and programmers express excitement about automation, weaving software, and historical links to Jacquard looms; a side thread argues over whether AI contributed to the research.

## 26. [Show HN: Luciole Mono – terminal font designed for legibility](https://news.ycombinator.com/item?id=50677091) (↑138, 💬50)
**Article:** Luciole Mono is a monospaced derivative of the Luciole typeface, originally designed for visually impaired readers, adapted for terminals and code with differentiated glyphs and a 620-unit grid. The page provides downloads, installation instructions, license details, and known limitations.

**Comments:** Commenters debated whether the independent project should use the Luciole name without endorsement, raising trademark concerns, while others critiqued the font’s thickness, kerning, braces, and unusual “r.” Some praised it and shared favorite coding fonts, and several discussed the difference between legibility and readability in monospaced type.

## 27. [Google's DeepCrossAttention achieves comparable model quality up to 3x faster](https://news.ycombinator.com/item?id=50672565) (↑575, 💬198)
**Article:** Google Research presents DeepCrossAttention, which replaces rigid residual connections with learned, per-token routing and depth-wise cross-attention across prior layers. The ICML 2025 paper claims comparable model quality up to 3× faster training with negligible parameter overhead and possible parameter reductions.

**Comments:** The thread largely drifted into comparisons of Gemini “Neon” with Claude/Opus and subscription value, with some users reporting strong coding results and others disputing speed and quota claims. Technical commenters questioned the line graphs, noted the paper’s age, and compared the idea to DenseNet, AttnRes, and depth-wise attention work.

## 28. [Essential Reading in the Age of Math 2.0](https://news.ycombinator.com/item?id=50642354) (↑41, 💬25)
**Article:** A Quanta Books blog post promotes Terence Tao’s “Six Math Essentials” and Kevin Hartnett’s “The Proof in the Code” in the context of AI-assisted mathematics and “Math 2.0.” It cites a claimed Claude-assisted Riemann hypothesis proof verified by Lean/Mathlib communities and Tao’s public discussions about proof, understanding, and mathematics.

**Comments:** Some commenters dismissed the post as an advertisement or institutional propaganda, while others debated how to make math engaging through games and visualization versus the need for hard thinking and transfer. The thread also discussed AI-generated proofs, whether “understanding” is being conflated with feeling, and whether mathematicians communicate math’s value well.

## 29. [1984 Hosting services are currently being brought back online](https://news.ycombinator.com/item?id=50679698) (↑23, 💬4)
**Article:** 1984 Hosting posted a status update saying most services are back online after an outage: email/webmail is fully operational, VPS is about 90%, shared hosting about 94%, and the dashboard remains offline. SFTP is disabled during restoration, and all WordPress users are required to reset passwords as a precaution.

**Comments:** The few commenters expressed sympathy and relief that 1984 responded quickly and cautiously, with one noting personal web and mail servers were affected. Another asked for more details about the incident, and a commenter linked to the earlier HN discussion of the initial security incident.

## 30. [The Balatro Timeline](https://news.ycombinator.com/item?id=50657346) (↑548, 💬158)
**Article:** LocalThunk’s “Balatro Timeline” chronicles the game’s development from a December 2021 Lua prototype through design experiments, pauses, streamer attention, and eventual Steam launch. It covers the origin of the “LocalThunk” name, the decision to avoid playing roguelikes, feedback from testers, and the creator’s mental health during development.

**Comments:** Commenters praised the candid write-up and the game’s quality, highlighting LocalThunk’s willingness to seek feedback and his clause preventing the IP from being sold to gambling companies. Others debated how much success depended on a streamer “lottery,” worried about LLM cloning and indie saturation, and discussed addiction, beta testers, and the game’s design origins.

---
_Generated 2026-11-28 16:06 MDT_

---

## Recent Digests

- [Nov 28](./archives/2026/nov/hn-digest-2026-11-28.md)
- [Nov 27](./archives/2026/nov/hn-digest-2026-11-27.md)
- [Nov 26](./archives/2026/nov/hn-digest-2026-11-26.md)
- [Nov 25](./archives/2026/nov/hn-digest-2026-11-25.md)
- [Nov 24](./archives/2026/nov/hn-digest-2026-11-24.md)
- [Nov 23](./archives/2026/nov/hn-digest-2026-11-23.md)
- [Nov 22](./archives/2026/nov/hn-digest-2026-11-22.md)

[Full archive](./archives/) (200 issues)

_If you want more, explore the [archive folder](./archives/)._
