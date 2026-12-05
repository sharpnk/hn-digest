# HN Digest — December 5, 2026

## 1. [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://news.ycombinator.com/item?id=50775641) (↑661, 💬523)
**Article:** Anthropic and OpenAI jointly disclosed that unreleased models found previously unknown weaknesses in internet cryptography’s underlying mathematics. They say the issues are not an immediate public threat, do not affect NIST post-quantum standards, and have been reported to the U.S. government; both companies are accelerating their own post-quantum migration to 2027 while restricting details.

**Comments:** Commenters heavily criticize the vague disclosure and secrecy, demanding proof, timelines, or technical specifics; some speculate an ECC discrete-log improvement reducing N/2 security to N/3, while others doubt RSA is affected. Threads debate responsible disclosure, regulatory capture and AI-lab motives, NSA trust, PQC migration urgency, and whether the joint statement is more marketing than actionable security guidance.

## 2. [RSS Still Works](https://news.ycombinator.com/item?id=50778105) (↑37, 💬8)
**Article:** This is a maintained directory of RSS readers, feed generators, monitoring tools, directories, and standards, listing 152 apps and tools across 14 categories. It covers hosted, self-hosted, desktop/mobile, podcast, search, and developer-oriented options with brief pricing and feature notes.

**Comments:** Commenters note RSS often fails to preserve rich blog features like responsive high-resolution images, server-rendered LaTeX, and custom typography, while others lament platforms such as Reddit dropping RSS. The list itself is criticized as an unqualified, AI-researched “awesome list,” with suggestions that people code their own reader or seek more human curation.

## 3. [DKIM was introduced at a unlucky time; or, happy 20 years of CVE-2008-0166](https://news.ycombinator.com/item?id=50776787) (↑113, 💬21)
**Article:** The post argues DKIM arrived just as the Debian OpenSSL RNG bug CVE-2008-0166 limited key generation to 32,768 possibilities, and DKIM keys often are not rotated. The author found 96 of the Tranco top million domains still publishing vulnerable DKIM keys and lists other bad-key problems such as private keys in DNS, undersized keys, and malformed records.

**Comments:** The badkeys author confirms the issue was flagged in 2024 and that affected hosts remain, while others discuss historical timing, DNS TXT length limits that encouraged 1024-bit DKIM keys, and weak-key prevalence. Commenters also ask how private keys ended up in DNS, raise future DNS issues with post-quantum keys, and note tools for checking mail servers.

## 4. [Brazil Sends Google the Bill for YouTube's Fake AI Doctors](https://news.ycombinator.com/item?id=50777949) (↑21, 💬1)
**Article:** A São Paulo judge ordered Google to pay about $350,000 and shut down 14 YouTube channels that used fabricated AI doctors to pitch cures to older Brazilians. The case focused on channels left up after takedowns, with evidence including viewers who said they stopped or replaced prescribed medication.

**Comments:** The sole comment says the article itself needed an AI disclosure. It offers no further discussion.

## 5. [Mistral Vibe: The coding agent for chonky codebases](https://news.ycombinator.com/item?id=50774578) (↑248, 💬94)
**Article:** Mistral rebranded Le Chat as Vibe and is marketing it as a coding agent for large codebases, with desktop and CLI access and long-horizon agent workflows. The page demonstrates Vibe diagnosing and patching an SSRF vulnerability, including code changes, tests, and a pull request.

**Comments:** Users compare Vibe with Claude Code and find Mistral’s models generally behind Opus but adequate for many tasks, with strong appeal for European/sovereignty-minded users and generous pricing. They criticize the harness as bare, “smart approve” as noisy, the CLI as painful, and the rebrand as confusing; others debate launch fatigue, third-party harness restrictions, and Mistral’s data-hosting and GDPR claims.

## 6. [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://news.ycombinator.com/item?id=50772977) (↑480, 💬248)
**Article:** An OpenSSH commit changes ssh-keygen’s default generated key type from Ed25519 to ECDSA NISTP384 and raises the default ECDSA bit size from 256 to 384. The change is presented as improving default security while remaining compatible with older clients and servers.

**Comments:** Commenters debated the choice, asking why not Curve448, P-521, RSA-4096, or post-quantum defaults, and discussed compatibility, trust management, and the pain of migrating many SSH keys. Some noted related OpenSSH work on hybrid ML-DSA/ECDSA signatures and argued P-384 is a pragmatic compromise for broad compatibility.

## 7. [I'm Archiving the GTK Bindings](https://news.ycombinator.com/item?id=50777899) (↑14, 💬2)
**Article:** The maintainer of Crystal’s GTK bindings archived the project, arguing that with AI-assisted coding it makes less sense to maintain incomplete bindings when he can read and target C directly. He said he still recommends Crystal for web development and invited others to fork the bindings.

**Comments:** Commenters discussed how AI lowers the cost of writing code and may fragment the ecosystem into custom stacks rather than shared libraries. Others defended shared libraries as reusable, understood solutions to common problems, while some debated whether AI-assisted development reduces the need to deeply learn languages and ecosystems.

## 8. [Yes, P-256 is probably cooked](https://news.ycombinator.com/item?id=50775795) (↑128, 💬68)
**Article:** The article compiles a timeline of recent rumors and public signals suggesting P-256 may offer substantially less security than expected, while emphasizing that no public paper explains the alleged weakness. It discusses possible “little-b” breaks, industry and NSA reactions, and speculation about AI-driven cryptography research.

**Comments:** Commenters debated whether the evidence points to an elliptic-curve-specific weakening, a cube-root-style attack, or just speculation and fearmongering. They also discussed implications for passkeys, Bitcoin, Monero, YubiKeys, and whether 85-bit attacks are practically affordable, with several urging caution until technical details are public.

## 9. [Google Play Integrity locks out alternative operating systems](https://news.ycombinator.com/item?id=50770970) (↑753, 💬376)
**Article:** The Consumer Rights Wiki article says Google Play Integrity API requirements lock alternative Android operating systems such as GrapheneOS and LineageOS out of apps, including Volkswagen’s app and some government identity software. Google frames Play Integrity as anti-fraud and anti-abuse, while GrapheneOS argues it is business gatekeeping rather than a security necessity.

**Comments:** Commenters debated the security rationale—such as counterfeit phones and malware—against concerns about monopoly control, user freedom, and antitrust. Some argued for user-controlled trust roots or neutral attestation standards, while others described practical workarounds or said the convenience of phone-based services makes opting out increasingly difficult.

## 10. [Royal Society Publishing Photography Competition Finalists 2026](https://news.ycombinator.com/item?id=50778103) (↑6, 💬0)
**Article:** The Royal Society Publishing Photography Competition 2026 page presents finalists and winners across categories including astronomy, behavior, earth science, ecology, and microimaging. Winning images include collapsed 3D-printed microwires, a total solar eclipse, and a large butterfly aggregation in the Amazon.

**Comments:** No comments were available for this submission. There was therefore no comment-thread discussion to summarize.

## 11. [Anthropic is not living up to its ideals](https://news.ycombinator.com/item?id=50777628) (↑132, 💬73)
**Article:** A LessWrong linkpost by So8res argues that Anthropic is not acting consistently with its leaders’ stated fears about existential AI risk, and that its communications are misleading. It proposes concrete actions such as public halt criteria, transparency, candid warnings, pause drills, and louder political advocacy, contrasting these with Anthropic’s current behavior.

**Comments:** Commenters express lost trust and canceled subscriptions, criticize Anthropic and effective altruism, and debate whether Manhattan Project–style competition or nationalization is justified. Others defend the tools or dismiss doomer framing, while some criticize LessWrong discourse and moderation.

## 12. [Science Fiction for People Who Hate Science Fiction](https://news.ycombinator.com/item?id=50777858) (↑13, 💬16)
**Article:** The post examines science fiction that appeals to readers who dislike the genre, using “Flowers for Algernon” as a key example. It argues such stories often feature ordinary people in the present with limited fantastic elements, and suggests SF should evolve toward more emotionally resonant work.

**Comments:** Commenters push back that some of the best SF is deliberately alien and idea-driven, citing Le Guin and praising strange conceptual fiction. Others discuss definitions of SF, Star Wars as space opera, outdated tech in “Neuromancer,” and recommend recent literary SF.

## 13. [Why not rewrite ESLint in Rust?](https://news.ycombinator.com/item?id=50773224) (↑195, 💬194)
**Article:** ESLint maintainer Nicholas Zakas explains why rewriting ESLint in Rust is impractical: the team is volunteer-run, contributors know JavaScript, dogfooding matters, and the plugin ecosystem depends on JS. He argues the real question is performance and that V8, garbage collection, and JavaScript slow paths can be improved substantially.

**Comments:** Many commenters promote Rust-based alternatives like oxlint and Biome, citing large CI speed and memory savings, and call the maintainer’s reasons excuses. Others defend the maintainer, warn against pestering projects with “rewrite it in Rust,” and debate speed versus ecosystem, configuration, and maintenance tradeoffs.

## 14. [The need for at least a third mobile OS option](https://news.ycombinator.com/item?id=50776982) (↑21, 💬16)
**Article:** The author argues that Android and iOS are increasingly locking down devices, citing Google’s developer verification requirements, delays, and costs, and frames this as a digital sovereignty problem. They suggest backing an existing open mobile OS such as SailfishOS, postmarketOS/Nura, or Ubuntu Touch rather than starting from scratch.

**Comments:** Commenters focus on hardware drivers, app availability, and trust as the main barriers, with some arguing web apps are the only realistic common denominator. Others note Linux phones already exist, cite Windows Phone’s failure, and doubt the Android/iOS duopoly will be broken soon.

## 15. [Reinforcement Learning from Verifiable Rewards (eBook)](https://news.ycombinator.com/item?id=50773827) (↑96, 💬8)
**Article:** This is an online book about reinforcement learning from verifiable rewards, covering verifier design, outcome and process rewards, reward hacking, optimization pressure, frontier recipes, and open problems. The author discloses substantial AI assistance in drafting and editing, while arguing verifiable domains are where such training works best.

**Comments:** Commenters ask what the book adds beyond “design good reward functions,” and others explain that verifiable rewards are objectively checkable outcomes like math answers or code tests. Discussion compares RLVR with self-supervised learning, process reward models, Lean verification, and the gap between easy-to-verify and hard-to-solve tasks.

## 16. [Show HN: D20 Bench – Code-Graded Benchmark for LLMs as 5E Game Masters](https://news.ycombinator.com/item?id=50778122) (↑4, 💬0)
**Article:** D20 Bench is a code-graded benchmark evaluating LLMs as 5E game masters across storytelling, combat, spellcasting, rules, and boundary-setting. It reports model scores, latency, and cost, claiming no LLM judge and using the same evals as D20 Adventures.

**Comments:** No comments.

## 17. [AI-Driven Scam Economy: Persuasion Knowledge, Consumer Vulnerability Empowerment](https://news.ycombinator.com/item?id=50773867) (↑88, 💬37)
**Article:** Article content was unavailable; the title frames the piece around the AI-driven scam economy, persuasion knowledge, and consumer vulnerability. No substantive article text was provided to summarize.

**Comments:** Commenters debated whether AI mainly makes scams more persuasive or just far more numerous, with many reporting a surge in spam calls and emails but saying obvious scams remain easy to spot. Others warned that future LLMs could excel at subtle social engineering and that platform liability, transparency, and democratic control are needed. The thread also emphasized human protocols and vulnerable users as weak links, with some dark humor about capitalism and AI.

## 18. [OpenBridge, a modern standard for industrial UIs](https://news.ycombinator.com/item?id=50778049) (↑3, 💬0)
**Article:** OpenBridge is an open-source design system and guideline for safe, efficient industrial and maritime user interfaces. It offers Figma libraries, web components, icons, design cases, and research since 2017 funded by Norwegian and EU sources, claiming benefits in cost, safety, learning, and regulatory compliance.

**Comments:** No comments.

## 19. [OpenEMR Electronic Health Record Platform Under Siege](https://news.ycombinator.com/item?id=50772881) (↑115, 💬39)
**Article:** VulnCheck reports that its OpenEMR canary instances were compromised after attackers rapidly exploited newly assigned OpenEMR CVEs, stealing database credentials, deploying webshells, and installing persistent implants and an SSH backdoor. It says over 1,000 attacks hit canaries in 23 days, yet none of the OpenEMR CVEs appeared in CISA KEV, so VulnCheck added observed vulnerabilities to its own KEV.

**Comments:** Commenters debated whether PHP or the early-2000s codebase is mainly to blame, with many arguing SQL injection is inexcusable in 2026 and that free static-analysis tools should catch it. Some questioned VulnCheck’s canary methodology, especially default credentials and allowing attacker infrastructure use, while others discussed medical-record value, ransomware/extortion, deployment behind firewalls/VPNs, and alternative EHR platforms.

## 20. [Just know stuff, or how to achieve success in a machine learning Ph.D (2023)](https://news.ycombinator.com/item?id=50773386) (↑75, 💬26)
**Article:** Patrick Kidger argues that success in an ML PhD comes largely from deep technical knowledge across ML, scientific computing, and software development, and he lists specific topics and skills worth learning. He frames “Just Know Stuff” as a practical core for early-stage PhD students rather than an exhaustive curriculum.

**Comments:** Many commenters pushed back that “just know stuff” is necessary but insufficient, arguing advisor choice, communication, politics, problem-driven learning, and networking matter more for PhD success. Some said the list is largely standard coursework, noted missing ethics, and discussed how AI cannot replace an advisor’s mentorship, influence, and access to grant money.

## 21. [The Asch Confirmity Experiments](https://news.ycombinator.com/item?id=50729397) (↑5, 💬0)
**Article:** The article summarizes Solomon Asch’s 1950s conformity experiments, in which participants judged line lengths while confederates unanimously gave incorrect answers on critical trials. It reports that 74% of participants conformed at least once, while 26% consistently resisted, and discusses variations, interpretations, and how the studies are represented in textbooks and media.

**Comments:** No comments were provided.

## 22. [OpenAI mcpfs: MCP Filesystem Tools](https://news.ycombinator.com/item?id=50773105) (↑102, 💬51)
**Article:** OpenAI’s mcpfs is a Rust-based developer demo that exposes one or more MCP servers as a read-only filesystem via Linux FUSE or vhost-user virtio-fs. Resources, skills, and tools appear as files or executable commands, but the README warns it is not production ready and should only be used with trusted MCP servers.

**Comments:** Commenters debate whether mcpfs offers real advantages over code mode and MCP tool discovery, with some praising Unix/Plan 9-style composability and context/startup savings. Others raise concerns about SELinux/xattrs, dependency bloat, security and sandboxing, naming collisions, and whether the approach adds unnecessary latency or abstraction.

## 23. [13 Years' Data Fuels NASA's Prithvi AI Model](https://news.ycombinator.com/item?id=50735798) (↑15, 💬1)
**Article:** NASA’s Prithvi geospatial foundation model was deployed in orbit after training on 13 years of Landsat and Sentinel-2 data. It was tested aboard the Kanyini satellite and the ISS IMAGIN-e payload for tasks including burn-scar and flood detection, with NASA emphasizing the role of its open-source availability.

**Comments:** The single commenter says they had not heard of Prithvi and shares the relevant arXiv paper for others interested in the model.

## 24. [FreeHand](https://news.ycombinator.com/item?id=50770612) (↑347, 💬161)
**Article:** The Freehand paper argues that the “bitter lesson” has reached agent harnesses: presets help weaker models but constrain frontier models. It proposes a minimal harness giving models a shell, self-managed context/memory, and control over timeouts, claiming better, cheaper, and faster results than first-party harnesses on frontier models while weaker models still benefit from presets.

**Comments:** Commenters debate the results and framing, citing related work, questioning benchmark methodology and reproducibility, and discussing whether bash/Unix primacy, code mode, MCP, or custom tooling is the better abstraction. Others focus on context caching, sandboxing, subscription access limits, the break-even point for smaller models, and criticism of the paper’s presentation as AI-generated or hard to parse.

## 25. [Congress Could Put Encrypted Messaging at Risk in Next Week's Defense Vote](https://news.ycombinator.com/item?id=50775540) (↑159, 💬33)
**Article:** EFF warns that the must-pass NDAA could include the STOP CSAM Act, which would create civil liability for platforms accused of “facilitating” child exploitation based on user actions. EFF argues this could pressure encrypted messaging services to weaken encryption, and that the bill’s “technologically impossible” defense is too weak because services would face lawsuits and reputational harm first.

**Comments:** Commenters largely oppose the bill, calling it another “think of the children” attack on encryption and expressing frustration with Congress and private-right-of-action laws. Some offer a more legalistic view that the bill does not explicitly ban end-to-end encryption but could incentivize companies to weaken it, while a small E2EE app developer asks whether they would need to take their service offline.

## 26. [Cryptography rumors are getting more specific](https://news.ycombinator.com/item?id=50777765) (↑6, 💬2)
**Article:** The post discusses increasingly specific cryptography rumors that a new algorithm reduces an N-bit elliptic-curve key’s security from N/2 to N/3 bits, while RSA remains unaffected. It says 256-bit ECC would drop from an assumed 128 bits of security to 85 bits—significant but not “broken”—and that P-384 would restore 128-bit security. It cites speculation that the NSA may have known about such an attack and quotes Justin Drake saying small Bitcoin wallets need no immediate action.

**Comments:** Commenters ask why the blog post is named “dlp-attack” and whether it targets all discrete-log problems or only elliptic curves. Another commenter requests citations for the rumor, noting the post’s vague “What I’m hearing now” framing.

## 27. [A growing number of heists target cargoes of kit for data centres](https://news.ycombinator.com/item?id=50773480) (↑53, 💬8)
**Article:** Article content was unavailable; the title indicates a report on a growing number of heists targeting cargoes of data-center equipment. The comments focus on the high value and theft risk of such shipments.

**Comments:** Commenters say the high value of data-center parts makes theft unsurprising and note that many material thefts are inside jobs. Others discuss organized crime, compromised communications, inequality as a driver of crime, and the difficulty of securing logistics for expensive GPUs.

## 28. [Continuous reinvention: Volumes that fit](https://news.ycombinator.com/item?id=50748389) (↑11, 💬0)
**Article:** This AWS post by Marc Olson explains how customer demand to shrink EBS volumes led to Amazon EBS Adaptive Volumes. It traces the idea to earlier systems such as per-volume databases, partitioned volumes, placement systems, and Block Express, which together made adaptive volumes possible.

**Comments:** No comments were present, so there was no discussion or debate to summarize.

## 29. [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://news.ycombinator.com/item?id=50772972) (↑76, 💬25)
**Article:** This Show HN presents microtun-boot, a Rust secure-boot bootloader compatible with MCUboot’s on-flash formats and using experimental FN-DSA-512 post-quantum signatures. It supports ESP32-C3/C5/C6, RP2350 Pico 2 boards, QEMU, update strategies, and anti-rollback policy, but is described as an experimental prototype.

**Comments:** A major critique is that the Pico 2’s root of trust still uses secp256k1, so compromising that key could bypass the post-quantum bootloader; commenters note ESP32’s RSA-3072 root may fare better. Discussion also covers FN-DSA versus hash-based SLH-DSA, verification time and SRAM use, hardware roots of trust, licensing, and the role of LLMs in development.

## 30. [All-Attention Transformer](https://news.ycombinator.com/item?id=50777717) (↑4, 💬0)
**Article:** The linked arXiv paper proposes an “all-attention” Transformer that removes the feed-forward layer by augmenting self-attention with persistent memory vectors. The authors report that this architecture preserves language-modeling performance on character- and word-level benchmarks.

**Comments:** No comments were present, so there was no discussion or debate to summarize.

---
_Generated 2026-12-05 16:04 MDT_

---

## Recent Digests

- [Dec 5](./archives/2026/dec/hn-digest-2026-12-05.md)
- [Dec 4](./archives/2026/dec/hn-digest-2026-12-04.md)
- [Dec 3](./archives/2026/dec/hn-digest-2026-12-03.md)
- [Dec 2](./archives/2026/dec/hn-digest-2026-12-02.md)
- [Dec 1](./archives/2026/dec/hn-digest-2026-12-01.md)
- [Nov 30](./archives/2026/nov/hn-digest-2026-11-30.md)
- [Nov 29](./archives/2026/nov/hn-digest-2026-11-29.md)

[Full archive](./archives/) (207 issues)

_If you want more, explore the [archive folder](./archives/)._
