# HN Digest — December 6, 2026

## 1. [Making open-source models reliable research assistants for mathematicians](https://news.ycombinator.com/item?id=50784883) (↑662, 💬255)
**Article:** Article text was unavailable; commenters describe it as a Tencent report on open-weight models (Hy4/HyProver) solving 65 of 140 benchmark math problems using Lean and traces. It reportedly includes a 65-year-old geometric tomography result, comparisons under Claude Code/Codex harnesses, GPT judging, and links to solution files.

**Comments:** The thread argues whether Lean/harness or the LLM deserves credit, with many saying Lean supplies a verification feedback loop while others note most AI proofs are drafted in natural language first. Commenters also debate benchmarkmaxxing, the “65 problems” framing, Chinese labs’ openness, and whether brute force or guided search explains the results.

## 2. [Cracking the cryptogram in a Zürich law firm's window](https://news.ycombinator.com/item?id=50785014) (↑333, 💬58)
**Article:** The author spots a symbol cryptogram in a Zürich law firm’s window, assumes left-to-right reading from inside, manually transcribes the panels, and uses simulated annealing with quadgram scoring plus Claude guidance to crack it. The post covers cipher structure, transcription, decryption tooling, and the revealed artwork/artist context.

**Comments:** Some commenters are impressed that ChatGPT/Gemini can solve such puzzles quickly, while others mourn how AI reduces the perceived value of human puzzle-solving and writeups. Replies note the author asked Claude for techniques rather than a solution, transcribed by hand, and that the interactive presentation and shared transcripts remain interesting.

## 3. [How fast can you break an elliptic curve?](https://news.ycombinator.com/item?id=50785772) (↑172, 💬50)
**Article:** ecdlp.live is a leaderboard/site tracking daily ECDLP “speedruns” across toy prime and pairing-friendly curves up to production canaries like Ed25519, secp256k1, P-256, BN254, and BLS12-381. It lists estimated Pollard rho/exTNFS work and RFC 9380 suite references for each curve.

**Comments:** Commenters question what the site demonstrates and debate security margins, cost estimates for breaking keys like Satoshi’s DSA-1024, and whether attacks would require ASICs or algorithmic breakthroughs. Many comments focus on typography/kerning and tooling jokes, with some serious discussion of POC value and illegal market manipulation.

## 4. [Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI](https://news.ycombinator.com/item?id=50787332) (↑180, 💬83)
**Article:** The New Republic/CBS report says Commerce Secretary Howard Lutnick and senior officials interfered in internal Nvidia chip-export probes, prompting investigators to send leads to the FBI. It details Megaspeed, Jensen Huang’s affair and testimony, Trump/Vance calls, Nvidia counsel contacts, and denials.

**Comments:** Commenters debate whether export controls on China are wise, whether Nvidia broke laws and escaped accountability, and whether Lutnick acted from corruption, laissez-faire ideology, or intelligence-community pressure. There is broad skepticism of official denials and discussion of political capture, strategic chip policy, and prosecution odds.

## 5. [I Randomly Started Caring About Coconut Water](https://news.ycombinator.com/item?id=50716851) (↑206, 💬131)
**Article:** The author discovers unpasteurized “pink” coconut water, explains why pasteurization and storage affect flavor, and describes ranking 40+ coconut waters in a vibe-coded review database. Harmless Harvest, Nana’s Farms, and Kirkland top the list, with unpasteurized options generally scoring higher.

**Comments:** Commenters share fresh-coconut experiences and recommend buying whole coconuts from Asian or Indian groceries, while debating pasteurization, HPP, nutrition, price, and brand quality. Tangents include nostalgia for discontinued drinks, orange-juice processing, alt text, and over-explained AI-generated website copy.

## 6. [Show HN: German Enigma Machine Walkthrough](https://news.ycombinator.com/item?id=50788058) (↑5, 💬0)
**Article:** This walkthrough explains the German Enigma machine from basic electrical components up to the full rotor, reflector, and pawl mechanism. It uses interactive diagrams to show how substitution, rotating rotors, reflectors, and stepping produce the cipher and why properties like no letter encrypting to itself mattered to codebreakers.

**Comments:** No comments were provided.

## 7. [LLM UI Smells and How to Avoid Them](https://news.ycombinator.com/item?id=50783703) (↑526, 💬242)
**Article:** The gist argues that LLM-generated interfaces often contain “UI smells” analogous to unmotivated camera moves in film, including monospace eyebrows, context leakage, pulsing badges, purple gradients, nested cards, emoji over-decoration, and marketing-style copy. It attributes these patterns to statistical convergence, RLHF rewarding flashiness, and prompt context leaking into user-facing text, then proposes restrained, function-driven design rules.

**Comments:** Commenters largely agree with the taxonomy but debate whether AI is solely responsible, noting similar trends predate LLMs and that many users like badges and decoration. Several criticize the article’s lack of images and jargon, while others report using the gist as an audit checklist, emphasize taste and dogfooding, and suggest anchoring prompts to specific aesthetics or component frameworks. A recurring side debate concerns whether the article itself appears AI-generated and whether visual flourish can ever be justified beyond pure function.

## 8. [Quantization Everywhere with Rotated Fourier Surrogate](https://news.ycombinator.com/item?id=50736518) (↑18, 💬0)
**Article:** This arXiv paper introduces Rotated Fourier Surrogate, a gradient estimator for quantization that extends the Straight-Through Estimator by reflecting the structure of the quantization operator rather than replacing its derivative with identity. The authors provide theoretical guarantees and evaluate RFS across integer/floating-point, weight/activation, and QAT/QAD/PTQ settings on LLMs, diffusion models, vision transformers, CNNs, and other applications, reporting consistent gains over strong baselines.

**Comments:** No comments were provided.

## 9. [Mt. Gox still hasn't finished paying creditors, 12 years on](https://news.ycombinator.com/item?id=50784058) (↑202, 💬125)
**Article:** Mt. Gox’s trustee has extended the repayment deadline a fourth time, to 31 October 2027, more than 13 years after withdrawals froze. About three quarters of the estate’s bitcoin was paid out within a year of repayments beginning in 2024, but roughly 34,387 BTC remains with a long tail of creditors who have not completed account registration or identity checks.

**Comments:** Creditors share anecdotes of small early purchases turning into large payouts because the collapse forced them to hold, prompting debate over whether the lesson is patience, luck, or avoiding sketchy exchanges. Commenters also discuss selling claims to Fortress, the slow legal process compared with FTX, the founder’s penalties, and criticism that the article reads like AI-generated slop.

## 10. [Using Kindle Paperwhite first gen (5th gen) in 2026](https://news.ycombinator.com/item?id=50785178) (↑70, 💬50)
**Article:** The author describes buying a used first-generation Kindle Paperwhite for $20 and jailbreaking it by downgrading firmware, installing a jailbreak, upgrading, and applying a hotfix. The post explains KUAL, KOReader, and kterm, how to install homebrew manually, and caveats such as Amazon account lockout and battery/UI tradeoffs.

**Comments:** Some commenters see little practical value in jailbreaking, preferring the stock UI with Calibre, while others praise KOReader, custom lock screens, SSH, and the longevity of old Kindles. Recurring concerns include KOReader’s battery drain, the loss of physical page buttons on newer models, confusing or bricking-prone instructions, and Amazon’s ecosystem lock-in.

## 11. [Learnings from running an LLM honeypot network](https://news.ycombinator.com/item?id=50787125) (↑28, 💬6)
**Article:** The article describes a four-week LLM honeypot network of exposed LiteLLM, Ollama, and vLLM servers that received 426,832 requests from 11,312 addresses. Most traffic was inventory/reconnaissance, secrets scanning, and exploits aimed at unrelated software; few requests actually used the model, and some targeted Ollama management routes for file reads or possible model swapping.

**Comments:** Commenters find the results unsurprising, comparing exposed LLM ports to SSH honeypots that immediately attract automated scans and miners. Several criticize the article’s writing as heavily LLM-generated and verbose, while one summarizes the core finding as scanners probing these services for exploits or free compute.

## 12. [How Hot Are Mitochondria?](https://news.ycombinator.com/item?id=50716565) (↑255, 💬104)
**Article:** The article examines the “hot mitochondria” paradox: a 2018 measurement found mitochondria at about 50°C versus 38°C in the cell, but heat-transfer estimates make such a difference seem physically impossible. It explores competing definitions of temperature, non-equilibrium thermodynamics, and mitochondria’s extremely high power density relative to their size.

**Comments:** Commenters push back on the Sun power-density comparison, noting the Sun’s volumetric power output is low and comparable to compost, while others discuss non-equilibrium temperature definitions and fluorescence or blackbody measurement issues. The thread also shares medical anecdotes and book recommendations and broadly praises the piece as an engaging explanation of open scientific questions.

## 13. [Robotic Dog Designed to Scare Off Bears, Research Team in Akita, Japan](https://news.ycombinator.com/item?id=50786310) (↑27, 💬36)
**Article:** Article content was unavailable; the title indicates a research team in Akita, Japan, designed a robotic dog intended to scare off bears.

**Comments:** Commenters are skeptical the robot dog will work long-term because bears are intelligent and likely to habituate to a non-threatening stimulus. Many suggest alternatives such as real dogs, pepper-ball guns, larger robotic animals, or humorously Mechagodzilla, while others question the robot-dog form factor and flag risks near bear cubs.

## 14. [OpenSSH adds support for composite ML-DSA 87 / ECDSA p384](https://news.ycombinator.com/item?id=50781297) (↑393, 💬143)
**Article:** The OpenSSH commit adds support for composite ML-DSA-87/ECDSA P-384 signatures as “ssh-mldsa87-p384” and a corresponding certificate type, based on an IETF draft. The feature is not enabled by default and touches key handling, configuration, paths, and related OpenSSH components.

**Comments:** Commenters welcome the post-quantum composite support but debate trust in NIST/NSA-derived cryptography, citing SIMON/SPECK and Dual_EC_DRBG, while noting the hybrid design reduces risk. Much of the thread focuses on practical migration challenges: static authorized_keys, non-upgradable YubiKeys/HSMs, automation, and distribution lag in Debian/Ubuntu.

## 15. [OpenAI trails internal targets in year-end push to increase revenue](https://news.ycombinator.com/item?id=50759372) (↑15, 💬7)
**Article:** The linked article reports that OpenAI is trailing internal revenue targets during a year-end push; a related item says OpenAI’s CFO’s “$3B ad run rate” was annualized from a single day.

**Comments:** The small comment thread largely ignores the revenue-target story and instead compares model quality, pricing, and vendor trust—e.g., Opus 5.5 versus Sol 6.2, Gemini account-ban fears, and alternatives like Grok, Qwen, or Neon. There is little discussion of OpenAI’s internal targets or the CFO’s ad-run-rate claim.

## 16. [Artie (YC S23) Is Hiring Senior/Staff Engineers and Enterprise AES](https://news.ycombinator.com/item?id=50785408) (↑1, 💬0)
**Article:** Artie, a YC S23 real-time data replication and managed Kafka company, is hiring for five roles, including a Senior Software Engineer and several sales/customer-facing positions in San Francisco. The page promotes its CDC, managed Kafka, MCP, and AI-tool integrations.

**Comments:** No comments were posted.

## 17. [Snakes can cartwheel, hilarious new slow-motion footage shows](https://news.ycombinator.com/item?id=50722008) (↑472, 💬81)
**Article:** Researchers at Toho University filmed dwarf reed snakes cartwheeling at up to 3.7 m/s—about four times faster than their fastest slither—while keeping their heads remarkably stable. The snakes alternate rolling each side of their bodies along the ground, a coordinated escape maneuver rather than a true rotating cartwheel.

**Comments:** Commenters joke about Australian hoop-snake and drop-bear folklore, debate whether “cartwheel” is the right term versus galloping, rolling, or whipping, and mix amusement with fear at the speed. Some compare the motion to sidewinding or parkour, ask whether robots could mimic it, and note that the behavior appears to be for escape rather than attack.

## 18. [Mirage: VLM and OCR and Detection and Segment and Decide in 22 MB](https://news.ycombinator.com/item?id=50785139) (↑49, 💬10)
**Article:** Cactus Compute released Mirage, a 51.3M-parameter vision model that fits in about 22 MB with 2-bit quantization and runs locally on phones, wearables, and browsers. It combines scene description, object detection, OCR, segmentation, spatial relations, reasoning traces, and structured decisions/forms in a single JSON-producing model, running in 74 ms on a Galaxy S26 NPU.

**Comments:** Commenters report inefficient model-weight redownloads in the browser demo and question generalization, saying Cactus models seem unreliable outside narrow use cases. Others ask about x86 performance, suggest blur detection for better OCR capture, and propose use cases like music-score staff detection; one jokes that the model labeled their cat “baby.”

## 19. [Mid-conversation system instructions in the Gemini API](https://news.ycombinator.com/item?id=50785466) (↑70, 💬24)
**Article:** Google’s Gemini API now supports mid-conversation system instructions and tool updates through the Interactions API in preview, using `system_input` steps that preserve the prompt cache. The new instructions carry system-level authority, can add or remove function tools, and appear in ordered traces for auditing and debugging.

**Comments:** Commenters raise concerns about ad injection or hidden instruction changes, while others discuss useful cases like deferred tool loading, authentication-gated tools, and avoiding cache invalidation. Several note that Anthropic’s Claude API already offers similar mid-conversation system messages, and the thread debates how system-prompt authority works and whether instruction hierarchies could help with prompt injection.

## 20. [MAI Transcribe 2.5: The new frontier of speech recognition](https://news.ycombinator.com/item?id=50780836) (↑398, 💬121)
**Article:** Microsoft released MAI Transcribe 2.5, claiming improvements in speed, transcription accuracy, and diarization, plus support for 10,000 keywords and 65 languages at $0.10 per hour of audio. Microsoft says it can process an hour of audio in under six seconds and outperforms MAI Transcribe 2 across every dimension.

**Comments:** Users praise its speed, price, keyword biasing, and handling of Japanese/English code-switching, with some saying it beats Teams transcription and other tested models. Others question closed weights, promo versus regular Azure pricing, benchmark methodology for non-native speakers and dialects, missing comparisons to Parakeet and Deepgram, and whether on-prem or open-weight alternatives are preferable; some also suspect astroturfing among the positive comments.

## 21. [Making It Easier to Build and Ship Games on Xbox](https://news.ycombinator.com/item?id=50737051) (↑122, 💬50)
**Article:** Xbox announced developer-focused updates aimed at making games easier to build and ship, including removing upfront concept approval, allowing retail consoles to act as devkits for ID@Xbox members, and adding FSR upscaling and faster shader compilation. It also introduced PlayFab Foundation Mode, a new CLI, expanded Playtest tools, and policy changes to prevent duplicate Achievements.

**Comments:** Commenters focused on the removal of concept approval and retail-console devkits, though some noted access still requires ID@Xbox enrollment, a business entity, and an NDA. Others debated whether this helps indies given Xbox’s market position and Game Pass economics, and worried that lower barriers could flood the store with AI-generated “slop.” Several also discussed prior limited dev modes, Series S parity constraints, and Microsoft’s use of Mesa-based shader tooling.

## 22. [NSA weighing restrictions on AI-powered cryptography work](https://news.ycombinator.com/item?id=50787397) (↑37, 💬32)
**Article:** The article content was unavailable, but the title indicates the NSA is considering restrictions on AI-powered cryptography work.

**Comments:** The thread was largely skeptical and critical, arguing the NSA lacks authority, that restrictions would be unconstitutional or self-defeating, and that adversaries would continue the research regardless. Some speculated the NSA may know of classical cryptanalytic weaknesses or fear AI-driven breakthroughs, while others raised concerns about export-control precedent, leak-like “oracle” behavior, and whether frontier labs would challenge the policy.

## 23. [Local models are good enough now](https://news.ycombinator.com/item?id=50783316) (↑450, 💬378)
**Article:** The post argues that local models are now “good enough,” with discussion centering on Qwen3.8-27B as a notable open-weight model.

**Comments:** Some users agreed that models like Qwen3.8-27B and Qwen4-35B-A3B are useful for many coding and general tasks, with benchmark comparisons placing smaller local models near older frontier systems. Others warned that the author’s experience is atypical, that local models still trail frontier models, and that hardware costs, quantization, electricity, and setup friction make cloud subscriptions more economical for many. Privacy, offline use, and control were cited as the strongest reasons to run locally.

## 24. [Minisign 2 Is Here](https://news.ycombinator.com/item?id=50781605) (↑198, 💬21)
**Article:** Minisign 2 has been released with support for SLH-DSA, a conservative hash-based post-quantum signature scheme, while preserving Minisign’s small public keys and simple formats. The author says SLH-DSA is slower and has larger signatures than Ed25519 but is a stable, well-understood choice for long-lived software signing. The release was prompted in part by recent urgency around post-quantum migration, despite interest in less standardized options like FAEST.

**Comments:** Commenters broadly praised the choice of SLH-DSA as a safe, simple post-quantum option and noted that 32-byte public keys preserve Minisign’s usability. They discussed the tradeoff of roughly 10 KB signatures, the lack of native Git/GitHub support for Minisign, and concerns about hardware-backed key storage and TPM/YubiKey support. Some also expressed interest in FAEST and frustration with the Authenticode certificate ecosystem.

## 25. [Gaia unveils two-billion-star map of our galaxy and beyond](https://news.ycombinator.com/item?id=50780204) (↑321, 💬114)
**Article:** ESA’s Gaia mission released Data Release 4, a map based on 66 months of observations covering 2.8 billion stars and other objects, with over 1.5 trillion observations and more than 400 TB of new data. The release includes 23 newly found dormant black holes, including the closest known to Earth and the most massive dormant one, plus thousands of exoplanet candidates.

**Comments:** Commenters were enthusiastic, sharing ways to render or query the data and discussing the closest black hole, interstellar travel, and the high prevalence of exoplanets. The thread also debated the Drake equation and Fermi paradox, clarified that the galaxy images are visualizations rather than photographs, and discussed the practical challenges of downloading or working with the full dataset.

## 26. [Intel confirms Hyper-Threading flaw in several CPUs](https://news.ycombinator.com/item?id=50781892) (↑285, 💬136)
**Article:** Intel documented a Hyper-Threading erratum affecting Alder Lake, Raptor Lake, Meteor Lake, and select Core Ultra 200U processors, where one logical thread can delay another sharing the same physical core under certain long-latency conditions. Intel lists the issue as “No Fix” for silicon but says BIOS or firmware mitigations may be possible through OEMs. Intel has not disclosed the triggering instructions, frequency, or real-world performance impact.

**Comments:** Commenters debate whether the behavior is just normal SMT resource contention or a more serious scheduling/security issue, with some raising side-channel concerns. Others criticize the “unfixable” framing, Intel’s reliability record, and the use of an AI-generated summary instead of Intel’s errata. Several argue Hyper-Threading is increasingly obsolete or that the practical impact is likely minor.

## 27. [What It Takes to Make Critical Mineral Recovery Bankable and Insurable](https://news.ycombinator.com/item?id=50754507) (↑3, 💬0)
**Article:** This CCSI event write-up argues the energy transition’s mineral demand cannot be met by mining alone and that recovering metals from the “urban mine” of buildings, power lines, and clean-energy assets is a supply-security strategy. Panelists discussed design choices, decommissioning stocks, and Metals-as-a-Service as ways to make critical-mineral recovery bankable and insurable. The piece emphasizes circularity, value retention, and long-term supply resilience.

**Comments:** No comments were posted. There is no comment-thread discussion to summarize.

## 28. [Trump Waived the Pollution Rules at a Texas Plant. It's Spewing Carcinogens](https://news.ycombinator.com/item?id=50787563) (↑64, 💬12)
**Article:** Article content was unavailable; the headline reports that the Trump administration waived pollution rules at a Texas plant that is emitting carcinogens. The story appears to concern federal environmental enforcement and industrial pollution.

**Comments:** Commenters note that the Clean Air Act and EPA had broad bipartisan support in 1970 and were signed by Nixon, contrasting that with today’s politics. Some express frustration that government and industry allow civilian harm through greed or incompetence, citing PFAS as another example. A debate arises over “you voted for this” arguments, with one side noting Trump’s vote share and nonvoters while the other argues abstention still enables the status quo.

## 29. [Project Gutenberg stuck offline after vandal turns book pages into link farm](https://news.ycombinator.com/item?id=50785118) (↑106, 💬38)
**Article:** Project Gutenberg went offline after an intruder used credentials belonging to its late CEO to insert porn-site links into popular book pages. The site says it fixed the damage within three days and reported no data theft, deletion, or encryption, but the University of North Carolina’s Information Security Office has delayed restoring access pending a security review. The executive director blamed “Claude kiddies” for the attack.

**Comments:** Commenters recommend Standard Ebooks as an alternative and note that Project Gutenberg later came back online. Many consider UNC’s security review reasonable, while strongly condemning vandalism of a free library. Others debate whether to blame AI, SEO/spam incentives, or malicious actors, and some push back on conspiracy theories about publishers orchestrating the attack.

## 30. [The bitter lesson for agent memory](https://news.ycombinator.com/item?id=50779419) (↑518, 💬162)
**Article:** The essay argues that letting agents run SQL queries and search over their own event logs beats or matches specialized memory systems across major memory benchmarks and scales with model intelligence. It contends that memory systems lose task-relevant information during compression, proposing an immutable event log with derived views and deferring compression until query time. The author also reports that “dreaming” or reflection loops add no gain over raw logs for strong models.

**Comments:** The author joins the thread and suggests future work on weight-space updates during “sleep,” while commenters share DIY memory setups using SQLite, FTS, markdown indexes, and transcript search. Many practitioners say built-in memory systems are noisy or over-engineered and prefer minimal context plus on-demand retrieval. Others caution that benchmarks may not capture real-world memory needs, such as temporal scoping, conflict resolution, team memory, and learning rather than lookup.

---
_Generated 2026-12-06 16:05 MDT_

---

## Recent Digests

- [Dec 6](./archives/2026/dec/hn-digest-2026-12-06.md)
- [Dec 5](./archives/2026/dec/hn-digest-2026-12-05.md)
- [Dec 4](./archives/2026/dec/hn-digest-2026-12-04.md)
- [Dec 3](./archives/2026/dec/hn-digest-2026-12-03.md)
- [Dec 2](./archives/2026/dec/hn-digest-2026-12-02.md)
- [Dec 1](./archives/2026/dec/hn-digest-2026-12-01.md)
- [Nov 30](./archives/2026/nov/hn-digest-2026-11-30.md)

[Full archive](./archives/) (208 issues)

_If you want more, explore the [archive folder](./archives/)._
