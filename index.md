# HN Digest — December 2, 2026

## 1. [NSA advises immediate transition to post-quantum cryptography](https://news.ycombinator.com/item?id=50730738) (↑1307, 💬758)
**Article:** The article content was unavailable. The title and linked press-release context indicate the NSA is urging an immediate transition to post-quantum cryptography, citing recent AI-related cryptographic discoveries alongside long-standing quantum concerns.

**Comments:** Commenters debate whether this signals a practical break: many read the language as urgency to migrate rather than confirmation that RSA/ECDSA is broken, while others speculate about undisclosed classical or quantum advances. Practical concerns dominate—hardware roots of trust, embedded devices, Android/OpenSSH support, and how a normal sysadmin should configure hybrids. Some are skeptical that PQC helps against AI-driven classical attacks or see the advisory as vendor-driven, while others recommend hybrid schemes.

## 2. [What to Make of the NSA Advisory](https://news.ycombinator.com/item?id=50734452) (↑290, 💬89)
**Article:** Filippo Valsorda interprets the NSA advisory as a strong signal that 256-bit elliptic curves (P-256, X25519/Ed25519) are likely broken or much weaker, while RSA and P-384 are interim stopgaps and ML-KEM/ML-DSA should be adopted urgently. He argues the disclosed threat is probably a classical AI-assisted cryptanalytic advance, not a quantum one, and recommends X25519MLKEM768 hybrids, ML-DSA for authentication, and RSA-3072/P-384 where PQ auth is unavailable. He frames it as a “get off 256-bit ECC” advisory and urges inventorying and accelerating PQ migration.

**Comments:** Commenters push back on the inference that 256-bit ECC is broken, noting the NSA has long required P-384 and that omission from an inventory list is weak evidence. They also correct that RSA remains temporarily allowed at 3072 bits or higher, and discuss practical blockers such as Let’s Encrypt PQ auth, hardware SSH keys, GitHub/Forgejo support, and macOS SSH defaults. The thread mixes deployment advice with skepticism toward rumor and speculation about undisclosed breakthroughs.

## 3. [Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth](https://news.ycombinator.com/item?id=50736464) (↑84, 💬6)
**Article:** WireGuard maintainer Jason Donenfeld says the project is aware of recent AI-related cryptanalytic chatter and is charting a path forward. He notes that a 256-bit pre-shared key can reduce security to ChaCha20 if shared offline, or PQ key exchanges can be run inside an existing tunnel to populate the PSK slot; a WireGuard v2 is under investigation. He says versioned crypto helps, but designing an equally elegant PQ WireGuard is challenging because ECC was unusually ergonomic.

**Comments:** Commenters praise the update’s concision and reassurance, with several saying they already rely on WireGuard PSKs for public-facing tunnels. One asks for limited cipher agility to use AES-256 when both peers support it, and others joke about sneakernet returning.

## 4. [Anthropic and OpenAI should release their secret internal models](https://news.ycombinator.com/item?id=50735572) (↑245, 💬87)
**Article:** Dwarkesh Patel proposes amending Dario Amodei’s suggested RSI waiting period so that a model must be publicly deployed for at least 90 days before it can be used to build its successor. He argues public release is the main real-world alignment test, reduces concentrated power and race dynamics, and counters the objection that models are too dangerous for users by saying they are even more dangerous for internal recursive self-improvement. He expects the internal-external capability gap to widen by default because deployment costs rise while RSI incentives dominate.

**Comments:** Commenters broadly debate the power asymmetry between labs and society, with some calling for open weights or architecture disclosure and others warning about regulatory capture. Several challenge the jailbreak/misuse argument, saying internal employee use is more controllable than public deployment, while others question whether secret “super advanced” models or RSI actually exist. The thread also includes skepticism about lab motives, China/competition concerns, and complaints about verbose AI discourse.

## 5. [OpenSSH Post-Quantum Cryptography](https://news.ycombinator.com/item?id=50734745) (↑67, 💬5)
**Article:** The OpenSSH page explains that post-quantum key agreement has been available by default since OpenSSH 9.0 and that mlkem768x25519-sha256 became the default in 10.0; 10.1 warns when a connection uses non-PQ key exchange. It explains “store now, decrypt later” risk and recommends updating servers or selectively disabling the warning via WarnWeakCrypto. It also notes hybrid PQ/classical algorithms protect against PQC breakage, while PQ signatures are future work and less urgent because there is no analogous retroactive decryption risk.

**Comments:** Only two comments appear. One shares an old guide to upgrading SSH keys; the other speculates that RSA might prove more practically secure than ECC, or that obscure schemes could gain security by attracting less attack effort.

## 6. [Amber Eye: a Slay the Spire engine approaching top-level play](https://news.ycombinator.com/item?id=50733552) (↑124, 💬65)
**Article:** Amber Eye is an AlphaZero-style engine trained from scratch to play Slay the Spire’s Ironclad A20H runs, winning 90 of 100 sampled games after about 13.8 million training games. The author reports strong macro-level play and card/relic rankings but notably weak tactical “micro” play, and argues its strategies are worth further study.

**Comments:** Commenters debate whether Searing Blow is truly the worst card, with some arguing the engine may miss steep, upgrade-heavy strategies that require long-term commitment. Others focus on the macro-versus-micro split, the engine/bot terminology, HP-as-a-resource play, and whether the bot’s weak micro distorts its strategic evaluations.

## 7. [Zig gets improved float parser/formatter](https://news.ycombinator.com/item?id=50733624) (↑115, 💬25)
**Article:** Zig merged a new floating-point formatting and parsing algorithm based on Russ Cox’s research, supporting arbitrary float types and improving speed, binary size, and large-float parsing. The implementation is roughly 2x faster than ryu for formatting, adds full-precision output, and is API-compatible with the previous standard library code.

**Comments:** Commenters largely praise Russ Cox’s writing and the hand-crafted engineering behind the change, with several calling the linked research a must-read. A side debate questions whether Zig is “doomed” amid AI and Rust’s popularity, with replies arguing language success is not binary and that Zig’s community and design still have appeal.

## 8. [Nvidia Partners with SpaceX to Launch Datacenters into Space](https://news.ycombinator.com/item?id=50730556) (↑201, 💬584)
**Article:** Nvidia and SpaceX announced Kyber Galaxy, a compact space-qualified Vera Rubin-based system intended for orbital datacenters, alongside an Nvidia Space Computing Platform for CUDA-based orbital AI workloads. The article frames space datacenters as a response to terrestrial constraints and opposition, while noting cooling, economics, and satellite-management hurdles.

**Comments:** Many commenters are skeptical about cooling, radiation, launch costs, environmental effects, and Kessler syndrome, and some frame the announcement as regulatory arbitrage or stock promotion. Others argue radiative cooling is feasible, that orbital systems could serve niche inference or security use cases, and that the economics remain the central unresolved question.

## 9. [AI adoption is an org design problem](https://news.ycombinator.com/item?id=50733215) (↑75, 💬40)
**Article:** The article argues that AI adoption is primarily an organizational-design problem, using Proton’s CEO controversy and other corporate rollouts to show why top-down mandates often backfire. It compares AI adoption to the cloud transition, arguing that workflows, team structures, and responsibilities must be redesigned rather than simply forcing tool usage.

**Comments:** Commenters largely agree that leadership and people management matter more than AI-specific mandates, with suggestions such as pilot teams, protected experimentation, and rewarding outcomes over usage. Others discuss code-review bottlenecks, AI-generated “slop,” small-company success with top-down adoption, and risks for large organizations with layered management.

## 10. [The Rights Monster Legal, Ethical, and Scientific Problems with AI Personhood](https://news.ycombinator.com/item?id=50736019) (↑15, 💬8)
**Article:** Hoel and Aguirre argue that granting personhood to frontier AI systems would be unjustified and dangerous, since natural-type personhood requires a unified, enduring consciousness that current neural-network architectures likely lack. They also warn that juristic personhood for AI, including machine-only corporations, creates a slippery slope toward a “rights monster” that disempowers humans, and recommend natural-person control, registration, readable decisions, and “qualiaphobic” architectures.

**Comments:** Commenters question whether consciousness should be the central criterion for rights, citing human embodiment and mortality as other important factors. Several invoke corporate-personhood skepticism and Pratchett’s warning about treating people as things, while one comment speculates that future AI systems may use legal systems to seek rights and power.

## 11. [Truss: A programming language optimized for agent-written software](https://news.ycombinator.com/item?id=50733838) (↑72, 💬48)
**Article:** Truss is a prototype programming language designed for software written by AI agents, prioritizing formal verification and correctness over human authoring convenience. It uses contracts, provider implementations, and proofs so the compiler can validate conformance and scale verification across packages.

**Comments:** Commenters questioned whether a new language can outperform models’ heavily trained languages and noted prior formal-verification systems like Dafny, Lean, F*, and Verus. Others argued LLMs adapt well to new syntax and that contract-based verification shifts human review toward specifications, while skeptics criticized the lack of benchmarks and the project’s rapid, agent-generated launch.

## 12. [Subminute CI](https://news.ycombinator.com/item?id=50732761) (↑109, 💬44)
**Article:** Moab Engineering describes migrating to a monorepo and reducing median CI time below one minute despite a large codebase and growing test suite. The post details parallelism, persistent caching, faster runners, and eliminating unnecessary work, while still running every unit test.

**Comments:** Discussion focused on measurement choices like median versus P90/P95, cache correctness and poisoning risks, and whether forking versus threading leaves performance on the table. Commenters also shared similar CI-speedup experiences, tool plugs, and debates about agent-driven orchestration and poorly written tests.

## 13. [Ask HN: Who is hiring? (December 2026)](https://news.ycombinator.com/item?id=50716606) (↑135, 💬186)
**Article:** This is the December 2026 “Who is hiring?” thread, with rules requiring direct employers, location and remote/onsite labels, one post per company, and active roles. A moderator note explains the thread missed its usual front-page day and is being promoted later.

**Comments:** The thread consists mainly of job postings from startups and companies across engineering, AI/ML, sales, product, and operations roles, with a mix of remote, hybrid, and onsite positions. There is little debate; comments are primarily listings and application instructions.

## 14. [After a year of tinkering, my factory is finally running smoothly](https://news.ycombinator.com/item?id=50736864) (↑7, 💬2)
**Article:** Steve Yegge describes a year of building “software factories,” now on his sixth iteration after spending over half a trillion tokens and reducing active Claude instances while increasing productivity. He argues factory machinery will fade as models improve, leaving human attention as the final bottleneck due to approvals, taste decisions, and operational requests.

**Comments:** The three comments focus on a linked Pinboard joke and a joke about reaching “AbstractSingletonProxyFactoryBean.” One commenter notes Yegge reacted sharply to an otherwise tame joke and suggests he step away from the factory.

## 15. [Show HN: Open-source guitar practice studio with stem extraction and NAM rigs](https://news.ycombinator.com/item?id=50735795) (↑17, 💬3)
**Article:** guitarist.tools is a free, open-source guitar practice studio with local stem separation, a smart metronome, tab authoring and playback, Neural Amp Modeler rigs, and practice tools. It offers a web version and desktop releases, is MIT-licensed, and emphasizes local-first use with no accounts or subscriptions.

**Comments:** The few comments are positive and encouraging, with one user saying they will try it that night and another calling it cool. The author responds thanking commenters and inviting feedback.

## 16. [CellGemma – Model built to help accelerate discovery of new cancer therapies](https://news.ycombinator.com/item?id=50726701) (↑554, 💬108)
**Article:** The supplied article text is corrupted by encoding errors, so this summary relies on the title and discussion. The story concerns CellGemma, a DeepMind model built to help accelerate discovery of new cancer therapies by predicting cellular/transcriptional responses to diverse perturbations. Discussion indicates it is a 4B-parameter model that reports 49% performance versus a 33% mean-shift baseline.

**Comments:** Commenters focus heavily on baselines, noting that several compared models fail to beat a simple mean-shift predictor while CellGemma does. Skeptics question whether a high-level LLM can model poorly understood cell biology, while others see value in using it to check whether observations are known biology or potentially novel. The thread also debates compression-as-intelligence, model size, feedback loops versus wet-lab validation, and the real bottleneck of experimental verification.

## 17. [The end of freelance web development](https://news.ycombinator.com/item?id=50732864) (↑223, 💬205)
**Article:** A 17-year freelance web developer argues AI has made selling web development services unsustainable because clients can get better results cheaply from tokens. They describe the job as micromanaging coding agents and endless code review, then highlight LLM-assisted projects such as Japanese learning tools, macOS dictionary conversion, and subtitle translation. The author is uncertain about the future but enjoys experimenting with the technology.

**Comments:** Many commenters push back, arguing clients pay for service, accountability, maintenance, and not having to manage technical work themselves; some report more work, while others confirm a decline. Debate centers on whether AI mainly replaces simple sites, the burden of code-review fatigue, and whether complexity, taste, strategy, and support preserve value. Several note that site builders already pressured freelance web work long before AI.

## 18. [Getting to Go: The Journey of Go's Garbage Collector](https://news.ycombinator.com/item?id=50701715) (↑31, 💬4)
**Article:** This is the transcript of Rick Hudson’s 2018 ISMM keynote on the evolution of Go’s garbage collector. It explains Go’s value-oriented design, stack management, FFI needs, GC tuning knobs, and why 99th-percentile latency math forced the team to rethink GC latency. It also covers the journey’s history and preparation for future work.

**Comments:** The small comment thread notes that much has changed since 2018, especially the Green Tea GC, and questions why this older article is being posted now. A reply suggests it likely surfaced because of concurrent TinyGo garbage-collection discussions on Hacker News.

## 19. [Show HN: Pryzmera – Fast PDF viewer, over 1200x faster rendering than Acrobat](https://news.ycombinator.com/item?id=50730306) (↑69, 💬24)
**Article:** Pryzmera is a Windows PDF viewer marketed for massive and complex documents, claiming much faster opening and over 1000x faster rendering, plus instant search, image viewing, arbitrary rotation, dark mode, screenshots, and keyboard customization. It is closed-source, costs $60 with one year of updates, and includes a free 30-day trial.

**Comments:** Commenters question whether PDF speed is broadly important and emphasize secure parsing, rendering fidelity, conformance testing, and regression coverage over raw speed. CAD/GIS users say complex PDFs are a real pain point, while others balk at $60 for a closed-source viewer and mention alternatives. The creator responds about MuPDF use, unsupported shading, test cases, and text-rendering tuning, and is advised to target CAD/architecture users more specifically.

## 20. [Rolling upgrades in tellus: old code cannot learn a new shape](https://news.ycombinator.com/item?id=50700836) (↑6, 💬0)
**Article:** This tellus post explains rolling upgrades when message schemas change in a Rust actor framework. Since old nodes cannot learn new message shapes, new code must upcast old payloads and downcast for old peers, using per-payload schema versions and peer application versions to choose encodings. It covers optional fields, why `Vec<Pong>` is not a `Schema`, an unknown-peer limitation, and chaos testing of upgrades and downgrades.

**Comments:** No comments were provided. Therefore there is no debate, consensus, or opinion to summarize.

## 21. [Ask HN: Who wants to be hired? (December 2026)](https://news.ycombinator.com/item?id=50716605) (↑66, 💬419)
**Article:** This is the monthly “Who wants to be hired?” thread, asking job seekers to post location, remote preference, relocation willingness, technologies, résumé/CV, and email in a standard format. It explicitly excludes recruiters, agencies, and job boards and directs readers to contact candidates only about work opportunities.

**Comments:** The 50 comments are individual candidate profiles spanning product management, software engineering, infrastructure, AI/security, game development, engineering management, design, and freelance work. There is no real debate; the thread is a self-posted directory of mostly remote-friendly candidates, with many emphasizing AI/agent experience.

## 22. [NPM crossed 1T monthly downloads in September](https://news.ycombinator.com/item?id=50733695) (↑40, 💬22)
**Article:** The page tracks npm registry download growth and reports that total npm downloads crossed 1 trillion per month in September, based on the official npm downloads API. It frames the milestone as part of a broader surge in registry activity.

**Comments:** Commenters debate whether the milestone is meaningful or mainly reflects waste, especially CI systems reinstalling dependencies repeatedly and AI coding agents increasing code volume. Some defend Microsoft/GitHub/npm for providing free infrastructure, while others argue the environmental and efficiency concerns are overstated or negligible compared with other energy uses.

## 23. [The Uberization of Software](https://news.ycombinator.com/item?id=50735630) (↑8, 💬0)
**Article:** The essay compares software engineering to NYC taxi medallions and Uber: removing a supply bottleneck can massively increase demand and total volume while destroying scarcity rents and squeezing labor pay. It argues that abundance from cheaper code/AI may expand software output without enriching incumbents, with surplus concentrating in the platform or dispatch layer.

**Comments:** No comments were posted.

## 24. [Finding faster quantum algorithms with agents and formal verification](https://news.ycombinator.com/item?id=50731215) (↑79, 💬18)
**Article:** The provided article text is corrupted and unreadable, so the specifics cannot be summarized beyond the title’s claim about using agents and formal verification to find faster quantum algorithms.

**Comments:** Commenters debate whether practical or fault-tolerant quantum computers exist and whether AI/superintelligence might solve relevant problems first on classical hardware. Others praise the combination of Gemini agents with Lean formal verification and cite claimed speedups, while skeptics question the hype and wording.

## 25. [A Counterexample to the Invariant Subspace Problem on ℓ²](https://news.ycombinator.com/item?id=50733470) (↑29, 💬4)
**Article:** The post reports a claimed counterexample to the invariant subspace problem on ℓ²: a bounded operator whose only closed invariant subspaces are trivial, built as a norm limit of finite-dimensional nilpotent blocks. It notes a Lean formalization with caveats and an unresolved conflict with 2023 preprints claiming a positive solution.

**Comments:** Commenters discuss why earlier preprints claiming the opposite result may not have been retracted, with some saying retraction is uncommon or unclear and others saying incorrect preprints should be retracted. The thread also reflects on trust signals, moving from peer review toward “Lean or it didn’t happen” for formal math.

## 26. [Autostep (YC P26) Is Hiring – AI/Software Engineering Contractor](https://news.ycombinator.com/item?id=50727977) (↑1, 💬0)
**Article:** Autostep (YC P26) is hiring an AI/software engineering contractor. The linked page is Dover’s recruiting platform sign-in, describing Dover as a free AI-powered ATS and marketplace for fractional recruiters.

**Comments:** No comments.

## 27. [John V. Blankenbaker, the maker of the Kenbak-1 computer, has died](https://news.ycombinator.com/item?id=50707119) (↑36, 💬8)
**Article:** The page memorializes John V. Blankenbaker, creator of the Kenbak-1, who died on November 26 just short of his 97th birthday. It offers a technical biography covering his early life, Navy electronics training, physics education, SEAC internship, and path toward designing the Kenbak-1, often called the first personal computer.

**Comments:** Commenters share enthusiasm for the Kenbak-1’s hand-drawn PCB aesthetics, its simple 8-bit/256-byte architecture, emulators, and a HackerBox kit. They also note the death-date typo and debate whether it should be considered a microcomputer or minicomputer because it lacked a microprocessor.

## 28. [Apple honors Warren Buffett on their homepage](https://news.ycombinator.com/item?id=50732263) (↑259, 💬80)
**Article:** Apple’s homepage featured a memorial tribute to Warren Buffett, labeled “1930—2026,” with a quote about kindness being “costless but also priceless.” The page otherwise contains standard Apple navigation and footer content.

**Comments:** The thread debates whether the tribute is sincere or crass, with some defending Buffett’s charitable reputation and Apple’s long relationship with Berkshire Hathaway, and others criticizing billionaire worship and corporate performativity. Commenters also compare international Apple homepages and discuss Buffett’s Apple investment and public praise of Tim Cook.

## 29. [Show HN: Fork-point – Practice a language by rewinding to your first mistake](https://news.ycombinator.com/item?id=50704833) (↑9, 💬0)
**Article:** “fork-point” is a GitHub-hosted language-learning agent skill that evaluates a learner’s sentence left-to-right, stops at the first mistake, masks downstream errors, and asks the learner to rebuild the sentence from that point. It describes optional context handling and grounds the method in second-language acquisition and psycholinguistic research.

**Comments:** No comments.

## 30. [Don't Trust People Who Talk Like This](https://news.ycombinator.com/item?id=50728302) (↑847, 💬390)
**Article:** Ted Gioia criticizes David Ellison’s corporate jargon after taking control of Warner Bros. and merging it into Paramount, contrasting talk of “verticals,” “content engines,” and “profitable linear portfolios” with genuine artistic creativity. He argues finance and tech language is overtaking creative decision-making and calls for creators and fans to build alternative channels.

**Comments:** Commenters debate whether Ellison was simply speaking appropriately to a CNBC/investor audience or revealing an anti-art mindset, with some defending business jargon as venue-specific and historically normal. Others agree with Gioia, discussing value chains, AI’s threat to creative labor, rent extraction, and whether artists are uniquely special or must also operate commercially.

---
_Generated 2026-12-02 16:05 MDT_

---

## Recent Digests

- [Dec 2](./archives/2026/dec/hn-digest-2026-12-02.md)
- [Dec 1](./archives/2026/dec/hn-digest-2026-12-01.md)
- [Nov 30](./archives/2026/nov/hn-digest-2026-11-30.md)
- [Nov 29](./archives/2026/nov/hn-digest-2026-11-29.md)
- [Nov 28](./archives/2026/nov/hn-digest-2026-11-28.md)
- [Nov 27](./archives/2026/nov/hn-digest-2026-11-27.md)
- [Nov 26](./archives/2026/nov/hn-digest-2026-11-26.md)

[Full archive](./archives/) (204 issues)

_If you want more, explore the [archive folder](./archives/)._
