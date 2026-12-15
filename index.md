# HN Digest — December 15, 2026

## 1. [Researcher releases iOS zero-day after no response from Apple](https://news.ycombinator.com/item?id=50906571) (↑1427, 💬687)
**Article:** A researcher published a public iOS sandbox escape for iOS 15.0 through 27.3 (RC) after Apple allegedly failed to act on the report for roughly five months. The chain abuses siriactionsd's `resolveBookmarkData:completion:` method, which skips the `allowFileBookmarksAccess` check that gates similar methods, combined with a path traversal in PhotosFileProvider to gain read/write access to `/private/var/mobile/Containers`, `Media`, and `Library` (excluding Keychain, TCC, and live Health data).

**Comments:** Most commenters blamed Apple for ignoring the report, citing stalled bug reports, opaque teams, and the expectation that AI-assisted vulnerability discovery will overwhelm them. Others argued the researcher should have warned Apple of a publication deadline and questioned how many follow-ups were sent, while several noted the bug requires no malicious app to be installed and could be chained with a WebKit exploit; the thread also digressed into bug-bounty economics, jailbreaking, and whether Apple deliberately leaves some bugs unpatched.

## 2. [OpenPilot 1.0](https://news.ycombinator.com/item?id=50909348) (↑342, 💬111)
**Article:** comma.ai announced openpilot 1.0, ten years after its 0.1 alpha, claiming steering, throttle, and braking all come from a single end-to-end model trained on 10 million minutes of human driving. The release highlights always-on driver sleep detection, support for 335 cars across 26 brands, a comma four device, and open code/datasets, with claimed state-of-the-art results on an NVIDIA driving benchmark.

**Comments:** Long-time users praised the product as a major quality-of-life improvement and a strong adaptive cruise control, though several questioned compatibility limits, single front-facing camera perception, overly aggressive driver monitoring, and a hot-cabin GPU. Skeptics raised safety concerns citing an NHTSA investigation involving crashes and fatalities, debated whether 10M minutes of training data is sufficient compared to Tesla or Waymo, and argued that explicit rules of the road should complement learned driving.

## 3. [CVS's Mandatory Prescription App Trains AI/sells ads based on your health info](https://news.ycombinator.com/item?id=50910525) (↑101, 💬26)
**Article:** The submitted link goes to Health100, a CVS Health subsidiary's AI-powered health engagement platform that CVS prescriptions and health records are migrating to. Its privacy policy states that it will not sell, share, or use personal information for targeted advertising without consent, and that AI models are trained on anonymized data.

**Comments:** Much of the thread disputed the "mandatory" framing — commenters said the app remains optional (phone and in-person refill paths still exist), but that users of the current CVS app are being pushed to Health100. Others raised HIPAA and consent concerns about vague privacy legalese and AI training on health data, while side arguments over private equity and a mistaken claim that UnitedHealthcare owns CVS were corrected.

## 4. [Ask HN: Is Hacker News getting slower?](https://news.ycombinator.com/item?id=50910683) (↑49, 💬26)
**Article:** An Ask HN post asks whether Hacker News has gotten noticeably slower over the past few days and wonders if AI-era scrapers and tools are overloading the site. Admin dang confirmed the site is being hit by new waves of bots, scrapers, and crawlers and said he is trying to find time to investigate.

**Comments:** Commenters confirmed the slowdown and noted logging out is much faster because logged-out traffic is served from the CDN edge cache, with Cloudflare and occasional CAPTCHAs reportedly more punitive on Firefox. Suggested remedies included tarpitting scrapers, pointing agents at the HN API or bulk dataset, and building a new API, alongside jokes about rewriting the site in Rust and complaints about front-page ranking fairness.

## 5. [Show HN: Dedalus Machines – Putting the E back in EC2](https://news.ycombinator.com/item?id=50905886) (↑45, 💬13)
**Article:** Dedalus Machines is a new cloud VM primitive pitched as "Lambda when idle, EC2 when active" — it sleeps at zero cost and wakes in milliseconds with files intact, allows live resizing of CPU, RAM, and storage without rebooting, and provides a real kernel with root, Docker, and `/dev/kvm`. It disaggregates compute from storage using dedalusfs, a claimed POSIX-compliant filesystem backed by object storage with a local write-ahead journal checkpointed to S3.

**Comments:** Several commenters asked how it differs from exe.dev, Fly.io Sprites, Lambda microVMs, Sail Research boxes, and CUA, with the founder replying that Sail is distracted by inference and that CUA operates a layer above as a desktop endpoint. A recurring framing was the shift from "cattle to pets" for agent machines, and the founder answered a technical question about random writes by describing locally journaled, replicated writes coalesced before checkpointing to S3.

## 6. [Fibmalloc, the new fastest general-purpose memory allocator](https://news.ycombinator.com/item?id=50907779) (↑112, 💬28)
**Article:** fibmalloc is a GitHub repository for a header-only C++23 memory allocator using per-worker size-class runs and a Fibonacci buddy allocator for page-sized grants, with cross-thread free handling, guard pages, and libc drop-in symbols. Its README claims low latency and 50–90% faster alloc/free performance than tested allocators with minimal fragmentation for predictable workloads. It is presented as suitable for game engines, servers, and compute workers.

**Comments:** Commenters debate the speed-versus-fragmentation tradeoff and ask for wastage percentages across allocation-size distributions. Several question the benchmark methodology and the 50–90% claim, recommend comparisons with mimalloc, rpmalloc, and libumem, and note that one TCMalloc comparison used an older gperftools version. Others discuss allocation hints and profile-guided optimization, while some criticize the long README as possibly LLM-generated.

## 7. [Ask HN: How do I stop getting dumber](https://news.ycombinator.com/item?id=50906074) (↑469, 💬354)
**Article:** A junior developer says AI has greatly increased productivity but worries about becoming a human proxy for agents and not retaining information from AI logs. They ask how to keep learning and growing the right skills. The post frames the concern as cognitive dependence alongside rapid productivity gains.

**Comments:** Many commenters recommend doing personal projects without AI, writing code manually for part of each day, using AI as a Socratic tutor, and interrogating agents about their decisions rather than passively accepting output. Others emphasize reading books, deliberate practice, mentors, and focusing on engineering judgment and architecture as coding itself becomes more automated. A minority argue that hand-coding skills may become less relevant and that AI can expand learning for those who use it actively.

## 8. [Go Contributions in the LLM Era](https://news.ycombinator.com/item?id=50905666) (↑246, 💬68)
**Article:** The Go team reports that total CLs have more than doubled recently, casual contributions have tripled, and their landing rate has halved to about 30%, increasing maintainer workload. It argues that human review remains essential for foundational software because simplicity, maintainability, pedagogical value, and the open-source social contract depend on human judgment. Contributors are expected to self-review, understand, and stand behind their contributions, with accountability resting on people rather than AI.

**Comments:** Commenters largely support the stance but question how it can be enforced, suggesting reputation systems, vouching, karma, or contributor-status mechanisms. The thread discusses a split between foundational infrastructure projects that require heavy review and user-facing applications built with little code inspection, and several explain why black-box testing is insufficient for security and correctness. Some warn that human review capacity may become a bottleneck and drive forks or agent-heavy alternatives, while others raise liability, language choice, and maintainer burnout.

## 9. [The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB](https://news.ycombinator.com/item?id=50906767) (↑130, 💬67)
**Article:** The author found a Go project binary exceeding 100 MB, with 75 MB attributed to the Anthropic and OpenAI SDKs. Go’s dead-code elimination was inhibited by reflection from html/template, which caused many unused exported SDK methods to be linked, while SDK init functions also registered union types at runtime and prevented pruning. The author says the providers should slim their SDKs and ultimately replaced the SDKs with direct HTTP calls.

**Comments:** An OpenAI engineer responded that the report prompted an immediate 20% binary-size reduction and that further fixes and a smaller Responses-only package are under consideration. Many commenters recommend direct HTTP calls or minimal generated clients, noting that other cloud and AI SDKs are also bloated and that the Go reflection/DCE issue is long-standing. Others discuss SDK value for complex streaming and edge cases, resource bloat in AI tooling, and the broader lack of concern for binary and memory usage.

## 10. [Cornell-born detector that sees atoms now on the market](https://news.ycombinator.com/item?id=50910359) (↑15, 💬3)
**Article:** Cornell’s EMPAD-G2 electron detector, now commercialized by Thermo Fisher, records 10,000 frames per second with single-electron sensitivity and is up to 20 times faster while handling 6 billion electrons per second versus 10 million for the previous generation. It enables 4D-STEM and electron ptychography for atomic-resolution imaging relevant to semiconductors, materials failure analysis, and cryo-electron microscopy of cells. The detector costs hundreds of thousands of dollars and is aimed at markets including semiconductor manufacturing and biological research.

**Comments:** The three comments are brief and mostly humorous. They note that the person in the photo is a friend, joke about atoms declaring themselves on or off the market, and ask whether the friend is tiny.

## 11. [Pwned Rewind](https://news.ycombinator.com/item?id=50909809) (↑37, 💬9)
**Article:** Pwned Rewind turns public Have I Been Pwned breach descriptions into a timeline and does not search email addresses. It encodes breach names as SHA-256/Base64URL fragments, downloads the public catalogue locally, and uses browser-side stats and music; the site says it was built with GPT-6.3 Astra in GitHub Copilot and Suno.

**Comments:** Commenters noticed the demo timeline stops at 2020 despite a December 2026 date, and one explained the demo uses 18 hardcoded breaches while HIBP search links pull the live list. Others criticized the lack of consequences or legislation for breaches, joked that it is “Spotify Wrapped for regret,” and questioned the vibe-coding quality.

## 12. [ZRuby: A Ruby Implementation in Zig](https://news.ycombinator.com/item?id=50906148) (↑161, 💬29)
**Article:** ZRuby is a Ruby implementation written in Zig, using the Prism parser and MMTk garbage collector, targeting Ruby 4.1 with an optimizing compiler and plans for AOT and speculative JIT. The author explicitly aims for high compatibility with common Ruby code rather than 100% CRuby compatibility, with a roadmap covering compatibility, optimizations, large compilation units, and ecosystem polish.

**Comments:** The author answered questions, saying ZRuby is intended as a modest language fork that removes performance-hindering warts, has no GIL because it uses green threads plus parallel Ractors, and will model its JIT after ZJIT. Commenters discussed MMTk/debug GC experience, the VOUCHED.td contributor-vetting file, AI contributions, and whether ZRuby could succeed or fork Ruby.

## 13. [Why Devs Shouldn't Concatenate Translated Strings](https://news.ycombinator.com/item?id=50857466) (↑22, 💬15)
**Article:** The article argues that developers should not concatenate translated string fragments because languages order subjects, verbs, objects, and modifiers differently. It recommends translating complete user-facing sentences with placeholders for markup such as links, rather than embedding translated fragments in code templates.

**Comments:** Commenters recommended established i18n libraries and formats such as Project Fluent, emphasizing complex plural rules, word order, and interpolation. Several said concatenation is common among less-experienced developers, while others noted they had rarely seen it; additional advice included translating early, using backend error codes, and sharing UI text carefully.

## 14. [I found a bird in Gaussian primes](https://news.ycombinator.com/item?id=50877143) (↑47, 💬7)
**Article:** The author describes finding a 27-prime Gaussian-prime cluster and a 24-move checker-step sequence at a very large distance from the origin, related to the Gaussian moat problem and the “Great Bird” pattern. The search code was AI-designed and written, and the post connects the result to a 1976 paper and the author’s college senior project.

**Comments:** Commenters asked whether the large coordinate has interesting nearby factorizations and whether a Riemann Hypothesis analogue applies to Gaussian primes, with one reply citing the Generalized Riemann Hypothesis. Others compared the discovery to the pi message in Contact, discussed pi normality and illegal-number implications, and recommended a math YouTube channel.

## 15. [Ask HN: Are you using your co-workers vibecoded tools?](https://news.ycombinator.com/item?id=50908326) (↑154, 💬152)
**Article:** The Ask HN post observes that many coworkers demo vibecoded internal tools, but almost everyone uses only their own tools rather than adopting each other’s. The author asks why this happens and notes having roughly 10 small tools on one team with little cross-use.

**Comments:** Commenters largely agreed that making a tool reusable requires interface, documentation, edge-case, and support work, while building a personal tool is now cheap enough that many prefer their own version. Some reported successful shared tools when there is ownership, collaboration, or a common workflow, and others raised concerns about duplicated tools, security, governance, and ephemeral “user base of 1” software.

## 16. [Lyria 4: Evolving music generation into co-production](https://news.ycombinator.com/item?id=50908817) (↑43, 💬23)
**Article:** Google introduces Lyria 4, a music-generation model built for studio-style co-production. It plans timestamped song structure before generating, accepts user recordings as anchors, and supports section rewriting, stem swaps, genre flips, and longer compositions. It is rolling out in Google Flow Music, AI Studio, the Gemini API, and the Gemini app for eligible Ultra subscribers.

**Comments:** Commenters are split between practical creative use and concern about displacement. Some use AI music for brainstorming, practice, and riff development but would not publish it, and some prefer local models like ACE over Flow Music’s interface. Others argue AI music will mainly replace working musicians and fill playlists, while defenders say it will not replace artists or live music and is most useful when seeded with human ideas.

## 17. [Sprites 2](https://news.ycombinator.com/item?id=50906969) (↑85, 💬43)
**Article:** Fly.io’s Sprites 2 is a rebuilt persistent Linux environment that sleeps when idle and wakes on demand, adding per-service URLs, private networking via grants, checkpoint forking, custom container images, durable or ephemeral disks, SSH control, scoped tokens, and egress controls. It has a different API from Sprites 1, runs only in Virginia for now, bills memory differently, and has no automatic migration tool. New organizations start on Sprites 2, while existing organizations must opt in.

**Comments:** A design partner praises Sprites 2 as a smooth backend for coding agents, and Fly staff highlight forking, custom images, SSH, networking, and sandboxing. Much of the thread challenges pricing versus EC2 and long-running workloads; Fly staff and users say Sprites are aimed at bursty, pay-for-use agent sandboxes rather than production hosts. Others debate Fly’s reduced regions and perceived pivot toward agents, cite reliability concerns, and compare alternatives such as Render and Railway.

## 18. [The Five Boxing Wizards Jump Quickly (open source AI writing detection)](https://news.ycombinator.com/item?id=50865383) (↑36, 💬24)
**Article:** Ben Recht examines AI-text detection and Pangram, then describes building an open-source detector called Wizard Boxer from pre-2022 human text and generated AI text. He reports that a fine-tuned BERT model and even a simple logistic-regression classifier perform reasonably well, while arguing that transparent open-data detectors are needed to debate accuracy, fairness, and commercial detector costs. He invites criticism and community improvements.

**Comments:** Some commenters say academic or formal writing styles get falsely flagged, while others demand concrete examples and report that Pangram rated their own writing as human. The thread debates false positives, past detector failures, and whether style tics such as em dashes or the “rule of three” are meaningful signals. Several users share local or browser-based detector projects and discuss whether detection is reliable enough to justify accusations.

## 19. [Principles of Loop Engineering](https://news.ycombinator.com/item?id=50903585) (↑477, 💬319)
**Article:** The article outlines “loop engineering” principles for autonomous AI workflows: define a measurable goal, tolerate controlled regressions, apply backpressure, avoid ownership cycles, close feedback loops, give each loop one purpose, keep the harness in the codebase, allow loops to remove code, and maintain stop triggers. It uses examples from Pyn, including automerge, documentation, and feedback-driven bug-fixing loops.

**Comments:** Some commenters share software-factory experience, emphasize TDD, control theory, queueing, and harness granularity, and note token-cost and terms-of-service limits. Others argue frontier models increasingly make elaborate harnesses unnecessary, call the ideas recycled or overhyped, and warn about token waste and “bitter lesson” obsolescence. A recurring view is that human review and understanding remain the main bottlenecks.

## 20. [Owl attacks persist outside Boston, despite capture of top suspect](https://news.ycombinator.com/item?id=50872035) (↑122, 💬88)
**Article:** Owl attacks continue near Boston after authorities captured a suspected aggressive owl, which later died and was suspected to have rodenticide poisoning. Reports describe nighttime swoops that surprised victims, while the article notes the attacks have drawn wide attention around Brookline.

**Comments:** Commenters focus on rodenticide and lead poisoning as likely contributors to animal aggression and urge safer rat control. Several discuss nest defense, overlapping territories, and possible solutions such as nest boxes rather than removing owls. Others share local owl anecdotes, compare similar Salem, Oregon attacks, and mix concern with jokes and skepticism about media-driven contagion.

## 21. [Windows testing 2 new sub system NtBasic and TrustedApp](https://news.ycombinator.com/item?id=50907564) (↑39, 💬26)
**Article:** The article examines Windows’ experimental NtBasic/Basic Process sandbox, which restricts a process to 29 kernel syscalls and relies on a broker to pass in handles to resources such as files. The author tested the sandbox in a VM, could not break out, and found that asking what the broker handed over and with what rights was more informative than counting syscalls; TrustedApp could not be run.

**Comments:** Commenters criticized the article’s LLM-like prose but engaged with how NtBasic would access non-file resources like microphones or USB devices via broker-provided handles. Others debated whether the design is practical only for projects like Chromium, questioned the meaning of “Trusted,” and compared Windows’ security direction to Apple and Google.

## 22. [This Weight Does Not Spark Joy](https://news.ycombinator.com/item?id=50905672) (↑93, 💬15)
**Article:** The post explains gated linear units and describes “deletion tuning,” where masking a very sparse set of gate weights can approximate fine-tuning while causing less degradation to the base model. The author reproduced the result on a Wordle task with LFM3-1.7B, finding strong performance but much less sparsity than the paper, and observed that different seeds deleted mostly different weights in the same blocks.

**Comments:** Commenters noted that the article initially omits SwiGLU, though the author addresses it in a footnote, and discussed whether bitmask adapters might stack more easily than LoRA. A larger debate contrasted empirical ML “witchdoctor” work with scientific understanding, with replies defending ablation-driven progress and framing the result in terms of model capacity.

## 23. [Beal's Conjecture has been solved by OpenAI [pdf]](https://news.ycombinator.com/item?id=50905945) (↑78, 💬36)
**Article:** The article content was unavailable; the submission title claims OpenAI has solved Beal’s Conjecture and links to a PDF. Based on the comments, readers treat the claim as a computational/proof result involving exhaustive search and a bound, but no article summary can be provided from the supplied text.

**Comments:** Commenters noted the submission is a duplicate and linked the earlier discussion, while others expressed skepticism that the proof has been verified and debated whether AI is advancing mathematics or merely brute-forcing human work. Several raised concerns about AI labs’ unreleased models, proof checkers, and the broader economic impact on mathematicians and cognitive workers.

## 24. [Why scientists can't recreate the sound of Stradivarius violins](https://news.ycombinator.com/item?id=50901760) (↑43, 💬71)
**Article:** The article explores why Stradivarius violins’ sound is difficult to recreate, invoking Walter Benjamin’s “aura” and describing factors such as Alpine spruce grown during the Maunder Minimum, wood from Val di Fiemme, and chemical treatments like borax and brine used against worm infestations. It argues that Stradivari’s undocumented process and the historical conditions behind the wood make exact reproduction unlikely.

**Comments:** Commenters debated whether Stradivarius violins actually sound better, citing blind tests and studies where modern violins were preferred or indistinguishable, while others emphasized differences in wood, chemistry, and player-instrument interaction. Anecdotes about playing or finding Strads were mixed with discussion of placebo effects, “aura,” high-end audio skepticism, and the impracticality of recreating historical materials.

## 25. [Computing an inverse modulo a power of two](https://news.ycombinator.com/item?id=50910889) (↑4, 💬0)
**Article:** The post presents a Python algorithm for computing a modular inverse modulo a power of two using Newton/Hensel lifting, doubling the number of correct bits each iteration. It proves correctness via the loop invariant, explains the connection to Hensel’s lemma and p-adic numbers, and mentions applications in symbolic computation and Montgomery multiplication.

**Comments:** No comments were posted. The thread is empty.

## 26. [Wisdom, believed to be the oldest wild bird, spotted on Hawaiian island](https://news.ycombinator.com/item?id=50870037) (↑160, 💬60)
**Article:** (Article content unavailable.) The headline reports that Wisdom, an albatross believed to be the oldest known wild bird at roughly 75 years old, has been spotted on a Hawaiian island.

**Comments:** Commenters expressed delight at rare good news, with several noting albatrosses' literary associations — good luck, or the bad luck of Coleridge's Ancient Mariner — and marveling that she remains fertile and has produced up to 60 eggs. A recurring skepticism concerned sampling bias: since only about 20% of the ~1 million nesting albatrosses are banded, the next-oldest known birds being only 30–40 years old suggests an outlier, and the true oldest bird is likely untracked. Side threads discussed longevity in other species (cockatoos, parrots, corvids, ravens), birds' Type II survivorship curves and reptilian biology, plus jokes about tag-passing and outliving husbands.

## 27. [Browser in the Agent API](https://news.ycombinator.com/item?id=50905922) (↑80, 💬49)
**Article:** (Article content unavailable.) The story appears to cover Perplexity's release of a browser-in-the-agent-API capability, letting agents drive a browser to search, navigate, and extract page content.

**Comments:** The dominant thread was skeptical about Perplexity's moat and value proposition — commenters argued the company owns neither models, search, compute, nor proprietary data, and that agentic browsers are commoditized (Chrome's CDP remote debugging, existing extensions, competitor computer-use offerings). Several builders in the thread announced their own similar projects (REL, browserless-based pipelines), while others debated practical blockers: CAPTCHAs and anti-bot defenses, credential/passkey handling, site operators blocking third-party agents, and efficiency of APIs or MCP servers. A sub-debate covered whether AI browsers will survive, with predictions that local or fine-tuned models will bypass CAPTCHA friction and that personal-agent access will simply come from a real user's browser; one commenter also criticized the post's auto-translated examples.

## 28. [Show HN: Ocelot – Compiled programming language for modelling programs with FSP](https://news.ycombinator.com/item?id=50910147) (↑6, 💬0)
**Article:** A Show HN for Ocelot, a statically typed, compiled language (GPL-3.0, self-hosted compiler, Immix GC) targeting compile-time data-race and concurrency safety via typed bounded channels, `spawn`/join futures, and `par` parallel loops. It notably includes FSP (Finite State Process) modelling where groups of state-machine "pro"s are model-checked at compile time for deadlock freedom, termination, and reachability.

**Comments:** No comments were posted.

## 29. [HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering](https://news.ycombinator.com/item?id=50906326) (↑45, 💬3)
**Article:** The paper introduces HarnessKG, a method that evolves an LLM's external memory as a knowledge hypergraph, using an evolutionary loop where candidate memory structures/content are modified, evaluated by the model on validation data, and kept only if they empirically improve performance. Across medical, chemical, and legal benchmarks it beat prompting without memory and led the evaluated retrieval and harness-optimization methods, and the selected hypergraphs transferred to a second frozen model, indicating reusable task knowledge.

**Comments:** Only three comments appeared: one asked whether the work targets coding and whether the benchmarks are coding-relevant, given that memory can hurt in constantly changing codebases; another described using RelatedB similarly to switch between model providers but without acceptance criteria gating what enters the graph; a third noted the abstract doesn't actually support the benchmark-superiority claim ("The Fine Abstract").

## 30. [Kyber – An OSS in-database reactivity engine for live queries in Postgres](https://news.ycombinator.com/item?id=50907117) (↑42, 💬12)
**Article:** Kyber is an MIT-licensed Postgres C extension that turns deterministic SELECTs (including joins, aggregates, CTEs, window functions) into live queries with no sidecar, by hooking `ExecutorStart_hook` to record index ranges and row keys, decoding WAL in-process to skip unrelated commits, and streaming row diffs over ordinary connections under each subscriber's role and RLS policies. Queries coalesce commits into state-based transitions, use a delta fast path for single-row updates, and include a `kybersql` drop-in driver for postgres.js; limits (100k rows / 8MB, parallel plans and index-only scans disabled, whole-table fallback for unpredicated sequential scans) are documented.

**Comments:** The creator explained the index-range invalidation design (similar to Convex), highlighted that RLS still works because queries rerun under the subscriber's role and session settings, and flagged the main catch: managed providers like RDS, Cloud SQL, Supabase, and Neon disallow arbitrary C extensions. Commenters asked how it compares to Materialize and LISTEN/NOTIFY, whether batching windows are configurable per subscriber for high-volume dashboards, and about delivery guarantees — answered that it is state-based rather than a replayable log, resyncing to the latest result on reconnect. Several jokes and side notes concerned name collisions with the Kyber post-quantum algorithm (and its crystal-derived naming lineage) and one commenter reported it being very fast in practice.

---
_Generated 2026-12-15 16:05 MDT_

---

## Recent Digests

- [Dec 15](./archives/2026/dec/hn-digest-2026-12-15.md)
- [Dec 14](./archives/2026/dec/hn-digest-2026-12-14.md)
- [Dec 13](./archives/2026/dec/hn-digest-2026-12-13.md)
- [Dec 12](./archives/2026/dec/hn-digest-2026-12-12.md)
- [Dec 11](./archives/2026/dec/hn-digest-2026-12-11.md)
- [Dec 10](./archives/2026/dec/hn-digest-2026-12-10.md)
- [Dec 9](./archives/2026/dec/hn-digest-2026-12-09.md)

[Full archive](./archives/) (217 issues)

_If you want more, explore the [archive folder](./archives/)._
