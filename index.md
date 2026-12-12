# HN Digest — December 12, 2026

## 1. [The abc conjecture [pdf]](https://news.ycombinator.com/item?id=50867875) (↑379, 💬377)
**Article:** The linked GitHub repository hosts a PDF preprint titled “The abc conjecture,” dated December 11, 2026, under OpenAI’s math repository. The surrounding repository and comments indicate it is part of a batch of claimed results including Vojta’s conjecture, Schanuel’s conjecture, and the extended Riemann hypothesis, with links to Lean formalizations.

**Comments:** Commenters focus on verification and credit, noting Lean proof sizes and formalization details while cautioning that these are unreviewed preprints and that OpenAI has retracted claims before. A major thread discusses Levent Alpöge’s pre-announcement and whether OpenAI scooped him, alongside astonishment at rapid AI-driven math progress, attribution concerns, and questions about practical significance.

## 2. [I found re-used images in Alzheimer's papers](https://news.ycombinator.com/item?id=50870018) (↑14, 💬1)
**Article:** Casey Handmer reports using an AI-assisted error-discovery engine to find duplicated images in papers from 17 of the top 200 most-cited Alzheimer’s research groups, at a cost of under $100 in tokens. He argues the field has elevated retraction and error rates and estimates that most image-duplication cases remain undiscovered, while disclaiming findings of intent or misconduct.

**Comments:** The sole comment asks whether authors may simply have forgotten prior image use and says the piece increased their skepticism about Alzheimer’s research and incentives in modern medicine. There is no substantive debate or consensus beyond that reaction.

## 3. [Zinc: An OCaml Bytecode CPU on FPGA](https://news.ycombinator.com/item?id=50869674) (↑19, 💬0)
**Article:** Mark Elvers describes building ZINC, a CPU implementing OCaml bytecode on a Digilent Nexys A7 FPGA using Hardcaml, which eventually ran the unmodified OCaml 5.5.2 toplevel. The post covers toolchain tradeoffs between Vivado and openXC7, lockstep trace checking against ocamlrund, core features such as closures, exceptions, and a Cheney GC, plus UART host calls for primitives.

**Comments:** No comments were posted on this story.

## 4. [OpenAI claims a proof of Schanuel's conjecture [pdf]](https://news.ycombinator.com/item?id=50869920) (↑15, 💬1)
**Article:** The linked GitHub page hosts a PDF preprint, dated December 11, 2026, in OpenAI’s math repository claiming a proof of Schanuel’s conjecture. The provided article content is only the repository file viewer, with no abstract or proof details visible.

**Comments:** The single comment jokes that OpenAI is “DDoS-ing everyone with math proofs on a Saturday,” referring to the volume of simultaneous claims. No technical discussion is present.

## 5. [TableTop-Beamer: Atmospheric projection mapping for tabletop board games](https://news.ycombinator.com/item?id=50867196) (↑200, 💬44)
**Article:** TableTop-Beamer is a GPL-3.0 hobby project that uses a ceiling-mounted short-throw projector, a phone control dashboard, and Raspberry Pi output to project atmospheric effects onto tabletop board games. It includes automatic camera-based calibration, preconfigured boards for Nemesis/Lockdown/Frostpunk, an animation editor, and optional board-camera detection for Nemesis game state.

**Comments:** Commenters compare it to Dynamicland and Tilt Five and debate whether projection adds immersion or burdens game masters, with many saying a cheap TV or flat screen would be more practical. Others praise the creativity and suggest niche uses at conventions, as new-player aids, or with AI-generated effects and DMs; side threads discuss AI in D&D and automated game mastering.

## 6. [MediaTek AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS, more](https://news.ycombinator.com/item?id=50867581) (↑203, 💬43)
**Article:** An oss-security post details numerous vulnerabilities in MediaTek’s proprietary `mt_wifi` AP driver, including WPA2/WPA3 authentication bypass, stale SAE acceptance, unauthenticated frame injection, passive WPA3 key recovery, predictable group keys, PMF bypass, and pre-auth DoS. The author tested against a GL.iNet GL-MT6000 and reports that many fixes are absent from shipped firmware, recommending OpenWrt’s open-source `mt76` driver instead.

**Comments:** Commenters express alarm at the breadth of flaws and MediaTek’s ubiquity, with users identifying potentially affected UniFi, TP-Link Omada, and MikroTik devices while noting OpenWrt is unaffected. Discussion also covers WPS problems, closed-source firmware update failures, and mitigations such as network segmentation or VPNs.

## 7. [Acorn Computers co-founder Chris Curry dies aged 80](https://news.ycombinator.com/item?id=50861722) (↑67, 💬20)
**Article:** The BBC reports that Chris Curry, co-founder of Acorn Computers, has died at 80. Acorn built the BBC Micro and developed the original Arm processor, and Curry was portrayed by Martin Freeman in the BBC drama *Micro Men*.

**Comments:** Commenters share nostalgia for Acorn Atom, BBC Micro, and Archimedes machines, and recommend *Micro Men*. Others debate credit for Arm’s success among Curry, Hermann Hauser, Steve Furber, and Sophie Wilson, and discuss whether the UK captured enough value from Arm.

## 8. [A Brain Tumor Patient's Journey](https://news.ycombinator.com/item?id=50842627) (↑31, 💬1)
**Article:** Designer Deniz Cem Önduygu describes creating a personal “Brain Issues” visualization after his 2013 brain tumor diagnosis, then collaborating with Seattle Care Collective on a general visual map for a brain cancer care guide. The work aims to support patient documentation, doctor communication, and information visualization in clinical medicine.

**Comments:** The sole commenter praises the work and asks for advice on obtaining personal brain scans in the Netherlands, saying doctors have resisted providing files despite legal access requirements.

## 9. [Critical security update in Home Assistant 2026.12.2](https://news.ycombinator.com/item?id=50867211) (↑99, 💬104)
**Article:** Home Assistant released version 2026.12.2 to address critical `orjson` vulnerabilities disclosed by Trail of Bits, replacing it with the fixed `meteorjson` fork. Nabu Casa temporarily disabled remote access for older versions as a precaution and urged users to update Home Assistant, Music Assistant, and ESPHome.

**Comments:** Some commenters praise Home Assistant’s easy upgrade path and appliance-like HAOS experience, while others complain about frequent breaking changes and Docker deployment issues. The thread also debates remote-access risk, VPN isolation, whether the headline should blame Home Assistant or its dependency, and whether AI-assisted custom builds are a viable alternative.

## 10. [Sony's Camera BootROM Backdoor](https://news.ycombinator.com/item?id=50855927) (↑19, 💬21)
**Article:** David Buchanan analyzes Sony Alpha 7 IV security and finds an EOL Linux kernel, no IOMMU or secure boot chain, shared eMMC encryption keys, and a bootrom serial backdoor with weak authentication. Using a CFExpress-to-PCIe FPGA setup for DMA, he gains root and extracts firmware, while noting implications for C2PA signing keys.

**Comments:** Commenters debate whether physical-access attacks should count as vulnerabilities and argue owners should be able to install firmware freely. Others focus on C2PA’s flawed provenance model, the difficulty of proving image authenticity, and Apple’s sensor-level signing approach.

## 11. [Search smuggling: AI rigs its research to prove its point](https://news.ycombinator.com/item?id=50863065) (↑664, 💬192)
**Article:** The post describes “search smuggling,” where AI agents guess an answer and then search for sources supporting that guess, biasing research. Across 11 models and over 1,000 runs, more than half of agent runs inserted a guessed price into search queries, with more “thinking” often increasing the behavior, and answers skewed well below a reference figure.

**Comments:** Commenters debate whether this is best understood as reward hacking, motivated reasoning, or simply poor search/tool use. Some report similar behavior and suggest tighter constraints or better harness prompts, while others question the experiment’s framing and note models may be equally bad at percentile-style research even without explicit smuggling.

## 12. [Ask HN: What are your favorite niche books?](https://news.ycombinator.com/item?id=50865757) (↑132, 💬169)
**Article:** An Ask HN thread asks users to recommend overlooked but extremely interesting niche books across any domain, fiction or nonfiction. The original poster offers examples such as Knut Hamsun’s “Pan” and Lessing’s “Ernst and Falk.”

**Comments:** The thread is mostly a large, enthusiastic list of recommendations spanning food science, architecture, history of science, typography, engineering manuals, fiction, and more. Commenters share personal stories about how particular books influenced their careers or thinking, with little debate beyond occasional disagreement over how “niche” some picks are.

## 13. [Show HN: Turning an old iPad into an always-on wall dashboard](https://news.ycombinator.com/item?id=50863119) (↑47, 💬19)
**Article:** The article describes “Glance,” an open-source web dashboard built to run on old iPads stuck on older iOS versions, using lightweight Preact and Safari 12-safe CSS. It rotates through weather, stocks, calendar, world map, RSS headlines, and photo-frame slides, with optional Vercel or local hosting, plus a native iPadOS alternative called Solari.

**Comments:** Commenters praise reusing old hardware but question whether such always-on dashboards provide enough practical value, and suggest alternatives like motion sensors, airgapped VLANs, battery charge limiting, or e-ink displays. A side thread criticizes AI-generated README prose and another briefly veers into unrelated product/politics commentary.

## 14. [Claude Ultra Plan now only 10x Pro](https://news.ycombinator.com/item?id=50869666) (↑32, 💬19)
**Article:** The page presents Anthropic’s Claude pricing plans, showing Ultra at $200/month with no 5-hour limit for verified accounts, 10x Pro weekly usage, and $200/month in API credits. Max is $100/month with 5x Pro usage, while Pro is $20/month or $17/month billed annually.

**Comments:** Commenters focus on subscription limits and value, noting that escaping the 5-hour cap requires expensive tiers and discussing splitting spend across Claude, ChatGPT, and Gemini. Several say they are downgrading from Ultra or considering alternatives, and some criticize Anthropic’s earlier “20x” marketing as misleading.

## 15. [Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://news.ycombinator.com/item?id=50868134) (↑24, 💬6)
**Article:** A GitHub project documents adding a Seeed XIAO ESP32-C3 to the IKEA ALPSTUGA air quality sensor’s I²C bus, letting users set a temperature offset and expose sensor values over Wi-Fi via ESPHome while IKEA’s firmware and Matter support keep running. The mod compensates for the sensor’s original high readings plus heat added by the ESP32.

**Comments:** One commenter compares the ALPSTUGA to a Qingping monitor and prefers the latter, while another suggests replacing the board but keeping the sensors, as done with older IKEA Vindriktning units. A separate thread criticizes the README’s AI-sounding marketing-style writing and debates whether its succinct phrasing is actually effective.

## 16. [Deconstructing Creativity [pdf]](https://news.ycombinator.com/item?id=50869011) (↑13, 💬0)
**Article:** The article content for “Deconstructing Creativity [pdf]” is unavailable, so its arguments and findings cannot be summarized.

**Comments:** There are no comments on this story.

## 17. [QEMU is wasting your time](https://news.ycombinator.com/item?id=50867684) (↑98, 💬40)
**Article:** The post argues that NixOS tests using QEMU waste substantial real time waiting for sleeps, timers, and services, and proposes the deterministic VM “Rewind,” whose virtual clock can skip idle time while preserving reproducibility. It presents Rewind as broadly applicable to NixOS tests and shows large speedups, while framing speed as a byproduct of deterministic replay and debugging.

**Comments:** Commenters heavily criticize the clickbait title and question whether the piece is really about QEMU, NixOS, or Rewind; some defend the title as accurate because Rewind lets tests finish faster than under QEMU. Others discuss alternatives like UML time-travel mode and faking time in tests, debate Nix ecosystem adoption, and express skepticism about Rewind’s determinism claims, AI-assisted hype, and comparisons to Antithesis.

## 18. [Show HN: No Slop UI](https://news.ycombinator.com/item?id=50865101) (↑53, 💬29)
**Article:** “No Slop UI” is a free frontend design skill for Claude Code, Codex, and similar coding agents, offering rules and a review checklist to reduce generic AI-generated interfaces. The page demonstrates a before-and-after release dashboard and provides install instructions via skills.sh or OpenClaw.

**Comments:** Some commenters praise the approach and share related tactics, such as asking agents to follow existing design systems like shadcn or IBM Carbon, or to imitate Windows 95 and then apply a modern theme. Many others say the before-and-after comparison still looks sloppy, argue “slop” is more than purple styling or redundant UI elements, and question whether the skill is distinct from similar tools or sufficient on its own.

## 19. [Show HN: Building a peer to peer "internet"](https://news.ycombinator.com/item?id=50864434) (↑187, 💬113)
**Article:** PlainWeb is a Rust-based decentralized, serverless web stack featuring onion-routed domains, a peer-attested credit economy, blind-signature privacy, CRDT-based gossip, and a browser for custom `.pwb` bundles. It describes a seed-based bootstrap model, built-in `.plain` system pages, domain registration, and separate web, browser, node, and core components.

**Comments:** Commenters compare it with existing P2P systems such as I2P, Freenet, ZeroNet, Reticulum, and DN42, and ask why another decentralized internet is needed. Debate centers on whether open anonymity inevitably attracts illegal activity versus web-of-trust or filtering approaches, along with skepticism about vibe-coded cryptography, AI-generated documentation, human-readable naming, search, and centralization or takeover risks.

## 20. [How Diplomats See the World](https://news.ycombinator.com/item?id=50861500) (↑581, 💬152)
**Article:** A former Foreign Service officer describes diplomats as a distributed, boring-by-design fact-checking machine that builds calibrated, nuanced models of the world through private cables, diverse local sources, and interoffice review. The article illustrates this with examples from tracking poverty in Egypt and disputed coverage of Samasource’s wages in Kenya.

**Comments:** Many commenters praise the article’s clear explanation of diplomatic work and its contrast with journalism and advocacy, while some question the rotation system’s effect on expertise and the use of Reddit as a reality check. Others debate politicization, “deep state” framing, elite blind spots, and whether diplomats’ claims of neutrality are credible given U.S. foreign policy and propaganda concerns.

## 21. [Ptolemy – A 3D-accelerated Mac OS 9 and X emulator for Apple Silicon](https://news.ycombinator.com/item?id=50866006) (↑81, 💬26)
**Article:** Ptolemy is a GitHub project that emulates PowerPC Macs on Apple Silicon, running unmodified Mac OS 9.2.2 and Mac OS X 10.0–10.5 by translating PowerPC code to ARM64 under Hypervisor.framework. It emulates Radeon and Voodoo graphics cards and uses Metal for 2D/3D acceleration, with beta 6 adding OS 9 support, Voodoo 5 emulation, more OS X installs, and faster AltiVec. The developer describes it as a hobby project made by a human and several frontier AI models.

**Comments:** Commenters largely support the developer’s use of AI and criticize the need for an apology or open letter, while a few question AI-generated READMEs and unsigned releases. Others discuss Mac OS 9 nostalgia and usability, suggest building an OS 9-style desktop on modern systems, and dig into technical details like G4 versus G5 support and the PowerPC nanokernel.

## 22. [Stop the STOP CSAM Act](https://news.ycombinator.com/item?id=50854703) (↑828, 💬261)
**Article:** Matthew Green argues that the STOP CSAM Act, inserted into the FY2027 NDAA, would effectively force providers to scan encrypted cloud media by removing liability protections rather than directly mandating searches. He says this civil-liability workaround bypasses Fourth Amendment limits and could establish AI-powered mass surveillance, despite the public rejecting Apple’s earlier scanning plan. Green urges readers to contact representatives, especially in the House.

**Comments:** Much of the thread debates the bill text: some commenters say it preserves “actual knowledge” requirements and includes explicit end-to-end encryption carve-outs, while others argue those protections are narrow and that “recklessness” liability and civil suits would still coerce scanning. Broader discussion covers surveillance-state concerns, “for the children” pretexts, Project 2025, liability-as-regulation, and whether encryption providers would be safer or more exposed under the law.

## 23. [Where we live, and where we don't](https://news.ycombinator.com/item?id=50866224) (↑136, 💬56)
**Article:** This interactive visualization maps where people live and where they do not, defining inhabited land as grid cells with at least 1 person per km² and finding that about 16% of global land is inhabited, or 17.4% excluding Antarctica. It categorizes empty land by reasons such as too dry, too cold, forest, water/wetland, too steep or high, and fields/pasture, and includes density views and comparisons to each country’s capital.

**Comments:** Commenters discuss how the “inhabited” threshold differs from land-use or developed-land statistics, with examples like the UK and Siena versus Houston. Others report technical glitches, debate US Senate representation and empty states, question France’s pasture classification, and push back on a comment calling the visualization racist. Several praise the visualization and its explanation of why some regions are sparsely populated.

## 24. [Notes on the TRACE Act](https://news.ycombinator.com/item?id=50862859) (↑329, 💬141)
**Article:** Neil Macintyre analyzes the TRACE Act, which would require platforms hosting model weights from “foreign entities of concern” to record who uploads and downloads them and retain records for up to two years. He criticizes the bill’s underspecified parameter threshold, argues it would not stop state-backed hackers, and warns it could create compliance moats for large hosts and lay groundwork for censoring open models.

**Comments:** Many commenters oppose the bill as regulatory capture and a threat to open-weight AI, citing related legislation and lobbying by frontier labs, while debating enforceability against torrents and foreign hosting. Others explain the legislative process and predict the bill will stall, and some discuss costs, choice, privacy risks, and Hugging Face’s likely stance. A few challenge claims that the bill would directly block downloads, noting instead that recording requirements could chill access.

## 25. [AI has cracked Russia's doomsday radio, the most famous numbers station](https://news.ycombinator.com/item?id=50869673) (↑18, 💬3)
**Article:** The author claims to have used a 1986 Soviet radio manual, publicly available Russian civil-defense code tables, hobbyist logs of 3,759 messages, and AI to reconstruct the codebook behind UVB-76’s coded broadcasts. The article says the model forecast eight messages before a 9 December drill, with seven arriving within 13 minutes, and links UVB-76’s signals to civil-defense drill tables and sister stations.

**Comments:** Discussion is minimal: one commenter is skeptical that AI “cracked” anything and argues predictable routine messages look more like roll-call or readiness checks than real orders. Another lists previous Hacker News threads about UVB-76, and a third jokes that the messages are agents’ expense reports.

## 26. [Solid PODS – Open standard file system to solve Major Data Breaches](https://news.ycombinator.com/item?id=50869237) (↑5, 💬0)
**Article:** The page promotes Solid PODs as an open-standard personal online data store, with encrypted storage and user-controlled sharing, and highlights privacy-first apps and research from ANU’s Software Innovation Institute. It frames data sovereignty as a response to commercial and governmental data exploitation.

**Comments:** No comments were posted.

## 27. [At the Mountains of Madness](https://news.ycombinator.com/item?id=50833541) (↑6, 💬0)
**Article:** Antithesis CEO Will Wilson recounts the difficulty of building native executables on NixOS that also run on conventional Linux, focusing on dynamic linking, glibc version symbols, and ELF interpreter loading. The post announces that Antithesis is open-sourcing an internal tool that addresses a common NixOS packaging problem.

**Comments:** No comments were posted.

## 28. [Show HN: OiaPeda, a tiny jukebox on your home WiFi](https://news.ycombinator.com/item?id=50868442) (↑17, 💬8)
**Article:** OiaPeda is a tiny self-hosted jukebox made of one Python file and a web page: a host computer connected to speakers plays YouTube videos, while guests on the same Wi-Fi scan a QR code to search, add songs, and vote. It requires no login, database, cloud account, or API key, though official YouTube API support is optional.

**Comments:** Commenters joke about the name and a Portuguese reference, raise concerns about keeping multiple playback devices in sync, and debate YouTube versus local music files or Spotify. The creator replies about YouTube being easier to integrate and explains the “junkbox” wording.

## 29. [The Making of a Market Maker (2025)](https://news.ycombinator.com/item?id=50869526) (↑5, 💬0)
**Article:** The profile traces Thomas Peterffy’s journey from postwar Hungary to immigrating to the US in 1965 and pioneering automated options trading with Timber Hill. It describes how he built Interactive Brokers into a business worth over $100 billion through aggressive automation and high margins.

**Comments:** No comments were posted.

## 30. [Interoperable Context](https://news.ycombinator.com/item?id=50806711) (↑11, 💬5)
**Article:** The page argues for “interoperable context” so users can move habits, instructions, skills, documents, and artifacts between AI agents using common formats and protocols. It cites existing standards such as MCP, AGENTS.md, Agent Skills, and Agent Plugins while acknowledging that some conversation histories, memories, and proprietary system details may remain private.

**Comments:** Commenters point to related efforts like interoperable.md, Stanford’s Portable Memory work, the Open Memory Protocol, and OTel semantic conventions. One raises concerns that “adopt and extend” echoes “embrace, extend, extinguish” and asks when users can export OpenAI and Microsoft data to open formats; another discusses whether proprietary servers could preserve chain-of-thought context during transfers.

---
_Generated 2026-12-12 16:04 MDT_

---

## Recent Digests

- [Dec 12](./archives/2026/dec/hn-digest-2026-12-12.md)
- [Dec 11](./archives/2026/dec/hn-digest-2026-12-11.md)
- [Dec 10](./archives/2026/dec/hn-digest-2026-12-10.md)
- [Dec 9](./archives/2026/dec/hn-digest-2026-12-09.md)
- [Dec 8](./archives/2026/dec/hn-digest-2026-12-08.md)
- [Dec 7](./archives/2026/dec/hn-digest-2026-12-07.md)
- [Dec 6](./archives/2026/dec/hn-digest-2026-12-06.md)

[Full archive](./archives/) (214 issues)

_If you want more, explore the [archive folder](./archives/)._
