# HN Digest — December 13, 2026

## 1. [Linux for M4 Macs with Vulkan 1.4; M5 Launch Imminent; Gravity Linux Release](https://news.ycombinator.com/item?id=50880229) (↑187, 💬65)
**Article:** Gravity Linux announced an alpha release supporting M4-class Macs and the MacBook Neo, with Vulkan 1.4, AAA gaming via translation layers, a rewritten audio stack, and a new installer. The project says M5 reverse engineering is complete but release is blocked by lack of hardware, and it is seeking sponsorship and planning upstreaming.

**Comments:** Commenters debated Gravity Linux against Asahi and Aurora Silicon, with some praising its audio design and rapid AI-assisted progress while others questioned reliability, clean-room legality, attribution, and upstreaming. Several focused on the role of LLMs in reverse engineering, Asahi’s no-AI policy, and whether these projects can deliver a polished daily-driver experience.

## 2. [AI is writing the equivalent of the public internet every 15 days](https://news.ycombinator.com/item?id=50879862) (↑229, 💬183)
**Article:** The article estimates that in 2026 LLM output tokens will exceed all human-generated digital text by about 1.7x, equivalent to generating the indexed public web every 15 days. It triangulates global token volume from revenue, provider disclosures, and third-party estimates, noting China likely dominates volume and that most LLM output is not landing in public or private human text corpora.

**Comments:** Many commenters challenged the comparison, arguing generated tokens are mostly unread, redundant, or machine-facing and not equivalent to published human writing. Others discussed dead-internet concerns, AI-generated SEO flooding, wasteful compute, and the possibility that most text will increasingly be written for machines rather than people.

## 3. [Ask HN: What are you working on? (December 2026)](https://news.ycombinator.com/item?id=50880426) (↑78, 💬248)
**Article:** This is the December 2026 “Ask HN: What are you working on?” thread, inviting users to share projects and current curiosities. The post itself is minimal; the substance is in the wide range of self-reported side projects, products, experiments, and tools.

**Comments:** Projects ranged from home infrastructure-as-code and festive-light maps to retro game ports, AI agent platforms, running apps, medical-price datasets, and browser-based ML tools. Recurring themes included LLM-assisted development, self-hosting, personal utilities, retrocomputing, and skepticism or enthusiasm about AI-native workflows.

## 4. [AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors](https://news.ycombinator.com/item?id=50869724) (↑220, 💬53)
**Article:** A Vector 35 researcher used an AI agent to analyze hundreds of monitor firmware images, recover 12 HDCP 2.x private keys, and build an FPGA-based HDCP receiver that decrypted protected 4K HDMI streams including Netflix. The finding creates a revocation dilemma because blocking the keys could break legal 4K playback on up to 303 monitor models.

**Comments:** The thread was largely hostile to HDCP, arguing DRM mainly frustrates paying customers while doing little to stop piracy. Commenters praised the researcher, debated why raw keys were withheld, discussed firmware-update and revocation problems, and explored analog holes, white-box crypto, and homomorphic encryption as inadequate or impractical fixes.

## 5. [Native macOS on OnePlus Pad 2 Pro](https://news.ycombinator.com/item?id=50881180) (↑34, 💬5)
**Article:** A GitHub project demonstrates native macOS running on a OnePlus Pad 2 Pro, using the XNU kernel directly with touch, stylus, keyboard-cover trackpad, hardware graphics acceleration, and multi-boot alongside Android and Ubuntu. The project claims Snapdragon 8 Elite CPU performance between Apple M2 and M3, while listing limitations such as partial sleep/wake and camera support.

**Comments:** Commenters expressed amazement at the pace of “software-runs-anywhere” projects and reflected on how such tinkering builds technical skill. Others joked about naming, noted Chinese reverse-engineering efforts and possible AI assistance, and criticized macOS as user-hostile or visually unappealing.

## 6. [The SØPHIA Android app can spot undercover cop cars using WiFi and Bluetooth](https://news.ycombinator.com/item?id=50839932) (↑150, 💬75)
**Article:** SØPHIA is a $39 Android app that scans Wi-Fi and Bluetooth signals to identify nearby devices and flag police-related equipment such as body cameras, routers, and fleet electronics; it supports watchlists, alerts, and data export. It is positioned as a supplemental awareness tool alongside radar detectors, with alternatives like RF Sentinel and Cop Spotter also discussed.

**Comments:** Commenters debate legality and privacy, citing Fourth Amendment cases and arguing over whether passive scanning of public radio emissions is constitutional, while others question practical reliability. Many share technical alternatives such as SDR, TPMS IDs, police radio signatures, and DIY license-plate recognition, alongside Wi-Fi SSID jokes and confusion over the “Ø” in the name.

## 7. [Google Fi adds Verizon as a second 5G network](https://news.ycombinator.com/item?id=50879762) (↑101, 💬68)
**Article:** Google Fi announced a “super network” that automatically switches eligible phones between two 5G networks and millions of encrypted Wi-Fi hotspots, initially on Pixel 9 and newer devices. The feature is included internationally on Unlimited Premium and Flexible plans, alongside an AI support agent and promotional offers.

**Comments:** Commenters quickly identify the unnamed second carrier as Verizon and compare Fi with US Mobile’s dual-SIM/MVNO approach, debating automatic switching, QoS priority, and number handling. They also discuss iPhone support, Fi’s earlier T-Mobile/Sprint/US Cellular switching history, and why MVNOs often cannot name their underlying networks.

## 8. [Bild AI (YC W25) Is a Founding Product Engineer](https://news.ycombinator.com/item?id=50881178) (↑1, 💬0)
**Article:** The item is a job listing for a Founding Product Engineer at Bild AI, a YC W25 company. The provided content contains only the role title and no additional job details.

**Comments:** No comments were posted. There is therefore no thread discussion, debate, or consensus to summarize.

## 9. [Consider the Lobster (2004) [pdf]](https://news.ycombinator.com/item?id=50879699) (↑72, 💬17)
**Article:** The item links to David Foster Wallace’s 2004 essay “Consider the Lobster.” The article text itself was unavailable in the provided content.

**Comments:** Commenters praise the essay as exemplary writing and humanist reporting, noting it uses lobsters to explore ethics, commerce, and perspective rather than being narrowly about lobster. They also share prior HN threads and audio recordings, discuss AI and pain, and wonder whether the film “The Lobster” was influenced by it.

## 10. [First steps on a new server](https://news.ycombinator.com/item?id=50876802) (↑318, 💬152)
**Article:** The post is a personal checklist for provisioning a fresh Linux server: DNS A/AAAA records, Debian install, root updates, sudo user, dotfiles, SSH keys, timezone/locale/hostname, UFW, unattended upgrades, fail2ban, nginx, and Let’s Encrypt. It emphasizes getting a secure baseline quickly and then building services on top.

**Comments:** Commenters push back on setting the system timezone instead of UTC and on a single large root partition, citing logging, DST, and log/compression bombs. Others recommend automation with Ansible, NixOS, or pyinfra, WireGuard/Tailscale instead of exposed SSH, alternatives like Caddy and nftables, and caution about fail2ban and unattended upgrades.

## 11. [A guide through civil court for people who show up alone](https://news.ycombinator.com/item?id=50872748) (↑51, 💬6)
**Article:** Free Law Project’s Litigant Portal is a pilot tool for people navigating civil court without a lawyer, organized into assess, prepare, and act stages with optional AI grounded in court-provided content. It is being developed with four pilot courts, is mobile-first and open source, and targets a public launch in late 2026 to early 2027.

**Comments:** Some commenters criticize the AI-assisted writing style, but most of the thread drifts into a UK court-injunction case involving Russell Brand and whether such orders can prevent someone from speaking to police. The debate covers civil contracts versus court injunctions, UK court powers, and claims of maladministration.

## 12. [I turned my hometown into a 144 km² open world by talking to an old Echo Dot](https://news.ycombinator.com/item?id=50876644) (↑257, 💬130)
**Article:** A developer used a refurbished Echo Dot, an Alexa skill, OpenClaw, and Codex to voice-build a 144 km² open-world game of Kudowa-Zdrój, Poland, using OpenStreetMap data, Blender, and Three.js. The project reportedly attracted about 1,000 local players in its first week and cost under $100 in subscription fees despite processing billions of tokens.

**Comments:** Commenters praise the local impact and ambition while debating whether vibe-coded games can achieve real quality, how the token costs were kept so low, and what the Echo Dot actually adds versus other voice interfaces. Others compare similar hometown 3D projects, question the Meta metaverse cost comparison, and discuss AI’s limits in game design.

## 13. [Rust Needs to Decentralize](https://news.ycombinator.com/item?id=50877748) (↑124, 💬65)
**Article:** The post argues that Rust is too centralized and slow at RFC decisions, citing long waits and stalled language features, and calls for decentralization, librarification, custom lints, and a clearer specification. It warns that frustrated users may increasingly build LLM-assisted alternative compilers if Rust does not address long-standing needs faster.

**Comments:** Many commenters push back, arguing that slow, careful evolution is a Rust strength and that decentralization risks fragmentation or C++-style feature bloat. Others acknowledge real gaps in async and tooling, raise concerns about the registry and Foundation, and debate whether AI will make forking or reimplementation more practical.

## 14. [Deterministic BitTorrent Infohashes for Open-Weight Models](https://news.ycombinator.com/item?id=50876782) (↑206, 💬37)
**Article:** The Canonical Packing Standard v1 defines deterministic BitTorrent infohashes for open-weight model folders by fixing hybrid v1/v2 layout, file ordering, piece sizing, padding, merkle roots, and the six-key info dictionary. The goal is to prevent compatible tools from producing different torrents and splitting swarms.

**Comments:** Commenters suggest Unicode normalization and ask about single-file cases, while debating whether the spec duplicates existing BitTorrent behavior or usefully resolves ambiguity. The thread also argues over the “pirateface” name and branding, swarm fragmentation, metadata identity, and accusations that parts of the project are AI-generated slop.

## 15. [Ask HN: What are you optimistic about?](https://news.ycombinator.com/item?id=50872798) (↑569, 💬1092)
**Article:** This Ask HN thread poses an Edge.org-style annual question: “What are you optimistic about?” The prompt is minimal and invites broad personal and societal answers.

**Comments:** Responses range from local AI and AI tutoring to renewable energy, battery costs, medical progress, space, robotics, ATProto, 3D printing, and personal milestones. Commenters also raise AI risk, inequality, and general pessimism, making the thread a mix of technological optimism and cautious realism.

## 16. [Ask HN: Best Podcasts of 2026?](https://news.ycombinator.com/item?id=50876124) (↑117, 💬177)
**Article:** The Ask HN post shares the author’s favorite 2026 podcasts, including TBPN, World War II with Tom Hanks, Bear Hunt, Prof G Markets, Philosophize This!, Stratechery, Sean Carroll’s Mindscape, and Cheeky Pint. It is a seed list rather than a full article.

**Comments:** Commenters add a wide range of recommendations across tech, security, history, business, philosophy, science, and comedy, with frequent mentions of Darknet Diaries, Search Engine, Acquired, Mindscape, Philosophize This!, and Oxide and Friends. Threads also ask for niche categories such as evidence-based gardening, sleep-friendly shows, and small-business deep dives, and some users link a Hacker News podcast-mention analysis.

## 17. [Engineered fabric cools skin by up to 12°C in extreme heat](https://news.ycombinator.com/item?id=50875205) (↑221, 💬105)
**Article:** KAUST researchers developed “Anti-B,” an all-polymer photonic textile combining chitosan and polyoxymethylene that cools simulated skin up to 12.3°C versus cotton and inhibits bacterial growth. The fabric uses passive radiative cooling, resists water while allowing vapor transport, survives UV/rooftop aging, and is made via roll-to-roll electrospinning; comfort and wearability remain future work.

**Comments:** Commenters question the thermal images and whether the fabric actually moves body heat away, and debate material safety, especially POM degradation and formaldehyde risk. Much of the thread compares natural and synthetic fibers—hemp, wool, linen, cotton, and polyester—while others note scalability benefits, compare existing cooling fabrics, or argue over °C versus K and marketing skepticism.

## 18. [Disappearing White Christmas](https://news.ycombinator.com/item?id=50874752) (↑350, 💬186)
**Article:** The post analyzes historical white-Christmas data since 1951 for U.S. metro areas and selected European cities, showing a long-term decline in the share of cities with snow on Christmas morning. It includes per-city probabilities for 1996–2025, methodology notes, and context on Dickens and an xkcd comic about shifting winter norms.

**Comments:** Many commenters share personal memories of snowier winters and describe rapid local losses of snow, ice, and ski seasons, generally framing this as vivid climate change. Others question data coverage and 2010/2015 anomalies, criticize doomerism or overstatement, debate geoengineering and urban heat effects, and comment on the site’s map colors and memory bias.

## 19. [Checksums Won: Btrfs, Bcachefs, OpenZFS, XFS, NTFS and ReFS in Late 2026](https://news.ycombinator.com/item?id=50880582) (↑19, 💬4)
**Article:** The article argues that checksumming filesystems have “won” by focusing on data integrity rather than raw speed, comparing Btrfs, bcachefs, OpenZFS, XFS, NTFS, and ReFS as of late 2026. It draws on modern-fs-benchmark results covering redundancy, snapshots, compression, reflinks, fsync latency, rebuilds, and silent corruption, and concludes that checksumming filesystems preserved data while XFS/ext4 on md/LVM RAID returned corruption.

**Comments:** The small comment thread says the benchmark is already outdated, citing newer kernel/filesystem releases and features such as Rust-rewritten bcachefs, faster XFS checksumming, and OpenZFS integrity fixes. One commenter criticizes the page’s low-contrast text, another links a newer benchmark run, and another argues 16 GB loopback devices are nearly irrelevant for filesystem benchmarking.

## 20. [A Language for Nobody](https://news.ycombinator.com/item?id=50878383) (↑42, 💬17)
**Article:** Armin Ronacher argues that AI agents are increasingly writing code, compilers, and even new languages for other agents, with Rust gaining favor for verification despite painful compile times and disk use. He describes “slopforks” and agent-built languages like Blood, notes Codex-generated CPython bytecode compilers and benchmark-driven hillclimbing, and worries that agent-optimized code may be hostile to human readability and language communities.

**Comments:** Commenters debate whether agents can handle architecture and whether humans still need readable languages for reviewing critical logic, with some arguing human-understandable APIs also help LLMs. Others discuss Rust versus Go tooling, mention BAML and a new language called Zena, and reflect on language communities, “slop” projects, and the value of programs as communication of ideas.

## 21. [TldrTLS: TLS in Plain English](https://news.ycombinator.com/item?id=50810823) (↑8, 💬3)
**Article:** tldrTLS is a practical field guide and checklist for people running HTTPS sites, focused on urgent TLS changes such as post-quantum migration warnings, Chrome’s 2027 P-256 CA deadline, HSTS, protocol versions, certificate lifetimes, and server-specific configs. It includes checking tools and a timeline of certificate and browser changes.

**Comments:** Commenters expected a plain-English explanation of how TLS works, but found an SSL Labs-like operational checklist with some client advice mixed in. One recommends tls13.xargs.org as a better resource for understanding the TLS handshake.

## 22. [An FSK radio on a tiny open-source chip](https://news.ycombinator.com/item?id=50812187) (↑48, 💬6)
**Article:** This is an interactive explainer/simulator for a 433 MHz FSK radio built on a tiny open-source chip as part of the Zero to ASIC course. The page is largely a guided visual tour of the radio design, with keyboard controls for stepping through the receiver simulation.

**Comments:** Commenters critique the RF design, arguing it needs a digital PLL, filtering/LNA before the mixer, and better handling of noise, aliasing, and the odd 72-degree phase choice. Others question the AI-assisted design decisions, warn about inverter-based oscillators, and note that the RP2350 is used as a calibration source rather than a locked clock.

## 23. [Global Azure Outage](https://news.ycombinator.com/item?id=50880412) (↑75, 💬10)
**Article:** Microsoft reported a widespread Azure Storage outage starting around 17:30 UTC on 13 December 2026, caused by Host Agent (RDAgent) failures and possible memory corruption after a suspected software or configuration change. Microsoft paused deployments, validated a recovery procedure, and estimated full recovery would take at least three hours, while advising customers on regional failover and zone-redundant storage options.

**Comments:** Commenters note that region tabs show much of Azure’s infrastructure remained healthy, though the storage outage was still significant. Discussion is largely cynical about repeated Microsoft outages and enterprises continuing to move workloads to Azure, with speculation about software/config changes, AI-generated code, and security patches.

## 24. [Lap: A Lisp Assembly Program for x86-64](https://news.ycombinator.com/item?id=50839509) (↑71, 💬15)
**Article:** LAP is a new x86-64 assembler, disassembler, and linker written entirely in portable Common Lisp, representing instructions as S-expressions and avoiding external toolchains. It supports COFF/PE32+ generation, VEX/EVEX encodings, peephole optimization, and direct executable creation from the REPL.

**Comments:** Commenters compare LAP to WebAssembly’s WAT and note that SBCL and Clozure CL already have internal LAP-like facilities, though not standalone/supported packages. A broader debate ensues over whether Lisp is the future, with some arguing LLMs make Lisp unusually practical while others say generated code still requires review and better ways to understand behavior.

## 25. [I found re-used images in Alzheimer's papers](https://news.ycombinator.com/item?id=50870018) (↑700, 💬314)
**Article:** Casey Handmer used an AI/GPU-assisted image-reuse detector on Alzheimer’s research and found duplicated images in papers from 17 of the top 200 most-cited groups for under $100 in tokens. The article details prior misconduct scandals, field-level retraction and image-problem estimates, and stresses that image duplication alone does not prove fraud or invalidate conclusions.

**Comments:** Researchers debate the scale of fraud and the amyloid hypothesis, with some defending amyloid/tau evidence and approved therapies while others argue misconduct and incentives have distorted the field. Commenters also criticize the AI-generated prose and the “dimming the future of the young” line, call for journals to run similar checks, and discuss reproducibility, immutable figures, and AI both detecting and enabling fraud.

## 26. [3D Printed Octocontrabass Clarinet [video]](https://news.ycombinator.com/item?id=50839955) (↑22, 💬10)
**Article:** The linked item is a YouTube video showing a 3D-printed octocontrabass clarinet. The available page text is mostly YouTube metadata rather than a substantive article.

**Comments:** Commenters joke that it resembles something from eXistenZ and call it a “biblically accurate clarinet,” while discussing how the octocontrabass name works. A debate arises over whether sub-20 Hz tones are music, with some arguing only harmonics make it audible and others defending psychoacoustics and clarinet waveforms.

## 27. [Apple's password reset is offline with error 503](https://news.ycombinator.com/item?id=50875702) (↑353, 💬202)
**Article:** The article body was unavailable; the title reports that Apple’s password-reset service was offline and returning HTTP 503 errors. No further article details were provided.

**Comments:** Commenters report repeated 503s, account lockouts, and difficult iCloud recovery flows, with several sharing phishing-driven account takeovers and Apple’s inability to restore access. Many criticize Apple’s authentication usability and call for stronger identity-recovery mechanisms, while others debate user fault versus systemic scam risk and recommend recovery contacts and independent backups.

## 28. [OpenDNS Service Unavailable to Users in Belgium](https://news.ycombinator.com/item?id=50881179) (↑4, 💬0)
**Article:** The article content was unavailable; the title reports that OpenDNS service was unavailable to users in Belgium. No further details were provided.

**Comments:** No comments were provided.

## 29. [Memory safe C and C++, checked at compile time](https://news.ycombinator.com/item?id=50873078) (↑325, 💬231)
**Article:** Safe C and Safe C++ is a Clang-based project that enforces a verifiably safe subset of ISO C and C++ at compile time, rejecting constructs such as raw pointer arithmetic, manual new/delete, and dangling references. It supports incremental adoption via syntax-only CI checks or use as a compiler with runtime bounds checks, and the project cites Lean proofs, fuzzing, NIST Juliet tests, and blocked CVEs as evidence.

**Comments:** Commenters see incremental adoption and mixing with legacy C/C++ as the project’s main appeal, but many question whether it is worth using over Rust and note that its documentation shows signs of LLM generation. Threads also compare it with Fil-C, debate static versus dynamic checking, and discuss weak industry support for compiler-level C/C++ safety.

## 30. [AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading](https://news.ycombinator.com/item?id=50879674) (↑82, 💬41)
**Article:** The article describes AI Hulud, a live Shai-Hulud variant that uses stolen GitHub tokens to plant Claude, Gemini, Cursor, and VS Code configuration files in victim repositories, causing a roughly 7 MB credential stealer to run when a developer opens the folder. It reports about 385 affected repositories across roughly 50 accounts, a 44-minute burst that hit 345 repositories, and a delivery GitHub Action created under victims’ own accounts.

**Comments:** Much of the thread criticizes the article’s AI-generated prose and stylistic “slop,” while technical commenters focus on why agent harnesses auto-execute repository hooks and how sandboxing or package-manager-style permissions could mitigate the risk. Others debate whether a poisoned text file counts as an attack or user negligence, with some defending the research findings despite the writing.

---
_Generated 2026-12-13 16:05 MDT_

---

## Recent Digests

- [Dec 13](./archives/2026/dec/hn-digest-2026-12-13.md)
- [Dec 12](./archives/2026/dec/hn-digest-2026-12-12.md)
- [Dec 11](./archives/2026/dec/hn-digest-2026-12-11.md)
- [Dec 10](./archives/2026/dec/hn-digest-2026-12-10.md)
- [Dec 9](./archives/2026/dec/hn-digest-2026-12-09.md)
- [Dec 8](./archives/2026/dec/hn-digest-2026-12-08.md)
- [Dec 7](./archives/2026/dec/hn-digest-2026-12-07.md)

[Full archive](./archives/) (215 issues)

_If you want more, explore the [archive folder](./archives/)._
