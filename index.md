# HN Digest — December 4, 2026

## 1. [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://news.ycombinator.com/item?id=50762585) (↑616, 💬426)
**Article:** The article speculates that a newly public ECC attack was already known to the NSA, pointing to the 2015 shift to P-384 in CNSA 1.0, the dropping of P-256, and NSA/GCHQ resistance to ECC-plus-PQC hybrids. It argues LLMs may have made the weakness impossible to keep secret, with implications for widely used 256-bit curves such as Curve25519.

**Comments:** Commenters are divided between accepting the “NSA knew” theory and calling it unsupported speculation from a non-cryptographer. Alternatives include ordinary tiered-security standardization, migration logistics, and possible improvements to known sub-exponential ECC attacks; others discuss backdoors, hardware key support, LLM secrecy, and whether the NSA remains a cryptography leader.

## 2. [Claude still falls for old jailbreak exploits](https://news.ycombinator.com/item?id=50764475) (↑210, 💬102)
**Article:** An IEEE Spectrum guest article says Anthropic’s Claude remained vulnerable to previously reported jailbreak prompts, including one called Inception, despite Anthropic marking the issues resolved. It also links the author’s “Time Bandit” technique to an Anthropic-reported agent incident and warns about cascading failures in multi-agent systems.

**Comments:** Many commenters argue the cited dangerous information is already widely available, so jailbreak “vulnerabilities” are mostly a framing problem and guardrails cannot reliably prevent it. Others favor sandboxing, permissions, and external monitoring over refusal training, while some criticize Anthropic’s silence and perceived hypocrisy on safety.

## 3. [Rare books destroyed in truck crash, upending Oakland man's future](https://news.ycombinator.com/item?id=50764364) (↑155, 💬43)
**Article:** A truck carrying thousands of rare occult books and personal belongings from bookseller Todd Pratum crashed on I-5, injuring the driver and scattering the collection. The books had been sold to Mollie Thomas for a Los Angeles community library, and some items were later recovered from a tow yard, though Pratum still faced eviction and housing insecurity.

**Comments:** Commenters note that some books were salvaged and express interest in restoration, while others focus on the messy buyer-seller dispute and the attempted truck rerouting before the crash. The thread also includes occult-themed jokes and a tangent about truck cargo safety, dangerous loads, and cargo-securement regulations.

## 4. [Into which trinitarian heresy hath ye fallen?](https://news.ycombinator.com/item?id=50764235) (↑232, 💬147)
**Article:** The linked site is an interactive decision-tree quiz that identifies which Trinitarian heresy the user’s theological answers correspond to, presented with a Catholic/orthodox framing and a “blesswrong” domain. It covers concepts such as modalism, Arianism, filioque, and iconoclasm.

**Comments:** Commenters correct the title’s grammar and debate the quiz’s accuracy, missing Protestant and other heresies, and whether its branches are too Catholic. Others enjoy the church-history references and argue many doctrinal distinctions function as in-group signifiers rather than practical beliefs.

## 5. [CleanYourTV: Remove Ads and Bloat from Android TV and Google TV](https://news.ycombinator.com/item?id=50762368) (↑289, 💬119)
**Article:** CleanYourTV is a project that removes ads and bloatware from Android TV and Google TV using ADB and an AI coding assistant prompt, replacing the launcher without root and providing a reversal command. It documents setup, backups, debloating, and safety checks across many TV models and brands.

**Comments:** Commenters debate the “prompt-as-installer” approach versus a deterministic script, with concerns about AI refusals, bans, testing, and unpredictable failure modes. Others share prior manual debloating methods, alternatives for webOS/Samsung/Roku/Fire TV, and worries that wider adoption will provoke vendor restrictions or higher TV prices.

## 6. [Our next chapter: Thunderbird Technologies Corporation](https://news.ycombinator.com/item?id=50764602) (↑120, 💬59)
**Article:** Thunderbird announced that MZLA Technologies Corporation is being renamed Thunderbird Technologies Corporation to reflect its expansion from a desktop email client into a family of privacy-focused products including Android, Thundermail, webmail, Send, and Appointment. CEO Ryan Sipes frames the change as building on community donations and a broader mission of user control over communication.

**Comments:** Commenters worry the expanded product family will add bloat and distract from the core email client, with some asking about alternatives and Mozilla ownership. Others debate the Android app’s K-9 Mail origins, criticize Thunderbird’s UX, question donation-funded side projects, and dismiss the post as corporate PR.

## 7. [Measuring model capabilities for pacing the frontier](https://news.ycombinator.com/item?id=50765700) (↑70, 💬30)
**Article:** Anthropic’s Jared Kaplan responds to OpenAI’s proposal to use pretraining loss/perplexity as a shared metric for pacing frontier AI development, sharing Anthropic’s loss curve and comparing it with capability-index trends. He argues loss is useful but incomplete because it misses RL-driven gains, can be gamed, and may incentivize labs to scale RL instead if only pretraining is limited.

**Comments:** Commenters focus on the unusual openness of labs sharing internal R&D data and debate whether “pacing” is genuine safety concern, regulatory capture, cost-cutting, or stock promotion. Technical discussion covers Goodharting, alignment, evaluation awareness, compute versus RL costs, and whether mandatory disclosure or public model releases would help.

## 8. [Open Source Volumetric Capture](https://news.ycombinator.com/item?id=50764457) (↑68, 💬0)
**Article:** OpenVolCap is an open-source volumetric capture system from an RIT Motion Picture Science capstone project, using DIY Raspberry Pi-based PoE cameras in 3D-printed enclosures for synchronized 24/30 fps capture. It offers AprilTag calibration, a single GUI, and automated processing into Postshot or Instant NGP formats with point clouds and preview meshes.

**Comments:** No comments were posted.

## 9. [Intellectual Debt After Generative AI](https://news.ycombinator.com/item?id=50757517) (↑404, 💬304)
**Article:** James O’Sullivan’s Noema essay extends the idea of technical debt to “intellectual debt,” arguing that generative AI lets people and institutions produce outputs that signal understanding without necessarily cultivating it. He cites an MIT Media Lab EEG study on ChatGPT-assisted essay writing and broader evidence of AI use in student and research writing, warning of consequences for expertise and accountability.

**Comments:** Many commenters praise the essay and share anecdotes of cognitive atrophy, deskilling, and lost taste from relying on LLMs for coding and writing. Others debate whether AI agents can carry intellectual debt, whether abstraction is legitimate progress, and how teams should require planning, understanding, and tests; some criticize the essay’s style or compare the concern to past technologies.

## 10. [I pen plotted secp256k1 (Bitcoin's elliptic curve)](https://news.ycombinator.com/item?id=50763308) (↑142, 💬41)
**Article:** Artist Marc describes pen-plotting artistic visualizations inspired by elliptic-curve mathematics, choosing Bitcoin’s secp256k1 and discussing the NSA-linked seed for P-256 and Satoshi Nakamoto’s choice of curve. He says he used Claude to implement code based on a paper on elliptic-curve visualization and sells related prints.

**Comments:** Commenters debate whether the images actually plot the curve or are AI-assisted artistic interpretations, with some calling the work “slop” and others defending it as a valid artistic rendering based on the cited paper. Discussion also covers Dual_EC, curve backdoors, P-256 versus secp256k1, finite-field curves, and missing links or plot videos.

## 11. [Wax: A User-Friendly Syntax for WebAssembly](https://news.ycombinator.com/item?id=50761885) (↑155, 💬35)
**Article:** Jérôme Vouillon at Tarides introduces Wax, a Rust-like syntax for WebAssembly that compiles to byte-for-byte identical instructions as hand-written WAT. Motivated by wasm_of_ocaml's ~27,000 lines of hand-written runtime WebAssembly, Wax ships an OCaml toolchain that converts bidirectionally between Wax, WAT text, and binary formats, including decompiling binaries back into readable Wax.

**Comments:** Commenters split on whether WAT's S-expression syntax is genuinely painful or actually fine, with Lisp fans defending it and others agreeing it was designed as an IR rather than a human-facing language. Many highlight decompilation as the most compelling use case, and some note LLMs write more Rust-like than Lisp-like code. A few criticize the article's somewhat AI-sounding prose, while others compare it to GIMPLE and asm.js.

## 12. [An OS with no threads: The Actor Model](https://news.ycombinator.com/item?id=50758542) (↑265, 💬139)
**Article:** A developer building a from-scratch Rust OS called DbgOS describes adopting the actor model as its concurrency foundation, where actors have isolated state and communicate only via messages. Rules like no writable shared segments, no blocking, no preemption, and bounded handler runtimes eliminate locks and enable hot-swapping, though CPU-heavy work must be manually structured as async tasks.

**Comments:** The thread goes deep into history and skepticism, covering COBOL queue-based systems vs. Erlang/BEAM, doubts about backpressure and non-blocking claims, and warnings that cooperative multitasking has failed before (MacOS 3.1). Commenters debate re-entrancy, debugging difficulties in actor systems, and compare to Hubris, Midori, and uFork. There is also discussion of whether the model is truly novel vs. just message passing.

## 13. [Got PQC?](https://news.ycombinator.com/item?id=50759568) (↑279, 💬146)
**Article:** HAProxy's "Got PQC?" tool checks whether a domain negotiates post-quantum key exchange, with a note that domains can be re-checked every 30 minutes. The page also links to instructions for enabling PQC and TLS termination with HAProxy.

**Comments:** Commenters share numerous alternative PQC checkers (SSL Labs, qcready, amipostquantum, CipherSound, etc.) and discuss how CDNs complicate testing origins. Debate breaks out over whether the PQC push is scaremongering vs. necessary ECC migration, with some arguing quantum computers may never be viable and others focused on IoT and harvest-now-decrypt-later risks. Several note specific results, such as GitHub failing the check and major banks differing.

## 14. [The spectrum between coding and vibe coding](https://news.ycombinator.com/item?id=50763084) (↑97, 💬67)
**Article:** Dmitry Frank proposes a five-level spectrum of LLM involvement in coding — vibezero, vibereview, vibetyping, vibejunior, and vibefull — based on how much code the human reads and understands. He argues vibetyping is the practical sweet spot in 2026, warning that vibejunior and vibefull often produce overengineered code and bad abstractions unless tech debt costs are near zero.

**Comments:** Many commenters share their positions — vibejunior with strong test suites, vibetyping, etc. — while others object to the terminology ("vibe" vs. "agentic engineering") or note missing intermediate levels like LLM autocomplete or partial use. Discussion also covers management pressure toward vibefull, liability for shipped code, and whether unread tests can be trusted.

## 15. [Darling: Steam, WebKit and the Road to Mac OS 9](https://news.ycombinator.com/item?id=50764816) (↑92, 💬16)
**Article:** Darling, a Wine-like runtime for running macOS applications on Linux, reports that Steam, VLC, Cuphead, and Age of Empires II now run, along with expanding Carbon-era support, its own Finder and System Preferences, and Apple's WebKit. The project is also exploring PowerPC and Mac OS 9-era apps, while Mach API emulation via darlingserver remains its main performance bottleneck.

**Comments:** Commenters are excited about the progress and note the project's shift to using AI after a previous maintainer stepped down over disagreement. Some doubt Mac OS 9 compatibility given it's a fundamentally different OS, and others ask why run macOS Steam on Linux (answer: it's the easiest way to install purchased Mac games). Discussion also covers the name (Darwin + Linux) and comparison to Android Translation Layer and Waydroid.

## 16. [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://news.ycombinator.com/item?id=50762625) (↑178, 💬85)
**Article:** Weavon is a Rust drop-in replacement for Pandoc 3.13 claiming 99.93% compatibility, 15–50x speedups, a 9.3 MB binary, and embedded PDF output without TeX. It also advertises Lua filters, citeproc, WebAssembly, Python/Node bindings, and multiple document-conversion formats.

**Comments:** The thread is dominated by debate over whether an LLM-assisted permissive rewrite of a GPL project amounts to “GPL laundering,” with critics questioning ethics and long-term maintenance and supporters praising performance and no-TeX PDFs. The author responds that Pandoc source/tests were excluded, only BSD/MIT ecosystem libraries were reused, and the “clean room” wording was revised after feedback; commenters also compare it with Typst and discuss embedded PDF implementation.

## 17. [Bruce Schneier: I just heard from a reliable source that ECC P-256 was broken](https://news.ycombinator.com/item?id=50767100) (↑40, 💬8)
**Article:** Bruce Schneier reports that the NSA is urging rapid migration to post-quantum cryptography and infers from its guidance that 256-bit elliptic-curve systems such as P-256, X25519, and Ed25519 may be significantly weakened. He notes that “broken” in cryptography may mean weaker-than-expected rather than practically exploitable, while CISA and major tech companies issued more measured statements supporting PQC migration.

**Comments:** Commenters debate what “broken” practically means and whether it enables retroactive decryption or only reduces security margins, with some demanding more scrutiny of ML-KEM and preferring RSA-4096. Others stress that details matter, note Bluetooth’s use of P-256, and joke about Bitcoin exposure.

## 18. [Icewind Dale](https://news.ycombinator.com/item?id=50763626) (↑144, 💬97)
**Article:** The Digital Antiquarian recounts Icewind Dale’s development amid Interplay’s financial troubles and French investment from Titus Interactive. It frames the game as a focused, combat-heavy “grognard’s” Infinity Engine CRPG and a deliberately tighter alternative to sprawling Baldur’s Gate-style epics.

**Comments:** Commenters share nostalgia for Icewind Dale’s atmosphere, music, linearity, and party-building, while comparing it favorably or unfavorably with Baldur’s Gate and Planescape: Torment. A major debate concerns real-time-with-pause versus turn-based combat, with some finding Infinity Engine combat a slog and others defending its tactical, tabletop-inspired design.

## 19. [C64 3D first person game written in assembly by an LLM](https://news.ycombinator.com/item?id=50765708) (↑62, 💬19)
**Article:** LEST is a first-person 3D game for the unmodified Commodore 64, written in assembly with LLM assistance and using character-mode rendering, ray-casting shortcuts, sprite occlusion, and other aggressive optimizations. It is playable in a browser and available as disk and cartridge images.

**Comments:** Commenters praise the frame rate and visual quality relative to earlier C64 3D efforts, while debating whether it is a technical demo or a complete game and how much credit belongs to the LLM versus the human designer. Side discussions cover ESDF versus WASD controls and comparisons with other C64 3D games; a friend of the author says it was a four-month passion project with level design and playtesting as major work.

## 20. [Who Is Accountable for the Acts of AI Systems?](https://news.ycombinator.com/item?id=50765531) (↑24, 💬26)
**Article:** Harvard Magazine examines legal accountability for autonomous AI systems through a “canine agentic framework” that categorizes AI as Pomeranians, pit bulls, foxes, or wolves based on risk and owner control. The proposal includes digital “dog tags,” regulation of high-risk ownerless agents, and possible legal-personhood-style liability for truly autonomous systems.

**Comments:** Most commenters argue that operators or owners remain accountable because AI is a tool, rejecting the wolf analogy as obscuring human responsibility. A few add nuance that model providers may be liable for unexpected defects, while others criticize the article’s vague use of “user” and worry that well-funded AI companies may escape accountability.

## 21. [How I almost found the eMudhra d=4 Private Key](https://news.ycombinator.com/item?id=50758376) (↑332, 💬65)
**Article:** The author, maintainer of the “badkeys” tool, explains how close he came to discovering the weak eMudhra ECDSA private keys, including one with private value d=4. He had already generated small-key test values and scanned CCADB certificates, but did not add them to his blocklist; he later pursued algorithmic detection and instead found vulnerable RSA keys with small private exponents.

**Comments:** Commenters explain Baby Step Giant Step and Pollard’s Kangaroo, discuss whether crawling HTTPS hosts or using Certificate Transparency could find such keys, and cite xkcd 221. Several focus on the actual cause—a host-side script truncating keys during HSM export—while others criticize the “almost found it” framing as self-aggrandizing and ask whether AI was used.

## 22. [Acute Effects of Fasting on Cognitive Performance: A Systematic Review](https://news.ycombinator.com/item?id=50763966) (↑46, 💬31)
**Article:** The provided article content is unavailable; based on the title and comments, it is a systematic review/meta-analysis of fasting and cognitive performance.

**Comments:** Much of the thread debates what counts as “fasting,” noting that 8–12 hours is essentially an overnight fast and that longer fasts may affect performance differently. Others share anecdotes about fasted exercise, keto, blood sugar, and military nutrition rules, while some criticize the conclusion as vague or potentially AI-written and defend the value of reporting a null result.

## 23. [HN Jobs Trends](https://news.ycombinator.com/item?id=50762554) (↑258, 💬155)
**Article:** This is a dashboard tracking trends in Hacker News’ “Who Is Hiring?” and “Who Wants to Be Hired?” threads over time. It visualizes monthly posting/comment activity to suggest shifts in the tech job market.

**Comments:** Commenters caution that the newest month is heavily undercounted, seasonal effects matter, and comments now arrive less within the first 24 hours. Debate centers on whether the decline is driven mainly by higher interest rates/ZIRP ending, a post-COVID correction, or AI, with many reporting that bot and AI spam has degraded HN hiring threads; others share job-search anecdotes, alternative indices, and prior-art dashboards.

## 24. [Hafenbaron – an economic simulation in the style of 'Ports of Call'](https://news.ycombinator.com/item?id=50765576) (↑17, 💬1)
**Article:** Amiga News announces “Hafenbaron,” a Ports of Call-style economic simulation, with version 0.5.16-rc4 and a major update available for download. The game requires an AGA chipset or graphics card, a fast processor, and plenty of RAM.

**Comments:** The single comment is nostalgic about playing Ports of Call long ago, especially the challenge of parking a large tanker pixel by pixel.

## 25. [Minimax M4 Benchmarks on Artificial Analysis](https://news.ycombinator.com/item?id=50766453) (↑7, 💬1)
**Article:** Artificial Analysis benchmarks MiniMax-M4 as an above-average, competitively priced proprietary model, with an Intelligence Index score of 47, $0.80/$3.10 per 1M input/output tokens, and a 1M-token context window. It is described as slower than average per task and very verbose, though well priced for its intelligence tier.

**Comments:** The sole comment expresses strong frustration over the lack of cheap open-weight models on the Pareto frontier and hostility toward proprietary AI labs and private equity. It uses inflammatory language about China, IP, and sabotage rather than offering technical analysis of the benchmarks.

## 26. [US banks are sharing Social Security numbers with advertising giants Reddit, X](https://news.ycombinator.com/item?id=50759957) (↑594, 💬232)
**Article:** Melurna researchers found eight U.S. banks and credit unions whose online application forms sent hashed versions of typed data—including names, emails, phone numbers, SSNs, and ID numbers—to X (analytics.twitter.com) and Reddit (alb.reddit.com) endpoints before the form was ever submitted. Because hashing is deterministic and there are only about a billion possible SSNs, the article argues the values are trivially reversible via lookup tables. It also notes an FTC post stating hashes are not anonymous.

**Comments:** Commenters expressed anger that data left the browser pre-submission and questioned why banks would permit this; several noted a full SSN hash table takes roughly two minutes to compute. Many asked which banks were involved (CIT and Northwest Bank named by one commenter) and criticized the article for not disclosing them. A recurring theme was that tag managers let marketing inject pixels without engineering or security review, with suggested fixes including strict CSPs, separate origins for sensitive forms, and uBlock/DNS blocking; others called for legislation, GDPR-style rules, or a modern national ID.

## 27. [Show HN: AI tools that run in browser via WebGPU with no uploads](https://news.ycombinator.com/item?id=50766754) (↑8, 💬2)
**Article:** OfflaneAI is a collection of 50 free browser-based tools—18 using neural networks—covering image editing, audio, video, and PDF/text tasks that run locally via WebGPU (with slower fallbacks on Firefox/Safari) so files never leave the device. The site argues local processing removes server costs, accounts, credits, watermarks, and daily limits, and mentions possible future ads for hosting.

**Comments:** With only a few comments, one asked whether the page can be downloaded and opened locally or served offline at sea, since all web pages are technically "open source." Another dismissed "with no uploads" as a "slop core" marketing phrase.

## 28. [Keeping HTTPS Connections Safe in Chrome](https://news.ycombinator.com/item?id=50756729) (↑490, 💬270)
**Article:** Google's Chrome Security Team announced that as of March 15, 2027, Chrome will stop trusting CA keys using ECDSA P-256 (secp256r1), showing a full-page interstitial for affected certificate chains, and urged site operators to obtain replacement certificates and adopt hybrid X25519MLKEM768 key agreement. The post frames this as accelerating the post-quantum migration and points to Merkle Tree Certificates for full PQC authentication.

**Comments:** Speculation dominated: many suspect P-256 itself has been weakened by a classical cryptanalysis advance, citing vague statements from Schneier and Mozilla about an "immediate but narrow threat" rather than quantum computing. Others criticized the very short three-month timeline for root/intermediate key deprecation and worried about IoT and legacy systems breaking. A large thread attacked Google for tying PQC to MTCs, arguing PQC works fine in standard X.509 certs and that MTC-only requirements centralize the web PKI and break non-browser TLS clients.

## 29. [Show HN: Plastic disk force chain simulator](https://news.ycombinator.com/item?id=50765469) (↑14, 💬3)
**Article:** A Show HN interactive simulator of plastic disk force chains, where users drag discs, clamp a vise jaw, and remove grains to build arches, with a polarized view illustrating stress-induced photoelastic birefringence in polycarbonate. It supports up to 1,000 discs with adjustable friction, side pressure, and scale.

**Comments:** Commenters found it hard to keep discs suspended with the floor removed even at high side force and friction, and described the toy as very satisfying to play with. One suggested it could become a Tetris-style game scored on building longer or stronger chains.

## 30. [Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)](https://news.ycombinator.com/item?id=50760520) (↑529, 💬303)
**Article:** The submitter recounts a $76K Google Cloud (Vertex/Gemini) bill from a runaway job, where a 20-minute AI spend alert fired about 10 hours late and the account was sent to collections despite the delay. (Article content was a Reddit link.)

**Comments:** The dominant thread was that budget alerts are notifications, not limits, and run on billing data that lags hours, so hard caps plus independent in-app token counters are essential; some noted GCP spend caps reached GA in late October 2026. Commenters shared similar runaway-bill stories at GCP and Bedrock and debated blame, with some saying the customer is responsible for spend and others arguing providers deliberately avoid hard caps because unlimited spend benefits them. A former GCP engineer described the billing pipeline as complex and slow to reconcile, and several commenters criticized the post's LLM-flavored prose as suspicious.

---
_Generated 2026-12-04 16:05 MDT_

---

## Recent Digests

- [Dec 4](./archives/2026/dec/hn-digest-2026-12-04.md)
- [Dec 3](./archives/2026/dec/hn-digest-2026-12-03.md)
- [Dec 2](./archives/2026/dec/hn-digest-2026-12-02.md)
- [Dec 1](./archives/2026/dec/hn-digest-2026-12-01.md)
- [Nov 30](./archives/2026/nov/hn-digest-2026-11-30.md)
- [Nov 29](./archives/2026/nov/hn-digest-2026-11-29.md)
- [Nov 28](./archives/2026/nov/hn-digest-2026-11-28.md)

[Full archive](./archives/) (206 issues)

_If you want more, explore the [archive folder](./archives/)._
