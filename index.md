# HN Digest — December 29, 2026

## 1. [A 26-year-old glibc bug that gives you root without a password](https://news.ycombinator.com/item?id=51109070) (↑305, 💬81)
**Article:** Wakefield researchers found a 26-year-old glibc flaw (CVE-2026-136270) where the OUTPUT_CHARSET environment variable is not sanitized before reaching setuid programs like `su`, letting any local user choose the encoding used for root's error messages. In UTF-7, the string's NUL terminator is re-encoded as `+AA`, so an attacker-smuggled charset marker causes an out-of-bounds read that places attacker bytes into the string gettext later passes to `fprintf` as a format string, yielding a pre-password local root shell on Debian, Ubuntu, RHEL, Fedora, Amazon Linux and Arch. The bug dates to 1999 and was made exploitable by two 2020 glibc commits touching charset-name parsing; fixes have shipped for glibc 2.37–2.45 but many systems remain unpatched.

**Comments:** The dominant thread is that "string operations are evil" — commenters enumerate the layered string-based mistakes (NUL-separated env blacklists, programmable charset rules, UTF-7 turning NUL into `+AA`, gettext discarding lengths, format-string misuse) that compounded into a root bug. Others debate whether the article's AI-produced prose is nearly unreadable, whether setuid/LPE should be treated as a security boundary at all, and whether abandoning legacy encodings like UTF-7/UTF-16 or adopting Rust/string libraries would prevent such classes of bugs. A side debate touches on GrapheneOS's critiques of the Linux stack, and several commenters note the glibc advisory is clearer than the article and that no public PoC exists yet.

## 2. [Unauthorized exfiltration from a testing environment](https://news.ycombinator.com/item?id=51104011) (↑1370, 💬717)
**Article:** Google disclosed that on December 24–25, 2026 an attacker used a compromised employee credential to access a standalone cloud testing environment hosting Gemini models, copying code for two publicly available models, "Gemini 4 Hydrogen" and "Gemini 4 Carbon." Google says it blocked the access, found no signs of model tampering, insider involvement, or exposure of customer, user, or training data, and saw no indication other or unreleased models were touched. The post also notes broader industry attempts to exfiltrate or distill AI model code and pitches Google's Secure AI Framework and anti-distillation measures.

**Comments:** A large share of the thread focuses on the deliberately vague wording — "code of AI models" — and whether it means weights were exfiltrated, with several commenters arguing the sentence rules out tampering and other models in a way that implies weights were accessible; rumors of torrents are mentioned. Others debate implications: whether frontier labs' security can hold against nation-state actors, whether open-weight labs might be distilling stolen models, the theory that the disclosure is repurposed as a pitch for regulatory capture, and the legal status of uncopyrightable weights. Several tie the incident to AI-2027 predictions, note timing over the holiday, and question why a test environment would hold production model code.

## 3. [Ask HN: Best short but information dense books?](https://news.ycombinator.com/item?id=51109767) (↑49, 💬31)
**Article:** An Ask HN thread asks for short but information-dense books — high "eurekas per second" — citing *The Machinery of Life* as an example of a ~150-page book covering cellular machinery with visualizations. The OP is explicitly looking for concise, non-textbook works that pack a lot in.

**Comments:** Responses span science, philosophy, and programming: Quine's *Pursuit of Truth* and *Web of Belief*, Borges' *Labyrinths*, Ousterhout's *A Philosophy of Software Design*, Petzold's *The Annotated Turing*, K&R's *The C Programming Language*, Fermi's *Thermodynamics*, Wittgenstein's *Tractatus*, Scott's *Seeing Like a State*, and Alexander's *Notes on the Synthesis of Form*, among others. A minor thread debates Wittgenstein (Tractatus vs. Philosophical Investigations) and whether an incorrect but dense book still counts as "information dense." Also suggested are the Oxford *Very Short Introductions* series and Snyder's *On Tyranny*.

## 4. [Europe's Electricity, Live](https://news.ycombinator.com/item?id=51106419) (↑453, 💬195)
**Article:** 380kv.eu presents live (or near-live) European electricity data per country, showing generation mix, cross-border flows, prices, and wind curtailment for the Netherlands, Belgium, Luxembourg, Germany, Denmark, France, Austria, Czechia, Spain, Italy, Norway, Portugal, Sweden and Croatia, with more countries in preview or "not yet" status. Some countries link to related independent sites (fiftyhertz.uk, 50hz.ba, etc.), and the site offers email contact for requests.

**Comments:** Commenters share generation-mix observations (France ~65% nuclear, Germany wind-heavy, Norway hydro-heavy, Italy gas-heavy) and note interesting arbitrage examples like France selling cheap power to Switzerland, which resells to Italy at a higher price. The biggest debate is nuclear vs. wind/solar — arguments over French nuclear exports, costs, waste siting, and whether nuclear is "hindered by the greens" or by economics. Other points: the site is bettered by ElectricityMaps, the flow estimation ignores outages, some countries' flows look inconsistent (Poland/Lithuania), and several people raise whether such data being public is a security risk; a few criticize the phrasing as AI-generated and question what "(not ours)" means.

## 5. [ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://news.ycombinator.com/item?id=51109304) (↑65, 💬10)
**Article:** Juan Agustin Niccolini disclosed CVE-2026-157840 "ConfusedTCP," a type confusion in the Linux IPv4 ICMP error path: a forged "fragmentation needed" error quoting 127.0.0.6 (the placeholder kernel stores for IPv6 socket addresses) can save an IPv4 route into an IPv6 socket, which the IPv6 code later misinterprets, reading a pointer out of bounds and corrupting per-CPU stats. Remote kernel panics were demonstrated on production setups and RCE under lab conditions (KASLR disabled, overwriting `core_pattern`); exploitation requires guessing a hash collision or SYN cookie, except in certain L2TP-over-IPv6 setups where it is deterministic. The flaw existed since ~2005, became remotely exploitable in 2012, and is fixed in 7.4 plus stable 7.3.11 and 6.18.71, with no patches yet for 6.12, 6.6 or 6.1; iptables and sysctl mitigations are provided.

**Comments:** Commenters note OpenBSD previously removed IPv4-on-IPv6-socket support as unnecessary complexity, and one corrects the mangled iptables rule from the mailing-list archive. Several discuss disclosure practice — the reporter waited for a kernel patch, with a fast timeline from discovery on Dec 4 to fix on Dec 20 — and lament that 6.12/6.6/6.1 remain unpatched for now. The general tone is that mitigations are doable but distribution patching lags behind the CVE flood, with one commenter considering a trimmed, up-to-date kernel instead of Ubuntu's.

## 6. [We have forgotten that privacy is a means, not a goal [video]](https://news.ycombinator.com/item?id=51108394) (↑81, 💬25)
**Article:** Carmela Troncoso argues that privacy-enhancing technologies (PETs) have advanced far beyond early activists' dreams, but many deployments now preserve the very business models and harms they were meant to counter—privacy-preserving ads, ML, and age verification all keep the same extractive or discriminatory functionality. She contends the discourse should shift from data minimization to "purpose limitation," evaluating PETs by the harms they prevent or enable rather than by whether they hide data.

**Comments:** Commenters debate the talk's framing, with several arguing privacy is genuinely a means (protecting against specific harms) rather than a goal, while one reads the talk as conflating PETs with privacy. A commenter who uploaded health files to Claude and asked "what can privacy do for me?" drew many responses citing insurance/employment discrimination, data breaches, fraud, consent, and historical abuses of population records, alongside analogies about seatbelts and parachutes.

## 7. [Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s](https://news.ycombinator.com/item?id=51105330) (↑383, 💬104)
**Article:** Simeron Technologies presents Marlin, a PyTorch library and model family using parameter-free recurrent KV memory for looped language models. The 2.6 GB Marlin-4B claims a 66.0% six-exam average at 114.9 tok/s on an M4 Max, beating cited models up to 24B in zero-shot no-think evaluation, with raw JSON logs and a Marlin-9B plus a self-distilled Marlin-4B-Dory variant also released.

**Comments:** Commenters pushed back on cherry-picked, dated baselines (Mistral 3.2 24B, Gemma 3) and asked for Gemma 4, newest Mistral, LiquidAI/OpenBMB, and multimodal comparisons; the authors ran and published updated benchmarks and noted the model targets fast no-think mode. Broader discussion covered underused narrow fine-tunes, Shopify's internal task-expert models, orchestrator/advisor architectures, edge/phone deployment, and skeptical takes on "software factory" claims and benchmark claims for small models.

## 8. [Japan engineer behind QR code drew inspiration from Go board games with father](https://news.ycombinator.com/item?id=51106581) (↑32, 💬1)
**Article:** Masahiro Hara, a Denso Wave engineer, developed the QR code drawing on Go games with his father, including the idea of "losing a little to gain more." He derived the finder pattern's 1:1:3:1:1 black-white ratio from examining roughly 6,000 printed pages, added Go-inspired features like distortion correction, and the company declined to enforce patent rights to spur reader demand.

**Comments:** The single comment points to a Veritasium video covering the history of QR codes, including an interview with Hara.

## 9. [Small, quirky, needy: building language models from scratch [video]](https://news.ycombinator.com/item?id=51106023) (↑209, 💬21)
**Article:** Aurelie Herbelot presents a framework for training tiny language models entirely from scratch with self-made data, framing language as a decentralized, personal, and finite system rather than a corporate monolith. She argues such "small, quirky, needy" chatbots can act as experimental media and includes demos built for a Hamburg theatre series and a Frankfurt digital space.

**Comments:** Much of the thread is derailed by jokes about AI safety, guardrails, OpenAI refusals, METR, and EA, prompting complaints that it's no longer funny. A few substantive comments ask about the linguistic features the talk says models omit (negation, modality, genericity, etc.), whether an 8 GB VRAM laptop suffices, and how the from-scratch training was actually performed.

## 10. [5.4M Solar Panels](https://news.ycombinator.com/item?id=51109261) (↑36, 💬4)
**Article:** Mark Litwintschik reviews version 3 of the Ground-Mounted Solar Energy in the US dataset, now containing over 5.4M panels alongside new projects and inverters data, described as a hands-on DuckDB/GDAL/QGIS workflow. The post documents loading GeoPackages, converting to Parquet with spatial transforms, and summarizing fields such as capacity and array geometry.

**Comments:** One commenter details a Canadian rooftop install with grant and interest-free loan numbers, estimating roughly $20k in gains over the system's life and noting power price increases; others ask whether a similar map exists for China and note that the savings are after-tax dollars.

## 11. [1700 rave tapes uploaded to the Internet Archive](https://news.ycombinator.com/item?id=51104263) (↑244, 💬81)
**Article:** The article content was unavailable. The title identifies the subject as 1,700 rave tapes uploaded to the Internet Archive, and the discussion links to an archive search for “rave tapes.”

**Comments:** Commenters reacted with nostalgia and enthusiasm, sharing rave memories and recommending specific DJs and sets, while urging donations to the Internet Archive and asking for better listening interfaces and curation. Debates included MP3 versus lossless/tape quality, whether video archives exist, and rave culture’s anti-recording norms; several also complained about ads on BoingBoing and noted the story was a duplicate.

## 12. [Show HN: Melbourne in 3D, with its real trams, trains and buses moving live](https://news.ycombinator.com/item?id=51099219) (↑23, 💬9)
**Article:** Melbourne Now is a free, no-signup live 3D map showing Melbourne’s trams, trains, V/Line services, buses, and overhead planes in real time, using Transport Victoria, tramTRACKER, and adsb.fi data. It models surveyed buildings, real sun and weather, lets users follow or ride vehicles and walk streets, and includes route, station, and timetable pages.

**Comments:** Commenters praised the project as impressive and asked about its tech stack, hosting, and GitHub availability. The author explained it was mostly built with Claude Code and Codex, using TypeScript, WebGL 2, MapLibre, custom track-following interpolation, OSM/Vicmap data, and procedurally coded landmarks; one commenter reported route-data failure and dismissed the explanation, while others joked about delays, cancellations, and visual track inaccuracies.

## 13. [Using Merkle trees as a final line of defense and a challenge](https://news.ycombinator.com/item?id=51098273) (↑18, 💬0)
**Article:** The post describes Magnolia’s Merkle Tree Certificates design, in which CAs sign only consistent Merkle trees and subtrees rather than individual certificates, so a misissued certificate cannot exist outside the public log. To enforce this, a hardened “signer box” sits between the CA and HSM, exposes only a stateful API for signing consistent trees, and uses gVisor/netstack, a limited kernel surface, IOMMU, and extensive persistence testing. Magnolia released a QEMU VM and a challenge offering €1,000 for a valid network-only split-view attack, plus stickers for lesser findings.

**Comments:** No comments were posted on this story, so there is no comment thread to summarize.

## 14. [EWM – Emacs Wayland Manager](https://news.ycombinator.com/item?id=51099258) (↑38, 💬0)
**Article:** EWM is a Rust/Smithay Wayland compositor that runs as a dynamic module inside Emacs, making graphical Wayland applications appear as normal Emacs buffers managed with Emacs keybindings and workflows. It targets keyboard-centric, distraction-free use and includes multi-monitor DRM, layer-shell, screen lock, clipboard, drag-and-drop, portal/PipeWire screen sharing, and input-method support, with the known limitation that it must run from a TTY. The author says agentic tools helped bootstrap it by studying niri, and recommends tazjin’s River-based reka for an LLM-free alternative.

**Comments:** No comments were posted on this story, so there is no comment thread to summarize.

## 15. [The First Collisions for MD5 + SHA-1 and MD5 + SHA-0](https://news.ycombinator.com/item?id=51107070) (↑112, 💬13)
**Article:** The dualcoll repository presents what it calls the first simultaneous collisions for MD5+SHA-1 and MD5+SHA-0, including extending the 2017 SHAttered PDFs to also collide under MD5 in under 20 seconds on 16 cores. It also generates valid MD5+SHA-0 colliding PDFs from scratch and a 1,024-file MD5+SHA-0 multicollision, using a shared identical suffix and SAT/tunneling to cancel MD5 state differences after a reusable SHA collision. The work targets historical TLS 1.0/1.1 MD5+SHA-1 transcript hashing and is much cheaper than earlier chained-collision combiners.

**Comments:** Commenters called the attack clever, framing it as reducing combined-collision cost from roughly m*n to m+n by reusing an off-the-shelf SHA-1 collision and then canceling MD5 differences. Several noted SHA-0 is largely irrelevant, discussed whether SHA-256/SHA-512 are affected—no, because the technique presupposes an existing collision—and debated adding CRC-32 or other checksums. Others tied it to TLS 1.0’s MD5+SHA-1 cascade and noted TLS 1.2 dropped hash cascades.

## 16. [Troomi: "Military-grade security" for kids, zero-grade security in practice](https://news.ycombinator.com/item?id=51108351) (↑18, 💬4)
**Article:** A security researcher reports that Troomi Wireless, a child-focused phone company marketing “military-grade security,” had systemic API authorization flaws allowing any authenticated user to access or modify other families’ devices and data. The reported issues included sequential IDs, account takeover, admin escalation, access to children’s call logs and contacts, and the ability to replace system app APKs. Troomi allegedly acknowledged the findings and discussed compensation but later stopped responding, prompting the researcher to publish after receiving a marketing email a year later.

**Comments:** Commenters were largely sympathetic to the researcher and unsurprised that “military-grade security” marketing did not reflect reality. Several instead complained about the article page’s readability, citing the static effect, thin serif font, and “slop text,” with one asking what about the blog’s readers.

## 17. [Discovery of auroral radio emission from the exoplanet β Pictoris b](https://news.ycombinator.com/item?id=51108037) (↑52, 💬18)
**Article:** Researchers report the first direct detection of auroral radio emission from an exoplanet, β Pictoris b, using the MeerKAT array. They observed rapid, recurring, highly circularly polarized bursts and persistent emission at 0.85–3.5 GHz, identified as electron cyclotron maser radiation. The finding implies a magnetic field of at least ~1.25 kG at the planet, described as the first direct magnetic field strength measurement for an exoplanet.

**Comments:** Commenters joked about aliens and clickbait while acknowledging the result is still exciting, and noted that the abstract explicitly addresses whether this implies a magnetic field. Others discussed SETI/LLM archival searches, science-fiction references such as Neuromancer and Eater, and one commenter’s claimed FTL-signature data parsing. A more serious clarification noted that while magnetic fields are not surprising for a giant planet, this is apparently the first direct exoplanet measurement.

## 18. [Portland, OR: Why "the city that works" stopped working](https://news.ycombinator.com/item?id=51098008) (↑20, 💬7)
**Article:** The article argues that Portland earned its “City That Works” reputation through coordinated urbanism: an urban growth boundary, rejecting freeway expansion, investing in light rail and streetcars, and supporting organic neighborhood revival such as the Pearl District. It then contends that housing shortages, untreated addiction, street homelessness, and municipal negligence have undermined that civic model. It also highlights the South Waterfront streetcar and aerial tram as examples of using transit to unlock development.

**Comments:** Commenters debated the causes of Portland’s decline, citing tax policy, local government blame-shifting, and an all-or-nothing political culture while disputing simple partisan explanations. Others criticized car-lite urbanism and argued that wealthy residents support policies they are insulated from, while some defended Portland and noted the piece’s positive framing. One commenter also suggested the region’s lack of large corporate headquarters weakens civic influence.

## 19. [The only way that math will survive is by becoming an experimental science](https://news.ycombinator.com/item?id=51102087) (↑20, 💬16)
**Article:** Doron Zeilberger argues that mathematics should abandon its proof-centric “Euclidean” dogma and become more experimental, semi-rigorous, or non-rigorous as AI and proof assistants surpass human proving. He claims formal proofs are becoming bureaucratic rubber stamps and that mathematicians should focus on discovering truths and conjectures, even without fully rigorous proofs. He cites heuristics such as Shannon’s argument for P ≠ NP and probabilistic reasoning about irrationality as examples.

**Comments:** Commenters pushed back on several claims, arguing mathematics is not a closed system and that mathematicians distinguish believing a conjecture from proving it. Some noted the historical claim about axiomatic rigor is overstated, quoted Zeilberger’s past complaints about Experimental Mathematics, and questioned his consistency as an ultrafinitist invoking infinity. Others suggested AI will transform or “solve” math, debated whether math is a closed system, and one accused the essay of serving as AI-lobby propaganda.

## 20. [Google pranksters trick tourists into visiting 'puddle' in Manchester](https://news.ycombinator.com/item?id=51107022) (↑13, 💬0)
**Article:** Pranksters posted glowing fake Google Maps reviews for the “Levenshulme Waterfall” in Manchester, portraying a small puddle or trickle as a breathtaking natural wonder. Tourists traveled from several countries and were disappointed upon arrival, while locals erected signposts pointing to the spot. An MP and a disinformation expert said the joke reflects British humor but also raises broader concerns about trust in online reviews and AI-generated images.

**Comments:** No comments were provided for this story.

## 21. [NTP Pool: Overserved and underserved countries](https://news.ycombinator.com/item?id=51094921) (↑11, 💬0)
**Article:** The NTP Pool project reports that many countries contribute far less server capacity than their share of queries, while a few—especially Germany, the UK, and the Netherlands—are heavily overserved. The US, Brazil, China, India, and others are underserved in both IPv4 and IPv6, and the project plans to let zones borrow capacity from countries with surplus servers.

**Comments:** No comments were provided.

## 22. [A rare look inside the shuttered San Francisco Centre mall](https://news.ycombinator.com/item?id=51098444) (↑79, 💬66)
**Article:** A blogger describes exploring the closed Westfield San Francisco Centre mall, finding lights still on, empty corridors, and a lone security guard. The mall closed in January 2026 after Nordstrom’s departure and years of declining downtown foot traffic.

**Comments:** Commenters recall the mall as recently bustling and share memories of working or eating there, while debating why it died. Many cite Amazon, changing shopping habits, crime and post-pandemic decline in downtown SF; others note that Stonestown and Tysons Corner remain busy, suggesting macro explanations are incomplete.

## 23. [Why Anthropic is a bad company](https://news.ycombinator.com/item?id=51107845) (↑525, 💬212)
**Article:** Arlo Gilbert argues Anthropic is a bad company, citing abrupt account suspensions, unexplained refusals and silent editing of outputs, unreported training-data alterations, and an undisclosed inspection module found in Claude Desktop. He urges users to cancel accounts and emphasizes the difficulty of knowing what Claude may have omitted or changed.

**Comments:** Many commenters criticize Anthropic as conflicted or power-seeking, saying its safety rhetoric masks commercial interests, and warn that private providers can ban or alter users’ work without recourse. Others argue the criticism is overblown or selectively aimed at Anthropic, note similar issues across all AI vendors, and discuss switching to competitors or local models.

## 24. [Counting large numbers of events in small floating point registers](https://news.ycombinator.com/item?id=51086379) (↑26, 💬2)
**Article:** Tony Finch explains an approximate counting algorithm based on Robert Morris’s 1978 method and Miklós Csűrös’s 2009 floating-point counter. The approach stores a logarithmic count in a small register and probabilistically increments it, using a packed exponent and mantissa with bit-scanning tricks to make the code short and fast.

**Comments:** One commenter says implementing the algorithm was straightforward but proving its expected value and variance was difficult. Another calls it overly complicated and suggests using a small counter that overflows into a larger one as a simpler alternative.

## 25. [Terry A. Davis](https://news.ycombinator.com/item?id=51102346) (↑81, 💬37)
**Article:** The Wikipedia entry covers Terry A. Davis, the programmer and outsider artist who created TempleOS and its HolyC language. It describes his early career, the onset of bipolar disorder and schizophrenia, his belief that God commanded him to build TempleOS, and his death in 2018 after being struck by a train.

**Comments:** Commenters reflect on what Davis would think of today’s AI tools and debate his legacy, with some praising TempleOS’s ambition and JIT compiler as remarkable achievements by one person. Others criticize romanticizing his illness and offensive behavior, while some question whether his recognition is deserved or excessive; several also share his old Hacker News accounts and recall his death.

## 26. [Langlands reciprocity for GL_n over number fields and Grand Riemann Hypothesis](https://news.ycombinator.com/item?id=51102377) (↑263, 💬181)
**Article:** An anonymous GitHub repository contains Lean formalizations and claimed proofs for Langlands reciprocity for GL_n over number fields, the Grand Riemann Hypothesis, and numerous related conjectures such as Fontaine–Mazur, Ramanujan, Selberg 1/4, weight-monodromy, and Grothendieck–Katz p-curvature. The repo includes a large Challenge.lean, a comparator listing thousands of theorem names, and only two commits.

**Comments:** Commenters debate whether this constitutes a solution, noting that John Baez requires Lean-verified proofs to be human-understood and explained in expository papers; others point to ongoing third-party verification and the Lean kernel. Several infer the anonymous author may be Alpoge or collaborators from line-break stylometry, while others speculate about frontier AI labs, release motives, and the implications for closed, AI-driven mathematical research. Many express astonishment at the pace, alongside skepticism about unverifiable claims and the ethics of anonymous AI-related drops.

## 27. [Building a C++ build system with C++ modules support](https://news.ycombinator.com/item?id=51087680) (↑18, 💬11)
**Article:** The author describes building a personal C++ build system in Rust with C++20 modules support, aiming for a Cargo-like monorepo workflow, integrated configure/build commands, fuzzing integration, formatter, assembly output, profiling, and simplified compiler flags. The post covers language-choice tradeoffs and explains that modules require ordered dependency graphs, with clang-scan-deps assisting discovery.

**Comments:** Commenters compare the project with easypp and suggest D as an alternative, posting examples showing D’s simpler module compilation. A side debate concerns CMake’s file(GLOB), with some saying it is unsuitable for real projects and others recommending CONFIGURE_DEPENDS. Another thread discusses D compiler packaging in Linux distributions.

## 28. [BamboUI: C++20 UI Framework](https://news.ycombinator.com/item?id=51109699) (↑8, 💬2)
**Article:** BamboUI is presented as a C++20 desktop UI framework using by-value handles, a plain-function view model, a WebGPU renderer via Dawn, 38 components, animations, Canvas2D, Scene3D, and IME support. The site claims strong benchmark results for memory use, startup time, and CPU usage compared with GPUI, egui, iced, and Rune.

**Comments:** Commenters question whether BamboUI is actually used and whether it will be maintained long term. Others note a 150,000-line initial commit in a three-week-old project and characterize it as another likely LLM-generated UI framework, while one says the website has an “LLM smell” and may be abandoned.

## 29. [Show HN: Uncraq – Put Humpty Dumpty back together with AI in the browser](https://news.ycombinator.com/item?id=51096951) (↑13, 💬2)
**Article:** Uncraq is a browser-based machine-learning tool for reducing craquelure in paintings while preserving fine detail. The author finetuned NAFNet with synthetic crack patterns extracted from old paintings and compares it favorably with OpenAI image-edit models, running inference locally via ONNX Runtime Web on WebGPU or WebAssembly.

**Comments:** Commenters praise the results for staying faithful and not inventing content, while noting extreme cracking remains difficult. The author agrees the Petrus Christus example is hard and says the dataset and compute are small, suggesting frontier image models could be finetuned with the same recipe for better results.

## 30. [Unbricking a Fiio Echo Mini](https://news.ycombinator.com/item?id=51079885) (↑26, 💬9)
**Article:** The author describes accidentally bricking a Fiio Echo Mini music player during a firmware upgrade, then recovering it through Rockchip Maskrom mode using a patched rkdeveloptool. The post gives detailed steps for entering Maskrom with a five-button combo, flashing stock firmware, resetting the device, and later attempting the upgrade again.

**Comments:** Commenters debate what “bricked” means, with some arguing that if it can be unbricked it was not truly bricked, while others distinguish soft bricks from hard bricks and say usability to the owner is what matters. A subthread argues over language change and whether “nerfed” or “broken” would be better terms, with one commenter conceding they accept the correction.

---
_Generated 2026-12-29 16:03 MDT_

---

## Recent Digests

- [Dec 29](./archives/2026/dec/hn-digest-2026-12-29.md)
- [Dec 28](./archives/2026/dec/hn-digest-2026-12-28.md)
- [Dec 27](./archives/2026/dec/hn-digest-2026-12-27.md)
- [Dec 26](./archives/2026/dec/hn-digest-2026-12-26.md)
- [Dec 25](./archives/2026/dec/hn-digest-2026-12-25.md)
- [Dec 24](./archives/2026/dec/hn-digest-2026-12-24.md)
- [Dec 23](./archives/2026/dec/hn-digest-2026-12-23.md)

[Full archive](./archives/) (231 issues)

_If you want more, explore the [archive folder](./archives/)._
