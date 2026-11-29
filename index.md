# HN Digest — November 29, 2026

## 1. [Why I can't sell you a €1 email inbox](https://news.ycombinator.com/item?id=50690685) (↑482, 💬236)
**Article:** A small European hosting founder built a working €1/month email inbox for publishers but found that EU NIS2 rules classify email providers as electronic communications services regardless of company size, requiring registration and incident reporting across many member states. He supports stronger cybersecurity but argues the compliance burden makes a tiny inbox product impractical.

**Comments:** Commenters debate whether his legal interpretation is correct and urge him to consult a lawyer, while suggesting alternatives like Posteo, Infomaniak, and Migadu. The thread broadly criticizes EU overregulation and fragmented single-market rules, though some note abuse handling, deliverability, support, and compliance are the real costs of running email.

## 2. [I Fucking Hate Snaps](https://news.ycombinator.com/item?id=50691994) (↑65, 💬39)
**Article:** The linked page is a minimalist rant site collecting complaints about Ubuntu snaps, with short user rants and a request for coffee donations rather than a substantive article. Its main content is the title’s hostile opinion of Snap packaging.

**Comments:** Commenters largely agree they dislike Snap, citing Canonical lock-in, forced installs, broken packages, and difficulty self-hosting Snap repositories; many say they switched to Debian, Fedora, or Linux Mint. Flatpak and AppImage are often preferred alternatives, though some dislike Flatpak too and defend apt or simpler packaging.

## 3. [If you want failover to work well, use it often](https://news.ycombinator.com/item?id=50689816) (↑207, 💬51)
**Article:** The article argues failover must be exercised regularly because idle standby environments can develop stale connections, expired credentials, changed firewall rules, or untested capacity assumptions. It recommends folding failover into release processes so traffic shifts become routine and automated, while noting planned failover does not fully validate unexpected failure detection.

**Comments:** Commenters strongly agree, sharing practices like chaos engineering, “Failure Fridays,” rolling reboots, RAID drive pulls, and backup restores. Some warn that reliability engineering can become overkill without a clear business case, while others discuss active-active capacity limits and the value of frequent DR drills.

## 4. [How the US Economy Works – an interactive map](https://news.ycombinator.com/item?id=50691676) (↑56, 💬23)
**Article:** This is an interactive, plain-English guide and map of the US economy covering money, banks, the Federal Reserve, Treasury borrowing, global markets, and related topics across 21 chapters. It includes worked examples, quizzes, glossary terms, animations, and current economic indicators.

**Comments:** Commenters criticize the site’s apparently AI-generated prose and lack of author/about information, making bias hard to assess. Some find the visualization useful but argue it is incomplete—missing consumers, workers, inequality, money velocity, and distributional issues—while others defend or debate the project’s economic and political framing.

## 5. [TrojanMaxxing: One-shotting VLM backdoors with weight-space programming](https://news.ycombinator.com/item?id=50689903) (↑166, 💬63)
**Article:** The arXiv paper describes “TrojanMaxxing,” using Claude agents to backdoor vision-language models through weight-space programming without training or gradient optimization. The agents edit weights and co-design imperceptible visual triggers, reportedly achieving 93–100% attack success on content moderation and 78–100% on OCR while preserving clean accuracy.

**Comments:** Commenters debate whether this is a true backdoor or merely manipulating attacker-controlled inputs, but many agree models should be treated like untrusted binaries and sourced only from trusted providers. Discussion covers supply-chain risk, checksums, detection difficulty, open-model trust, and skepticism toward “cyber model” hype; some also object to the paper’s “maxxing” title.

## 6. [Nearly 2B credentials exposed in a publicly accessible database](https://news.ycombinator.com/item?id=50690043) (↑144, 💬63)
**Article:** Security researcher Jeremiah Fowler discovered an unsecured, unencrypted database containing roughly 2 billion credentials — emails, passwords, session tokens, cookies, device data, and thousands of Tor .onion accounts — likely amassed from infostealer malware and underground marketplaces. He notified the hosting provider and access was restricted days later; the article offers estimated record counts by service and possible explanations including a criminal aggregation operation or a legitimate research collection.

**Comments:** Commenters mostly asked about checking exposure via Have I Been Pwned and shared personal security practices (unique passwords, separate 2FA vaults, KeePassXC/Syncthing). Several were skeptical, arguing such leaks are usually repackaged older breach data repurposed as ExpressVPN marketing, and questioned the credibility and practical value of the story while joking about credential-stuffing and "hunter2."

## 7. [Software Is Dead, Dying, or on Notice](https://news.ycombinator.com/item?id=50692234) (↑20, 💬15)
**Article:** A blog post argues that AI coding tools have upended software engineering: "personal software" (used by under five people) is effectively dead because anyone can generate bespoke apps, enterprise software within organizational boundaries is on its deathbed, and consumer software will follow once standardized data interchange formats exist. The author predicts the software engineering vocation is disappearing through democratization.

**Comments:** Commenters pushed back on the hyperbole: one reports their company hiring engineers at breakneck speed as "hyper producers" managing agent teams, and others noted agent-generated software still requires substantial QA and that maintenance/security overhead will raise costs. Several critiqued the vague "postal services" concept for data exchange and the hand-wavy claims, while some agreed software is approaching post-scarcity and welcomed bespoke personal tooling.

## 8. [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://news.ycombinator.com/item?id=50686688) (↑550, 💬282)
**Article:** A GitHub bug report documents that Antigravity CLI 1.5.17 consumes exactly 4x the Gemini weekly and 5-hour quota per token for custom agents (`--agent <name>`) compared to 1.5.16 and the default agent, with detailed reproduction steps and quota measurements. The reporter notes nothing in the release notes mentions the multiplier.

**Comments:** Commenters were largely outraged, with a maintainer-linked comment indicating Google says the behavior is intentional; many see it as vendor lock-in pushing users toward official harnesses (ACP allowed only in "official" editors). Threads also covered fears of Google account bans for ToS violations with no real appeal, reports of inflated token metering in Vertex, and users switching to Anthropic, OpenRouter, or Chinese model providers.

## 9. [Microplastics in household dust](https://news.ycombinator.com/item?id=50690267) (↑86, 💬113)
**Article:** A Dutch-German study analyzed 208 dust samples from 105 Utrecht-area households using pyrolysis-gas chromatography-mass spectrometry, finding PET in 99.5% of samples and 80% of detected plastic mass, with average deposition around 35 micrograms/m²/day. Researchers attribute most particles to indoor sources like synthetic textiles and curtains, and suggest reducing synthetic fabrics and using air filtration.

**Comments:** The top comment flags a factor-of-1000 error in the press release (13 mg vs. 13 g per year), and another notes lipids can cause false positives for polyethylene with the study's method. A major debate centered on whether microplastics are actually harmful, with some calling for stronger health evidence and others citing colorectal cancer links; side threads covered how hard it is to avoid synthetic textiles, air purifiers, and one commenter's advice about OCD-driven avoidance.

## 10. [Underrated reasons to be thankful VI](https://news.ycombinator.com/item?id=50690404) (↑82, 💬28)
**Article:** Dynomight's annual list of "underrated reasons to be thankful" covers an eclectic mix of facts: low violent-crime risk in crowds, isopropyl alcohol for nausea, why pants need washing less often, lightning-and-fire feedback regulating oxygen, CO2 levels and cognition, improved car and trauma survival rates, tear drainage anatomy, animal body-ratio taxonomy, Maslow-like needs ordering, continence anatomy, and solar energy scales.

**Comments:** Many praised the post as a favorite annual read, and the top joke was misreading "VI" as the vi editor. Others criticized the repetitive "That..." sentence-fragment style as awkward and called the "boring best practices" relationship advice vacuous, prompting defenses that the point is most people don't try at all (citing Dan Luu's p95-skill essay); tangents included Vonnegut, opossum nipples, and a drone-warfare calculation about Spain.

## 11. [Four federal cases trace $974M in Nvidia chips and servers to China](https://news.ycombinator.com/item?id=50690625) (↑125, 💬56)
**Article:** Four DOJ cases trace roughly $974 million in restricted Nvidia chips and servers diverted to China through shell companies, falsified paperwork, and Southeast Asian transshipment. The cases involve Janford Realtor, Hao Global, Supermicro-linked defendants, and Earthmade Computer, with eleven people charged and some guilty pleas.

**Comments:** Commenters debated the significance of the dollar figure relative to Nvidia’s revenue and whether it suggests Nvidia complicity or merely weak enforcement. Others discussed the rationale for export controls, skepticism about border enforcement, LLC transparency, China’s domestic chip efforts, and broader geopolitical and protectionist arguments.

## 12. [Borland's DOS compilers, rebuilt from their own binaries](https://news.ycombinator.com/item?id=50687448) (↑175, 💬75)
**Article:** A GitHub project called borland-reborn reconstructs source code from Borland’s DOS compiler binaries so the recovered C and assembly rebuild the original executables byte-for-byte. The first target is Borland C++ 2.0’s BCC.EXE, with 22 executables rebuilt and a readability pass adding names, comments, and structure.

**Comments:** Commenters praised the technical feat and shared nostalgia for Borland tools, while some questioned the readability, licensing implications, and AI-assisted reconstruction approach. The thread also branched into related decompilation projects, COBOL modernization, and criticism of AI-generated title and writing conventions.

## 13. ["This message has been on the screen for almost two hours now."](https://news.ycombinator.com/item?id=50680841) (↑173, 💬111)
**Article:** Marcin Wichary’s essay examines the Windows message asking users to “release the power button” during shutdown, tracing the shift from hard power switches to software-mediated power-by-wire and failsafe timers. It critiques the resulting complexity and the unsettling user experience of a computer pleading for more shutdown time.

**Comments:** Commenters compared the message to HAL 9000 and criticized Windows for taking control away from users, tying it to unwanted updates, soft buttons, and enshittification. Others discussed journaling filesystems, crash-only software, dump-capture timing, iPhone power controls, and Microsoft’s condescending UI language.

## 14. [A Completely Useless Instruction?](https://news.ycombinator.com/item?id=50670180) (↑6, 💬0)
**Article:** The OS/2 Museum examines the obscure FRSTPM instruction on the Intel 80287XL and M80287, explaining its relationship to FSETPM and protected-mode FPU state handling. It argues FRSTPM was largely useless in practice and notes conflicting documentation over whether its opcode is DB F4 or DB E5.

**Comments:** No comments were provided.

## 15. [An exhaustive review of design tool hover areas](https://news.ycombinator.com/item?id=50678242) (↑153, 💬17)
**Article:** tldraw’s Steve Ruiz surveys the hover hit areas for selection-box handles across design tools, using a Hammerspoon script to map cursor behavior on a grid. The post compares tldraw, Figma, Sketch, Paper, Framer, Excalidraw, Mural, Canva, Miro, Spline, Illustrator, and others.

**Comments:** Commenters discussed how intuitive design often means conventional design and praised the invisible UX work behind such details. They also requested color legends, shared interest in Hammerspoon, debated pointing-device ergonomics, and emphasized dogfooding real products.

## 16. [Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](https://news.ycombinator.com/item?id=50689389) (↑242, 💬66)
**Article:** Authors filed an amended complaint alleging NVIDIA downloaded pirated books from shadow libraries via BitTorrent and failed to fully prevent seeding, based on NVIDIA’s own torrenting code and internal documents. The complaint also claims NVIDIA shared pirated books with partners including Adobe, Cohere, and Imbue through training-data projects. A judge allowed the amendment, and NVIDIA’s response is due in December.

**Comments:** Commenters debate corporate hypocrisy around IP and predict more lawsuits against AI firms that used LibGen, especially after the Anthropic settlement. Several correct technical points about leeching versus seeding and download-only liability, while others propose open weights or broader copyright reform. A recurring view is that enforcement is selective and that AI labs’ use of pirated data is widely suspected but unevenly punished.

## 17. [The Math Behind Counter-Strike Surfing](https://news.ycombinator.com/item?id=50665337) (↑219, 💬35)
**Article:** The article explains Counter-Strike surfing through Source engine movement physics: air acceleration, strafing, steep-ramp handling, and gravity conversion let players build speed along ramps. It covers the 0.7 surface-normal threshold, tick-rate effects, and map design, with visualizations and a surfing bot. The piece frames surfing as an emergent consequence of Quake-derived movement mechanics.

**Comments:** Commenters share nostalgia for surf and KZ maps and explain practical techniques like holding A or D into ramps and steering with the mouse. There is a minor correction about gravity values across Valve games, plus recommendations for Momentum Mod and browser-based surf ports. Many praise the article’s clear explanations and lightweight, well-made visualizations.

## 18. [Your family should have a shared two-factor authentication code](https://news.ycombinator.com/item?id=50687538) (↑296, 💬104)
**Article:** The post proposes a shared family TOTP secret, distributed by QR code, so relatives can challenge each other by splitting the current six-digit code in both directions. It acknowledges failure modes including lost or compromised devices, coercion, interception, impersonation, and clock drift. The author presents it as a simple extra layer against AI voice scams, not a foolproof system.

**Comments:** Most commenters find the scheme impractical because losing a phone is exactly when the code is unavailable, and timing makes text-based verification awkward. They prefer a memorized family passphrase, private shared-memory questions, calling back on a known number, or using Signal. A few support the idea or suggest backups, one-time pads, or dedicated 2FA forwarding setups.

## 19. [Marmot, an Alternative Go Compiler](https://news.ycombinator.com/item?id=50666051) (↑68, 💬19)
**Article:** Marmot is an experimental Go compiler built on MLIR and LLVM that keeps Go’s type checker, SSA builder, and standard library while replacing code generation. It claims smaller binaries, faster builds, better diagnostics, and roughly 1.54x faster runtime on its benchmark set, and it can compile itself. The project is explicitly not production-ready.

**Comments:** Commenters suspect the project is heavily AI-generated and want more disclosure and evidence of trustworthiness. They compare it with TinyGo and llgo and worry that its custom runtime, GC, and scheduler will struggle under allocation and concurrency pressure beyond trivial benchmarks. Others note that compilers are testable and that the project reportedly uncovered a real Go compiler bug, but ask for stronger compliance and test-suite proof.

## 20. [Study explains why radiation-triggered failures occur in electronics](https://news.ycombinator.com/item?id=50651729) (↑38, 💬4)
**Article:** NC State researchers investigated single-event burnout in aluminum nitride diodes under heavy-ion irradiation and developed an analytical model for why energetic particles trigger catastrophic failures at high voltage. The model describes ion-generated charge separation creating a localized field that drives avalanche breakdown, and it fits data across multiple semiconductor materials. The findings could inform design rules for more radiation-resistant electronics.

**Comments:** Commenters note the headline is broad: the work concerns single-event burnout in high-voltage devices, while single-event upsets have long been managed with redundancy and process design. One asks whether rad-hard devices did not already exist, and another explains that the goal is better materials and more resistant designs. A side point is that rad-hard manufacturing often relies on old process nodes that are increasingly hard to source.

## 21. [FP64 Is All You Want, INT8 Is All You Need, FP4/6/8 Is All You Have](https://news.ycombinator.com/item?id=50685643) (↑217, 💬59)
**Article:** The paper treats Ozaki-style FP64 emulation through low-precision modular arithmetic as one family and formulates scheme selection as a combinatorial optimization that minimizes low-precision GEMMs. It derives lower bounds and presents first FP6 schemes, an improved FP8 scheme, and a competitive FP4 scheme, reporting up to 83x speedup over native FP64 on Blackwell B300 GPUs.

**Comments:** Commenters question the 83x claim, noting missing discussion of FP64 exponent range, exceptions, and real-world application speedups. Others debate whether minimizing GEMM count is the right metric, why scientific computing still needs FP64, and how B300’s reduced FP64 throughput affects the result.

## 22. [Salesforce: Turning a Freescale Dev Board into a Macintosh](https://news.ycombinator.com/item?id=50689469) (↑58, 💬22)
**Article:** Brian Benchoff describes booting Mac OS 9.2.2 natively on a Freescale MPC8313E development board by replacing Apple’s Open Firmware with a minimal implementation modeled on QEMU’s mac99 logs. The “Salesforce” project aims to recreate Apple-specific Mac I/O controller functions in an FPGA PCI card so the PowerPC dev board can behave more like a New World Macintosh.

**Comments:** Most discussion focuses on the “Salesforce” name and logo, with commenters warning about trademark confusion and legal risk, and suggesting safer names. Others ask about the transit-center naming joke, PowerPC/AIM history, and technical details such as OHCI support and open-source release plans.

## 23. [Attention Kmart shoppers – music played over the store PA](https://news.ycombinator.com/item?id=50684400) (↑479, 💬146)
**Article:** This fan archive presents Kmart in-store PA tapes from 1973–1992, sourced largely from the Internet Archive, with a cassette-style player, random tape/aisle options, liner notes, and historical store photos. It explains that Tape-Athon supplied monthly tapes until 1991, after which Tower Sound & Communications took over.

**Comments:** Commenters enjoy the calm easy-listening music and low-key ads, contrasting it with modern data-driven retail audio and noting its value as cultural history and vaporwave/mallsoft source material. Others share Kmart memories, ask about date/count discrepancies, and repeatedly nitpick that the cassette reels turn the wrong way.

## 24. [I Like Working on Hard Problems](https://news.ycombinator.com/item?id=50688360) (↑64, 💬37)
**Article:** The essay argues that hard problems build reasoning ability, persistence, taste for worthwhile work, and exposure to exceptional collaborators. The author worries that AI tends to take direct solution paths and may skip the detours that generate unexpected discoveries, illustrated with a Supabase ETL schema-change example.

**Comments:** Commenters debate whether LLMs cheapen the sense of ownership and community accomplishment, with some lamenting that “I made this” is now assumed to mean AI-assisted work. Others argue experts can use AI to scale ambitious projects and that final products matter most, while some focus on lost learning, struggle, and responsibility.

## 25. [So you want to build a mainstream formally verifiable language](https://news.ycombinator.com/item?id=50687017) (↑78, 💬57)
**Article:** The post is a guide for would-be creators of a mainstream formally verifiable language, covering logic foundations, the specification gap, object versus metalanguages, semantics, core languages, proof repair, and intrinsic versus extrinsic verification. It frames open questions about what such a language should verify and how it could achieve mainstream adoption.

**Comments:** Commenters debate whether a new language is needed or whether Lean is already powerful and mainstream enough, with side discussions of Rocq/Coq, SPARK, Eiffel, seL4 refinement proofs, and IR-level verification. Some criticize the article for not focusing on practical properties developers want to prove, while others praise its technical detail and discuss intrinsic versus extrinsic verification approaches.

## 26. [Get a Cable Modem Go to Jail (1999)](https://news.ycombinator.com/item?id=50686078) (↑178, 💬81)
**Article:** Judy Sammel recounts a 1999 ordeal with Comcast@home: installers failed to put a video trap on her cable-modem line, she had repeated service and support problems, and Comcast later had criminal “cable fraud” charges filed against her. Comcast’s attorney said the charges would be withdrawn, but the process involved court summonses, runarounds between Comcast and @home, and missing parts.

**Comments:** Commenters trade technical lore about cable video traps and PPV billing, and many criticize Comcast as historically awful and bureaucratic. Several warn that ignoring a prosecution can lead to default judgment or a warrant, and a side debate covers whether people must answer police at the door without a warrant, with U.S./European comparisons.

## 27. [Vernor Vinge: The curse of the mummy's tomb (1992)](https://news.ycombinator.com/item?id=50652028) (↑123, 💬83)
**Article:** The provided article text is unavailable; comments identify it as Vernor Vinge’s 1992 prologue “The Curse of the Mummy’s Tomb,” later part of A Fire Upon the Deep, depicting the release/awakening of the Blight AI.

**Comments:** Commenters strongly praise Vinge, especially A Fire Upon the Deep and A Deepness in the Sky, and call the prologue a powerful, eerie depiction of an AI awakening that feels newly relevant. Some debate whether Vinge’s novels are uneven or mismatched in genre, while others recommend Rainbows End, Marooned in Real Time, True Names, and his singularity essays.

## 28. [A portable SCTP userland stack](https://news.ycombinator.com/item?id=50689083) (↑30, 💬22)
**Article:** The GitHub repository sctplab/usrsctp hosts a portable userland SCTP stack supporting FreeBSD, OpenBSD, Linux, macOS, and Windows under a BSD-3-Clause license. It includes build tooling, fuzzers, programs, and a library for using SCTP outside the kernel.

**Comments:** Commenters express affection for SCTP and discuss running it over UDP, with recommendations for Go’s Pion SCTP and Rust’s dcsctp as more current alternatives. The main debate is protocol ossification: middleboxes and NATs hampered native SCTP deployment, while QUIC now competes by solving head-of-line blocking over UDP; some also argue over IP-vs-UDP layering and IPv6 support.

## 29. [Spectral imaging through time – Elad Orbach](https://news.ycombinator.com/item?id=50689523) (↑21, 💬3)
**Article:** Elad Orbach describes reconstructing 29 spectral images from a single monochrome frame by synchronizing rolling-shutter exposure with precisely timed LED flashes across 33 wavelengths. The system uses an LED array, Arduino, Basler camera, and curve-fitting reconstruction, validates against per-wavelength captures, and runs live on a Jetson at roughly 12 fps.

**Comments:** One commenter suggests an optical combiner or diffuser could reduce spatial variation caused by LED positions. Another asks why this beats ordinary RGB CMOS sensors, and a reply explains spectral imaging can distinguish same-colored materials and reveal details invisible in visible-light images.

## 30. [A curated selection of Arc-inspired browsers](https://news.ycombinator.com/item?id=50690694) (↑32, 💬31)
**Article:** ArcLikes is a curated list of Arc-inspired browsers published ahead of Arc’s December 22 shutdown, covering projects like Yab, Zen, Dia, and others with OS, engine, open-source status, and likes. It is presented by two German web designers as a partial replacement guide rather than a perfect substitute.

**Comments:** Arc users mourn the shutdown and compare alternatives, with Dia and Zen getting positive mentions and some noting Chrome now has hidden vertical tabs. Commenters debate whether Arc’s features are unique or replicable via tiling window managers/extensions, and several worry that many Arc-like browsers are “vibe-coded” or AI-generated, which is risky for browser security.

---
_Generated 2026-11-29 16:06 MDT_

---

## Recent Digests

- [Nov 29](./archives/2026/nov/hn-digest-2026-11-29.md)
- [Nov 28](./archives/2026/nov/hn-digest-2026-11-28.md)
- [Nov 27](./archives/2026/nov/hn-digest-2026-11-27.md)
- [Nov 26](./archives/2026/nov/hn-digest-2026-11-26.md)
- [Nov 25](./archives/2026/nov/hn-digest-2026-11-25.md)
- [Nov 24](./archives/2026/nov/hn-digest-2026-11-24.md)
- [Nov 23](./archives/2026/nov/hn-digest-2026-11-23.md)

[Full archive](./archives/) (201 issues)

_If you want more, explore the [archive folder](./archives/)._
