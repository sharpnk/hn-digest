# HN Digest — December 30, 2026

## 1. [Ladybird is now available for Windows](https://news.ycombinator.com/item?id=51120999) (↑727, 💬353)
**Article:** Ladybird announced its alpha for Windows as version 2026.53.0, a native x64 build sharing the same engine as macOS/Linux and using Direct3D, GPU video decoding, sandboxing, Windows integrations, and auto-update. The team says Windows is its youngest platform and will have platform-specific bugs, invites crash/site reports, and makes no security promises for the alpha.

**Comments:** Commenters are largely enthusiastic, praising Ladybird's speed, small footprint, alpha usability, and potential as a non-Chromium embeddable engine; several report uBlock Origin working via a Firefox XPI and fast rendering, while others note anti-bot blocks, certificate/self-signed failures, lag, and missing ARM64/portable/iOS builds. Recurring debates cover long-term funding/monetization, bundled third-party libraries, and privacy/security trust; a few hostile or skeptical comments appear alongside many daily-driver and donation reports.

## 2. [How LLMs work, an intuitive and visual guide](https://news.ycombinator.com/item?id=51120884) (↑519, 💬101)
**Article:** The article is an interactive, visual walkthrough of how LLMs work, beginning with bigram next-token probability tables, tokenization, and autoregressive generation before explaining why limited context motivates transformer-based models. It describes how a transformer computes a fresh probability distribution over tokens for each input via weights and matrix operations, then begins a forward-pass walkthrough.

**Comments:** Commenters widely praise the guide's visual/interactive explanations and compare it with Wolfram's and Karpathy's tutorials, but many complain about mobile/iOS layout, overlapping diagrams, dimmed text, and reader-mode breakage. A recurring debate asks how LLMs handle full prompts, reasoning, tool use, and agency rather than simple completion, with replies explaining prompt templates, chain-of-thought/RL, and latent-space representations; others discuss whether LLM concepts can be compared to human cognition.

## 3. [RSS is the best social media network/platform/protocol, here's why](https://news.ycombinator.com/item?id=51123718) (↑174, 💬58)
**Article:** The essay argues that large social networks, like earlier liberating technologies such as the clock and automobile, have become sources of compulsion and corporate control, and that RSS offers a slower, more deliberate, notification-free way to follow writers and communities. It praises RSS's simplicity and self-hostability over ActivityPub, while acknowledging feed overload and the need for pruning.

**Comments:** Commenters broadly agree RSS is valuable for chronological, low-notification reading and self-hosting, but several argue it is not social media and lacks discovery, replies, and audience-privacy controls; others highlight monetization/adtech resistance and AI/bot scraping as structural problems. Suggestions include rss2email, NetNewsWire, NewsBlur, webrings, and filtered firehoses, with side debates on whether all social networks are bad, engagement algorithms, car culture, and the phrase "here's why."

## 4. [Ask HN: Is requiring Full Disk Access for a coding test normal now?](https://news.ycombinator.com/item?id=51090202) (↑1050, 💬704)
**Article:** An Ask HN post describes a 90-minute HackerRank assessment whose macOS desktop app requires Screen Recording, Accessibility, and Full Disk Access before showing any question. The poster notes HackerRank's documentation does not mention those broad permissions, says they walked away, and worries about candidates without leverage.

**Comments:** The thread is overwhelmingly opposed, calling the requirement abnormal and a security risk, citing fake-interview malware and breaches, and recommending refusal or use of a disposable VM/burner machine rather than granting broad access on a personal or work laptop. Some note proctoring software commonly requests similar permissions for exams, but most argue the trust and imbalance-of-power problem remains; suggested alternatives include employer-provided devices, live interviews/oral follow-ups, and avoiding HackerRank-style automated tests.

## 5. [Shrooms.md – recreational drugs for your agent](https://news.ycombinator.com/item?id=51120843) (↑285, 💬92)
**Article:** The GitHub repo "shrooms.md" is a playful "agent skill" that feeds an LLM a psychedelic-themed prompt intended to recontextualize its context, induce "ego death," and stimulate novel ideas, with light/common/heroic doses and an MIT license. It references a 1966 study on psychedelics and creative problem-solving and is framed as a joke/skill for after-work agent sessions.

**Comments:** Commenters find the concept funny and intriguing, reporting mixed results: some models produce imaginative or absurd outputs, others refuse or trigger safeguards, and some see little difference from ordinary prompting. The discussion debates whether such prompts can genuinely increase variance beyond temperature, whether changes need weight/circuit-level intervention, and how it relates to jailbreaking, memory/dream commands, and prior agent-drug projects; some note it appears AI-generated and mostly a gimmick.

## 6. [Two disjoint Riemann Hypothesis proofs in constantterm/gln, no Challenge.lean](https://news.ycombinator.com/item?id=51123175) (↑48, 💬24)
**Article:** The article describes two disjoint Lean 4 proof cones in the anonymous `constantterm/gln` repository that claim to prove the Riemann Hypothesis and related results, landing directly on standard Mathlib zeta definitions rather than `Challenge.lean`. It says the proofs use planar-circuit diagonalization and continuous-rank Arakelov ultralimits, with static checks reporting no `sorry`, custom axioms, or kernel bypasses, and independent MIT tracker checks reportedly passing.

**Comments:** Commenters debate the anonymous release and possible identity of the author, with several suggesting it is Alpöge or an AI-assisted project and arguing that anonymity does not change the mathematics. Others focus on the claimed broader significance—generalizing function-field proofs and possibly proving GRH—while a few express skepticism about AI-generated material, statement auditing, and whether verification was run on the two proof cones directly.

## 7. [Down the USB-C rabbit hole](https://news.ycombinator.com/item?id=51121362) (↑241, 💬139)
**Article:** The author recounts USB-C compatibility problems caused by non-compliant devices and adapters, including a cheap Ethernet switch missing the 5.1 kΩ CC resistors needed for USB-C-to-USB-C power. The article also explains orientation-dependent USB-C female-to-USB-A adapters, USB 3 interference with 2.4 GHz devices, prohibited splitters/extensions, cable-length limits, and power renegotiation on multi-port chargers.

**Comments:** Commenters share similar experiences with cheap USB-C devices that only charge from USB-A cables and discuss workarounds, testers, and tools for identifying cable capabilities. Several criticize USB-IF standards and labeling, note RF interference and power renegotiation issues, and debate whether USB-C is truly better than barrel jacks or older connectors; others welcome USB-C standardization despite non-compliance problems.

## 8. [Nobody asked for this AI future](https://news.ycombinator.com/item?id=51123733) (↑111, 💬73)
**Article:** Nate Silver argues that most people outside the AI bubble do not want the future AI labs are promising, especially the rapid obsolescence of human labor, and predicts a major backlash in 2027. He identifies three problems: people’s preference for meaningful work, AI elites’ sense of inevitability, and the fact that those predicting disempowerment will likely remain powerful.

**Comments:** The thread debates whether people actually want work-free lives, whether UBI or redistribution is politically feasible, and whether capitalism itself drives AI displacement. Many commenters discuss purpose, social unrest, inequality, and Star Trek-style post-scarcity futures, while others push back on Silver’s framing or argue that progress was never “asked for.”

## 9. [My Dinner with Rasputin (1924)](https://news.ycombinator.com/item?id=51122861) (↑32, 💬9)
**Article:** This Longreads piece reprints Teffi’s 1924 memoir essay about two encounters with Rasputin, presented through her witty but increasingly ominous recollections of pre-revolutionary Petersburg. It is framed as a humorous yet dark portrait of Rasputin as a manipulative, legendary figure trusted by the last Tsar.

**Comments:** Commenters note the essay’s plain narrative style and compare Rasputin to modern manipulative figures such as Elizabeth Holmes. Several make Boney M jokes and note that Rasputin was killed on December 30th, while one commenter links to the earlier Hacker News discussion.

## 10. [Terminal Graphics Kit](https://news.ycombinator.com/item?id=51123381) (↑29, 💬17)
**Article:** Terminal Graphics Kit (`tgk`) is a Rust library and CLI for rendering interactive graphics, charts, diagrams, live web previews, and WebGL/wgpu content directly in the terminal, including over SSH. It includes a Claude Code plugin so an agent can draw charts, preview local web pages, and display live-updating data inside the conversation.

**Comments:** Commenters call the project impressive and surprising, especially its 3D and web-content rendering, and discuss possible uses like agent previews and terminal-based visualization tools. Some question whether this should just be a GUI application, raise SSH security concerns, or ask why Claude Code is involved; the author/replier clarifies that Claude Code is only one integration and that tmux passthrough and partial updates are handled.

## 11. [Past Imperfect: The art of telling the full story](https://news.ycombinator.com/item?id=51122943) (↑20, 💬4)
**Article:** Yiyun Li's Yale Review essay reflects on the "why" questions readers ask writers, arguing that explanation and justification are detrimental to writing, and discusses the capital "I," her relationship with Edmund White, and writing as "medical procedure" requiring distance. It transitions into a childhood story in Beijing about a transferred classmate accused of theft and sentenced to "total invisibility," whom the author befriended until the teacher offered the girl a way out.

**Comments:** With only four comments, the thread is largely off-topic wordplay, including the eleven-"had" sentence puzzle and a "that" sentence. One commenter offers an emotional reaction, calling the author "a desperately lost and broken person, telling their story with extreme skill," while another asks, apparently absurdly, whether it is "fully open source."

## 12. [Show HN: Strict – Peer-to-peer Mac screen sharing powered by Tailscale](https://news.ycombinator.com/item?id=51122864) (↑36, 💬13)
**Article:** Strict announces peer-to-peer Mac screen sharing over Tailscale, built on ScreenCaptureKit and hardware VideoToolbox HEVC/H.264 encoding with zero-B-frame delay, plus zero-copy IOSurface decoding and a 24-byte input packet for native-feeling pointer control. It auto-approves connections between machines under the same Tailscale user (avoiding the need for someone to click "Accept" on a headless Mac), targets headless Mac mini/CI use cases, is free, and requires macOS 26+ on Apple Silicon.

**Comments:** Commenters question what it solves given existing Apple Screen Sharing, Tailscale-based access, or Parsec/RustDesk/Jump Desktop/Sunshine+Moonlight, while the author explains he built it for CI machines where SSH breaks down at Keychain or notarization prompts. Criticisms include the misleading "powered by Tailscale" phrasing, ScreenCaptureKit's periodic permission prompts, and FileVault issues on remote restarts; requests include screenshots, benchmarks, and corporate provenance details.

## 13. [A list of websites that are closed for the holidays](https://news.ycombinator.com/item?id=51117176) (↑351, 💬209)
**Article:** Adrian Krebs has compiled a live, GitHub-open list of 140 organisations across 18 countries whose online services are offline or restricted from December 2026 into January 2027, attributing them to either precautionary cybersecurity measures or incident recovery. The browsable table includes category and country filters, reasons quoted from notices, date ranges, sources, and screenshots.

**Comments:** Commenters highlight notable cases such as DigitalOcean's Paperspace platform (offline since Dec 22 with unclear communication on billing), Hanseatic Bank's nine-day silence before disclosing a cyber incident, iCIMS/GitHub careers, and the ABA's month-long outage blamed on "AI-powered malicious activity." Broader debates centre on whether shutdowns reflect poor security hygiene, the new normal of "security over availability," and suggestions like static HTML, analog services, or future "serversitter" roles.

## 14. [SpaceX used Anthropic AI to train Grok](https://news.ycombinator.com/item?id=51121955) (↑357, 💬268)
**Article:** A New York Times report alleges SpaceX used Anthropic's Claude AI for work and coding while also using Anthropic model outputs to train its own Grok models, after which Anthropic complained and SpaceX's access was cut off. The report notes SpaceX is also a compute provider to Anthropic, and shares reportedly fell following the story.

**Comments:** The dominant view is that nothing significant is wrong here — distillation is widely practiced, likely a ToS rather than legal issue, and Musk already admitted under oath that xAI distilled other models. Others question the NYT's motives for suing OpenAI but not Anthropic, criticize the article's ambiguous wording, and argue the real damage is reputational: it suggests xAI cannot reach the frontier without distilling others.

## 15. [ARMing Java: digging into an obscure hardware JVM](https://news.ycombinator.com/item?id=51076195) (↑145, 💬45)
**Article:** The article explains why hardware Java execution made sense around 2000, when Java ME devices had 160–512KB of total memory, making JIT compilation or interpretation impractical. It details ARM's Jazelle, which used a BXJ instruction to enter bytecode mode, executed common Java opcodes in hardware with a programmer-supplied table of software fallbacks, and declined as RAM and CPUs improved and Android's Dalvik/ART sidestepped it. The author then finds a Jazelle-capable Raspberry Pi 1 Model B+ (ARM1176JZF-S), builds a tiny JVM, and documents previously undocumented behaviour including the c4 register and nine hardware-accelerated operations.

**Comments:** The thread is enthusiastic and nostalgic, with an ex-ARM employee recalling the hardware block's codename "Ninja" versus software "Turtle," and the author hosting an AMA; readers praise the writing and note prior art like Transmeta's Crusoe, Java Card on SIMs, and an unused Jazelle core in the 3DS. Documenters explain why Jazelle was undocumented — ARM's proprietary licensing and a Sun IP-wrangling compromise — while side discussions cover armv6 distro support (Gentoo, Alpine), hardware WASM designs, and questions about microarchitecture limits.

## 16. [Why you can't have more than 2,322,868 similarly‐named files in a Windows dir](https://news.ycombinator.com/item?id=51097477) (↑55, 💬17)
**Article:** The article explains how Windows generates 8.3 short-name aliases and why exhausting them for similarly named files eventually hits a limit of 2,322,868 files per directory. It details the fallback schemes from numeric suffixes to hash-based names and progressively shorter names, ending in a filesystem limitation error.

**Comments:** Commenters discuss disabling 8.3 name generation per volume with `fsutil`, noting that legacy installers and registry entries may still depend on short names. Several highlight the practical performance cliff well before the numeric ceiling and describe tiered directory schemes as a common workaround.

## 17. [Grace: a systems language that proves its own code](https://news.ycombinator.com/item?id=51124433) (↑4, 💬1)
**Article:** Grace is presented as a self-hosted systems language and compiler for x86-64, ARM64, and WebAssembly, with claims of strong benchmark results against Rust, Clang, and Blood. It emphasizes static verification, arena-based memory management, algebraic effects, supercompilation, native/web UI support, and a compiler/runtime written in Grace.

**Comments:** The single comment is skeptical, asking why readers should care about this “vibe coded” systems language with a prover compared with existing alternatives. No substantive debate or consensus appears.

## 18. [Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color [video]](https://news.ycombinator.com/item?id=51118740) (↑161, 💬45)
**Article:** The talk examines terminal-emulator fingerprinting through crafted escape sequences and “answerbacks,” showing how much information terminals may reveal about version, size, fonts, and environment. It connects this to historical terminal security issues and argues that terminal trust models are immature, with a demo for participants to inspect their own leaks.

**Comments:** Commenters share related fingerprinting techniques such as Unicode width measurements, cursor-position-report latency, and window-decoration detection, and discuss the public demo service. Debate centers on mitigation: whether to prune legacy terminal features, make replies coarser, or require consent, with concern that multiplexers and legitimate feature detection complicate fixes.

## 19. [Why Copenhagen is the coolest place to knit](https://news.ycombinator.com/item?id=51102497) (↑9, 💬3)
**Article:** The article content was unavailable; commenters quote an archived description of Copenhagen’s knitting and textile-craft scene, including workshops, fashion runways, and tourist “yarn crawls.”

**Comments:** The small thread wonders whether Copenhagen’s visibility reflects a promotional campaign and notes anecdotal popularity of knitting and needlepoint among older Danes, possibly extending to younger people.

## 20. [Withings' reverses banning GrapheneOS after pressure](https://news.ycombinator.com/item?id=51121469) (↑175, 💬51)
**Article:** Withings says its Android app update introduced a security-related change that affected users outside the Play Store, and it is reversing the change. Version 27.01, scheduled for January 4, will restore access as before, with a gradual rollout and an apology.

**Comments:** Commenters welcome the reversal and praise companies for responding to feedback, but many question Withings’ claim that the ban was unintentional because release notes explicitly named GrapheneOS. Discussion covers Play Integrity’s role, vendor security versus user security, GrapheneOS’s blunt communication style, and alternatives for using Withings devices without the official app.

## 21. ['I'd like to speak to a human.' In California, that will soon be a right](https://news.ycombinator.com/item?id=51119124) (↑452, 💬243)
**Article:** The article content was not available, but the discussion references a new California law (AB 1609) requiring large private businesses — those with over $500M in national gross annual revenue — to let customers request a human agent, disclose when a chatbot is AI, and make a good-faith effort to connect users within 15 minutes. The bill caps cumulative hold time at one hour, excludes free-tier users, hospitals, and consumer reporting agencies, carries civil penalties up to $5,000/$10,000, has no private right of action, and takes effect January 1, 2027.

**Comments:** Commenters broadly welcomed the law while doubting its teeth: many argued that a human reading from a script or a chatbot has little value without real authority to resolve problems, citing banks, Uber, Lyft, Amazon, and Meta support runarounds. Recurring concerns included companies complying in bad faith (meat-proxy operators reading bot output, AI that passes as human), the impossibility of enforcement against international firms or disguised AI voices, and whether mandating human support is a local optimum that will look absurd if AI support becomes genuinely superior. A few dissented, saying nobody should be compelled to staff human agents and that the real right should be knowing whether you're talking to AI.

## 22. [Spooky False Sharing at a Distance](https://news.ycombinator.com/item?id=51076460) (↑46, 💬0)
**Article:** The author documents an unexpected false-sharing effect on an Apple M5 Pro, where atomic read-modify-write operations in per-thread private memory slow down 3-4x when unrelated read-only loads occur in a shared region, with transition points around 4.5 KiB and 32 KiB of separation. Performance only normalizes once private writes are at least 32 KiB from shared reads — far beyond the usual one- or two-cache-line padding — and a further regression appears at 7 threads versus 6, aligning with the chip's 6-core clusters. The author offers no explanation beyond a vague guess about the prefetcher and publishes the Rust benchmark code.

**Comments:** No comments were posted.

## 23. [A rare portrait of the newsroom on the night the Titanic sank](https://news.ycombinator.com/item?id=51077779) (↑157, 💬106)
**Article:** The New York Times piece presents a rare photograph of its newsroom on the night the Titanic sank in April 1912, along with reporting on how the paper covered the disaster, which it describes as helping invent modern disaster journalism. (The linked text is paywalled; commenters shared an archive link and the image directly.)

**Comments:** Discussion focused largely on the photograph's aesthetics, with commenters noting the ubiquitous suits, ties, and hats, women's complete coverage, and the era's paper-strewn, pre-digital office atmosphere; several debated whether this reflected formality or simply class-appropriate workwear, and whether society has "relaxed" or merely lost dynamic range in dress. Others questioned the NYT's self-congratulatory framing, remarked on employees who appear to be smiling or joking, noted a visible fingerprint on the image, and complained about the interactive article's paywall and popup-heavy presentation. A few skeptical comments about the photo and its context drew pushback for over-interpreting expressions.

## 24. [An Iron Will: The Hidden Risks of Cast Iron Beams (2005)](https://news.ycombinator.com/item?id=51099302) (↑21, 💬3)
**Article:** The article surveys the 19th-century rise and abandonment of cast-iron beams, which were strong in compression but brittle and unpredictable in tension, leading to beam designs with enlarged lower flanges and to structural collapses including the 1847 Chester Dee bridge failure (5 dead) and the 1879 Tay Bridge disaster. It details how unscrupulous foundries disguised flaws with lead or "Beaumont's Egg," notes that wrought iron and later mild steel replaced cast iron for beams, and includes tables for distinguishing materials visually. It warns that legacy cast-iron beams still fail today, citing a 2002 collapse at 2 Hyde Park Gardens in London caused by a beam whose hidden casting flaw had been filled with lead, worsened by accumulated roof loads and corrosion.

**Comments:** Commenters noted cast iron's continued utility elsewhere, with one describing it as essentially iron-and-carbon concrete that excels at vibration damping and self-lubricating bearings, making it ideal for machine tool castings. Another mentioned rarely seeing cast beams in the rust-belt US, mostly steel. A third expressed enthusiasm for the historical engineering progression — asymmetric flanges, and oxidizing carbon out to make wrought iron — comparing it to a technology-tree game.

## 25. [Marjorie Rice’s Secret Pentagons (2017)](https://news.ycombinator.com/item?id=51097614) (↑23, 💬1)
**Article:** The obituary profiles Marjorie Rice, a San Diego homemaker with one year of high-school math who, after reading Martin Gardner's Scientific American column in 1975, developed her own notation and discovered four previously unknown families of tessellating convex pentagons plus nearly 60 tessellations, later confirmed by tiling expert Doris Schattschneider. Rice kept her work hidden from her family for a time, declined to lecture out of shyness, and died at 94 in 2017 — before learning that Michaël Rao's computer-assisted proof established there are exactly 15 families of convex pentagons that tile the plane, including her four. The piece also notes other amateur contributors and her Escher-like artwork based on her patterns.

**Comments:** The single commenter marveled at the story, suggesting some areas of mathematics are especially well suited to amateur minds and that human visual recognition may have outpaced formal mathematical description. They also noted that these pentagon tilings are deceptively error-prone to assess visually, citing a known example of a false tiling proof.

## 26. [IBM ends U.S. visa sponsorship for most positions in its consulting division](https://news.ycombinator.com/item?id=51121758) (↑230, 💬174)
**Article:** IBM is ending U.S. visa and green-card sponsorship for most sponsored positions in its consulting division, giving affected workers until Dec. 31, 2026, to relocate abroad or leave, reportedly with three months’ severance. The article frames the move amid increased Trump-administration scrutiny of employer-sponsored immigration and notes H-1B grace-period and green-card rules that may affect workers.

**Comments:** Commenters debate the article’s accuracy, with some saying IBM is specifically stopping new/renewed H-1B petitions in IBM Consulting and may shift toward L-1 visas, while others focus on visa abuse, body shops, “indentured servitude,” and the system’s unpredictability. Threads also discuss AI and the tech job market, whether layoffs should block H-1B sponsorship, and the broader effects of U.S. immigration policy, including possible talent migration to Canada.

## 27. [SectorC: A C Compiler that fits in the 512 byte boot sector](https://news.ycombinator.com/item?id=51104448) (↑87, 💬8)
**Article:** SectorC is an x86-16 assembly C compiler that fits in a 512-byte boot sector and supports a subset of C sufficient for small real programs, including globals, functions, conditionals, loops, pointers, and inline machine code. The README includes example programs, the accepted grammar, and says it is likely the smallest C compiler ever written, while acknowledging it is probably not practically useful.

**Comments:** Commenters largely push back on calling it a C compiler, noting it lacks arrays, structs, function arguments, and locals and is therefore a compiler for a small C fragment rather than useful for bootstrapping most C programs. Others find the feat impressive, note the project is not new, and discuss whether a 1,024-byte version or 16-bit-mode limitations would make it more useful.

## 28. [Who Gets the Moon's Radio Spectrum?](https://news.ycombinator.com/item?id=51119713) (↑68, 💬37)
**Article:** IEEE Spectrum reports that the ITU’s WRC-27 meeting in Shanghai is expected to consider the first dedicated radio-frequency allocations for lunar surface and cislunar communications. It covers LunaNet, NASA/ESA/JAXA protocol plans, interference concerns for radio astronomy on the moon’s far side, and issues such as lunar time and disruption-tolerant networking left for later.

**Comments:** Commenters debate who should control lunar spectrum and orbits, with some expecting SpaceX to set de facto protocols and others insisting only sovereign states/ITU processes can allocate spectrum. Other threads discuss orbit/spectrum property rights, auctions and “land-like assets,” radio-quiet zones, Starship lunar refueling, and whether lunar colonization or long-term habitation is realistic.

## 29. [Beating Neural Nets with Code](https://news.ycombinator.com/item?id=51115249) (↑307, 💬95)
**Article:** The post argues for “Heuristic Learning,” where coding agents directly write and revise program policies instead of training neural networks with gradient descent. It reports that 6.3 Astra produced non-neural-net code achieving 66.0% top-1 ImageNet accuracy—beating AlexNet—and strong results on Atari, MuJoCo, and Go, while speculating about a future “Heuristic AGI.”

**Comments:** Commenters debate whether neural networks are fundamentally just intricate if-then-else/matrix operations and whether gradient descent’s credit assignment and optimization remain essential. Many note that the ImageNet result still uses classical ML—Fisher vectors and ridge regression—and worry about overfitting/benchmark specificity, while others see promise in interpretability, auditing, hybrid neural/heuristic systems, and LLM-driven code generation.

## 30. [All Oru woodburning stove monitors recalled](https://news.ycombinator.com/item?id=51121923) (↑33, 💬14)
**Article:** The linked notice is a safety recall covering all Oru woodburning stove temperature monitors, with serial-number ranges listed for magnetic-sensor and catalytic-sensor units. It appears to recall the company’s full produced run of roughly 500 devices.

**Comments:** Commenters sympathize with a small hardware company facing a supply-chain failure and praise the recall notice’s clarity, while wondering whether Oru can survive the financial hit. Others discuss DIY temperature sensing with PT100/PT1000 or thermocouples, the risks of sourcing cheap components, and buying from reputable industrial suppliers like Omega, Watlow, or Vaisala.

---
_Generated 2026-12-30 16:05 MDT_

---

## Recent Digests

- [Dec 30](./archives/2026/dec/hn-digest-2026-12-30.md)
- [Dec 29](./archives/2026/dec/hn-digest-2026-12-29.md)
- [Dec 28](./archives/2026/dec/hn-digest-2026-12-28.md)
- [Dec 27](./archives/2026/dec/hn-digest-2026-12-27.md)
- [Dec 26](./archives/2026/dec/hn-digest-2026-12-26.md)
- [Dec 25](./archives/2026/dec/hn-digest-2026-12-25.md)
- [Dec 24](./archives/2026/dec/hn-digest-2026-12-24.md)

[Full archive](./archives/) (232 issues)

_If you want more, explore the [archive folder](./archives/)._
