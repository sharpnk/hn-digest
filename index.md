# HN Digest — December 1, 2026

## 1. [Amazon Ergo: A fast, cost-effective open-weights model](https://news.ycombinator.com/item?id=50718402) (↑584, 💬261)
**Article:** Amazon introduced Ergo, an open-weights agentic reasoning model for software engineering and agentic workflows, claiming strong coding benchmark results and top performance among U.S. open-weights models. It is offered on Bedrock with low token pricing, high throughput on Trainium3, zero data retention, and a custom open-weights license.

**Comments:** Commenters are impressed by the speed, low cost, and open weights, calling it a compelling option for agentic workloads. Skeptics question benchmark comparisons, the license’s model-as-a-service restriction, missing tool-calling on OpenRouter, and Amazon’s data/training incentives.

## 2. [Advent of Code 2026](https://news.ycombinator.com/item?id=50698717) (↑227, 💬460)
**Article:** The page announces Advent of Code 2026, providing the event calendar, login links, sponsor information, and minimal descriptive text. It serves as the entry point for the annual programming puzzle event.

**Comments:** Commenters largely discuss doing puzzles by hand or in new and esoteric languages as a way to counter reliance on AI, while noting the removal of the global leaderboard. Others share private leaderboards, alternative advent calendars, and a security anecdote about malicious posted solutions.

## 3. [ATProto's private data protocol is now in beta](https://news.ycombinator.com/item?id=50719485) (↑124, 💬43)
**Article:** The AT Protocol team launched the public beta of Spaces, extending atproto to permissioned/private data contexts ranging from personal journals to large communities while keeping data in users’ PDSes. The post describes SDK and documentation updates, ecosystem support, and Atmosphere Groups as an early group specification demonstrated by Grain.

**Comments:** Commenters debate whether Spaces improves decentralization or remains Bluesky-centric, citing VC ownership and centralized chokepoints. Supporters value data portability and self-hosting, while others ask about encryption, private repos, abuse and storage costs, and federated-private-data tradeoffs.

## 4. [Ty 1.0: Fast Python type checker and language server](https://news.ycombinator.com/item?id=50717444) (↑310, 💬75)
**Article:** Astral announced ty 1.0, a Rust-based Python type checker and language server claiming faster checking and editor updates than mypy, Pyright, Pyrefly, and Zuban, with OpenAI as a major adopter. It highlights gradual and set-theoretic typing, improved inference, and built-in support for Pydantic, Django, pytest, and attrs.

**Comments:** Commenters praise ty’s speed and editor responsiveness but criticize the announcement’s charts and benchmark presentation. Discussion compares ty with Pyrefly, basedpyright, and mypy, raises Django support gaps and OpenAI/Astral ownership concerns, and notes LSP multiplexing and ecosystem lock-in.

## 5. [GTA 6 and the Weaponization of Copyright](https://news.ycombinator.com/item?id=50720975) (↑71, 💬48)
**Article:** The author describes GitHub disabling his fork and about 10,100 repositories across Take-Two DMCA notices targeting GTA VI recompilation and fork networks, arguing the notices do not identify specific infringing code or assets. The post connects this to broader concerns about copyright enforcement against compatibility software and Microsoft/GitHub conflicts of interest.

**Comments:** Commenters are split: some say targeting leaked GTA VI material and cracking tools is expected, while others criticize Take-Two and GitHub overreach and note the difficulty of challenging DMCA claims. Threads debate clean-room and Wine/emulator analogies, piracy justifications, and whether developers should host elsewhere.

## 6. [15% of Black Friday and Cyber Monday Deals Were Fake](https://news.ycombinator.com/item?id=50721272) (↑15, 💬2)
**Article:** PriceLasso tracked 86,961 products from a month before Black Friday through Cyber Monday and found 15% of deals were fake: prices had been raised at least 5% and then “cut” back, with 54% still costing more than a month earlier. It reports Cyber Monday had a higher fake-deal share than Black Friday, lists store rates, and notes EU/US/California pricing rules while advising shoppers to check 30–60 day price history.

**Comments:** One commenter argues 15% is implausibly low, estimating 80%+ and counting spend-threshold promotions as poor deals. Another sarcastically claims fake deals are fine if buyers believe they got value, invoking efficient markets and revealed preferences.

## 7. [Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses](https://news.ycombinator.com/item?id=50717029) (↑280, 💬120)
**Article:** Requesty analyzed 30 days of coding-agent traffic and found 23.1% of Claude API bills went to rebuilding expired prompt caches versus 9.3% for GPT, driven mainly by Claude’s default 5-minute TTL versus GPT’s 30-minute TTL. Pauses of 5–30 minutes cost Claude 15.2% of its bill and GPT 0.8%, while both converge after 30 minutes; the post discusses 1-hour/12-hour cache options and keepalive pings.

**Comments:** Commenters clarify the findings apply to API-billed traffic: Claude Code subscriptions default main sessions to 1-hour cache and subagents to 5 minutes, and an Anthropic employee confirms the API options. Others discuss keepalive pings, /compact, cache settings/statusline, local/DeepSeek alternatives, and criticize the long AI-style article and clickbait title for omitting “API.”

## 8. [CellGemma: Predicting cell responses to help accelerate cancer research](https://news.ycombinator.com/item?id=50717614) (↑135, 💬29)
**Article:** Google DeepMind introduced CellGemma, an open Gemma 4 E4B-based model trained on 564 million cell states to predict cellular responses to small-molecule drugs, cytokines, CRISPR perturbations, and patient treatments on a single workstation GPU. It uses whole-gene tokens and biological context, and with academic partners helped identify drugs that sensitize resistant tumor cells to CAR T immunotherapy, verified in the lab.

**Comments:** Commenters praise AI-for-biology and Google/DeepMind’s societal focus, but some question the novelty and whether beating an average-response baseline is a major breakthrough. A larger debate pits hopes for cancer research against concerns about AI’s broader social impact, with pushback on dystopian framing and discussion of whether pathways/cell modeling is progressing.

## 9. [Cryptopocalypse](https://news.ycombinator.com/item?id=50716305) (↑384, 💬222)
**Article:** Ben Recht argues the recent “cryptopocalypse” rumors were irresponsible: Shor’s algorithm is decades old, practical quantum computers do not exist, and Anthropic’s actual result was a galactic quasipolynomial-time quantum algorithm against a particular post-quantum scheme—practically a nothing result. He criticizes Anthropic and commentators for letting RSA-breaking rumors spread and frames the episode as fear-marketing and a communications failure.

**Comments:** Commenters debate Recht’s fairness, noting Scott Aaronson’s quoted “bombshell” line was followed by caveats and that his post was mainly about math results, not an RSA break. Others criticize Anthropic’s rumor handling/fear marketing, speculate about NSA secrecy, and argue AI-accelerated math could eventually threaten crypto while quantum/post-quantum risks remain real.

## 10. [TCP/IP over the air with LinHT](https://news.ycombinator.com/item?id=50687515) (↑81, 💬11)
**Article:** M17 Project developers built FART (Fast Amateur Radio Transport) to carry IP packets over 70 cm amateur radio using LinHT handhelds and their SX1255 transceivers, going from idea to a 161.7 km link in six days. The system offers 13 modem profiles at 14–400 kbit/s, supports netcat and Quake III chat, and surfaced RF/charging issues while tuning for interactive traffic.

**Comments:** Commenters ask about US licensing and discuss radio hardware/modulation limits, including 4FSK versus SDR/IQ chips and achievable data rates. The thread mostly jokes about the FART acronym/title and shares corrected or geoblocked links.

## 11. [Micromorts – visualizing your chances of dying doing everyday activities](https://news.ycombinator.com/item?id=50715275) (↑262, 💬142)
**Article:** An interactive page visualizes 177 everyday risks in micromorts—a one-in-a-million chance of death—using primary-source death and exposure counts, 90% uncertainty ranges, and comparisons to a day of being 30. It explains the computations, caveats, log/linear scales, and sources, with a porcelain-figure dice-roll interface.

**Comments:** Commenters praised the porcelain visuals and concept but debated the log scale, the dice metaphor, and apparent inconsistencies such as anesthesia versus kidney donation. Others noted age and heart-attack skew, grouped-risk issues for air travel, mixed local/global odds, LLM-like wording, and a CPU-usage bug.

## 12. [Unnatural Maths](https://news.ycombinator.com/item?id=50720969) (↑10, 💬1)
**Article:** The LRB blog uses G.H. Hardy’s Riemann Hypothesis postcard anecdote to introduce the famous open problem and its formulations. It then describes Levent Alpöge’s 2026 claim, made “working with Claude,” of a proof backed by 17 million lines of Lean code that specialists verified within hours, while emphasizing that humans still lack a coherent mathematical understanding.

**Comments:** The sole comment compares the proof’s apparently arbitrary steps to Sylow theorems in algebra. It suggests some mathematical truths may be true through massive coincidence rather than a beautiful, interpretable cause.

## 13. [Z2RAM Claims SRAM Memory Speeds at Much Greater Density](https://news.ycombinator.com/item?id=50720630) (↑24, 💬4)
**Article:** IEEE Spectrum reports that Georgia Tech spinout Nagare Labs has raised $5 million from Playground for Z2RAM, a two-transistor, capacitor-free memory cell stacked vertically above CMOS. The company pitches it as an SRAM addition rather than a DRAM replacement, claiming 1–2 ns reads and first-generation density about five times SRAM, with long-term potential for much higher stacking.

**Comments:** Commenters questioned how the cell stores charge without a dedicated capacitor and recalled AMD’s failed Z-RAM licensing as a cautionary precedent. Others dismissed the Pat Gelsinger endorsement and joked about adding ECC.

## 14. [How Neo4j built a graph database in 20 years and 10 weeks](https://news.ycombinator.com/item?id=50611496) (↑64, 💬17)
**Article:** GDB-Engines examines why Neo4j, a 20-year-old graph database company, released Relate, an Apache-2.0 embedded in-memory graph database in Rust for AI-agent memory and sandboxes, in under three months. It places the launch in the context of Neo4j’s Cypher/GQL history, open-source licensing complications, and a wave of AI-assisted graph database releases.

**Comments:** A Neo4j staffer says Relate was built from scratch using agent-generated PRs but benefited from existing tests and 15 years of database design experience. Commenters debated whether it is a rewrite or a new product, saw a possible open-source ecosystem/enterprise upsell strategy, and expressed skepticism about graph databases and Neo4j’s market position; some suggested LadybugDB as an alternative.

## 15. [Michael Caine has died](https://news.ycombinator.com/item?id=50717648) (↑341, 💬141)
**Article:** Deadline’s obituary reports that Sir Michael Caine died at 93 in London, citing a family statement that he died peacefully at home surrounded by family. It recounts a six-decade, 160-film career including two supporting-actor Oscars for Hannah and Her Sisters and The Cider House Rules, plus Alfie, Zulu, The Italian Job, Sleuth, and Christopher Nolan’s Batman films.

**Comments:** Commenters offered tributes and favorite roles, quoting The Prestige, The Italian Job, Zulu, Muppet Christmas Carol, and Alfred in Nolan’s Batman films. The thread was largely nostalgic and celebratory, with discussion of his autobiography, audiobook narration, and memorable quotes.

## 16. [We detail the cost of a story, and how it's gone since we removed the paywall](https://news.ycombinator.com/item?id=50721097) (↑8, 💬1)
**Article:** The Salt Lake Tribune’s 2026 annual report examines the cost of producing journalism, estimating about $1,300 for a routine story and nearly $35,000 for a major data-center coverage project. It says removing the paywall went well, with 90% of May subscribers retained through October after switching to voluntary donations, and announces a Reporting Fund to build reserves and an endowment while protecting editorial independence.

**Comments:** The sole comment highlights the report’s claim that paywall removal produced 90% retention after subscribers were moved to voluntary donations.

## 17. [Amazon S3 now supports reading parts of multipart uploads in progress](https://news.ycombinator.com/item?id=50695740) (↑67, 💬12)
**Article:** Amazon S3 added a GetPart API that lets applications read a full part or byte range of an in-progress multipart upload, plus an event notification when each part arrives. AWS says this can parallelize upload and downstream processing for media ingest, transcoding, analytics, and AI transcription without changing upload workflows.

**Comments:** Commenters focus on potential media and genomics workflows, including starting processing, thumbnail generation, trimming, and live transcription before uploads finish. Some question whether arbitrary chunks are useful given codec dependencies, while others joke that S3 is becoming bloated by supporting unintended use cases.

## 18. [Bacteria Linked to Inflammatory Bowel Disease Identified with Help from Gamers](https://news.ycombinator.com/item?id=50720734) (↑15, 💬0)
**Article:** UC San Diego and McGill researchers used AI trained on data from about 20,000 Borderlands 3 players’ Borderlands Science minigame to identify two gut microbial signals associated with inflammatory bowel disease: Alistipes and Pseudoruminococcus. The study argues citizen-science games can support biomedical discovery at large scale.

**Comments:** No comments were posted.

## 19. [Goals don't work. Rely on your values](https://news.ycombinator.com/item?id=50713342) (↑363, 💬147)
**Article:** The post argues that goals often fail because they require changing daily routines, and proposes focusing instead on the content of everyday life, reflection, and values-aligned direction. It describes nightly reflection and daily planning across life areas as a bottom-up alternative to goal-setting.

**Comments:** Commenters largely agree that systems, values, or expectations matter but debate whether goals are truly ineffective, with many noting goals and values can complement each other. Threads cite burnout, Scott Adams’s goals-vs-systems framing, Atomic Habits, Acceptance and Commitment Therapy, implementation intentions, and the risk that “values” becomes another vague goal.

## 20. [The invention of the supermarket](https://news.ycombinator.com/item?id=50715208) (↑36, 💬7)
**Article:** The article traces the supermarket’s origins to the 1912 Marketeria in Butte, Montana, and Clarence Saunders’s Piggly Wiggly layout, explaining how self-service shifted labor to customers and required standardized packaging and pricing. It argues the impersonal model lowered prices and, in some contexts, reduced racial and class discrimination at checkout.

**Comments:** Commenters add examples of clerk-service retail persisting in Guatemala and discuss how supermarket layouts function as advertising by forcing customers past more products. Others note the shift back toward app-based pickup, share local supermarket history, and recommend books on the grocery industry.

## 21. [Baggins End](https://news.ycombinator.com/item?id=50713737) (↑81, 💬39)
**Article:** The site is a historical archive celebrating Baggins End, the student-built fiberglass dome housing cooperative at UC Davis founded in 1972. It collects founder stories, construction photos, early drawings, press, videos, and 50th-reunion material for a project planned as a seven-year experiment but still active after 50 years.

**Comments:** Alumni and visitors describe the Domes as a magical, community-oriented place with shared dinners, low rent, and unusual spaces, while acknowledging practical flaws in dome living. Threads discuss the community’s 2011 survival under the Solar Community Housing Association, the Tolkien-derived name, and a sharp debate over whether the website adequately explains what Baggins End is.

## 22. [Coalescing small writes on object storage](https://news.ycombinator.com/item?id=50679125) (↑8, 💬0)
**Article:** S2 explains how it reduces object-storage request costs by packing small segments from many quiet streams into shared objects, rather than issuing one PUT per stream segment. The post covers segment tiering, hot-versus-quiet stream skew, packed-object reads, space and read amplification, and compaction as a future mitigation.

**Comments:** No comments were posted.

## 23. [Cause of FAA systems failure that grounded flights identified, L3Harris says](https://news.ycombinator.com/item?id=50710127) (↑174, 💬158)
**Article:** FAA administrator Bryan Bedford and contractor L3Harris explained the November 13 nationwide ground stop as stemming from a router installation over a faulty fiber line that caused a signaling flood on a backup copper line. L3Harris cited incompatibility between router types after a copper-to-fiber upgrade, affecting 17 of 22 en route centers; the company says it has taken immediate steps and requested a software fix.

**Comments:** Commenters are skeptical and technical, speculating about broadcast storms, spanning-tree failures, missing rate limits, TDM-to-IP bridging, and inadequate testing or monitoring. Many criticize legacy equipment and single-point failure, debate accountability and the earlier AI-related narrative, and argue over whether copper-to-fiber migration was the underlying trigger.

## 24. [Roald Dahl's contribution to neurosurgery: the Wade-Dahl-Till shunt](https://news.ycombinator.com/item?id=50681678) (↑139, 💬36)
**Article:** The article recounts how Roald Dahl’s son Theo developed hydrocephalus after a 1960 taxi accident, leading Dahl to work with toymaker Stanley Wade and surgeon Kenneth Till on the Wade-Dahl-Till shunt and introducer. The stainless-steel WDT valve was cheaper and designed to avoid obstruction, was used in roughly 2,000–3,000 children, and was superseded by newer valves; Theo’s condition arrested before he received it.

**Comments:** Commenters admire Dahl’s unusually varied life and the parent-driven medical innovation, comparing it to Lorenzo’s Oil and discussing cerebral debris and shunt design. The thread also digresses into Dahl’s short stories and a heated debate over his antisemitism, plus confusion over the ambiguous “two to 3,000” figure.

## 25. [Neural Amp Modeler (Nam) Architecture 2 (A2)](https://news.ycombinator.com/item?id=50692129) (↑26, 💬8)
**Article:** TONE3000 announces Neural Amp Modeler Architecture 2 (A2), developed with NAM creator Steve Atkinson, claiming higher accuracy than Neural DSP V2, ToneX V2, and Line 6 Proxy in quantitative and blind listening tests. A2 is open source, with A2-Full for DAWs using less CPU and A2-Lite running at 50% CPU on a $3 ARM Cortex-M7 chip; Blackstar, Darkglass, HeadRush, and others are supporting it.

**Comments:** Reactions are mixed: some praise NAM’s open ecosystem, portability, DIY potential, and sound quality, while others prefer tube amps and criticize NAM hype and gear-forum pressure on manufacturers. Commenters also discuss compute footprint, practical gigging setups, and whether modeled amps can capture distinctive pickup and playing nuances.

## 26. [Caveling-2-Mini (post-trained/fine-tuned Inkling-2-Mini)](https://news.ycombinator.com/item?id=50721160) (↑3, 💬0)
**Article:** Caveling-2-Mini is a post-trained/fine-tuned version of Thinking Machines’ Inkling-2-Mini designed to reduce excessive reasoning loops. It claims to retain 100.5% of base accuracy on text benchmarks with 43.1% fewer reasoning tokens and open weights under Apache-2.0.

**Comments:** No comments were provided.

## 27. [Show HN: A GUI for polishing the text your coding agent writes](https://news.ycombinator.com/item?id=50713581) (↑190, 💬89)
**Article:** Draftmux is a GUI editor for refining text written by coding agents, with live previews for GitHub, Slack, rich text, or plain text. It supports selection-level rewrites, chat-based edits, handoff back to the originating agent, and file editing via command line.

**Comments:** Commenters debated whether AI-generated prose still reads as AI-shaped even after polishing, and some questioned the need for a dedicated tool versus prompting or CLAUDE.md rules. Others praised the workflow, shared similar annotation/review tools, and raised concerns about harness-specific integrations and declining writing skills.

## 28. [Backblaze sending the names of files on B2 to an ad tracker again](https://news.ycombinator.com/item?id=50717723) (↑217, 💬40)
**Article:** The story reports that Backblaze B2 was again sending uploaded file names to an ad tracker, with one commenter noting the payload was base64-encoded and gzip-compressed and later saying it also included file hashes. The report prompted discussion of opt-outs, privacy policy timing, and whether the data is for ads or broader surveillance.

**Comments:** Commenters strongly criticized Backblaze over privacy and trust, recommending encrypted backup tools such as restic, borg, rustic, or rclone crypt and describing migrations to alternatives like Hetzner. Some debated whether the encoding was intentional obfuscation or normal analytics behavior, while others raised support, reliability, and company-culture complaints.

## 29. [C++ needs to catch up](https://news.ycombinator.com/item?id=50712143) (↑281, 💬299)
**Article:** Vinnie Falco argues C++’s bigger problem is not memory safety but its weak library ecosystem, package management, and composability, which led him to build a new project in Rust. He cites missing official SDKs, CMake/vcpkg/Conan friction, and Rust’s Cargo-based dependency workflow as reasons C++ struggles for new network, AI, and desktop projects.

**Comments:** Many commenters agreed that C++’s build and dependency experience is painful and that Rust offers better developer experience, with some calling C++ increasingly niche or “walking dead.” Others pushed back or qualified the argument, citing C++’s continued role in games and AI infrastructure, Bazel/Nix/ESP-IDF as partial fixes, standards-committee tradeoffs, supply-chain concerns, and cultural rather than purely technical obstacles.

## 30. [Jovial J73 Compiler](https://news.ycombinator.com/item?id=50721114) (↑6, 💬0)
**Article:** The GitHub project is a native compiler for JOVIAL J73, a 1959 military programming language, built in Rust with LLVM and offering executable, C, LLVM IR, object, and AST outputs. It includes an LSP, examples, prebuilt binaries, and notes a possible C rewrite for embedded use.

**Comments:** No comments were provided.

---
_Generated 2026-12-01 16:05 MDT_

---

## Recent Digests

- [Dec 1](./archives/2026/dec/hn-digest-2026-12-01.md)
- [Nov 30](./archives/2026/nov/hn-digest-2026-11-30.md)
- [Nov 29](./archives/2026/nov/hn-digest-2026-11-29.md)
- [Nov 28](./archives/2026/nov/hn-digest-2026-11-28.md)
- [Nov 27](./archives/2026/nov/hn-digest-2026-11-27.md)
- [Nov 26](./archives/2026/nov/hn-digest-2026-11-26.md)
- [Nov 25](./archives/2026/nov/hn-digest-2026-11-25.md)

[Full archive](./archives/) (203 issues)

_If you want more, explore the [archive folder](./archives/)._
