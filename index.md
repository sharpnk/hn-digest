# HN Digest — December 27, 2026

## 1. [Pulling Up the Ladder, Locking Down the Future](https://news.ycombinator.com/item?id=51074546) (↑582, 💬247)
**Article:** The author argues that LLMs have been an equalizing technology, but frontier labs like Anthropic and OpenAI are now restricting agent access, pre-training use, and other capabilities under the guise of safety, effectively pulling up the ladder and creating a competitive moat. He connects this to broader surveillance and control concerns such as Flock cameras, warning that private labs and governments could decide what knowledge is allowed. The post concludes that open models are the main remaining path to independence and freedom.

**Comments:** Commenters debate whether the threat is existential or overstated, with some arguing that open models, competition, and provider-switching provide practical independence, while others warn about regulatory capture, arms-control-style restrictions, and labs’ control over safety and cybersecurity access. Several discuss the safety argument seriously, noting real harms and public concern, while others dismiss the doom framing and point to open-source alternatives, distributed training, and historical commoditization of technology. A recurring theme is distrust of a handful of companies or governments deciding what is acceptable.

## 2. [JSON Huang: an algorithm for parsing JSON on GPUs](https://news.ycombinator.com/item?id=51075712) (↑352, 💬66)
**Article:** The post explains an algorithm for parsing JSON entirely on GPUs by expressing sequential parsing as parallel primitives such as maps and prefix scans over monoids. It outlines a six-step process for tokenizing JSON, identifying strings via a parallelized finite state machine, computing nesting, assembling tokens, and validating against RFC 8259, implemented in the Rust GPU library `pleasant`. The author promises later posts on profiling, optimization, and benchmarks against simdjson.

**Comments:** Commenters praise the clear explanation of prefix scans and monoids and enjoy the “JSON Huang” name, while many question practical performance given PCIe transfer overhead and small-document latency. Several note that GPU parsing can win for large batches or data already resident on the GPU, citing StringZilla, cuDF, Metal-based grep, and unified-memory/NVLink cases. Others ask about SIMD comparisons, energy benchmarks, and use cases like streaming JSON or local LLM idle GPU time.

## 3. [Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023](https://news.ycombinator.com/item?id=51073598) (↑304, 💬219)
**Article:** Epoch AI estimates that Nvidia’s AI chips consumed 6–9% of global EUV lithography capacity in 2026, up from about 1% in 2023, with roughly 60% of the increase driven by high-bandwidth memory. It notes that Nvidia’s EUV use is growing faster than global EUV capacity, which roughly doubled over the period and is supplied solely by ASML. The analysis projects continued growth into 2027 and highlights uncertainty in chip sales, exposures per chip, and scanner throughput.

**Comments:** Many commenters are surprised the share is only 6–9% and see remaining headroom, while others discuss Nvidia’s supply constraints and booked TSMC capacity. The thread branches into ASML’s global supply chain and geopolitics, including US, German, and Dutch components, China’s DUV alternatives, and possible EUV alternatives. Other tangents cover energy and heat dissipation, dark silicon, RAM prices, Apple’s TSMC usage, and whether compute growth is ultimately energy-limited.

## 4. [Everything I know about arithmetic tensor geometry](https://news.ycombinator.com/item?id=51045308) (↑46, 💬14)
**Article:** The author relates arithmetic tensor geometry, described as part of the machinery behind recent OpenAI proofs, to his `dice-nine` library for probabilistic programs and frontier dynamic programming. He explains how liveness analysis and state merging reduce memory use, then shows that sweeping a line across a configuration and averaging memory pressure over random sweeps gives perimeter/pi, matching a cut-bound formula in arithmetic tensor geometry. He also notes that working modulo primes and using the Chinese remainder theorem connects the library to arithmetic aspects of tensor geometry.

**Comments:** Much of the thread is an impromptu tutorial on tensors, with commenters offering definitions as multilinear maps, multidimensional arrays with transformation rules, and “cubes full of numbers.” Others ask whether any serious mathematicians have commented on arithmetic tensor geometry and its novel proof ideas, and speculate about why cross-disciplinary connections were hard for humans but may be easier for LLMs. A few commenters note that the mathematical framing may change over time, comparing it to early formulations of quantum mechanics.

## 5. [New Collision Attacks on SHA-512](https://news.ycombinator.com/item?id=51072633) (↑490, 💬157)
**Article:** Article content was unavailable, but commenters describe the paper as presenting new collision attacks on step-reduced SHA-512, achieving practical 37- and 38-step collisions with large cost reductions and a theoretical 39-step result. Full 80-step SHA-512 is not broken, and the methods reportedly extend to 38–39 steps of SHA-256.

**Comments:** Commenters stress that the headline overstates the result: full SHA-512 remains far from practical attack, and the paper is a notable but expected cryptanalytic improvement on reduced-round variants. The thread discusses the sharp cost cliff between 38 and 39 steps, the role of experienced cryptanalysts including Hongbo Yu, and whether AI is accelerating attacks or merely helping implementation. Many recommend crypto-agility, larger security margins, SHA-3/SHAKE, or BLAKE3, while others debate the limits of AI-driven cryptanalysis.

## 6. [Model_Citizens: 40th Chaos Communication Congress](https://news.ycombinator.com/item?id=51074580) (↑178, 💬85)
**Article:** The official landing page for the 40th Chaos Communication Congress (40C3), held 27–30 December 2026 at Hamburg Messe. It aggregates links to info pages, the Fahrplan talk schedule, self-organized sessions, lightning talks, the media.ccc.de archive, volunteer registration, c3nav venue maps, and accessibility/safety resources.

**Comments:** Commenters discuss specific talks (Max Schrems on the GDPR Omnibus, C memory safety in Fil-C, formal verification in Lean, lockpicking with SSDeV) and a livestream link. A recurring debate concerns ticket scarcity — several say attending in person is now essentially impossible, while others recall the early days when you could just show up at the venue. Sentiment is split between nostalgia (favorite year: 31C3) and the view that talk quality varies by year.

## 7. [Tinyapps.org: catalog of <1.44MB software for Windows and Mac](https://news.ycombinator.com/item?id=51073734) (↑269, 💬50)
**Article:** Tinyapps.org is a long-running, now loosely maintained catalog of very small, well-made software (traditionally under 1.44MB, a 3.5" floppy's capacity), primarily for Windows but with Palm OS and macOS categories. The site now functions mostly as an irregular tech blog and document vault, browsable via search and an FAQ.

**Comments:** Thread is heavy on nostalgia — shareware newsletters, dial-up downloads.com/TUCOWS, and screensavers — plus recommendations of tiny utilities (IrfanView, SumatraPDF, HxD, PuTTY, foobar2000, ImageOptim, Diskitude). Debate arises over methodology: static vs. dynamic linking makes size comparisons apples-to-oranges, some entries cheat by listing old versions, and old floppy sizes are pedantically corrected (1,474,560 bytes, not 1.44MB). Many argue tiny software is newly relevant against bloated, AI-generated apps.

## 8. [New stool test detects 90% of colorectal cancer cases](https://news.ycombinator.com/item?id=51076855) (↑146, 💬54)
**Article:** University of Geneva researchers built a machine-learning catalog of human gut bacteria at the subspecies level and used it to detect colorectal cancer from stool samples with 90% sensitivity, close to colonoscopy's ~94%. They propose it as an accessible, inexpensive screening step rather than a replacement, with a clinical trial planned at Geneva University Hospitals.

**Comments:** The dominant critique is that the article omits false-positive rates; one commenter recomputed specificity from the GitHub repo and found it an appalling ~33%, calling the coverage clickbait pop science. Others defend colonoscopy because it removes precancerous polyps while stool tests only detect existing cancer, and note ~3/1,000 complication risk. A widely shared anecdote of stage IV cancer ten months after a clean scope prompted strong "just get the scope" consensus, alongside discussion of free postal screening kits in the UK, Australia, Canada, and Japan.

## 9. [Asahi Linux Progress Linux 7.4](https://news.ycombinator.com/item?id=51072336) (↑408, 💬168)
**Article:** Asahi Linux's progress report for Linux 7.4 covers continued upstreaming (M5 device trees, M3 CPU operating points, AVD/macaudio/M3 USB work), enabling higher speaker and headset sample rates, and a subtle I²S clock-edge bug that crashed speakersafetyd on M1 Air/Pro. It also details MSR, an AVD-adjacent hardware block for scaling, rotation and color conversion, now supported via a V4L2 driver and VAAPI wrapper, plus in-depth writing on Apple's haptic trackpad.

**Comments:** Commenters praise the depth of the reverse-engineering writeups and the unusually civil, informative style of the reports, singling out the Taptic Engine explanation as the best available. A recurring complaint is practical usability — installation/uninstall friction, forced Fedora/Wayland defaults, and dependence on macOS — with some preferring Aurora Silicon, which uses heavy AI assistance for faster device support. Others note Asahi's upstreaming is what will eventually make stock Debian viable, and discussion touches on Apple hardware lying about SEIS/PMUv3 support and M3 virtualization workarounds.

## 10. [AI debt insurance cost surges to record level](https://news.ycombinator.com/item?id=51077249) (↑89, 💬35)
**Article:** The linked Financial Times article content was not available in the submission; based on the title and comment thread, it concerns credit default swap spreads on AI-related debt rising to record levels.

**Comments:** Commenters compare the spreads to 2007–08 bank CDS, with one noting the 3-month vs. 5-year tenor difference, and draw parallels to the telecom/fiber bubble where the bets were right but early. A key debate is over what's actually being hedged — some frame it as bets against Oracle, CoreWeave, and neoclouds rather than AI itself, citing the Stargate project's role in Oracle's valuation. Skeptics argue hyperscalers have exhausted cash reserves and that revenue/profit explosions haven't materialized, while others caution that a crisis would hurt ordinary people most and that CDS's mere existence isn't itself a signal of weakness.

## 11. [Jucheware: The Everyday Software of North Korean IT Workers [video]](https://news.ycombinator.com/item?id=51075346) (↑56, 💬3)
**Article:** A CCC talk presents “Jucheware,” the everyday non-adversarial software used by North Korean IT workers, including time-tracking, communication, and VPN/network tools. The speakers examine UI/UX and reverse-engineered binary artifacts such as missing EULAs, silent persistence, and unusual installation behavior to offer a rare view of DPRK software engineering.

**Comments:** One commenter found the tool UX interesting but criticized the talk for lacking context on how the tools are actually used, weak answers about English interfaces and AI, and little insight beyond the demos, linking a deeper article. Other comments were brief and philosophical, invoking Nietzsche’s abyss and arguing that North Korea and other corrupt systems already “stare back.”

## 12. [Predictive store forwarding on Zen 3](https://news.ycombinator.com/item?id=51024725) (↑42, 💬7)
**Article:** The post explains how Zen 3 and later AMD CPUs use predictive store forwarding to bypass the usual ~7-cycle store-to-load forwarding delay when the same instruction pair repeats. It finds that loads sharing a macro-op with a computation, such as movsxd or memory-operand add/imul, are not predicted, and changing the “rat” compiler to separate loads from sign-extension improved benchmarks but had under 1% effect on SQLite and zlib.

**Comments:** Commenters debate whether a larger or effectively unbounded register file, SSA-style ISA, or CPU-managed spill-to-cache could extract more performance. The consensus is that modern CPUs already rename architectural registers to hundreds of physical registers, so the main bottlenecks are cache and memory; one reply notes that encoding many registers would increase code size. Others discuss micro-ops and how the ISA is now an abstraction far removed from execution.

## 13. [I spent 4 days trying to fake a human mouse](https://news.ycombinator.com/item?id=51035710) (↑307, 💬82)
**Article:** The author spent four days investigating why a site blocked an automated Playwright click but allowed a human click in the same browser, focusing on mousemove event shape, timing, and speed. The article walks through straight-line moves, Bézier curves, minimum-jerk profiles, Fitts’s law, two-stage corrective movements, and noise, showing why simple automation looks non-human.

**Comments:** Commenters cite RuneScape botting as prior art and argue detection relies on more than mouse paths, including session behavior, GPUs/fonts, CAPTCHAs, and consistency metrics; some note keyboard or accessibility users get falsely flagged. Others debate the arms race, predict more agent-to-agent traffic and API use, and criticize the article for not revealing which detection checks actually caused the block. Several joke about the title and AI-style writing.

## 14. [Tailremote, a WebRTC desktop streaming that fits on a floppy](https://news.ycombinator.com/item?id=51036693) (↑99, 💬33)
**Article:** TailRemote is a roughly 0.5 MB native remote-desktop host for macOS, Windows, and Linux that streams hardware HEVC/H.264 over WebRTC through Tailscale or LAN, using a custom C WebRTC stack called TailRTC. It claims up to 120fps, virtual displays, remote unlock, browser viewing, and much smaller installs than TeamViewer, RustDesk, Parsec, or Moonlight.

**Comments:** The author answers questions and says TailRTC is small because it omits browser-oriented WebRTC features such as TURN and software codecs. Commenters debate the “ask your agent to install” instructions and agent-level access versus curl\|sh, raise trust concerns about undisclosed AI-generated code, question 120fps claims and missing TURN support, and suggest the custom WebRTC stack could interest browser vendors.

## 15. [Multimedia patents: MPEG-1, MPEG-2 and MPEG-4 Visual](https://news.ycombinator.com/item?id=51076992) (↑15, 💬3)
**Article:** Jean-Baptiste Kempf reviews US patent status for MPEG-1, MPEG-2, and MPEG-4 Visual, finding the MPEG-2 patent pools’ last US patent expired in 2018 and arguing original MPEG-1/MPEG-2 Video and Systems tools are patent-free in the US, including professional and scalable profiles. He notes two apparently active Malaysian patents still keep the MPEG-2 pool alive and plans later posts on H.264, AAC, and Dolby codecs.

**Comments:** One commenter says European patent practice has expanded “technical effect” to cover CPU or bandwidth savings, contra the failed 2005 software-patent directive. Others argue software patents should not exist and criticize patent monopoly clauses for letting companies lock down markets instead of merely receiving proportionate financial reward.

## 16. [Filling arbitrary shapes with non-overlapping procedural floral patterns](https://news.ycombinator.com/item?id=51065904) (↑558, 💬45)
**Article:** A MIT Media Lab project presents an algorithm for filling arbitrary shapes with interlocking, procedurally generated floral patterns, aimed at typography and ornament. It combines Poisson-disk sampling, Voronoi cells, a relaxed “Voronoi of Voronoi” for vine corners, spanning-forest path generation, spline interpolation, and approximate clipping to avoid overlap. The author argues the core ideas could generalize beyond floral motifs to other ornamental styles.

**Comments:** Commenters compare the work to William Morris wallpaper, Oskar Stålberg’s procedural work, and SIGGRAPH floral-ornament research, while several argue it is not actually Wave Function Collapse. Some praise the clear algorithm and the animated “Bad Apple” demo, but others criticize the output as busy, mechanical, or “slop” and note jitter in animated sections. Practical suggestions include using it for LaTeX, paper cutting, map generation, and improving branching or allowing small overlaps.

## 17. [He was one of the world’s most wanted men, so he bought a west African country](https://news.ycombinator.com/item?id=51072509) (↑257, 💬125)
**Article:** The article profiles Jos Leijdekkers, a Dutch fugitive known as “Chubby Jos,” who allegedly built a cocaine-trafficking network and operated openly in Sierra Leone under the alias “Omar Sheriff.” It describes his ties to Sierra Leone’s political elite, a suspected diplomatic passport, presidential-guard escorts, and a relationship with the president’s daughter, while claiming he has turned the country into a cocaine hub. It frames the story as an alleged takeover of a state by drug money.

**Comments:** Commenters update the story with a higher reward and the president’s implicit acknowledgment, and note that Leijdekkers’s mother and sister were convicted of money laundering but avoided jail. Debate centers on whether his money brought stability, comparisons to Miami, Amsterdam, London, and colonial drug trades, and criticism of lenient European sentencing. Others discuss corruption and impunity, legalization, historical context, and whether the article’s framing is self-aggrandizing.

## 18. [Dav1d 1.6.0 Concorde](https://news.ycombinator.com/item?id=51071146) (↑246, 💬49)
**Article:** VideoLAN announces dav1d 1.6.0 “Concorde,” an AV1 decoder release focused on threading and C-code improvements. The new mostly lock-free scheduler reduces context switches and improves decoding speed, reaching about 40% faster with 64 threads, while frame threading uses less memory and several x86/ARM64 SIMD paths are optimized. The release also includes bug fixes and notes that work is shifting toward dav2d while dav1d remains maintained.

**Comments:** Commenters compare the scheduler fix to PostgreSQL’s LISTEN/NOTIFY work and mention heartbeat scheduling, while discussing how faster decoding translates to lower CPU use and battery savings. Several note that hardware AV1 decoding is still not ubiquitous and that Apple/Safari support remains a practical blocker for streaming adoption. The thread also drifts into theoretical speed limits, dav2d, and an extended off-topic discussion about reusing server heat for hot water and sand-battery storage.

## 19. [Ask HN: What is your favorite deep, elegant, or beautiful explanation?](https://news.ycombinator.com/item?id=51073273) (↑300, 💬323)
**Article:** This is an Ask HN prompt inviting users to share explanations that changed how they see something, modeled on Edge.org’s annual questions. It asks for deep, elegant, or beautiful explanations across mathematics, physics, biology, computer science, economics, and human behavior, and links previous entries in the series.

**Comments:** Responses form a broad list rather than a single debate, including magnetism as special relativity, Coase’s theory of the firm, the selfish gene, Curry–Howard correspondence, Kolmogorov complexity, Noether’s theorem, Cantor’s diagonalization, search algorithms as agenda data structures, and thermodynamics’ arrow of time. Several entries are philosophical or personal, such as Buddhist and Bhagavad Gita ideas, Gadamer’s hermeneutics, “the medium is the message,” and “unspoken expectations are premeditated resentments.” The tone is mostly appreciative and reflective, with occasional clarifications and links.

## 20. [The anime girl blocking bots from websites](https://news.ycombinator.com/item?id=51077295) (↑61, 💬71)
**Article:** The article explains Anubis, an open-source, self-hostable anti-bot system that uses a SHA-256 proof-of-work challenge instead of traditional CAPTCHA puzzles or tracking. It argues that this raises scraping costs while avoiding user puzzles, and cites git.kernel.org’s experience: about 6.1 million daily requests, with 2.1 million passing Anubis and roughly 117,000 expected to be real users. It also reviews criticisms about wasted computation and effectiveness.

**Comments:** Commenters question Anubis’s effectiveness, saying JS-capable scrapers can solve or bypass it and that caching, rate limiting, session/IP checks, or Cloudflare may work better. Some criticize the anime/furry mascot as off-putting or unprofessional, while others defend it or note it can be replaced; a few allege the challenge is really about advertising/tracking or punishing humans. The thread also discusses proof-of-work economics, browser diversity, zip-bomb/tarpit responses, and possible payment-based alternatives.

## 21. [Windows 3.1 source code leaked](https://news.ycombinator.com/item?id=51075782) (↑101, 💬21)
**Article:** The article reports that source code for the Windows 3.1 implementation bundled with IBM OS/2 2.x was leaked to archive.org, including OS and application code. It explains the Microsoft-IBM OS/2 history and notes that OS/2 could run multiple Windows 3.x and DOS sessions via VDMs.

**Comments:** Commenters focused on the leak’s limited practical use and the risk that reading it could “taint” developers contributing to Wine, ReactOS, Proton, or similar projects. Some argued the code is mainly valuable as a historical artifact or AI training data, while others discussed legal risk, prior Windows XP/Server 2003 leaks, and software quality decline.

## 22. [Frequency Modulation Synthesis](https://news.ycombinator.com/item?id=51042938) (↑9, 💬0)
**Article:** The article explains frequency modulation synthesis, including the math of carrier and modulator sine waves, phase modulation, and John Chowning’s accidental discovery at Stanford. It traces FM’s commercial history through Yamaha’s GS1 and the DX7’s role in defining 1980s synth sounds.

**Comments:** No comments were posted.

## 23. ["I Built a Camera Lens That Works Like the Human Eye" [video]](https://news.ycombinator.com/item?id=51023882) (↑125, 💬13)
**Article:** The linked YouTube video shows a creator building a camera lens intended to work like the human eye; no article text was provided.

**Comments:** Commenters noted commercial analogues such as poLight’s polymer autofocus lens and Optotune’s liquid lens, and clarified that human vision involves substantial brain post-processing beyond the cornea. A separate debate compared the video with Ben Krasnow/Applied Science content, with some criticizing HN’s treatment of video submissions and others saying the creator’s photography-focused approach differs from engineering-focused channels.

## 24. [Meta-review identifies what works and what doesn't, to reduce crime and violence](https://news.ycombinator.com/item?id=51070087) (↑208, 💬395)
**Article:** The article summarizes a large meta-review of 169 systematic reviews that rated 11 interventions as having strong evidence for reducing crime or violence, including hot-spots policing, cognitive behavioral interventions, family therapy, and diversion programs. It also reports moderate evidence of no effect or harm for custodial sanctions, boot camps, community policing, and shall-issue concealed-carry/stand-your-ground laws, while listing methodological caveats.

**Comments:** Commenters debated whether the review’s recidivism focus misses deterrence and social-contagion effects, with several citing El Salvador’s mass incarceration and anecdotes about military service as alternatives to jail. Others criticized the GEAR rating system and the review’s methodology, questioned the exclusion of inequality and domestic violence, and argued over punishment versus rehabilitation and the reliability of social-science meta-analyses.

## 25. [Japan's word of the year is 'gyurareru', a term for losing your job to AI](https://news.ycombinator.com/item?id=51072023) (↑467, 💬238)
**Article:** The article reports that Sanseidō chose “gyurareru,” internet slang for being outdone or made obsolete by AI, as its 2026 word of the year, combining “singularity” with a passive Japanese suffix. It also lists related new words and notes Shōgakukan chose the suffix “-zukare” (“fatigue”) for its own 2026 word.

**Comments:** Several commenters said they had never heard “gyurareru” in Japan and suggested it was an editor-picked or niche term, while others cited its spread among job seekers and new graduates. Discussion also covered AI’s labor-market effects, Japan’s demographics and automation, Japanese morphology, China’s word-of-the-year choices, and skepticism about claims that AI is already causing mass unemployment.

## 26. [You Can't Force People to Fix Things: An Interview with Colin Percival](https://news.ycombinator.com/item?id=51035138) (↑161, 💬78)
**Article:** A SaaS Mag email interview with Colin Percival, founder of Tarsnap and longtime FreeBSD security figure, prompted by his essay "The Duty of a Scholar." Percival argues that researchers owe follow-up past publication in some cases, that the duty always ends somewhere ("You can't force people to fix things"), and that coordinated disclosure has gotten worse amid middlemen and early leaks. He also explains Tarsnap's deliberate smallness as a security decision rather than temperament, and critiques how open-source projects and businesses misunderstand each other.

**Comments:** A large cluster of commenters derail into complaints about LLM-flavored phrasing in the article's framing paragraphs, with some calling it grating, others defending the passive-voice sentences as ordinary prose, and Percival himself confirming the interviewer was "at a minimum LLM-assisted." The most substantive thread debates whether AI-driven vulnerability discovery will force a reckoning with technical debt (some predict a low point followed by cleanup and a C++ decline, others note the vast long tail of unmaintained software), while a side thread argues over whether security consultancies are "middlemen." Others note Percival's contribution with scrypt and link to a classic HN "comeback" thread.

## 27. [Dedicated Cryptanalysis Safeguards for Gemini](https://news.ycombinator.com/item?id=51074534) (↑160, 💬186)
**Article:** Google DeepMind announced a policy update prohibiting use of Gemini models to reduce the security of widely used cryptography, citing accelerating AI-assisted cryptanalysis and a recent NSA/CISA advisory pushing post-quantum migration. Safeguards are being rolled out on current Gemini models (Carbon and Neon) to block breaking cryptographic schemes, weakening hardness assumptions, or narrowing complexity-class gaps relevant to cryptography, while stating defensive security work, PQC migration, and academic cryptography study remain supported with minimal expected impact.

**Comments:** Nearly unanimous outrage at what commenters call security-through-obscurity, with many drawing parallels to the 1990s Crypto Wars and suspecting US government pressure on every frontier lab. A recurring theme is suspicion that labs already know of a serious break in deployed asymmetric crypto (ECC, RSA) and are suppressing it, while skeptics counter that published weaknesses get fixed and that restricting cryptanalysis just pushes researchers to open models. A few defenders make a more measured case that a temporary delay has real value given rapid AI progress in mathematics, and several predict frontier AI access bifurcating into rich/approved vs. "lobotomized" public tiers.

## 28. [How Does the P-85 EPiano2 Bark?](https://news.ycombinator.com/item?id=51036405) (↑24, 💬3)
**Article:** Jeff Kaufman analyzed the Rhodes-style electric piano voice on his Yamaha P-85, finding a four-layer sampled design with abrupt switches across velocity ranges he labels pure, bright, growl, and bark, using short loops and samples shared across adjacent notes. Raw energy actually decreases at each layer break, so he walks through progressively better loudness models — A-weighting, then Zwicker loudness (ISO 532-1) — to match his perception that volume jumps at each transition. He suspects these dramatic tonal cliffs are why he loves the voice, and why Yamaha later abandoned the behavior.

**Comments:** With only three comments, the thread is mostly appreciation plus domain color: one commenter recalls growing up with a Fender Rhodes and notes that on Rhodes-style instruments velocity changes tone radically while affecting volume only slightly, and recommends Joe Zawinul and Ramsey Lewis as demonstrations of seamless movement between the voices. Another requests audio samples for readers without the instrument, and the author replies with a Spotify playlist.

## 29. [Dither is a programming language for creative coding](https://news.ycombinator.com/item?id=51070142) (↑180, 💬47)
**Article:** Dither is a new creative-coding language from Lingdong Huang at MIT Media Lab's Future Sketches group, offering both interpreted and compiled modes, native and web targets, type inference, built-in vector/matrix math, and the ability to compile directly to shaders. Examples shown include fragment-shader dithering, Processing-style drawing with pushMatrix, direct sound-card output, and 3D terrain rendering, alongside a Scratch-like block editor.

**Comments:** Many compare it to Processing/p5.js and ask what differentiates it; the answer given is first-class compile-time-checked GPU support, compiled or interpreted modes, native compilation, and namespace modules, with Design By Numbers and the shared MIT Media Lab lineage cited as historical context. A long-running tangent debates whether LLMs commodify coding and makes it "art," with one extended comment arguing that engineering — reconciling problem-space mental models with solution-space constraints — remains the durable human role. Smaller threads flag a type bug (the i32 factorial returning float for large inputs), criticize `:=` versus `=` syntax, and digress into Python dependency reproducibility.

## 30. [The Vindication of Ernst Mach?](https://news.ycombinator.com/item?id=51018813) (↑13, 💬3)
**Article:** An Aeon essay by Katharine Mullen revisits the feud between Ernst Mach and Max Planck over whether physics describes an observer-independent reality or only observations. Mach, inspired by his rejection of Kant's "thing-in-itself," held that physics describes the "elements" of experience and strongly influenced Einstein's special relativity, while Planck argued physics must describe a unified real world independent of observers and publicly attacked Mach as a false prophet. The essay contends that quantum mechanics reopened the question in a way that common sense still resists.

**Comments:** With three comments, the response is largely critical of the essay's framing: one commenter says the piece misrepresents Kant (whose point was that space and time cannot be known independent of experience) and objects to loaded wording like "worship" for physicists' convictions. Another argues that relativity-based observer dependence is not a new idea and that all observers can agree on canonical measurements, and warns such discussions are often misused to claim all science is arbitrary. A separate comment disputes the essay's characterization of Alain Aspect's experiments as mere "refinements," calling them seminal Nobel-winning work.

---
_Generated 2026-12-27 16:05 MDT_

---

## Recent Digests

- [Dec 27](./archives/2026/dec/hn-digest-2026-12-27.md)
- [Dec 26](./archives/2026/dec/hn-digest-2026-12-26.md)
- [Dec 25](./archives/2026/dec/hn-digest-2026-12-25.md)
- [Dec 24](./archives/2026/dec/hn-digest-2026-12-24.md)
- [Dec 23](./archives/2026/dec/hn-digest-2026-12-23.md)
- [Dec 22](./archives/2026/dec/hn-digest-2026-12-22.md)
- [Dec 21](./archives/2026/dec/hn-digest-2026-12-21.md)

[Full archive](./archives/) (229 issues)

_If you want more, explore the [archive folder](./archives/)._
