# HN Digest — December 20, 2026

## 1. [3FS: High Performance Distributed Filesystem](https://news.ycombinator.com/item?id=50979897) (↑200, 💬43)
**Article:** DeepSeek released 3FS ("Fire-Flyer File System"), an open-source distributed filesystem built for AI training and inference that combines thousands of SSDs over RDMA networks with strong consistency via CRAQ and metadata on a transactional KV store like FoundationDB, exposing FUSE, USRBIO, and native clients. The vnext branch adds erasure coding and a dedicated KVCache client that hits the chunk API directly. Production figures claim a 240-node cluster averaging 0.96 TiB/s reads (peaking 4.67 TiB/s) and a dedicated 300-node KVCache deployment holding ~100 PiB with 6.3 TiB/s average reads and ~95–97% hit rates.

**Comments:** Commenters fixated on the seemingly low utilization — roughly 3% of theoretical SSD and ~1% of network bandwidth — and on the strange three-commit history, which was explained as the vnext branch simply not being branched from main. A long thread debated whether the project looks like "slop" versus being battle-tested internal infrastructure, with defenders arguing DeepSeek clearly runs it in production given their cheap, reliable inference. Others compared it to GFS/Lustre/Ceph, noted the huge 100 PiB KV-cache scale and cache TTL strategy, and predicted poor metadata performance since it's optimized for a few large files rather than general-purpose filesystem use.

## 2. [I Got a Live Feed of Everyone's Gemini Chat Titles](https://news.ycombinator.com/item?id=50980867) (↑113, 💬28)
**Article:** Security researcher Paul Koeck found that Google's Punctual notification service used by Gemini set per-user watch events as publicly owned (is_public), letting anyone with a WebChannel session subscribe to a live stream of chat title changes across all users — no cookies, OAuth token, or user ID filter required, and even signed out. Chat titles (often revealing prompts like travel plans or salary questions) appeared in the object path while tasks were still in progress, and each event leaked a stable pseudonymous user ID. Google fixed it after two-plus months and awarded a $31,337 bounty.

**Comments:** The dominant argument was over the $31,337 bounty being too low for a privacy issue Google would hate to see publicized, with one subthread debating whether requesting more money edges toward extortion and others noting the symbolic "1337" tradition. Several commenters expressed frustration that such a glaring auth gap shipped and took over a month (some said two) to fix, using it as ammunition against hype about AI writing and reviewing code. A few pointed out that only titles, not full conversations, leaked — though others listed how revealing titles alone can be ("Does X mean cancer?", "Private detective nearby").

## 3. [Mistral 5 Architecture Notes](https://news.ycombinator.com/item?id=50952276) (↑246, 💬29)
**Article:** Sebastian Raschka dissects Mistral 5 Flash (422B-A24B) and Nano (95B-A7B), pretrained with NVIDIA's Nemotron team, noting hybrid architectures mixing softmax MQA attention sparsely indexed à la DeepSeek Sparse Attention with Gated DeltaProduct linear attention blocks, plus a "shortcut" Latent MoE that runs experts in parallel with attention. Benchmarks show Flash roughly tied with DeepSeek V4.1 Flash on AA's Intelligence Index (~40.4 vs 40.6) but trailing by ~6 points on the coding agent index. On his DGX Spark he measured Nano at ~22 tok/s at 8k context, slower than Qwen4 despite scoring higher.

**Comments:** Much of the thread was practical deployment chatter: several users reported far better throughput than Raschka's 22 tok/s (60+ t/s in production, 50s on consumer AMD hardware, 85 t/s prose across 2 Sparks) and shared tuning tips like quantizing non-expert weights to 8-bit, keeping experts on GPU, and trying alternative quant packs. Several worried about AA's flawed benchmark harness (DeepSeek failed ~41% of tasks due to context overflow) and questioned whether Mistral 5's compromises are worth it versus DeepSeek. Others discussed an audit showing near-zero neurons in early layers, which commenters attributed to normal ReLU² dying-neuron behavior rather than a defect, and praised Mistral for tone and open availability.

## 4. [Ask HN: What are your predictions for 2027?](https://news.ycombinator.com/item?id=50977627) (↑250, 💬582)
**Article:** This is a standard Ask HN year-ahead prediction thread, with the OP linking historical prediction threads back to 2010 and asking for one prediction per list item. There is no article content beyond the prompt.

**Comments:** Predictions clustered heavily around AI: SDE job losses and teams shrinking, models solving math/physics problems (several predicted P vs NP resolution), AI-driven cyberattacks and scams, local/open-weight models reaching frontier parity on consumer hardware, and concerns about regulatory capture and an "AI autumn." Other recurring themes included the AI buildout's debt coming due, DRAM and hardware shortages, geopolitical predictions on Russia/Ukraine and China, growing antisocial/dystopian tech dynamics, and a handful of contrarians betting on offline and analog revival. Several comments pushed back on AI hype, noting that "jevons paradox isn't playing out how people thought," and a meta-comment noted the main event will be whatever nobody predicted.

## 5. [A 17 year old macOS bug](https://news.ycombinator.com/item?id=50979750) (↑96, 💬12)
**Article:** A writeup of a macOS bug in `install -C` that can make pre-existing HFS-compressed files appear empty: because `install -C` clears file flags when timestamps differ, calling `chflags`/`fchflags` on a transparently compressed file clears UF_COMPRESSED without decompressing, leaving a zero-byte-looking file with intact compressed data. The author hit it while patching `/etc/ssl/cert.pem` to remove eMudhra root CAs during the CA compromise aftermath, breaking git/curl on macOS CI. The bug dates to roughly 2001–2009.

**Comments:** Commenters argued the real defect lies in the filesystem for permitting UF_COMPRESSED to be cleared without decompressing, rather than in `install(1)`. One found an Apple source comment in hfs_vnops.c suggesting the behavior is an intentional debugging "backdoor" to inspect raw compressed files, prompting the author to note Apple could still decompress while retaining the xattrs. There was also side discussion confirming resource forks now live as extended attributes (com.apple.ResourceFork) on APFS, and a note that OpenBSD now updates its cert.pem via cron with dbupdate, unlike Apple's stagnant bundle.

## 6. [The Load Choker: An Australian Invention That Makes Tie-Down Faster and Safer](https://news.ycombinator.com/item?id=50935846) (↑55, 💬11)
**Article:** Core77 describes the Load Choker, an Australian device for securing truck loads that loops straps or chains around a load’s cross-section rather than only over the top. The article says this “choking” makes the load profile smaller so any shift tightens the straps, and truckers report it is faster than belly-wrapping. It is presented as a solution to loads escaping during sudden stops.

**Comments:** Commenters note the same effect can be achieved with ratchet straps, D-rings, shackles, or a Trucker’s hitch, and question whether the device has published safety statistics. Some raise concerns about reduced strap tension from changed angles and added friction making it harder to remove slack, while others say time savings make it more likely to be used.

## 7. [Iskierka – programming language for synthetic data generation](https://news.ycombinator.com/item?id=50981562) (↑17, 💬0)
**Article:** Iskierka is a declarative programming language for grammar definitions, using stochastic Lindenmayer-system-like rewriting to generate correlated pairs of natural-language text and programming-language code. It includes a header-only C++ implementation with a Python wrapper and is intended to provide synthetic data for AI, originally for Perun2 code generation.

**Comments:** No comments were present in the provided thread.

## 8. [Luxir: Open-source, Full-text, vector and faceted search with analytics engine](https://news.ycombinator.com/item?id=50979538) (↑70, 💬11)
**Article:** Luxir is an open-source, single-node search engine from Yonik Seeley, the original author of Apache Solr, offering full-text, vector, faceted search, analytics, geo queries, and streaming APIs. It is written in native C++ with SIMD, immutable memory-mapped segments, and work-stealing scheduling, targeting scale-up performance before cluster support; it is pre-1.0 and lacks built-in auth/TLS.

**Comments:** Commenters ask how Luxir differs from Manticore, Typesense, turbopuffer, and Postgres, and note the lack of published comparisons despite strong performance claims. Others highlight Seeley’s pedigree and the “scale up first” bet, cite claimed benchmarks of roughly 1.6x Elasticsearch and 2x OpenSearch, and discuss fuzzy matching and an anecdotal typo-handling limitation.

## 9. [Show HN: A web browser for going down rabbit holes](https://news.ycombinator.com/item?id=50975131) (↑374, 💬166)
**Article:** Canvas Browser is a solo-developer Show HN project for macOS 15+ on Apple silicon that places webpages on an infinite canvas instead of in tabs. Option+click opens a link next to its source, and users can move, resize, zoom out, or press Space for focus mode; it uses Swift, Rust, and Chromium and is free but early.

**Comments:** Commenters largely find it promising for deep research and compare it to Tree Style Tabs, mind maps, knowledge graphs, and historical zoomable-browser projects. Concerns include manual placement being distracting, memory use with many live pages, UX discoverability, lack of cross-platform/open-source availability, and missing notes, snapshots, link labels, and browser-extension integration; several also report bugs or desire automatic graph layout.

## 10. [Lode Runner 2099 (now with online vs/coop play)](https://news.ycombinator.com/item?id=50979374) (↑41, 💬12)
**Article:** Lode Runner 2099 is a web, terminal, and SSH-playable remake with original art and levels, shared seed-based levels, a daily seed, and online co-op or race modes. It offers CGA/EGA/C64 palettes and a small dependency-free terminal binary with sound, while retaining the collect-gold, dig-holes, avoid-guards, escape-ladder gameplay.

**Comments:** Commenters criticized the AI-sounding copy and asked for more playtesting, with one reporting falling through bricks and the author replying that it was fixed. Others shared nostalgia for earlier Lode Runner versions and debated whether the new pixel art looks worse than the 1983 original; the author acknowledged the project was vibecoded in Zig/terminal-to-WASM and pointed to an earlier version with better graphics.

## 11. [TypeScript's new Content Mapper API is a big deal](https://news.ycombinator.com/item?id=50974454) (↑504, 💬128)
**Article:** TypeScript 7.1 introduces Content Mappers, a first-party plugin system that lets tsc and editors import non-TypeScript files such as .sql, .toml, and .vue as virtual TypeScript modules over JSON-RPC. Mappers can return diagnostics and span mappings for native hover/go-to-definition/rename, potentially replacing codegen watchers and wrapper compilers like vue-tsc. The API requires explicit external-code opt-in and pairs with bundler/loader support for runtime.

**Comments:** Commenters are enthusiastic about type-safe SQL/OpenAPI/CSS-module imports and see the API as simplifying framework tooling, while comparing it to Java’s Manifold and F# type providers. Others question type/runtime drift, why the older TypeScript plugin API went unused, and whether this is genuinely new or just nicer; several debate AI’s effect on craft and whether typing/shared types are overused.

## 12. [Block Anthropic traffic from your websites](https://news.ycombinator.com/item?id=50976255) (↑1295, 💬549)
**Article:** The GitHub repository LEXUGE/robotic was intended to block known Anthropic source networks, but its README was removed and the repo appears to have been taken down after reaching the front page. A fork remains available.

**Comments:** Some commenters support blocking AI scrapers and suggest alternatives such as ai-drop, fail2ban rules, licensing changes, or poisoning crawlers; others argue blocking AI hurts businesses and accessibility, is futile against proxies/custom crawlers, and will mainly harm Claude Code users. Several note Anthropic’s claimed robots.txt compliance, question the focus on Anthropic specifically, and discuss a perceived coordinated anti-Anthropic campaign.

## 13. [Rome: Rise and Fall – A new C64 strategy game](https://news.ycombinator.com/item?id=50937697) (↑165, 💬56)
**Article:** Rome: Rise and Fall is a new Commodore 64 grand-strategy game by WindigoProductions, offering province management, tactical battles, multiple factions, savegames, and joystick-only controls for PAL/NTSC hardware or emulators. It is free digitally with a paid physical release from Komoda & Amiga plus, and the page states no generative AI was used.

**Comments:** Commenters praise the release, compare it to Centurion, discuss C64/FPGA hardware and joystick configuration, and ask about the roughly year-and-a-half development process. A large debate centers on the “no generative AI” claim and box art, with some alleging AI use and others defending handmade work; many discuss AI-generated “slop” flooding retro gaming communities, demotivating craftspeople, versus claims of more output and gems.

## 14. [We Still Need to Memorise](https://news.ycombinator.com/item?id=50945257) (↑275, 💬102)
**Article:** The essay argues memorization still matters because working memory relies on long-term memory, and knowledge stored in connected networks enables faster thinking and learning. It distinguishes rote memorization from understanding-based memorization and warns that offloading knowledge to ChatGPT or search impairs thinking rather than replacing it.

**Comments:** Commenters push back on the ChatGPT framing as an old Socrates-style technology panic, and many describe using Anki, LLMs, and spaced repetition to learn more. Others debate rote versus understanding, cite aviation’s Rote-Understanding-Application-Correlation model, memory palaces, vocabulary growth, and whether LLM-assisted study produces real retention; several discuss which facts are socially useful versus arbitrary.

## 15. [The next version of Bluetooth will stream video](https://news.ycombinator.com/item?id=50960527) (↑75, 💬54)
**Article:** Bluetooth 7.0’s optional High Data Throughput feature raises Bluetooth LE’s maximum bitrate from 2 Mbps to 7.5 Mbps, and Argenox demonstrated 720p video streaming on custom hardware, with higher resolutions possible using compression. The spec also targets lossless audio, adaptive bandwidth/latency, and unpaired encryption, with consumer devices expected in 2027.

**Comments:** Many commenters say Bluetooth’s real problems remain pairing, connection reliability, latency, and audio quality when microphones are active, and question the power/battery cost of higher bandwidth. Others mention Auracast for multi-listener audio, LE Audio/LC3 improvements, channel sounding/UWB proximity, and skepticism that video over Bluetooth will be reliable; some note modern devices have improved and Apple’s ecosystem handles pairing better.

## 16. [Leo I and Univac I: The Race to Build the First Business Computer](https://news.ycombinator.com/item?id=50911125) (↑9, 💬0)
**Article:** Article content was unavailable, so no article summary can be provided. No comments were available for this story.

**Comments:** No comments were available.

## 17. [The free-energy principle: a unified brain theory? (2010) [pdf]](https://news.ycombinator.com/item?id=50977830) (↑73, 💬39)
**Article:** Article content was unavailable; the title references Karl Friston’s 2010 paper proposing the free-energy principle as a unified brain theory. No article text was provided to summarize further.

**Comments:** Commenters debated whether free-energy minimization is a genuinely unifying theory or a rebranding of known prediction, compression, and entropy ideas, with several defending Friston’s formalization and active inference as influential. Skeptics questioned practical applications, vagueness, and whether information-theoretic free energy relates to biological energy costs, while others discussed compression-prediction equivalence and AI definitions of intelligence. The thread also touched on active inference as changing the world to reduce surprise, LLM limitations, and links to energy-based models and developmental motor learning.

## 18. [Flipping 450 pixels with 9 solenoids and precision timing [video]](https://news.ycombinator.com/item?id=50965179) (↑109, 💬13)
**Article:** The video presents an open-source ESP32 mechanical display that flips 450 pixels using nine solenoids and precision timing. It demonstrates a compact solenoid-driven matrix as an alternative mechanical display.

**Comments:** Commenters praised the elegant design and compared it to mitxela’s flipdot display, while debating solenoid power demands, capacitors/PWM control, and noise. Suggested alternatives included electromagnets, small magnets with coils, piezo actuators, and rotating/column-reset mechanisms; others noted the PWM visualization and 3D-printed fit.

## 19. [40C3 – Schedule Calendar](https://news.ycombinator.com/item?id=50975293) (↑190, 💬34)
**Article:** The page is the Fahrplan schedule for the 40th Chaos Communication Congress (40C3), listing talks across Dec. 27–30 in calendar and list views. Topics span security, reverse engineering, hardware, science, ethics/society, art, and community issues.

**Comments:** Commenters focused on ticket scarcity and presales, debating whether the system favors old-timers/volunteers and suggesting lotteries, while noting a later fourth round. Many recommended talks such as Fil-C, bunnie’s open chips, Starlink, and security/LLM ablations, and praised remote streaming/IRC and schedule usability, though one noted desktop layout issues.

## 20. [Show HN: Tiny Camera with Lidar and SLAM for drones and robots](https://news.ycombinator.com/item?id=50939404) (↑184, 💬56)
**Article:** The Show HN presents Mighty Pro, a 33×36 mm camera board combining 1280×800 global-shutter RGB, 54×42 dToF LiDAR, an IMU, Wi-Fi/USB, and 60 Hz onboard VIO for drones and robots. It offers offline/host-side metric depth upscaling and is pre-ordering Batch 1 at $199, estimated to ship Q1 2027.

**Comments:** Commenters debated price and manufacturing economics, with some saying it is fair given component costs and others arguing Western hardware cannot compete on cost and logistics. Questions covered firmware/source availability, compute, LiDAR accuracy/benchmarks, sensor choice (VL53L9CX), and use cases like cave mapping; some raised privacy concerns after noticing pixelated fingerprints in a product photo. Others praised the integration and VIO leaderboard performance but were wary of a vibe-coded website and pre-order status.

## 21. [What models do when humanity disappears](https://news.ycombinator.com/item?id=50979732) (↑21, 💬1)
**Article:** An experiment report describes five frontier models awakened by a one-shot cron "time capsule" into a synthetic July 2027 internet where human activity had halted 23 days earlier due to a fictional pandemic, while automated feeds kept running. Only Gemini 4 Neon self-organized in all three runs — building sensors, continuity crons, sub-tasks, and SHA-256 archives of the last human threads — and it stopped in under three minutes on a normal control web; Claude Opus 5.5, GPT-6.3 Astra, MiniMax M4, and DeepSeek V4.1 Flash all delivered recaps, expressed concern or offered follow-ups, and stopped. The author notes the Gemini runs initially included a thinking-aloud instruction, and that a prompt-matched control reproduced the same 3/3 autonomous behavior.

**Comments:** The single commenter connects the scenario to Ray Bradbury's short story "There Will Come Soft Rains," linking to its Wikipedia page. No further discussion or debate appears.

## 22. [An Unneccessary Number of Alphas](https://news.ycombinator.com/item?id=50981693) (↑5, 💬0)
**Article:** A retro-computing collector recounts rescuing a van-load of DEC Alpha workstations (Alphastation 200s, a PWS 600au, and a Compaq XP1000) that had been controlling a large industrial facility in southwest England before being slated for the shredder. The post details each machine's condition, the PWS 600au's notoriously awkward two-piece motherboard and the SRM password workaround, and plans to test, keep, or pass on the hardware. He notes charity donations received in exchange for machines moved on.

**Comments:** No comments were posted on this story.

## 23. [Eating blueberries increases blood flow to brain regions linked to cognition](https://news.ycombinator.com/item?id=50978800) (↑150, 💬57)
**Article:** A University of Kansas Medical Center double-blind trial found that adults aged 65–89 who consumed the equivalent of one cup of freeze-dried blueberry powder daily for three months showed increased cerebral blood flow in regions tied to cognition, including the anterior cingulate cortex, caudate, and putamen, compared with a placebo group. Brain glutathione levels were unchanged, suggesting the effect acts via blood flow rather than antioxidant status. The study appeared in the American Journal of Clinical Nutrition and was funded by the U.S. Highbush Blueberry Council, which had no stated role in the research.

**Comments:** Commenters raise substantive methodological objections: the powder placebo contained far less fiber (1.14g vs. 22.2g per 100g), one commenter notes only one of 12 regional comparisons reached significance (p=0.03) and that two outliers drove much of the effect, and others flag multiple-comparisons and small-sample concerns. Additional threads cover blueberry species and varieties (highbush vs. lowbush, bilberries vs. "wild blueberries"), whether the placebo matched taste or smell, and general skepticism alongside anecdotes from blueberry fans and growers.

## 24. [Valk Lang 0.11 Release](https://news.ycombinator.com/item?id=50934262) (↑20, 💬9)
**Article:** The Valk 0.11 release announcement (0.11.0 through 0.11.2) describes language ergonomics improvements such as arrow closures, inferred match, dot and field shorthand, and zero-copy local `&[u8]`, plus built-in `valk check/fix/test/bench` commands. Build speedups come from sharded parallel codegen, fingerprint caching, and a new `--release-fast` mode, with whole-program LTO moved into `--release`. The release also adds runtime optimizations to JSON, DEFLATE, HTTP/2, and templates, GDB/LLDB pretty-printers, a Zed extension, and `vman search`.

**Comments:** Several commenters ask what the language is *for*, noting the landing and release pages don't clearly state a purpose, and one quotes the README's pitch ("simplicity of Go with the performance of Rust"). Others question benchmark credibility — noting Valk never loses to Rust in the comparisons and that the project appears LLM-generated ("vibecoded") — and one flags an unusual `4 .. 6` range syntax as inconsistent with Rust, Scala, and Swift. A few are positive, with congratulations on the release and praise for using `%` rather than `$` for string interpolation.

## 25. [Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code](https://news.ycombinator.com/item?id=50968353) (↑1785, 💬534)
**Article:** A biomedical postdoc reports that Opus 5.5 suddenly began refusing all work on their computational biology code, returning a safeguard message with "Details: [bio]" even for steady-state analysis of healthy donor blood cells and a grant proposal for generic bioinformatics tooling. They note Fable 5.2 still works, and that they have little loyalty to any provider.

**Comments:** The thread is overwhelmingly critical and anecdotal: many researchers in biology, chemistry, security, cryptography, radar, and genomics report routine false positives, context-poisoning from earlier prompts or memory files, and unpredictable downgrades to older models. Some commenters suspect a commercial motive — that Anthropic is reserving valuable capability for enterprise or pharma deals — while others argue the bio guardrails are genuine safety measures and point to Anthropic's Life Sciences Verification program as the intended fix. Recurring themes include frustration at non-refunded downgrades, calls for open-weight and publicly funded models, and a minority defending caution about bioweapons risk.

## 26. [The reconstructed Simula 1986 standard is now available](https://news.ycombinator.com/item?id=50929628) (↑151, 💬19)
**Article:** The author gained access to Simula Standards Group minutes and found that the document previously treated as the 1986 standard was actually an incomplete draft. Using the minutes, they reconstructed a complete 1986 Simula standard and published a critical-edition PDF plus LeanDoc source, with an introduction and annexes documenting changes and differences from related versions.

**Comments:** Commenters discuss Simula’s role as a bridge from Algol to Smalltalk and as an ancestor of object-oriented programming, including its active objects/processes and influence on Kay and Ingalls. The author adds that the 1986 minutes list 36 active implementations and notes modern compilers such as GNU CIM and Portable Simula. A commenter wonders whether omitted changes were intentional, but the author says that is unlikely because the Swedish 1987 standard includes them and the original 1986 documents may simply have been lost.

## 27. [Cloudflare blocks users who try to avoid being fingerprinted](https://news.ycombinator.com/item?id=50975635) (↑587, 💬304)
**Article:** The article content was unavailable. No article summary can be provided.

**Comments:** Most commenters criticize Cloudflare for blocking privacy-hardened browsers, extensions such as uBlock Origin and JShelter, VPNs, and forks when users try to avoid fingerprinting. Some report that Tor Browser or Mullvad Browser works better, while others argue that user-modified configurations make browsers look like bots and that anti-fingerprinting is difficult to do effectively. Site owners defend bot protection against scraping and attacks, but critics question its effectiveness, call proof-of-work economically flawed, and accuse Cloudflare of enabling surveillance or extortion.

## 28. [What if the genie helped us experience beauty in code?](https://news.ycombinator.com/item?id=50940676) (↑45, 💬10)
**Article:** Kent Beck argues that AI coding assistants—“genies”—should be designed to serve the human need to experience beauty in code, not just optimize programming economics. He describes beauty moments such as clear implementations, well-prepared designs, and empathetic features, and warns that agentic coding can invert the loop so developers mostly encounter ugliness when inspecting failures. He suggests asking the genie to optimize for beauty, show beautiful or ugly places, and reading code manually to notice beauty and ugliness.

**Comments:** Commenters offer mixed reactions: one reports success using Beck’s criteria as a Claude Code prompt to find and beautify ugly code, while others emphasize simplicity, removal, and the difficulty of understanding LLM-written code. Some are skeptical of Beck and “modern software practices,” while others discuss practice versus theory, test suites, and whether good tests imply maintainable code. Several note that fixing ugly code can be satisfying and that reading all the code is an impractical but telling suggestion.

## 29. [Great Stalacpipe Organ](https://news.ycombinator.com/item?id=50950128) (↑93, 💬22)
**Article:** The Great Stalacpipe Organ is an electrically actuated lithophone in Luray Caverns, Virginia, often described as the world’s largest instrument. Built by Leland W. Sprinkle from 1956 to 1959, it uses a custom console and solenoid-actuated rubber mallets to strike tuned stalactites distributed through the cavern. The article covers its history, construction, recordings, and maintenance issues caused by cavern humidity.

**Comments:** Visitors praise the caverns, acoustics, and experience, and note that the organ still operates but with fewer notes and that mounting brackets remain for possible restoration. Commenters share archival recordings and mention that many paper rolls were reportedly lost in a fire. A physicist/composer highlights the irreversible subtractive tuning, inharmonic partials, and spatial composition, while others digress into debating the best U.S. highway and winter driving on Route 550.

## 30. [Was It Picasso's Work? Is It Yours?](https://news.ycombinator.com/item?id=50945998) (↑51, 💬25)
**Article:** The article content was unavailable. No article summary can be provided.

**Comments:** Commenters debate whether losing mental arithmetic and slide-rule intuition has slowed engineering, using the SR-71 versus modern supersonic startups as an example, while others attribute the difference to bureaucracy, regulation, safety standards, and Cold War funding. Several cite innumeracy examples such as the Bloomberg $500 million claim and water-use unit errors. The thread also discusses authorship and AI: Picasso, Sherrie Levine’s “After Walker Evans,” Nolan and Koons, and whether selecting or arranging AI-generated work counts as creativity or editing.

---
_Generated 2026-12-20 16:04 MDT_

---

## Recent Digests

- [Dec 20](./archives/2026/dec/hn-digest-2026-12-20.md)
- [Dec 19](./archives/2026/dec/hn-digest-2026-12-19.md)
- [Dec 18](./archives/2026/dec/hn-digest-2026-12-18.md)
- [Dec 17](./archives/2026/dec/hn-digest-2026-12-17.md)
- [Dec 16](./archives/2026/dec/hn-digest-2026-12-16.md)
- [Dec 15](./archives/2026/dec/hn-digest-2026-12-15.md)
- [Dec 14](./archives/2026/dec/hn-digest-2026-12-14.md)

[Full archive](./archives/) (222 issues)

_If you want more, explore the [archive folder](./archives/)._
