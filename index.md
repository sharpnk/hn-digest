# HN Digest — December 18, 2026

## 1. [Anna's Archive Torrent Swarm Triage](https://news.ycombinator.com/item?id=50955002) (↑646, 💬207)
**Article:** ATor is a live dashboard for the Anna's Archive torrent swarm that classifies torrents as dead, critical, endangered, or healthy by seeder count and offers a seed generator, magnet/CSV export, and reproducible JSON updates via a scraper. It aims to help volunteers identify which torrents most need seeding based on available disk space.

**Comments:** Commenters debated whether "dead" is misleading because unseeded torrents may be partially available and file-based collections can still be usable or later revived, while others urged seeding, shared seedbox/VPS tips, and proposed alternative P2P storage designs. Some raised concerns about hosting the project on GitHub, legality/piracy, and Anna's Archive's quality control, while many praised the preservation effort.

## 2. [Redis Confirms GitHub Breach: Hijacked Accounts Hit Signing Key](https://news.ycombinator.com/item?id=50957204) (↑62, 💬13)
**Article:** Redis confirmed that attackers compromised a third-party test-results service, stole GitHub tokens for two engineers, and pushed secret-dumping CI workflows into nine public repositories, reaching an environment holding the APT signing key. Redis says 26 customer databases had backups copied and 8.4 MB exfiltrated, rotated its signing keys, disabled Actions, and found no evidence of tampered releases.

**Comments:** Commenters focused on CI/CD as a high-privilege secret exposure point and proposed hardware-backed keys, workload identity federation, human approvals, one-time deploy tokens, and separating code-change, deploy, and manifest-push permissions. Several noted this was the third major CI-secrets incident that month and questioned whether AI-generated bloat or underappreciated basic separation-of-duties caused the pattern.

## 3. [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B) (chonk.cpp)](https://news.ycombinator.com/item?id=50956530) (↑103, 💬34)
**Article:** chonk.cpp runs Mistral 5 Nano (95B) on one RTX 3090 at 107.9 tok/s using a CUDA MoE hot-expert cache, async PCIe prefetch, compact quantization, and MTP-2 rollback, with reported large prefill and decode gains over stock llama.cpp. The README documents quantization choices, benchmark conditions, memory usage, output-quality checks, and patches for upstream llama.cpp.

**Comments:** Commenters were impressed by running a large model on consumer hardware but debated whether tok/s headlines are gameable without quantization, context, and quality details; some cited Goodhart's law and compared other models such as Qwen on 24 GB GPUs. Others asked about eGPUs, Strix Halo, Linux, and break-even economics, while the author clarified the benchmark setup, KLD/perplexity results, and prefetching gains.

## 4. [New versions of CockroachDB are going to be closed source](https://news.ycombinator.com/item?id=50957123) (↑69, 💬55)
**Article:** Cockroach Labs announced that new CockroachDB and Pebble source code will be developed privately and no longer published, while the existing public repos remain as frozen snapshots and the license is unchanged. The company cites AI-enabled vulnerability discovery and IP reproduction as security and legal risks, saying it will still maintain some open-source Go libraries and upstream contributions.

**Comments:** Most commenters criticized the move as a business-driven rug pull and rejected the security-through-obscurity rationale, noting AI can also analyze binaries and that attackers are not the only ones who benefit from source access. Others discussed prior license changes and forks such as Oxide's, predicted community forks or benefits to competitors like Yugabyte, and debated whether open-source business models and VC funding make such closures inevitable.

## 5. [Swarmholler: Search Anna's Archive and other book and paper catalogs offline](https://news.ycombinator.com/item?id=50954980) (↑137, 💬7)
**Article:** Swarmholler is a local search engine that builds SQLite FTS5 indexes from Anna's Archive and other book/paper catalog dumps for offline searching, and can resolve a selected file to its containing torrent and fetch only needed pieces while checking hashes. It can also look up open-access PDFs by DOI via OpenAlex and supports adding LibGen, Sci-Hub, arXiv, and other indexes.

**Comments:** Commenters asked how overlapping collections are ranked or deduplicated and whether metadata alone can be legally hosted online, while others discussed Anna's Archive's extensive ID-mapping data and the difficulty of choosing the best scan/edition across shadow libraries. The thread also framed the project as part of digital preservation and long-term access to knowledge, with several lamenting the archive's disruption and hoping for community-driven alternatives.

## 6. [GPT‑Live‑1.2 with full-duplex video](https://news.ycombinator.com/item?id=50953208) (↑344, 💬155)
**Article:** OpenAI released GPT-Live-1.2, a voice model with native full-duplex video that can listen, speak, and see simultaneously, plus live video and screen sharing on iOS/Android and API access. It becomes the default voice model for Plus/Pro/Business/Enterprise, adds new voices and languages, and reports stronger video and voice benchmark results. OpenAI highlights uses such as step-by-step troubleshooting, translation, learning, and audio-visual agents.

**Comments:** Commenters were excited about uses like gaming companions, language tutoring, robotics, and smart glasses, with some describing working prototypes. Others debated the meaning of “full-duplex video,” expecting real-time video generation or an avatar rather than camera input, and criticized the demos as banal or potentially unsafe when AI is confidently wrong. Several said Gemini/Copilot already offered similar live video, questioned product strategy and FPS/latency, and reported mixed quality versus earlier voice models.

## 7. [Gemini Helium](https://news.ycombinator.com/item?id=50953587) (↑501, 💬427)
**Article:** Google DeepMind introduced Gemini Helium, a faster, cheaper model for high-volume workloads, parallel subagents, coding, and multi-step tasks. Google says it matches Gemini Hydrogen’s top intelligence score at default thinking while using over 40% fewer output tokens, with lower latency and cost, and prices it at $1.50/$7.50 per million input/output tokens with a 1M context window. It is available in the Gemini API, AI Studio, Antigravity, Gemini for business, the Gemini app, and AI Mode in Search.

**Comments:** Most discussion focused on Google’s element-based naming, with users saying the model lineup is confusing and dilutes the Gemini brand. Commenters debated whether Helium is well-positioned versus Neon, Sonnet, and cheaper open models, and some reported it auto-replaced Hydrogen in the Gemini app with worse results or higher quota use. Others praised Google’s release pace and value, shared benchmark/eval links, and questioned the practical niche given cheaper alternatives.

## 8. [Muse Glimmer 30B](https://news.ycombinator.com/item?id=50957517) (↑11, 💬1)
**Article:** Meta’s Muse Glimmer 1.5 is a 30B dense multimodal open-weight model under Apache 2.0, aimed at local agentic and coding work on supported GPUs and Macs. It emphasizes reliable tool calling, persistent state, self-managed memory, screen/document reading, and local deployment with quantization, vLLM, llama.cpp, and ExecuTorch support. The page includes benchmarks against Muse Glimmer 1.0, Inkling 2 Mini, and Qwen models.

**Comments:** The only comment notes that the submitted link points to the model family rather than the 1.5 announcement and provides the direct Muse Glimmer 1.5 blog link. There is no substantive discussion in the thread.

## 9. [Run Gemma 4 faster on desktop with new LiteRT accelerators](https://news.ycombinator.com/item?id=50952346) (↑135, 💬34)
**Article:** Google AI Edge’s LiteRT runtime added optimized desktop accelerator backends for Gemma 4: NVIDIA TensorRT RTX, Apple Core AI on the Neural Engine, and Intel OpenVINO on NPU. Google reports up to 1.6x faster inference and lower energy use, with benchmarks for long-context and summarization workloads across RTX GPUs, Macs, and Intel Core Ultra systems. The backends are exposed through LiteRT’s portable API for offline, low-latency on-device inference.

**Comments:** Commenters praised the energy savings and argued that smaller Gemma models are underappreciated outside coding-centric use cases. Several asked when Gemma 5 will arrive and noted Google is late to Apple Neural Engine acceleration, while others discussed fine-tuning, data extraction, prose quality, and local deployment versus cloud models. Some questioned relevance or hardware support, and a few shared anecdotes about Gemma 4 being useful for non-coding tasks.

## 10. [British tax agency was hacked and never told 8.5M people their data was stolen](https://news.ycombinator.com/item?id=50955223) (↑248, 💬55)
**Article:** HMRC knew about an easily exploitable Oracle WebLogic vulnerability, CVE-2017-10271, but judged the risk acceptable because it planned to migrate away from the server. Hackers later exploited it to steal names, addresses, and call dates/times for 8.5 million people, and HMRC did not detect the intrusion; the NCSC alerted the agency in 2024. The ICO reprimanded HMRC, which accepted the findings but has not notified affected individuals, saying the data posed low risk and no accounts were accessed.

**Comments:** Commenters strongly criticized HMRC’s “low sensitivity” judgment, arguing the metadata is useful for impersonation scams and that withholding notification is patronizing and naive. Many called for individual accountability, stronger penalties, credit freezes/CIFAS protective registration, and assumed all personal data is already compromised. Others criticized HMRC’s IT management, outsourcing/IR35 arrangements, and public-sector accountability, while some asked for the full ICO reprimand and discussed dogfooding government systems.

## 11. [The Future of Libjpeg-Turbo](https://news.ycombinator.com/item?id=50951802) (↑209, 💬101)
**Article:** The libjpeg-turbo maintainer (D. Richard Hipp-style solo maintainer, "DRC") warns that AI-driven bug reporting has increased report volume ~10x, with most findings being pedantic edge cases unlikely to affect real applications, and has forced him to shut down public PR and security advisory access due to spam. He reports being 300 hours in unpaid deficit over six months, argues he cannot use LLM-generated code due to unclear licensing provenance and copyright concerns, and notes that AI has also eroded paid upstream feature development as companies prefer downstream AI-generated forks. The project is now feature-frozen until at least 2028, and he asks whether industry will accept a frozen library or fund it.

**Comments:** Commenters largely agree the situation is dire and sketch a future of "one-way open source" — vetted, paid, or closed contribution models (like SQLite's), with some noting the libtiff project faces identical problems. A significant debate arises over accountability: some cite specific GitHub issues to accuse the maintainer of ego and overreaction, while others defend him and point to the asymmetry of effort between AI-driven report filing and human triage. Recurring themes include asking AI companies to fund maintainers or donate tokens, requiring reproducers/ASan traces, porting C decoders to memory-safe languages as the long-term fix, and skepticism about whether enterprise bureaucracy can even donate money vs. buy support contracts.

## 12. [Luigi Mangione sentenced to 35 years in prison for killing health insurance CEO](https://news.ycombinator.com/item?id=50957554) (↑40, 💬0)
**Article:** No article content was available for this story.

**Comments:** No comments were provided for this story.

## 13. [I Love APL and Tacit Programming [video]](https://news.ycombinator.com/item?id=50903730) (↑18, 💬5)
**Article:** A YouTube video arguing in favor of APL and tacit (point-free) programming; only the video page boilerplate is available, with no substantive article text.

**Comments:** A commenter asks for pros and cons, and replies cite special characters as a downside (with note of a reserved-word variant) while praising the array-oriented paradigm for GPU/HPC work and prototyping. One detailed reply explains that APL originated as a whiteboard notation for thinking about data shape and transformation (Iverson's "Notation as a Tool of Thought"), making it well suited to ad-hoc data manipulation and exploratory prototyping rather than shipping production code. Another commenter draws a parallel to PHP's everything-is-an-array style and laments underappreciated list-comprehension and type-oriented approaches.

## 14. [The Issue with Nvidia No One Is Talking About](https://news.ycombinator.com/item?id=50957659) (↑8, 💬2)
**Article:** Law professor and MeidasTouch founder Ben Meiselas argues in an opinion piece that NVIDIA could face bankruptcy over securities liability stemming from allegedly undisclosed material facts about CEO Jensen Huang's relationship with Alice Huang, a former executive of customer Megaspeed whom U.S. officials reportedly suspect of being a Chinese intelligence asset. He argues a securities class action filed Nov. 9 and a derivative suit could produce a damages model near $3 trillion based on a ~47.5% stock decline from October to December, and that the board should be consulting bankruptcy counsel given limited D&O coverage (~$900-950M Side A, lacking company-side securities coverage). He also contends the board was pressured by the Trump administration into reinstating Huang, and notes Trump's shifting statements about who was responsible.

**Comments:** One commenter disputes the causality, arguing the ~18% QQQ drop and tech selloff reflect post-election concerns about datacenter economics, congestion in Congress, and doubts that hyperscaler AI capex can pay off (requiring roughly $8.5T in AI revenue in three years) — calling blame on the spy scandal alone "willful ignorance." A second commenter makes a wry joke about the "no one is talking about" framing, suggesting the piece was partly written by an NVIDIA chip.

## 15. [Anthropic's Rattle Language](https://news.ycombinator.com/item?id=50953345) (↑466, 💬323)
**Article:** Anthropic released Rattle, a research-preview, Rust-like dependently-typed language and compiler aimed at end-to-end formal verification of programs down to x86 machine bytes, with contracts expressed in its AnTT dependent type theory proof assistant. Stated goals include 10x faster debug builds than Rust, sub-100ms incremental builds, and a fully verified self-hosted O3 backend; demos include a verified compiler, a verified zlib reportedly ~1.5x faster than libdeflate, a verified ray tracer, and an executable formal x86 model that boots Linux. The README explicitly warns it is unmaintained, not accepting contributions, not security audited, and not suitable for production, and it notes the frontend from surface language to MIR remains trusted.

**Comments:** Many commenters announced their own overlapping language projects (Cinch, Naut, Hale, Brass, Chelis, Rue, Nimony-based DSLs), while others asked whether 10x build targets hold with proofs involved and criticized the README for not articulating its verification assumptions clearly. Skeptics questioned whether LLM-designed languages are coherent or merely "good enough," argued formal verification is a bet against model progress, noted the suspicious absence of actual dependent types in the guide, and worried about vendors building languages for agents rather than humans. Others were enthusiastic, envisioning spec-driven development where agents produce proven-correct, fast code, though several raised trust concerns about Anthropic (including a commenter accusing it of acting in bad faith toward the Rust ecosystem), and a few noted it resembles Hoare logic/RefinedRust/CompCert combinations.

## 16. [NoModem – LTE on a $5 ESP32-S3: no modem chip, no SIM card](https://news.ycombinator.com/item?id=50947421) (↑640, 💬168)
**Article:** NoModem is a GitHub project that repurposes an ESP32-S3’s Wi-Fi radio as a software-defined LTE radio, using parts of srsRAN for the LTE stack and a SoftSIM profile instead of a SIM card to obtain IP and TCP/UDP networking. It includes a receive-only cell scanner, self-test, crystal calibration, and examples; the author warns that transmitting on licensed frequencies is lab-only and that scans can reveal location.

**Comments:** Commenters debated legality and practicality: FCC/carrier certification, licensed-spectrum rules, lab-only use, and whether real FDD LTE networks are compatible with the hardware’s frequency range and half-duplex limitations. Security-focused comments warned about air-gapped networks, USB devices, and state-level exfiltration, but others noted USB LTE modems already exist and the capability is not fundamentally new. Many praised it as an impressive hack and possible open-source modem path, while questioning SoftSIM/eSIM/IMEI cloning, packet latency, and the AGPL license.

## 17. [Lies, Damned Lies, and AI Benchmarks](https://news.ycombinator.com/item?id=50948647) (↑432, 💬165)
**Article:** Hamel Husain and Antaripa Saha argue that public AI benchmarks are often unreliable for model selection, citing grader bugs, answer-key cheating, impossible tasks, inconsistent grading, hidden requirements, and variance hidden by averaging. They describe a growing “industrial-benchmark complex” with perverse incentives and recommend reading agent traces and building private evals rather than trusting third-party scores.

**Comments:** Many commenters agreed benchmarks are flawed, “jagged,” contaminated by training, subject to Goodhart’s law, and insufficient for real tasks; several recommended custom evals, trace review, human grading, or SNR analysis. Others pushed back that benchmarks remain useful standardized signals and that homemade benchmarks are also hard and error-prone. Discussion included model anecdotes, benchmark noise examples, questions about benchmark-aware “dieselgate” behavior, and debate over whether human review or private evaluations are practical alternatives.

## 18. [M 7.1 – East of Hokkaido, Japan](https://news.ycombinator.com/item?id=50955630) (↑130, 💬22)
**Article:** The linked page is the USGS earthquake event page for a magnitude 7.1 earthquake east of Hokkaido, Japan, with event details and notification/feed links.

**Comments:** Commenters characterized it as an intraslab strike-slip quake away from population centers, with limited surface shaking and low tsunami risk, calling it a best-case large earthquake for Japan. They noted local timing, reported no Japanese tsunami alert and no U.S. tsunami threat, and discussed JMA intensity versus magnitude and a possible larger follow-up quake. Some confusion arose over a video banner claiming a U.S. tsunami warning, which commenters said was not reflected in official pages or was automatically issued and rescinded.

## 19. [Long Live Anna's Archive](https://news.ycombinator.com/item?id=50951237) (↑1059, 💬286)
**Article:** The essay laments Anna’s Archive’s takedown after creators lost server access and argues anti-piracy enforcement prioritizes protecting AI companies over public access to knowledge. It criticizes Anthropic’s Project Panama book-scanning/destruction and AI training on creators’ work, while saying many creators do not object to human piracy and that books are a luxury for much of the world.

**Comments:** Commenters shared alternatives such as WeLib and Library Genesis, discussed torrents and indexing, and debated whether Anna’s Archive should be romanticized or whether creators actually support piracy. Some argued copyright is a practical tool, disputed claims about Project Panama and Anthropic’s legal settlement, and noted that scanning/destroying purchased books can reflect first-sale/fair-use constraints. Others discussed P2P/IPFS censorship resistance, public libraries, AI-mediated access to knowledge, and whether the archive can be rebuilt.

## 20. [Faster Monte Carlo with Rust's Algebraic Floats](https://news.ycombinator.com/item?id=50920672) (↑9, 💬2)
**Article:** The post explains Rust 1.98’s algebraic float operators, which selectively permit fast-math-style optimizations such as reassociation, FMA contraction, reciprocal multiplication, and zero-sign ignoring. It uses a Monte Carlo/reduction example to show how floats break algebraic laws because of rounding, and how `algebraic_add` can unlock SIMD vectorization and speedups without enabling fast math globally.

**Comments:** One commenter said they planned to apply the technique to a toy language and recalled earlier C++ attempts and per-function pragmas. Another disputed the article’s opening claim, saying major C++ compilers have long supported per-function math compiler options.

## 21. [Ask HN: What is the point of LICENCE in the AI age?](https://news.ycombinator.com/item?id=50954030) (↑100, 💬154)
**Article:** This Ask HN post asks why anyone should still respect software and content licenses when major AI labs are widely assumed to be ingesting human-produced data, code, and art regardless of license terms. The author poses it as a question about both societal norms and legal enforceability. There is no linked article — the post itself is the prompt.

**Comments:** Many commenters argue the premise conflates ideas with expression, noting that training on data isn't infringement per se and that copyright covers specific expression, not knowledge — infringement depends on whether outputs are substantially similar. Several say licenses were already weak in practice (enforcement requires lawyers and money) and that AI merely exposed the problem, while others call for copyright reform, fees or public-domain requirements for commercial models, or warn that "information wants to be free" rhetoric is a reversal for the hacker community. A minority report closing their open-source projects, and a recurring theme is that big companies ignore terms they dislike while small authors bear the cost.

## 22. [Academic Conferences Are Overloaded. Peer Review Is Broken](https://news.ycombinator.com/item?id=50953837) (↑53, 💬40)
**Article:** Rohan Padhye argues that computer science conferences are overloaded because they're asked to simultaneously perform quality gating, mentoring/feedback, credentialing, and talk-slot allocation — and AI-driven submission growth is straining all four. He traces a vicious cycle: more submissions, larger and less-expert program committees, formulaic "number go up" acceptance criteria, anonymous reviewers with weak accountability, near-random accept/reject outcomes (citing a NeurIPS experiment where 57% of accepted papers were rejected by an independent committee), long resubmission treadmills, and talks presenting stale work. His proposed fixes include strict per-author submission caps, publishing all sound research, and separating the functions so each can be optimized individually.

**Comments:** Commenters largely agree the system was already broken before AI — citing citation circles, insider dynamics, unreproducible results, and credential inflation — with several PhD students and academics expressing pessimism about fixing it from within. Suggestions include 2600-style simplicity, swarming or Lean-style formal protocols, pseudonymous or fully open reviews (with concern that unblinding could expose juniors to retaliation from senior figures), and incentive changes tied to funding agencies. A recurring debate concerns how to evaluate candidates (grad students, faculty, tenure) when publications no longer signal quality, alongside sharp disagreement over whether LLM-generated text is inherently bad or just detectable slop.

## 23. [Ask HN: Should HN have its own /meet page?](https://news.ycombinator.com/item?id=50950472) (↑295, 💬130)
**Article:** The creator of meet.hn asks whether Hacker News should add its own /meet page, noting that dang said in September 2024 he was "open to the idea long-term." He argues that with the AI boom, in-person interaction is more valuable than ever for generating and refining ideas, and cites Zapier's co-founders as people who met through a similar site.

**Comments:** The thread is split, with a strong majority in favor of an opt-in, low-friction feature and a vocal minority citing HN's deliberate anti-social friction (no DMs, no reply notifications, no algorithmic feed) as core to its value. Recommended implementations favor the 2600 model — posted city, venue, and recurring time with no RSVPs or contact info — while concerns raised include privacy (linking location to a user's public comment history), moderation burden and reputational risk from in-person incidents, and the possibility of it becoming a VC networking venue rather than authentic community. dang commented that he remains interested but pointed to pending API work, and others suggested starting with "Meet HN:" threads and letting site features follow user behavior.

## 24. [Contabo got pwned. How bad is it? They'd like to know too](https://news.ycombinator.com/item?id=50951711) (↑296, 💬74)
**Article:** A customer of Contabo — a low-cost Munich hosting provider — recounts a November 2026 breach in which they received contradictory, delayed notifications, including a December email saying two of their servers "belong to a group with an elevated risk profile" 33 days after the intrusion was detected. They also found their Object Storage keys nonfunctional, buckets apparently gone, a control panel showing both "Ready" and a 403 error, and a support chatbot ("ContaBro") that refused to open a ticket while a status page listed the incident as "Resolved." The post sharply criticizes the company's security marketing claims and unanswered questions about what the attacker accessed.

**Comments:** Several commenters dispute the framing, noting Contabo did send a broad incident email on 17 November and that the 33-day figure refers only to the later, individualized notification — though others reply that the article already accounts for this staging. Broader criticism of Contabo is common: abuse handling and support quality, the company asking customers to email ID scans for KYC, noisy-neighbor and DDoS reputation problems, surprising provisioning UX (no Fedora image, VNC default, no SSH key/cloud-init) — balanced by a few satisfied users who say they accept the tradeoffs given the price. Recommended alternatives include Hetzner, OVH, and neoclouds, with an ongoing side debate about whether KYC by email is actually insecure given TLS transport.

## 25. [Ask HN: Intentional Typos on HN?](https://news.ycombinator.com/item?id=50953555) (↑31, 💬65)
**Article:** An Ask HN poster asks whether others have noticed an uptick in unusual typos — specifically patterns like missing initial letters or doubled first/second letters — and speculates these might be deliberate authenticity markers added by people (or bots) to make AI-assisted comments look human-written. The poster notes it's unscientific and not meant as an accusation, only a concern about bots posting on the site.

**Comments:** Many commenters say they intentionally leave typos uncorrected as "signatures of hand-crafted content," and some admit prompt-engineering typos into AI output; others attribute the pattern to phone keyboards and autocorrect (iOS and Pixel both criticized), or to the Baader–Meinhof frequency illusion. A competing explanation is that heavy LLM use has degraded people's typing discipline, and one commenter notes LLM-driven "humanizing" tools now insert typos by design. A few call the whole premise overthinking and warn that detectors and typo-based heuristics are unreliable, with some proposing user-muting or tagging as a better defense against bots.

## 26. [Glasskube (YC S24) Is Hiring a Founding GTM in Chicago](https://news.ycombinator.com/item?id=50950255) (↑1, 💬0)
**Article:** Glasskube (YC S24), which builds "Distr," a platform letting software companies offer self-hosted enterprise deployments, is hiring a founding GTM/sales role in Chicago. The listing details outbound pipeline ownership, multichannel prospecting, and building AI agents/automations for GTM, with $65–75K base, $105–125K OTE, and 0.10–0.30% equity. It stresses founding-team collaboration, a tech stack of Apollo/HeyReach/PostHog/custom scrapers, and a four-stage interview process ending in a paid work trial.

**Comments:** No comments were posted on this job listing.

## 27. [Trees Before Trees: A Natural History of Billions of Years of Plant Evolution](https://news.ycombinator.com/item?id=50942995) (↑77, 💬14)
**Article:** An excerpt from Jonathan Silvertown's book (via Literary Hub/Scribner) traces the deep history of plant evolution, focusing on how chloroplasts originated from a cyanobacterium symbiosis roughly 1.5 billion years ago, and how photosynthesis genes predate cyanobacteria and were likely acquired via horizontal gene transfer. It closes by setting up the question of how leaves and land plants emerged, later citing evidence that falling atmospheric CO₂ enabled larger leaves via greater stomatal density.

**Comments:** Commenters largely praised the essay, debating whether CO₂ decline drove leaf evolution or whether leaves caused the cooling (a causation/correlation quibble), and noting "tree" is not a clade — it has evolved convergently at least 100 times. A detailed comment pushed back on the book's simplification of horizontal gene transfer, arguing it's unclear whether cyanobacteria acquired or retained phototrophy given non-photosynthetic Melainabacteria relatives; others shared book/video recommendations, noted a comically large 1.1MB hero image, and corrected a minor geography detail about Rhynie.

## 28. [Using Apple's foundation models in Wolfram Language sessions](https://news.ycombinator.com/item?id=50951473) (↑78, 💬22)
**Article:** A Wolfram Community Staff Pick post by Anton Antonov walks through using Apple's on-device foundation models from within Wolfram Language sessions, including a downloadable notebook. The post body itself is mostly metadata and related-topic links; the substance is the demonstration, with related posts covering local LLMs in Wolfram Language.

**Comments:** The thread is a wide-ranging critique of Apple's Foundation Models, with users reporting they are too weak for document-level tasks, update only once a year, and are smaller locally than in Private Cloud Compute, though useful for small tagging/triage tasks (some via the Apfel CLI tool). Recurring debate: whether on-device models can approach frontier quality, whether "facts" can be stripped from models without losing reasoning, and complaints about Apple's marketing implying on-device processing. Side threads discuss Mathematica's declining value and pricing versus LLMs, its new MCP server, and one user's test of which models can list a McDonald's Istanbul menu.

## 29. [IP address retention by ISPs approved in Germany](https://news.ycombinator.com/item?id=50950000) (↑437, 💬341)
**Article:** The linked page is a German Bundestag site whose extractable text is almost entirely navigation menus, but the title and discussion indicate the Bundestag approved a law requiring ISPs to retain users' IP address logs (reportedly for three months) without specific cause. The vote passed despite prior opposition to similar data retention measures.

**Comments:** Commenters were overwhelmingly negative, calling it a surveillance law and predicting it will be struck down by courts given CJEU rulings that untargeted data retention violates EU law — but also noting a "rinse and repeat" cycle of such laws. Many observed the near-total absence of media coverage compared to the 2009 outcry, argued the parties are "not all the same" on digital policy, and raised practical issues like CGNAT port logging, VPNs, and whether ISPs already did this. Others shared personal anecdotes — one Australian's house was raided on IP evidence alone — and frustration with German politics and apathy.

## 30. [PiSKuit: WPA2/WPA3 Bypasses (and More) on GL.iNet's Fixed Mediatek Driver](https://news.ycombinator.com/item?id=50957129) (↑4, 💬0)
**Article:** A security researcher publishes multiple WPA2/WPA3 bypasses affecting GL.iNet routers running MediaTek's proprietary `mt_wifi` driver, even after firmware 4.11.5 fixed several earlier issues (SAEnguine). Remaining flaws include joining WPA2/mixed networks without a password using a crafted AKM list, joining WPA3-only networks using another client's login within a narrow window, and two-frame remote reboots and freezes. The researcher declines "responsible" disclosure, notes LLM assistance, and recommends installing OpenWrt.

**Comments:** No comments were posted on this story.

---
_Generated 2026-12-18 16:05 MDT_

---

## Recent Digests

- [Dec 18](./archives/2026/dec/hn-digest-2026-12-18.md)
- [Dec 17](./archives/2026/dec/hn-digest-2026-12-17.md)
- [Dec 16](./archives/2026/dec/hn-digest-2026-12-16.md)
- [Dec 15](./archives/2026/dec/hn-digest-2026-12-15.md)
- [Dec 14](./archives/2026/dec/hn-digest-2026-12-14.md)
- [Dec 13](./archives/2026/dec/hn-digest-2026-12-13.md)
- [Dec 12](./archives/2026/dec/hn-digest-2026-12-12.md)

[Full archive](./archives/) (220 issues)

_If you want more, explore the [archive folder](./archives/)._
