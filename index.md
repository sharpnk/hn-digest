# HN Digest — December 22, 2026

## 1. [Starship Caught](https://news.ycombinator.com/item?id=51012156) (↑560, 💬287)
**Article:** SpaceX's Starship Flight 16 achieved the first full recovery of an orbital rocket, catching both Super Heavy booster and the Ship upper stage with the launch tower's chopsticks at Starbase, Texas on Dec. 22, 2026. The 22.5-hour mission also deployed 24 Starlink V3 satellites, and Musk declared both stages will be reflown.

**Comments:** Commenters were overwhelmingly celebratory, framing it as a Wright-brothers-level milestone and calculating fuel-only costs near $17/kg to LEO plus a long milestone checklist toward full reuse and lunar landings. Skeptical notes covered environmental impacts on the local area, Musk's politics, the fact that Starship is effectively dedicated to Starlink/space data centers rather than commercial payloads, and open questions about heat shield turnaround time and recouping development costs.

## 2. [OpenRouter Introduces "Verified ZDR"](https://news.ycombinator.com/item?id=51012951) (↑161, 💬52)
**Article:** OpenRouter launched "Verified ZDR," a stricter tier of zero data retention that routes requests only to qualifying providers across 127 models at launch. Providers must either pass quarterly independent audits against OpenRouter's ZDR definition or pass Stripe's vendor security assessment, and are also subject to continuous canary/fingerprinting tests and public security disclosures.

**Comments:** The dominant debate was semantic and practical, with many arguing "zero" data retention is a misnomer given permitted CSAM-screening and legally required abuse retention exceptions, plus unaddressed metadata retention. Others questioned whether provider-paid auditors and reliance on cloud providers (AWS, Google, OpenAI) constitute real guarantees, while a recurring thread pushed TEE-based alternatives like Tinfoil and Privatemode as the only truly trustworthy option; complaints about unclear geographic routing also appeared.

## 3. [Mistral Discovery: Frontier AI in the hands of scientists](https://news.ycombinator.com/item?id=51008586) (↑1091, 💬221)
**Article:** Mistral announced Mistral Discovery, a research team of domain scientists, AI researchers, and engineers working in a Bell Labs spirit on open, sovereign AI for science. It covers physics-aware transformers for quantum/materials simulation, interactive scientific tools, and frontier reasoning models (Mistral 5 Flash/Nano) claimed to run on a single laptop, with partnerships including CNRS, INRIA, CERN, ASML, and Samsung.

**Comments:** Most commenters praised Mistral as a credible third pole between the US and Chinese labs, emphasizing open weights, reproducibility, and a small model that performs strongly on local hardware. Recurring caveats included dislike of the Vibe harness/desktop app, questions about coding quality and censorship compared to Anthropic/OpenAI, comparisons to OpenAI's Voyager program, and one sharp criticism that Mistral's output and benchmark claims trail competitors; a separate thread noted dependence on US chips complicates the sovereignty claim.

## 4. [Tell HN: Upvote interesting stories on /newest](https://news.ycombinator.com/item?id=51008888) (↑193, 💬23)
**Article:** A "Tell HN" reminder that users can shape the front page by upvoting stories on /newest, noting there are no story downvotes and encouraging people to submit content when /newest is thin.

**Comments:** Commenters pointed to /pool (the second-chance pool) and /active as better curated views, with several saying they'd switched their bookmarks; many agreed that low /newest traffic causes good submissions to be missed. Others discussed mechanics — flagging requires a karma threshold while comment downvoting requires 500, and hiding only affects your own view — and one commenter aired a grievance about a submission being flagged.

## 5. [Blood – Programming Language](https://news.ycombinator.com/item?id=51013015) (↑154, 💬53)
**Article:** anomalyco published Blood, an early pre-alpha systems language that compiles to native code and WebAssembly, with compile-time ownership checking (no GC or lifetime parameters), structured concurrency, cost/effect-like `needs` declarations for dependency injection in tests, property-based testing, incremental checking, and bundled UI, SQL, and HTTP libraries. The README warns of known ownership-checker gaps, unaudited crypto/TLS, and claims a benchmark WASM module 25-27% smaller than Rust's after gzip.

**Comments:** Several commenters were skeptical of heavily vibecoded language projects and of large performance claims without visible benchmarks (later linked), while others were positive about the feature set and asked about formal verification, tradeoffs versus Rust, and comparison to Flix. A parallel discussion speculated about a future where AI agents converge on provably-correct languages, with replies arguing human-crafted languages and hardware-specific targets will persist; the "pre-alpha" status, the name itself, and self-hosting/bootstrapping were also recurring topics.

## 6. [New York governor vetoes threat to the open web](https://news.ycombinator.com/item?id=50998293) (↑148, 💬20)
**Article:** EFF praises New York Governor Kathy Hochul for vetoing the "Stealth Crawler Protection Act," which would have required automated web crawlers to disclose the identity and purpose of their operators. EFF and 17 civil rights groups argued the bill would chill beneficial crawling by researchers, journalists, security professionals, and privacy advocates, and would let publishers veto lawful public access rather than narrowly targeting AI-related harms.

**Comments:** Commenters broadly welcomed the veto, with several noting Hochul's record is mixed since she also recently vetoed surveillance-pricing and balcony-solar bills, and some describing Albany's pattern of the legislature passing bills it knows will be vetoed as performative signaling to constituencies. A technical thread questioned whether crawler "identities" are enforceable at all, citing the bill's "valid and accurate" user-agent language versus spoofing and residential proxies, with one reply that identity without cryptographic attestation isn't identity. The recurring refrain was that the open web is "already dead, just hasn't gotten a replacement yet."

## 7. [AI is worse for the climate than previously known](https://news.ycombinator.com/item?id=51013474) (↑98, 💬45)
**Article:** A Yale Climate Connections article (republished on Skeptical Science) reports that a Nature Climate Change paper projects AI could raise cumulative global CO2 emissions up to 11% above baseline by 2040 in a "climate-misaligned" worst case, versus a 1.4% decrease in a "climate-aligned" case. It also covers less-discussed impacts: data centers building off-grid gas generation (potentially ~200M tons CO2/year), AI tools boosting oil and gas extraction efficiency, and economic growth driving consumption.

**Comments:** The dominant critique was that the headline is misleading, since the 11% figure is a single-study worst case over 15 years while the climate-aligned scenario actually reduces emissions. Others attacked the GDP/consumption mechanism as weak analysis, disputed the "50–80% worse" off-grid gas comparison as using average grid mix rather than marginal dispatch, and some dismissed the piece as anti-AI propaganda. A separate thread descended into debate over the "every human endeavor is a burden on the planet" framing, with tangents on nuclear power, degrowth, and whether AI's grid demand is real.

## 8. [Google got Gemini back to the frontier](https://news.ycombinator.com/item?id=51012173) (↑89, 💬24)
**Article:** A Google DeepMind Q&A with VP Melvin Johnson describes how the team rebuilt Gemini's coding and agentic post-training data, recipes, and evaluation pipelines after falling behind, iterating quickly on smaller models while running a larger pre-training effort in parallel. It highlights internal dogfooding with 100,000 Google engineers on an agent-first workflow, behavioral metrics like "under-service" and "overreach," and the new Gemini Helium model's efficiency gains (matching Hydrogen's top score with 40%+ fewer output tokens).

**Comments:** The most upvoted reaction was that a Pangram check flagged the interview as 100% AI-written, echoed by others who found the piece fluffy and lacking any actionable technical detail about what actually changed. A counterpoint argued the real takeaway is Google's scale advantage in using 100,000 engineers' real task data for evals and RL, and several commenters noted how bad most public RL environments are. A long meta-thread complained about the edited HN title (the page's HTML title says "Google" rather than "we"), and some praised Johnson for discussing safety soberly compared to rivals.

## 9. [Linux on Apple Silicon M1-M6](https://news.ycombinator.com/item?id=51006486) (↑658, 💬560)
**Article:** Aurora Silicon announces its beta release, an open-source project built on Asahi Linux that provides installers for Omarchy (flagship), Fedora, Arch Linux ARM, Debian, and NixOS across KDE, GNOME, or minimal shells, plus an Ubuntu-based edition. It targets Apple Silicon from M1 through M6 and the MacBook Neo with working display, GPU, Vulkan 1.4, Touch ID, audio, camera, Wi-Fi, and Bluetooth, and is developing drivers for native Windows on Apple Silicon.

**Comments:** Many commenters reported positive hands-on results (M1 Air, M4 Air, M5 Max, M6 Mac Mini), calling it daily-drivable with good battery and sleep, with some concerns about early-days GPU/gaming on M3 chips and heavy AI-assisted development. The central debate was political and methodological: Aurora vs. Asahi Linux, where Asahi bans LLM-generated code and emphasizes upstreaming, while Aurora uses AI heavily and its docs discourage contacting upstream projects — some lamented Asahi's "lunch being eaten," others praised the faster progress, and several questioned maintainability, upstreaming prospects, and Omarchy's politics and AI-key integrations. Side threads covered local LLM inference performance, dual-boot gaming, home-server use, and ZFS support.

## 10. [Anthropic's Crypto-Notes](https://news.ycombinator.com/item?id=51012335) (↑78, 💬35)
**Article:** Anthropic published a GitHub repository of "rough notes and working ideas related to cryptography research," dual-licensed MIT/CC0 and explicitly unpolished, with no PRs or issues accepted. The contents include numerous numbered notes containing math and security proofs, apparently largely generated by its AI models.

**Comments:** Commenters flagged specific notes as the most interesting, including a theorem on quadratic-gap public-key lower bounds, "MA has no circuits of fixed polynomial size," and notes on the sponge as a random oracle and Merkle's quadratic gap surviving quantum computers, with discussion that verified lower bounds (not P vs NP) are the real goal. The most-discussed irony was that Claude Opus 5.6's own cryptanalysis safeguards refuse to summarize the repo, blocking theoretical-math content, which commenters found hilarious and cited as evidence of over-conservative classifiers. A few were skeptical the unvetted output contains anything of real value, some helped out with a searchable index and a 3.3GB mirror just in case, and one noted the repo shows no GitHub contributors.

## 11. [Making AI represent knowledge more accurately using less space](https://news.ycombinator.com/item?id=51013783) (↑15, 💬1)
**Article:** Bram Cohen (BitTorrent creator) argues that hyperbolic embeddings for hierarchies can be substantially improved without adding model complexity, via three changes: splitting each item's vector into many small 4–5 dimensional hyperbolic blocks, optimizing direction and magnitude separately, and training on Brier score instead of log loss. On WordNet benchmarks with ten numbers per noun, average rank of a true ancestor drops from 1.46 to 1.05, with code released.

**Comments:** The single comment is skeptical of the paper's provenance, saying a free Pangram account lacked credits to scan the full paper but that the abstract reads as "100% AI." No technical discussion of the claims occurred.

## 12. [My challenge to everyone making TLA+ model checkers](https://news.ycombinator.com/item?id=51012902) (↑40, 💬3)
**Article:** Andrew Helwer notes that TLA+ model checkers have exploded from two at the start of 2026 to 22 by year's end, many claiming 100x–4,500x speedups over TLC by differential-testing against it for correctness. He argues this means they only replicate TLC's capabilities faster, and challenges developers to implement unsupported features like \EE (refinement mapping with existential quantification), the -+-> operator, reals/real-time, and additional temporal equation forms. A bonus section defends model checking against "full proofs are the future" arguments, citing Antithesis experiments where a 1.6M-state Raft model was proven for ~$1200 in tokens.

**Comments:** One commenter says they're happy the new checkers exist despite parity with TLC, since they avoid a Java dependency; they use Everystate and find it faster with matching results. Others push back on the framing, noting TLA+ checking performance has never been the bottleneck and that other verification tools/hammers exist beyond TLA+.

## 13. [Endometriosis: A cancer-like phenomenon](https://news.ycombinator.com/item?id=51006911) (↑448, 💬137)
**Article:** An IntechOpen book chapter surveys how endometriosis and adenomyosis, though benign, share features with malignant tumors — reduced apoptosis, elevated proliferation, invasiveness, neuroangiogenesis, and spread to distant sites — and argues Sampson's retrograde menstruation theory can't fully explain deep infiltrating endometriosis. It discusses genetic and epigenetic alterations, stem/progenitor cell origins, and immune interactions, suggesting cancer research frameworks could inform endometriosis management.

**Comments:** The thread is dominated by personal accounts of severe chronic pain, repeated surgeries, excision specialists being scarce and expensive, and years of misdiagnosis or dismissal by clinicians, with many lamenting that research funding and awareness lag far behind prevalence. Several commenters endorse the "if it were a male disease it would be cured" claim, while others dispute it, citing uncured male conditions (BPH, chronic prostatitis) and Alzheimer's/Parkinson's funding without cures; a subthread debates underfunding of women's health as data-driven versus sound-bite, and an MD-adjacent commenter explains why diagnosis is genuinely hard given non-specific symptoms, common asymptomatic findings, and limited ultrasound sensitivity. Minor threads include pedantry over the "10% of the population" phrasing, proposals for symptom-tracking apps, NAC as a supplement, and speculation that continuous birth control is underused.

## 14. [The NSF wants to fast-track PhDs](https://news.ycombinator.com/item?id=51014014) (↑12, 💬1)
**Article:** The NSF announced a pilot program, Accelerated Bachelor's to PhD (AccelPhD), encouraging universities to let STEM students earn both a bachelor's and doctorate in six years or less. For context, US chemistry PhD recipients in 2025 finished a median 6.3 years after their bachelor's; projects aligned with the Trump administration's priorities — biotechnology, quantum information science, advanced manufacturing, semiconductors — are encouraged.

**Comments:** The only comment is a link to an archive.ph mirror of the paywalled article.

## 15. [I do not consent to be governed by AI corporations](https://news.ycombinator.com/item?id=51011848) (↑47, 💬0)
**Article:** Colin argues that the AI industry's rhetoric, Anthropic's enormous valuation, and the consolidation of capability by a handful of labs amount to an unaccountable power grab that effectively obsoletes democratic governance, and he formally withdraws his consent to be governed by AI corporations. He draws an analogy to GMOs — a genuine technical achievement captured and polarized by corporate value-extraction versus reflexive fear — and calls for a "sovereign AI" effort, floating ideas like local model clusters in public libraries and an EFF/FSF-style advocacy organization for open AI.

**Comments:** No comments were posted.

## 16. [Ask HN: Where did you move to from Claude Code](https://news.ycombinator.com/item?id=51002896) (↑1197, 💬492)
**Article:** An Ask HN post asks where users moved their agentic coding work after losing trust in Claude Code due to recent guardrail changes, and whether they use subscriptions or per-token pricing and which harness. It solicits alternatives for models, tooling, and provider arrangements.

**Comments:** Commenters report moving to open-weight models such as DeepSeek, Kimi, GLM, and Qwen, or to Gemini Neon/Antigravity, OpenAI Codex/Astra, and Mistral, often via OpenRouter or direct APIs. Popular harnesses include Pi, OpenCode/OpenChamber, Codex CLI, Goose, and custom setups, with users valuing provider flexibility, lower cost, data ownership, and less restrictive or lecturing behavior. Debate centers on subscription versus token pricing, reliance on any single vendor, and whether custom or minimal harnesses are now sufficient.

## 17. [Ask HN: Best book you read in 2026?](https://news.ycombinator.com/item?id=51008021) (↑89, 💬132)
**Article:** An Ask HN thread asks readers for the best book they read in 2026, inviting fiction and nonfiction recommendations. The post is framed as a holiday reading thread.

**Comments:** Responses are largely enthusiastic recommendations and mini-reviews spanning science fiction, fantasy, classics, history, and nonfiction. Recurring favorites include *There Is No Antimemetics Division*, *The Soul of a New Machine*, *Dungeon Crawler Carl*, Dune sequels, the Culture novels, and *The Three-Body Problem*. There is little disagreement; side discussions touch on reading habits, audiobooks, e-ink Kindles, and abandoned books.

## 18. [Bike Around NYC](https://news.ycombinator.com/item?id=51000559) (↑95, 💬30)
**Article:** “Bike Around NYC” is a browser-based 3D demo that lets users ride a bike through a generated New York City, requiring a relatively recent browser. It appears to use map data plus generative modeling to recreate streets and buildings.

**Comments:** Commenters find the demo impressive but report an uncanny-valley effect: familiar areas have wrong facades, businesses, building details, and sometimes missing or generic structures. They note missing topography, overly wide streets, questionable traffic/NPC density, and random businesses, while praising subway exits, pedestrian reactions, and certain neighborhoods. Others compare it to NYC bike-messenger videos, discuss cycling safety and helmets, and suggest uses for route preview or street memorization.

## 19. [Can an indoor antenna hear shooting stars?](https://news.ycombinator.com/item?id=51001305) (↑40, 💬5)
**Article:** The article describes an amateur radio-astronomy experiment in Bordeaux using a Raspberry Pi and SDR to listen for GRAVES radar echoes at 143.050 MHz reflected by meteor trails. It reports a pre-registered Geminids 2026 test with 75 meteor candidates versus 6.6 expected, about 11× the reference rate, while stressing these are candidates, not individually confirmed meteors, and the result is provisional pending RMOB comparison. It also documents coverage, control-band checks, noise, and a dongle disconnection incident.

**Comments:** One commenter relates the technique to Meteor Burst Communications, noting those usually use lower HF bands rather than VHF. Other comments criticize the website’s design and mention an advertisement, with little technical debate.

## 20. [Bosch launches official heat pump APIs for local and remote access](https://news.ycombinator.com/item?id=51005157) (↑425, 💬234)
**Article:** Bosch’s Home Comfort Group developer portal offers heat-pump APIs including Open Web API, Open Local API, EEBus, Matter, and partner APIs for commercial fleet/local integration. The Open Local API is read-only and noncommercial, while the Open Web API allows read/write with a 1,000-calls-per-day limit; partner APIs support commercial remote control and building-automation protocols.

**Comments:** Commenters welcome official local access but are skeptical about security, cloud dependency, potential API removal, and Bosch’s pricing and closed ecosystem. Many prefer existing DIY or third-party options such as HeishaMon, EMS-ESP, Modbus/MQTT adapters, and Mitsubishi/Panasonic integrations. Several note that local write access appears partner-only, raise DIY installation and refrigerant-regulation issues, and warn about exposing critical infrastructure to remote access and AI-assisted attacks.

## 21. [You probably want to train your own decision model](https://news.ycombinator.com/item?id=51009503) (↑124, 💬27)
**Article:** The author argues that "decision models" — LLMs adapted to return structured classifications with calibrated probabilities — are best understood as an evolution of traditional ML classifiers, and that small, cheaply trained models outperform generalist ones for repetitive high-throughput tasks. They explain the mechanism: keep the prefill phase but skip decode, restricting the next-token probability distribution to just the option-letter tokens (A, B, C) and renormalizing. Their own fine-tuned model, linden-1, was built on Gemma 4 31B in a day and reportedly beat Jev on their benchmark.

**Comments:** Commenters broadly agree that a decision model is just a classifier, and that the real bottleneck is high-quality labeled data rather than model size — one poster's own testing found fine-tuned models only win when you have enough clean data. Several shared practical experience: Gemma 4 31B performs strongly as a base, dense models beat MoEs, and truncated Qwen with a trainable head works well for routing. Critics noted the article's "Uber for dogs" example misuses a Jev-style model (which should answer objective sub-questions, not make loaded judgments) and asked for harder numbers; the author replied that the example was comedic and that they also train 2B-scale models.

## 22. [Anthropic is speedrunning the "trust" problem](https://news.ycombinator.com/item?id=51010557) (↑194, 💬97)
**Article:** The post argues Anthropic is damaging hard-won consumer and enterprise trust — citing silently degrading ML research tasks, expanded guardrails in Opus 5.6, and the perception that restrictions serve anti-competitive ends now that the company has IPO'd. The author contends that LLMs are a commodity, so trust is the real asset, and that lost trust is very hard to recover.

**Comments:** The thread is split between those who see consistent safety-first behavior (Anthropic was founded over safety disagreements, and false negatives invite lawsuits) and those who view it as hypocrisy or a business moat, especially after the IPO imposes fiduciary duty to maximize profit. Many note switching costs are low since Gemini and OpenAI are substitutes, while others speculate Anthropic is content to shed loud, token-hungry subsidized users in favor of enterprise and government accounts. Recurring themes include lobbying to restrict open models, broader-than-advertised filters (a disclosed cybersecurity false positive), and the argument that guardrails applied via LLMs are inherently noisy.

## 23. [BookedOS: Community Driven Android E-Ink Experience](https://news.ycombinator.com/item?id=51013634) (↑16, 💬1)
**Article:** BookedOS is a free, AGPL-licensed Android distribution built on LineageOS and aimed at e-ink devices, with a custom display engine that selects refresh waveforms per screen change and per app. It ships with Notes (handwriting plus on-device conversion), Reader, an RSS reader, a keyboard, clock, and e-ink settings, and runs without a Google account; the Boox Go 7 is the first supported device, with signed updates and whole-device backup/restore.

**Comments:** Only one comment: it praises the project's appearance but wishes for a side-by-side video comparing stock OS versus BookedOS to judge how much improvement the refresh engine actually delivers.

## 24. [Ruby 4.1 is the most memory efficient version of Ruby](https://news.ycombinator.com/item?id=50975459) (↑189, 💬102)
**Article:** Ruby 4.1 is billed as the most memory-efficient Ruby yet, motivated by AI-driven RAM shortages, cutting about 18.4MB on railsbench to reach 96MB. Most of the gain comes from smaller instruction sequences (~13MB), with smaller contributions from finer GC slot sizes (40/80/160/320/640 bytes expanded to 12 sizes from 32 to 1024), dynamically sized small hash tables, and avoiding call caches for cold methods. The post details 2-bit packing and inlining of local variable state arrays, and notes the hash change can regress for empty hashes later filled past eight elements.

**Comments:** A large share of the thread is nostalgic and elegiac rather than technical — many lament that "Ruby is for humans" is eroding in an agentic era, and one long comment blames ecosystem governance (RubyGems policy, Ruby Central purges) and LLM-generated contributions for contributor loss. Others discussed performance tradeoffs of 2-bit state flags, corrected the framing that 3.2 was the previous best, and disagreed about whether LLMs actually favor popular languages, with some reporting niche languages work fine. A subthread argued over the title's tautology and whether memory-efficiency work addresses Ruby's real problems.

## 25. [Chicago's last manual public elevators retire](https://news.ycombinator.com/item?id=50983819) (↑42, 💬21)
**Article:** Article content was unavailable, but the story reports that Chicago's last manually operated public elevators — at the Fine Arts Building — have retired after more than a century of service.

**Comments:** Commenters shared personal memories of riding the elevators and other manual lifts (Mendelson's in Dayton, Marina City manlifts, paternosters), and appreciated the retired operator's joke about a career with "plenty of ups and downs." A popular tangent used the elevators' century-plus survival as an optimistic analogy for how slowly automation actually displaces workers, and another noted the title was compressed from a longer original, prompting discussion of headline length and screen resolution.

## 26. [Show HN: Self-hosted web scraping engine that bypasses any captcha and challenge](https://news.ycombinator.com/item?id=51013633) (↑15, 💬1)
**Article:** Trawl is a self-hosted web scraping engine with native apps, CLI, TypeScript SDK, Docker, MCP, and a FlareSolverr-compatible API. It handles supported browser challenges and CAPTCHAs through HTTP clearance reuse and browser fallback, and includes isolated sessions, caching, and proxy support.

**Comments:** One commenter objects that such tools worsen the burden AI scrapers place on server operators, questioning why CAPTCHAs exist. Another argues frontier AI labs and search companies already have robust scraping capabilities while restricting scraping of their own content, so tools like this help level the playing field.

## 27. [Claude Opus 5.6 requires data retention by default](https://news.ycombinator.com/item?id=51009951) (↑568, 💬252)
**Article:** Anthropic says Opus 5.6 is available with Zero Data Retention for eligible enterprise customers, while consumer plans are unchanged and self-serve API users get 30-day retention. It describes Enterprise Frontier Safeguards, where customers encrypt and store their own data while Anthropic's automated systems monitor for abuse, and notes an application process for ZDR. The page's title and wording drew confusion because it says retention is "required by default" while also describing ZDR eligibility.

**Comments:** Commenters largely criticize the change and the unclear wording, citing privacy, legal confidentiality, compliance, and trust concerns, with several saying they will cancel or switch to open-weight models. Some note that 30-day retention was already standard and defend retention as necessary for abuse detection, while others object to the ZDR eligibility process requiring government ID, company details, and verifiable business metrics. Several also debate whether the change mainly affects enterprise/ZDR customers or signals a broader retreat from privacy commitments.

## 28. [Finders Keepers](https://news.ycombinator.com/item?id=50977947) (↑11, 💬0)
**Article:** The Atavist recounts how Dave Hawley, his family, and partners excavated the steamboat Arabia from a Kansas cornfield in 1988, recovering roughly 200 tons of pre–Civil War cargo. It follows the financial and personal costs of the discovery and the family's later effort, decades on, to preserve and rescue the collection.

**Comments:** No comments.

## 29. [OpenWrt 25.12.7 fixes critical vulnerability](https://news.ycombinator.com/item?id=51006467) (↑143, 💬74)
**Article:** OpenWrt 25.12.7 fixes a critical uHTTPd flaw that could let anyone able to reach the web interface run commands as root without authentication; default firewall settings block WAN access, but LAN or other permitted networks could be exposed. The release also fixes other vulnerabilities, including an IPv6 firewall bypass, and strongly recommends updating.

**Comments:** Commenters debate whether OpenWrt's release cadence is too slow, with some criticizing delays and others defending the volunteer project's resource constraints and urging donations or volunteering. Much of the thread shifts to hardware recommendations—such as Flint 2, OpenWrt One, Xiaomi AX3000T, and x86/OPNsense setups—and to hardening advice like avoiding exposed admin interfaces and using Tailscale or WireGuard. Others report overloaded update servers and discuss package-only updates versus full reflashing.

## 30. [Show HN: Lone Lisp, a Freestanding Lisp for Linux](https://news.ycombinator.com/item?id=51011417) (↑31, 💬10)
**Article:** Lone is a freestanding Lisp interpreter that runs directly on the Linux kernel with full syscall support and no dependencies, not even the C standard library. It includes modules, generators, delimited continuations, a garbage collector, and support for x86_64 and aarch64.

**Comments:** Commenters compare it with LispBM, a microcontroller-focused concurrent Lisp; the author says LispBM is more advanced on concurrency, while Lone targets systems programming and a custom Linux userspace. The thread also digresses into LLM-era affection for programming languages and Lisp REPLs as agent-friendly environments. The author adds that the goal is to go lower-level, possibly toward bare metal.

---
_Generated 2026-12-22 16:04 MDT_

---

## Recent Digests

- [Dec 22](./archives/2026/dec/hn-digest-2026-12-22.md)
- [Dec 21](./archives/2026/dec/hn-digest-2026-12-21.md)
- [Dec 20](./archives/2026/dec/hn-digest-2026-12-20.md)
- [Dec 19](./archives/2026/dec/hn-digest-2026-12-19.md)
- [Dec 18](./archives/2026/dec/hn-digest-2026-12-18.md)
- [Dec 17](./archives/2026/dec/hn-digest-2026-12-17.md)
- [Dec 16](./archives/2026/dec/hn-digest-2026-12-16.md)

[Full archive](./archives/) (224 issues)

_If you want more, explore the [archive folder](./archives/)._
