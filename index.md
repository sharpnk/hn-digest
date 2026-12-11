# HN Digest — December 11, 2026

## 1. [GPT-6.3 Astra](https://news.ycombinator.com/item?id=50857431) (↑761, 💬424)
**Article:** OpenAI announced GPT‑6.3 Astra, a new flagship model it claims leads on coding, visual design, and professional-work benchmarks while costing less per task than Claude and Gemini competitors. The release adds native audio/video perception (sound as tokens, motion understanding), a "persistent" mode that can work for up to 24 hours, 3x higher usage limits for Plus/Pro/Business, and 25% faster API serving.

**Comments:** An OpenAI employee opened with highlights (better writing, audiovisual work, intent understanding, less laziness) and users largely agreed it feels like a major usability jump, with praise for token efficiency versus Anthropic. A recurring dispute centers on pricing claims: several commenters say Astra is actually ~3x more expensive than Gemini 4 Neon on average rather than cheaper, while others counter that benchmark costs are mixed and efficiency is the real win. Side threads cover the daughter-named-Astra coincidence, pelican/SVG benchmarks, persistent mode, and anticipation of an Opus 5.6 response.

## 2. [MSNightmare, researcher who disclosed 14 Windows zero days, reportedly dead](https://news.ycombinator.com/item?id=50856761) (↑314, 💬125)
**Article:** The ProjectNightcrawler blog confirmed the death of the researcher known as MSNightmare (Abdelhamid Naceri), who disclosed numerous Windows zero-days, and warned that fabricated stories and accusations may surface to smear him. The post also states that police had raided him and confiscated his equipment, phones, and passwords shortly before his death, and urges people not to message his accounts since any recent activity was not him.

**Comments:** The thread is largely speculative, mixing Aaron Swartz comparisons and conspiracy framing with caution that details are unverified and that the subject had retracted some earlier claims about Microsoft. A large tangent debates the merits of *Hackers* versus *Sneakers* and whether an unofficial "Hackers Trilogy" exists. Other subthreads warn about fentanyl contamination (noting the case was in Germany, where such contamination is rare), question the site's domain-blocklist status, and discuss drug culture in hacker communities.

## 3. [Jank is being renamed to ClojureNative](https://news.ycombinator.com/item?id=50857365) (↑181, 💬32)
**Article:** Jeaye Wilkerson announced that the Clojure dialect jank is being renamed ClojureNative after Rich Hickey offered the Clojure name at Clojure Conj 2026, following the Scala Native and Kotlin Native precedent. The migration affects packages, the binary (jank → cljn), file extension (.jank → .cljn), reader conditional (:cljn), and GitHub organization, with backward-compatible wrappers kept temporarily ahead of the beta release.

**Comments:** The reception is warm and congratulatory, with the author commenting that the change is bittersweet but too great an honor to decline. A subthread jokes about adding feathers to the logo as a nod to "Native," and commenters discuss the practical `cljn` abbreviation, lost merch opportunities, and the project's potential for robotics and embedded work. A few note missing project pages or ask how it differs from other "Python but faster" efforts.

## 4. [Crush v1.0.0](https://news.ycombinator.com/item?id=50856699) (↑128, 💬83)
**Article:** Charmbracelet released Crush v1.0.0, a terminal-based, model-agnostic coding agent distributed as a small statically linked binary for many platforms. The release adds a docs site, a real interactive terminal pane for programs like `git commit` or `gh auth login`, improved context compaction, a mode picker, Turtle coreutils enabled by default everywhere, and saved plans as Markdown.

**Comments:** The dominant debate is "what do I get over Claude Code, Pi, or OpenCode," answered with model/provider freedom, no lock-in, customizability, a lean Go binary, XDG compliance, and built-in LSP support versus Pi's extension-first approach. Others criticize the cutesy branding as either charming or cringe-inducing, complain the README buries the one-line description, and note the lack of sandboxing discussion. A maintainer replied to the `--yolo` complaint, pointing to Sysadmin Mode and a new `-yy`/`--sysadmin` flag.

## 5. [Evolution strategies at scale: LLM fine-tuning beyond reinforcement learning](https://news.ycombinator.com/item?id=50855968) (↑140, 💬32)
**Article:** An ICML 2026 paper (arXiv 2509.24372) reports the first successful full-parameter fine-tuning of billion-parameter LLMs using evolution strategies without dimensionality reduction. The authors claim ES outperforms RL baselines on long-horizon and delayed rewards, robustness across base models, resistance to reward hacking, and training stability, positioning it as a backpropagation-free post-training alternative.

**Comments:** Skeptics call it another "zeroth-order methods can work" paper and argue fine-tuning near pretrained weights is an easy case, while others note the practical upside: no optimizer state (less VRAM), minimal interconnect, and possible distribution across sites. Authors and readers point to the appendix showing matched sample counts, lower FLOPs per sample versus GRPO, and cross-country distributed runs. A side thread pedantically disputes the use of big-O notation for "order of magnitude."

## 6. [OpenFace – A permanent archive for open-source AI models](https://news.ycombinator.com/item?id=50850418) (↑791, 💬160)
**Article:** OpenFace is a proposed permanent archive for open AI models and datasets using BitTorrent v2 swarms, HTTP WebSeeds, and Hugging Face-compatible mirrors with no central model storage. It offers SHA-256 verification, a catalog with priority/endangered tiers, and CLI tools for pulling, seeding, mirroring, and archival. The site is MIT-licensed and seeks volunteer seeders and independent mirrors.

**Comments:** Commenters debated “open source” versus “open weights” and whether training code and data are required. Several asked about hashes, with others noting magnet links and per-file SHA-256 manifests; others criticized the LLM-generated, cluttered UI, overlap with PirateFace, anonymity, takedown/Cloudflare dependence, and BitTorrent v2 client compatibility.

## 7. [Portable Markdown – A PDF Alternative](https://news.ycombinator.com/item?id=50859578) (↑8, 💬0)
**Article:** Portable Markdown (.pmd) is a draft format combining Markdown text, CSS-like styling, fonts, and images in a single file with deterministic pagination. It supports forms, comments, tagged PDF export, and a browser reference implementation that renders pages locally. The specification and implementation are MIT-licensed at version 0.1.

**Comments:** The comment thread contains only a delayed placeholder and no substantive discussion.

## 8. [Lean is cool, but have you heard of Dafny?](https://news.ycombinator.com/item?id=50856392) (↑96, 💬29)
**Article:** The post argues that for verifying AI-generated code, Dafny is often more practical than Lean because contracts and loop invariants let the Z3 SMT solver carry the proof burden. It walks through a binary-search example, including an overflow bug Dafny catches, and contrasts it with Lean’s manual tactic proofs. It concludes Lean wins for math and trusted kernels while Dafny fits code-level verification and agent loops.

**Comments:** Commenters debated Dafny’s reliance on Z3, citing brittleness and opaque failures versus Lean/Rocq’s explicit proofs; some praised Dafny’s readability and tooling. Others warned agents could rewrite specifications to match bad code, requiring tests or fuzzing, and discussed Lean’s newer requires/ensures features, Dafny targets, and the logo.

## 9. [RISC-V ISA Manuals Ratified as ISO/IEC 26791 International Standards](https://news.ycombinator.com/item?id=50856949) (↑51, 💬10)
**Article:** RISC-V International announced that the RISC-V ISA Manuals for unprivileged and privileged architecture were ratified as ISO/IEC 26791-1 and -2. The ballots passed 100% after RISC-V International became an ISO/IEC JTC 1 Recognized Submitter, making RISC-V the only ISA ratified as an international standard. The article cites procurement, long-lifecycle de-risking, fragmentation prevention, and supplier choice as benefits.

**Comments:** Commenters focused on ISO access costs, citing CHF 185 and high ISO/ANSI prices, while noting the manuals likely remain free on GitHub. Some criticized standards paywalls and asked where fees go; others joked about the RISC-V name and manual readability.

## 10. [IBM banning communications about HashiCorp incident](https://news.ycombinator.com/item?id=50858627) (↑126, 💬32)
**Article:** A Gergely Orosz X thread alleged that IBM CEO Arvind Krishna personally vetoed HashiCorp communications during a 52-hour incident, even as HashiCorp employees wanted to post updates. The thread includes Mitchell Hashimoto commenting on the situation and says customers are learning details from outsiders rather than HashiCorp. Orosz argues the communications shutdown made the outage far worse and could push customers away from Terraform.

**Comments:** Commenters said the incident made OpenTofu/OpenBao migration a priority and predicted a HashiCorp customer exodus. They speculated that silence stemmed from not knowing the cause, legal advice, or a serious/nation-state breach, and discussed lock-in, state-file access, and provider registry/signing-key risks.

## 11. [Designing fault-tolerant industrial networks: Lessons learned the hard way](https://news.ycombinator.com/item?id=50858350) (↑25, 💬1)
**Article:** The article argues that industrial network fault tolerance requires matching redundancy protocols to control-loop tolerances, citing MRP, DLR, PRP, and HSR recovery times. It emphasizes physical-layer discipline, proper IGMP snooping and storm control, and segmentation that preserves real-time OT traffic.

**Comments:** The sole comment points readers to Rockwell Automation’s industrial-network design guides as a useful resource.

## 12. [A Statement from Cryptography Researchers](https://news.ycombinator.com/item?id=50852427) (↑270, 💬75)
**Article:** A large group of cryptography researchers calls on Anthropic and OpenAI to give the cryptography community access to state-of-the-art models under narrow safeguards. The statement argues that restricting defenders while adversaries can use other models gives attackers an advantage and hinders vulnerability research.

**Comments:** Commenters compare the dispute to the 1990s Crypto Wars and debate open-weight models, regulatory capture, and whether the researchers are “begging” for access or issuing a warning. Some defend lab safety restrictions or note that labs already search for vulnerabilities, while others argue that restricted access will entrench AI-lab control and weaken public security.

## 13. [Dario Amodei wants to destroy open LLMs through the TRACE Act?](https://news.ycombinator.com/item?id=50852005) (↑1656, 💬824)
**Article:** The article alleges that Anthropic CEO Dario Amodei supports the TRACE Act as a way to restrict open LLMs, detailing the bill’s registration requirements for covered models on platforms like Hugging Face and GitHub. It argues that broad “foreign entity of concern” definitions could cover Chinese models and derivatives, and it documents campaign donations and advocacy ties between Anthropic-linked donors and the bill’s sponsors.

**Comments:** Commenters are divided: many accuse Anthropic of regulatory capture and oppose the bill as a threat to open models, while others say it is mild KYC-style registration rather than a ban. Debate also covers First Amendment concerns, regulated-industry needs for local models, Chinese hosting workarounds, and whether open models have already caught up to frontier systems.

## 14. [DeepSeek weighs $250B IPO, filing by February](https://news.ycombinator.com/item?id=50836838) (↑433, 💬431)
**Article:** The article content was unavailable; the title reports that DeepSeek is weighing a $250 billion IPO with a filing by February.

**Comments:** Commenters praise DeepSeek 4.1 Flash as fast, cheap, and strong value, with some saying it is sufficient for many tasks compared with frontier subscriptions. Others question the $250 billion valuation and DeepSeek’s business model, noting that many users access its models through third-party inference providers and that the listing may be Shanghai-based.

## 15. [Secret Squares: Why Do Quadratic Forms Rule Physics?](https://news.ycombinator.com/item?id=50856305) (↑58, 💬40)
**Article:** The article explores why quadratic forms appear so widely in physics, tracing examples from Pythagoras and Taylor expansions to linear field equations and three-dimensional space. It suggests that quadratic relationships are common because they are tractable, symmetry-compatible, and often the leading approximation around equilibria.

**Comments:** Commenters add that LLM attention uses a bilinear form and debate whether quadratics rule physics because of fundamental structure or selection bias toward solvable models. Several criticize the article for hand-waving and technical errors, while others discuss effective field theory, dimensional analysis, higher dimensions, and second time dimensions.

## 16. [Earliest evidence of human ancestors butchering an elephant, 2.6M years ago](https://news.ycombinator.com/item?id=50852616) (↑65, 💬4)
**Article:** Researchers found 2.6-million-year-old elephant bones with cut marks and hundreds of stone tools at Ali Toyta 2 in Ethiopia, describing the oldest known elephant butchery site. They suggest small hominins scavenged the carcass while competing with hyenas and crocodiles, making tools on-site and cooperating to access meat and fat; the tool-making species remains unknown.

**Comments:** The four comments are mostly jokes about Cain’s offering, elephants butchering humans, and FOMO hype cycles. One commenter clarifies that the article describes the elephant dying first and then being scavenged by animals and early humans.

## 17. [Compromising Global Passport, Visa and Immigration Systems](https://news.ycombinator.com/item?id=50850084) (↑430, 💬157)
**Article:** A researcher disclosed at Black Hat Europe that vulnerabilities in passport, visa, and immigration systems across Nigeria, Ethiopia, Fiji, Sri Lanka, Zambia, and Ghana gave access to millions of applications and admin controls. The writeup describes approving or denying visas, changing fees, viewing sensitive personal data including celebrities and royals, and subsequent remediation and redaction.

**Comments:** Commenters debate the ethics of pulling celebrity passport data, responsible-disclosure norms, and whether such exposure was necessary. Many blame contractors, corruption, and weak procurement for insecure systems and argue for VPNs, zero trust, in-house government software, or open source; others note royal-name schema quirks and varied remediation timelines.

## 18. [What insurance claims say about Waymo safety](https://news.ycombinator.com/item?id=50857341) (↑148, 💬128)
**Article:** Swiss Re analyzed third-party liability claims across 220.7 million fully autonomous Waymo miles in five U.S. metros and reported 93.7% fewer property-damage claims and 95.2% fewer bodily-injury claims than human drivers in the same ZIP codes. It says the advantage remains above 90% against newer ADAS-equipped vehicles and low-risk driver demographics, while cautioning that results may not generalize to all AVs.

**Comments:** Many commenters are impressed and treat Swiss Re’s actuarial data as more credible than prior AV safety claims. Skeptics question comparability of short, limited-condition trips, responsibility adjustment, possible gaming, pedestrian interactions, and second-order effects; others discuss insurance pricing and job impacts.

## 19. [The Oscillating Pendulum Is Bamboozling](https://news.ycombinator.com/item?id=50823760) (↑41, 💬4)
**Article:** The post uses a Lego pendulum to demonstrate dynamic stabilization, where rapid vertical oscillation of the pivot can stabilize an otherwise unstable inverted pendulum. It explains Kapitza averaging, potential wells, parameter regimes like nodding and chaotic motion, noise effects, and analogies to Paul traps and Levitron toys.

**Comments:** One commenter offers an intuitive “quick wiggle” explanation and another refines the angle-dependence argument. Others praise the Lego/mechatronics setup and animations and suggest testing the lowest balancing speed.

## 20. [Drones that land on live power lines and recharge from the magnetic field](https://news.ycombinator.com/item?id=50854365) (↑51, 💬25)
**Article:** Article content was unavailable, so no summary of the article itself can be provided.

**Comments:** Commenters discuss whether drawing power from lines is theft, note the likely intended use by utility line inspectors, and raise military or security concerns such as drones landing on power lines or tracks. Others mention that magnetic-field charging would likely work only for AC lines and compare the idea to birds perching on wires.

## 21. [Decoding FAT12's 1.5-byte table entries by hand](https://news.ycombinator.com/item?id=50852409) (↑17, 💬3)
**Article:** The article explains why FAT12’s 12-bit FAT entries are awkward to read: each entry is 1.5 bytes, so entries alternate between byte-aligned and nibble-shifted positions and are stored little-endian. It walks through decoding real entries from a disk image with `xxd`, verifies the cluster chain against file data, and then shows the corresponding C code.

**Comments:** The author says he wrote the piece because most explanations give the formula without explaining why it works, and invites corrections. One commenter shares a JavaScript FAT12 implementation with a quine on the disk, while another notes a moderation/vouching incident.

## 22. [UChicago and Northwestern Build Molecular Qubits on the Surface of a 2D Material](https://news.ycombinator.com/item?id=50854826) (↑45, 💬2)
**Article:** The article content was unavailable, but the title reports that UChicago and Northwestern researchers built molecular qubits on the surface of a 2D material.

**Comments:** One commenter compares the approach to other surface-chemistry techniques where defects are accumulated until the substrate geometry works, citing controlled dielectric breakdown. Another is interested in why singlet fission was not observed in the pentacene aggregates.

## 23. [The Ups and Downs of Robot Sounds](https://news.ycombinator.com/item?id=50795063) (↑7, 💬4)
**Article:** The IEEE Spectrum article discusses nonverbal robot sounds, drawing on R2-D2, WALL-E, and lab experiments with a UR5e arm and other robots. It reports that higher-pitched sounds and “character-like” sound profiles increased perceived cuteness, happiness, social warmth, and competence, and that such sounds can also affect perceived financial value.

**Comments:** Commenters note that simple nonverbal tones can communicate across language barriers and compare robot squeaks to baby or puppy sounds. Others question humanizing robots, observe that movie-computer sounds rarely appear in real devices, and note that speech is easier to record than nonlinguistic sound.

## 24. [CircuitPlan – paper schematics in, step-by-step breadboard guide out](https://news.ycombinator.com/item?id=50818495) (↑71, 💬22)
**Article:** CircuitPlan converts a photographed schematic, screenshot, or LTspice/KiCad/SPICE netlist into a step-by-step breadboard guide with correction and component placement prompts. It is free and open source, and the author says the tool can also specify jumper wire colors and cut lengths.

**Comments:** Commenters praise the project, especially for beginners and visual thinkers, but debate whether such tools discourage learning by trial and error and whether breadboarding is worth it now that PCBs are cheap. The author clarifies the “Flat wires” option, and others discuss tidy wiring, stray inductance, and weak hands-on experience among some EE students.

## 25. [Is your son an open source AI hacker?](https://news.ycombinator.com/item?id=50848787) (↑1062, 💬184)
**Article:** This is an Adequacy.org-style parody of a 2001 “Is your son a computer hacker?” panic article, rewritten for open-source AI. It satirizes parental surveillance, provider lock-in, local models, GPUs, AI safety literature, and compliance with approved AI services.

**Comments:** Commenters largely recognize and praise the parody, share anecdotes about children using AI tools creatively, and joke about local models and “permission to multiply numbers.” Some discuss provider dependence and AI-safety framing, including pushback against the parody’s implied alignment between concerned parents and AI-safety advocates.

## 26. [Stop the STOP CSAM Act](https://news.ycombinator.com/item?id=50854703) (↑706, 💬226)
**Article:** Matthew Green argues the STOP CSAM Act was inserted into the FY2027 NDAA and would effectively force encrypted cloud providers to scan user media by removing liability protections, exposing them to third-party lawsuits. He warns this creates an AI-powered surveillance infrastructure and urges readers to contact representatives, especially in the House.

**Comments:** Commenters debate the bill text, with several arguing its encryption carve-outs and “actual knowledge” requirement contradict Green’s claim that scanning becomes mandatory. Others argue recklessness liability and civil-suit enforcement still pressure providers toward scanning, and the thread broadly discusses surveillance expansion, CSAM policy trade-offs, and alternatives that avoid mass scanning.

## 27. [Tensordyne is making AI more efficient using logarithms](https://news.ycombinator.com/item?id=50819034) (↑81, 💬13)
**Article:** The article examines Tensordyne’s logarithmic number format for AI chips, which turns multiplication into addition and uses approximations plus proprietary techniques to preserve accuracy. It questions whether more efficient compute matters for memory-bound generative AI workloads, though smaller multipliers could free die area for more on-chip SRAM.

**Comments:** Tensordyne cofounder “gilles” responds that adders remain cheap, the approach is a form of quantization, and the design yields roughly 3x smaller die size with good accuracy. Other commenters remain skeptical versus quantization and memory-bandwidth limits, while a side thread jokes about the “-dyne” name and Cyberdyne Systems.

## 28. [HashiCorp hasn't updated about the breach since 44 hours](https://news.ycombinator.com/item?id=50852885) (↑337, 💬127)
**Article:** Gergely Orosz reports that HashiCorp went roughly 44–48 hours without public updates after a breach, while allegedly telling some customers it did not know whether attackers were still inside and advising them to rotate every secret. A later HashiCorp forum update said a small subset of customers was impacted and HCP Terraform remained suspended for security hardening.

**Comments:** Commenters criticize HashiCorp’s incident communication as unprofessional and untrustworthy, with many describing secret rotation, Terraform state recovery, and consideration of OpenTofu, Bao, or Crossplane. Discussion also covers supply-chain risks, module pinning, IBM’s role after the acquisition, and frustration that affected customers learned little directly from the company.

## 29. [Show HN: GitHub Unwrapped – any GitHub profile as an animated story, no login](https://news.ycombinator.com/item?id=50854266) (↑44, 💬22)
**Article:** GitHub Unwrapped is a free, no-login open-source site that turns any public GitHub profile into an animated nine-card story covering account age, contributions, streaks, languages, repos, and a generated coder name. It reads only public data and offers shareable result cards.

**Comments:** Commenters generally find it fun and charming, but note that organization-owned repos are not merged into personal profiles and that time-zone and “before 100.0%” rounding could be improved. Other threads discuss early GitHub user numbers, the age of the “claude” username, and feedback on the project’s presentation and engagement.

## 30. [I'm back to daily-driving a BlackBerry, kind of](https://news.ycombinator.com/item?id=50799027) (↑116, 💬60)
**Article:** The author daily-drives a Zinwa Q25, a modified BlackBerry Q20 with a modern motherboard running Android, and likes its small size and physical keyboard. They catalog janky issues including an invalid IMEI workaround, poor camera, buggy keyboard firmware, narrow brightness range, awkward trackpad integration, tiny-screen Android problems, and closed hardware with documentation largely confined to Discord.

**Comments:** Commenters compare alternatives such as Unihertz Titan, Clicks Communicator, and minimal-phone setups, and discuss using separate work/personal devices for banking and 2FA. Some debate the privilege of attending the Recurse Center and whether “daily driver” is an AI-ism, while others trade advice on reviving BlackBerrys and carrying a phone for emergencies.

---
_Generated 2026-12-11 16:05 MDT_

---

## Recent Digests

- [Dec 11](./archives/2026/dec/hn-digest-2026-12-11.md)
- [Dec 10](./archives/2026/dec/hn-digest-2026-12-10.md)
- [Dec 9](./archives/2026/dec/hn-digest-2026-12-09.md)
- [Dec 8](./archives/2026/dec/hn-digest-2026-12-08.md)
- [Dec 7](./archives/2026/dec/hn-digest-2026-12-07.md)
- [Dec 6](./archives/2026/dec/hn-digest-2026-12-06.md)
- [Dec 5](./archives/2026/dec/hn-digest-2026-12-05.md)

[Full archive](./archives/) (213 issues)

_If you want more, explore the [archive folder](./archives/)._
