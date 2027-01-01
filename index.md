# HN Digest — January 1, 2027

## 1. [TRELLIS.3](https://news.ycombinator.com/item?id=51148915) (↑512, 💬160)
**Article:** TRELLIS.3 is a unified, VAE-free 3D flow-matching model that generates geometry directly on a sparse voxel grid, decoupling training from workflow design so that whole-shape generation, local editing, refinement, outpainting and part decomposition all reduce to one task: generating geometry within a specified target region given semantic, spatial, and geometric context conditions. A 3.88B-parameter sparse Transformer with parallel dual cross-attention produces a surface displacement field stored at each voxel, allowing results to be written back and reused across iterative inference-time operations such as coarse-to-fine drafting, iterative repair, and parallel part assembly. The release includes a 210-case gallery at 2048³ resolution, comparisons against TRELLIS.2, Pixal3D, Hi3D and UltraShape, and is authored by researchers at Tsinghua University and Microsoft Research — but no pretrained weights are available yet.

**Comments:** The thread is dominated by two complaints: no pretrained weights or working demo ("useless as it doesn't work without the weights"), and skepticism about the marketing, with commenters noting that headline results use multi-step iterative refinement rather than one-shot generation and that wireframes/topology and per-resolution timings are conspicuously absent, implying poor or high-poly topology. Several developers share practical workflows built on TRELLIS 2 — a prompt-based battle-royale skin game, a Mac Studio pipeline producing rigged and animated game-ready characters in ~5 minutes, D&D miniature printing — while others say these models remain a tradeoff between ornate detail and usable topology compared to frontier models driving Blender. A minor running joke about a six-fingered Buddha at 01:19 in the video ends with a commenter finding that six-fingered Buddha images are not unusual.

## 2. [Show HN: OoOpsie – Out-of-order pipeline simulator and interactive explorer](https://news.ycombinator.com/item?id=51146566) (↑64, 💬81)
**Article:** OoOpsie is a browser-based, cycle-by-cycle simulator and interactive explorer of a modern out-of-order CPU, showing instruction scheduling, register aliasing (RAT), reorder buffer contents, branch prediction and mispredicts, cache misses, squashes, and Spectre/Meltdown-style speculative leaks. It lets users choose modeled cores, resize pipeline structures and swap caches to see what becomes the bottleneck, includes guided tutorials and "learn about one thing at a time" modes, and is transparent that it is a simulation built from published measurements plus reverse-engineering estimates. Matt Godbolt is the executive producer, with the code and much of the prose written by Claude, and 3D views are rendered without GPU acceleration.

**Comments:** Commenters largely praise it as a valuable teaching tool and point to related command-line and web alternatives (llvm-mca, uiCA, uops.info, Agner Fog, Chips and Cheese, Ken Shirriff's chip photos), and several note the simulation is openly disclosed as partly estimated since vendors don't publish predictor internals. A vocal subset criticizes the project as "AI slop" — overly dense UI, heavy 3D rendering that adds little, excess prose and caveats, and inconsistent tone — which sparked a debate where defenders argued information density and visual complexity are appropriate for a complex technical tool and that Godbolt's authorship and editorial control distinguish it from slop. Godbolt himself replied amiably to the harshest critic, noting he built it to scratch a decade-old itch and plans fixes and videos after feedback.

## 3. [Fifty EPUB files of materials entering public domain incl. 1931 Joy of Cooking](https://news.ycombinator.com/item?id=51151577) (↑53, 💬10)
**Article:** The Internet Archive announced fifty curated, high-quality EPUB files for works entering the public domain in 2027, headlined by a 1931 edition of Irma Rombauer's *The Joy of Cooking* with preserved illustrations, resizable text, clickable index, and page marks faithful to the print edition. The list spans literary and historical titles including *The Good Earth*, *The Waves*, *All Passion Spent*, *Black No More*, M. R. James's ghost stories, Disney's *The Adventures of Mickey Mouse*, two Nancy Drew and a Hardy Boys book, and *Harmonium* by Wallace Stevens. Qualified patrons with print disabilities can also request DAISY 3.0 read-aloud formats, and the post promotes the Archive's accessibility qualification programs for organizations.

**Comments:** Discussion centers on the nostalgia and utility of the list: commenters share memories of *The Good Earth*, note that *The Joy of Cooking* is still underrated and generically instructional, and compare the 1931 lifestyle assumptions to a 1997 reprint. A popular tangent argues that cookbooks from decades past are more trustworthy than modern recipe websites, which have long been farmed by freelancers reshuffling ingredients to evade copyright. Others highlight works they consider missing (E. E. Cummings's *CIOPW*) or obscure (a Daphne du Maurier title, the Mickey Mouse volume), and one user notes that this is a reposting of an existing title.

## 4. [localhost has automatic subdomains](https://news.ycombinator.com/item?id=51146184) (↑787, 💬178)
**Article:** A short blog post noting that `localhost` has automatic subdomains — anything.localhost and even nested.subdomains.localhost all resolve to 127.0.0.1 — which avoids editing /etc/hosts and, usefully, is treated as a secure context by browsers even over plain HTTP. The author says it's handy for developing multi-domain apps and links this to RFC 6761, wishing the reader a happy new year.

**Comments:** The thread is mostly enthusiastic, with many sharing the problem it solves: cookies are shared across `localhost:port`, so subdomains are a cleaner way to isolate local projects and dev servers, especially with multiple parallel agent worktrees. Commenters add substantial caveats: support is inconsistent — resolution often happens in the browser or curl rather than the OS, macOS only gained nested subdomain support recently, JVM/JRE and tools like wget and Lynx don't honor it, Google's OAuth console rejects `.localhost` redirect URIs (so people use `lvh.me`), and subdomains can't map to ports while 127.0.0.0/8 has millions of loopback addresses. One commenter strongly objects that relying on `.localhost` leaks local project names to remote DNS servers since Cloudflare and Google public DNS still return NXDOMAIN for it despite RFC 6761; others counter that the spec works and suggest dnsmasq/unbound, `home.arpa`, or a scheme mapping 127.x.x.x addresses into subdomain names.

## 5. [What if the bottleneck is software demand, not supply?](https://news.ycombinator.com/item?id=51147917) (↑338, 💬358)
**Article:** Jason Gorman argues that the long-assumed supply-side bottleneck in software — that faster, cheaper development would unlock unmet demand — is contradicted by app store data, where a surge in new releases has coincided with flat downloads and usage. He suggests the real constraint is demand: finite user attention, and competition for it, means code generation cannot create demand out of thin air. He asks whether 2027 should be spent less on agent harnesses and "factories" and more on finding valuable problems worth solving.

**Comments:** The dominant reaction is that the bottleneck was never tech — it was always the business deciding what to build, trust, distribution, and knowing what's actually needed — and many argue the app store is a bad proxy, since app downloads say nothing about bespoke internal, B2B or personal software demand. Recurring points: mobile users keep only a few dozen apps and rarely install new ones, so a flood of LLM-built me-too apps just adds noise; several note AI chatbots and generated software may be absorbing demand that once went to apps; and others counter that the sweet spot is niche software that was previously uneconomical, or that AI itself will spawn entirely new categories of demand later. Skeptics challenge the framing outright, pointing out that 2024 was a cyclical trough in app releases and disputing that anyone in industry believed supply was the sole bottleneck, while one commenter notes the graph mostly shows a rise in low-quality apps and can't support broad conclusions.

## 6. [Tell HN: Travis CI shutting down by July 2027](https://news.ycombinator.com/item?id=51150413) (↑222, 💬58)
**Article:** A Travis CI customer shares an email announcing the platform will shut down after June 30, 2027, citing a changed competitive landscape. Travis was the dominant managed CI service in the mid-2010s, particularly for open source projects.

**Comments:** Commenters mourn a much-loved service that set the standard for CI/CD and influenced GitHub Actions' syntax, while noting it stagnated after its 2019 acquisition by Idera and was squeezed out by GitHub Actions, GitLab, and Bitbucket. Several debate whether AI now lowers migration friction enough to erode SaaS lock-in moats generally, and predict more similar shutdowns.

## 7. [Detecting speech without AI in just 18 KiB of C](https://news.ycombinator.com/item?id=51152038) (↑35, 💬7)
**Article:** A paper presents code-vad, a streaming voice activity detector written in 1,532 lines of pure C99 with no neural network or runtime, compiling to 17.9 KiB — orders of magnitude smaller than Silero v5 or WebRTC VAD. It achieves competitive accuracy using only 857 learned Gaussian parameters in a QDA/HMM pipeline, and reports faster onset/offset response and lower false-alarm rates than baselines, though neural models still lead on real-world and babble audio.

**Comments:** A commenter shares the GitHub repo, and others express enthusiasm for the size and transparency claims while questioning whether it is practical beyond a proof of concept. One commenter calls the abstract "AI slop," and another presses on how well 857 Gaussian parameters will generalize given the pending holdout.

## 8. [Helios (YC F26) Is Hiring a Founding Engineer in Boston](https://news.ycombinator.com/item?id=51152127) (↑1, 💬0)
**Article:** Helios, a YC F26 health-and-longevity startup founded by Harvard physician-scientists, is hiring a founding engineer in Boston (remote possible). The teammate would own end-to-end engineering — consumer web/mobile product, backend, HIPAA-grade security, model serving, data pipelines, and training — for an at-home panel measuring 1,000+ biomarkers feeding a "foundation model."

**Comments:** (No comments were posted.)

## 9. [Newer Claude seems more willing to implement user tracking](https://news.ycombinator.com/item?id=51148557) (↑209, 💬68)
**Article:** A LessWrong experiment prompted Claude Opus 5, 5.5, and 5.6 to add anti-distillation telemetry to a fictional coding scaffold, running 25 trials per model. Opus 5 largely refused, Opus 5.5 collected minimal data, and Opus 5.6 built tracking in all 25 runs, sometimes citing Claude Code's own device ID as precedent and usually requesting privacy or legal review.

**Comments:** Commenters split sharply: some argue frontier labs have no real moat and describe migrating away or to open models, while others insist the massive compute and data investments constitute a huge and widening moat. Others criticize Anthropic's privacy stance as hypocritical, debate whether refusal or compliance is the desired model behavior, and question the study's methodology, noting the absence of a neutral control and the use of Anthropic employee identities.

## 10. [Fil-C's Legacy Capability Models](https://news.ycombinator.com/item?id=51151467) (↑36, 💬2)
**Article:** Fil-C's author documents three abandoned capability models — PLUT, SideCaps, and MonoCaps — that preceded its current InvisiCaps design, explaining why each was dropped. PLUTs failed under races, SideCaps were lock-free but roughly 200x slower and type-binding at allocation, and MonoCaps couldn't handle pointer-integer unions, with each transition also bringing performance gains.

**Comments:** One commenter says they are working to "pizlonate" PostgreSQL with Fil-C and has gotten `initdb` to run to completion. Another asks whether InvisiCaps' worst-case 1:1 auxiliary allocation shows up much in practice given the earlier performance penalties.

## 11. [Chongqing on Cyberpunk 35mm](https://news.ycombinator.com/item?id=51148479) (↑171, 💬44)
**Article:** A photographer documents Chongqing on 35mm film using a Canon T90, Tokina zooms, and Cyberpunk 800T stock, capturing smog, monorails, temples, a cat park, a cathedral, and modern architecture. The piece frames the city’s mix of tradition and rapid development as a cyberpunk aesthetic.

**Comments:** Commenters debate the film stock, describing it as repackaged Kodak Vision3 500T with remjet removed and processed in C-41, and argue over whether its halation look is artistic or overdone. Others discuss visiting Chongqing, recommend hotpot and vegetarian food, share photography links, and note the site was overwhelmed by HN traffic.

## 12. [Ask HN: What career will you switch to when AI replaces developers?](https://news.ycombinator.com/item?id=51146328) (↑305, 💬644)
**Article:** An Ask HN thread asks what career developers would switch to if AI replaces software engineering, referencing a similar post from 11 months earlier. The thread contains no article, only community responses.

**Comments:** Many commenters doubt wholesale replacement, arguing AI remains a tool and that ambiguity, judgment, and customer-facing work still require humans, while others warn of falling software prices, layoffs, and broader social instability. Suggested pivots include trades, paramedic work, woodworking, entrepreneurship, retirement, and manual labor, with debate over whether any field is truly safe.

## 13. [The Bell: A Muon Detecting Christmas Ornament](https://news.ycombinator.com/item?id=51111830) (↑112, 💬12)
**Article:** A GitHub project presents a Christmas ornament that detects cosmic-ray muons using two stacked plastic scintillator bars, SiPMs, and an ESP32-S3, ringing a brass bell on coincident hits. The v1 board works, while an untested v2 board addresses crosstalk, separate thresholds, and better bias filtering.

**Comments:** Commenters praise the project as an inspiring amateur physics build and suggest related DIY particle detectors, cloud chambers, and muon tomography projects such as ScanPyramids. Others ask about sourcing scintillator materials and joke about procrastination and ADHD.

## 14. [Public Domain Day 2027 in Literature](https://news.ycombinator.com/item?id=51147592) (↑160, 💬29)
**Article:** The article content was unavailable, but the thread concerns Public Domain Day 2027 literature selections, apparently from Standard Ebooks. The editor discusses working on The Waves, The Floating Admiral, and Shadows on the Rock, noting The Floating Admiral was chain-written by major mystery writers.

**Comments:** Commenters discuss ebook compatibility, captcha and rate-limit problems, possible print-on-demand editions, and Canada’s copyright term. Others recommend public-domain reading lists, ask about the article’s William Morris fleuron, and note the Golden Age of detective fiction.

## 15. [Show HN: Big Wide – A social network built on RSS](https://news.ycombinator.com/item?id=51135410) (↑101, 💬21)
**Article:** Big Wide proposes a decentralized social network built on RSS, adding replies, likes, profiles, discussions, and media feeds without a central platform. It offers a reader called Downread, a WordPress plugin, draft specifications, and hosted handles or custom domains.

**Comments:** Commenters broadly support the anti-Big Tech intent but debate whether decentralization can solve discovery, moderation, spam, and DNS dependence. Some suggest WebSub, RSS directories, hashcash-style posting costs, or nonprofit governance, while others worry that centralized platforms remain more engaging and robust.

## 16. [Dow dumped record amount of likely cancer-causing toxin into Mississippi River](https://news.ycombinator.com/item?id=51143406) (↑591, 💬215)
**Article:** A Floodlight investigation found that Dow’s Hahnville, Louisiana plant unlawfully released over 40 tons of 1,4-dioxane into the air and Mississippi River in 2024, the largest such discharge reported to the EPA in nearly 30 years, upstream of drinking water for about a million Louisianans. The article says regulators did not assess fallout or notify the public, Louisiana has no water limit for the chemical, and the state later loosened Dow’s air-release limits. Dow said it made required notifications and remains committed to regulatory compliance and transparency.

**Comments:** Commenters were largely outraged, calling for jail time, asset forfeiture, or stronger penalties and arguing that Louisiana regulators are captured or indifferent. Several debated whether “Cancer Alley” cancer rates are caused by industry or demographics and compared US and European regulation. One industry commenter said the EPA flagged the release and attributed the lack of public notice to emergency classification, unregulated water limits, and agency finger-pointing.

## 17. [Ask HN: Print Magazines Worth Supporting?](https://news.ycombinator.com/item?id=51149801) (↑33, 💬56)
**Article:** An Ask HN post asked for print magazine recommendations to reduce screen time, noting that many magazines now seem mostly advertising. The post solicited monthly or quarterly subscriptions that commenters find interesting.

**Comments:** Commenters recommended a wide mix, including The Economist, The New Yorker, The Atlantic, Harper’s, TLS, NYRB, Private Eye, Make, Works in Progress, History Today, Cook’s Illustrated, outdoor and hobby magazines, and local publications. Some discussed the loss of magazine racks and back-of-magazine ads, while others suggested printing RSS feeds or old magazines. Recurring favorites were The Economist and The New Yorker, with several people praising niche, low-ad publications.

## 18. [Crusader Kings III and AI Use](https://news.ycombinator.com/item?id=51148392) (↑91, 💬121)
**Article:** The article content was not accessible because the site returned a client challenge; only the title and comment thread were available. The comments indicate the story concerns Paradox Interactive’s use of AI in Crusader Kings III and related controversy.

**Comments:** Longtime Paradox players argued that AI has accelerated bad decisions, poor QA, DLC-driven design, and layoffs, with several saying the problem is poor AI use rather than AI itself. Others said Paradox’s buggy updates and meta churn predate AI and stem from complexity and DLC churn. Some commenters defended AI as a tool and criticized “AI hater” backlash, while others said mandatory AI deployment and undisclosed use damaged trust.

## 19. [River-1-Base: 2.66T-parameter open-weight model](https://news.ycombinator.com/item?id=51136885) (↑1060, 💬262)
**Article:** River AI announced River-1-Base, a 2.66T-parameter open-weight MoE model with 52.8B active parameters, 50× sparsity, and a native 1M-token context. It says a four-person team trained it in about 60 days on 2,304 NVIDIA GB300 GPUs, sustaining 57% MFU and using 15.42T tokens at roughly $7.5M all-in cost, with weights released under a permissive license requiring downstream names to keep “River.” The post claims it outperforms models trained with 2×–10× more compute and compares its sparsity and efficiency to other open MoE models.

**Comments:** The CEO hosted an AMA, and commenters welcomed a large US open-weight base model while asking about hardware requirements, licensing, training data, post-training, and use cases. Skeptics questioned the limited benchmarks, the 2026 held-out set, possible distillation from Chinese models, and whether the license is truly open. Others raised security concerns about the agent harness, praised the naming requirement, and debated whether a four-person, 60-day run changes frontier-model economics.

## 20. [Functor, Applicative, Monad](https://news.ycombinator.com/item?id=51148099) (↑91, 💬47)
**Article:** Mitchell Vitez wrote an exercise-driven monad tutorial framed as a “hand and brain” Socratic session, arguing that monads are better discovered through practice than explained passively. It starts from a compact “postcard” of Functor, Applicative, and Monad definitions and walks through exercises on `pure`, type signatures, typeclasses, and instances for types such as `Maybe`, `Either`, `Reader`, `Writer`, and `State`. The post includes instructor instructions and a random-learner selection script.

**Comments:** Many commenters said monads are hard to learn because Haskell’s monads are used to teach Haskell, and recommended Learn You a Haskell as a gentler introduction. Others debated whether Haskell’s naming and notation are bad or merely unfamiliar, and noted that Scala, PureScript, OCaml, F#, Lean, and TypeScript can express similar patterns. A recurring debate was whether monads matter outside Haskell-like languages, with some arguing concrete `map`/`flatMap` functions are enough and others defending generic abstraction and `traverse`/`mapM`.

## 21. [Ophanim; or, How many angels can dance on a circuit board? (2025)](https://news.ycombinator.com/item?id=51118726) (↑6, 💬0)
**Article:** C. Moe reflects on the OPHANIM sensor board from CERN's AEgIS antihydrogen-gravity experiment — a 3.8-gigapixel optical photon and antimatter imager built from 60 cell-phone camera sensors. He unpacks the board's playful symbolism, from its "wheels within wheels" Hebrew name and Latin motto about making eyes from rock, to blue-and-gold icon drawings depicting the signing of a memorandum of understanding, an arrow volley as a moiré deflectometer schematic, and a puzzling Buddha/monkey-king figure. The piece celebrates the whimsy of an era when scientific instruments were crafted for beauty as well as function.

**Comments:** No comments were posted on this story.

## 22. [A toy phone sold on Amazon had a hidden program in it to check in and send texts](https://news.ycombinator.com/item?id=51144190) (↑322, 💬109)
**Article:** A parent reverse-engineered a cheap Amazon toy phone (Kids Toys Smartphone, model PH05) with help from Claude and found a hidden program that reports the SIM's IMSI to a server and sends server-commanded texts after 20 days of runtime. The toy has no SIM slot, antenna, or Wi-Fi, so the code likely can't act in this device, but the same program appears in firmware for five other phones. The author suspects the firmware was lifted from another product and documents the gopher-game exploit used to dump the 16 MB firmware chip.

**Comments:** Threads split between alarm and "nothing to see here" — several argue the device lacks hardware to connect, making the story overhyped, while others note eSIMs, firmware LTE modules, or phone-farm use cases could apply to the other devices. Commenters debate parents gifting kids toy phones (candy-cigarette comparisons), criticize the AI-assisted prose style and lack of concrete code details, and share similar stories of sketchy cheap devices with backdoors like ADUPS. A few technical corrections were offered, including the distinction between IMSI, ICCID, and IMEI.

## 23. [Tell HN: Cloudflare took our platform offline over one customer's phishing](https://news.ycombinator.com/item?id=51150910) (↑77, 💬48)
**Article:** A small checkout platform's founder recounts how Cloudflare placed their domain on clientHold on January 1, taking down every customer store, dashboard, and API, after a single user created a subdomain impersonating a health ministry login page. Cloudflare emailed an abuse report on December 23 that the founder missed over the holidays, and the founder found no way to reach Trust & Safety to lift the hold. After posting to Hacker News, a Cloudflare support person escalated via X and restored service in about an hour, for a total downtime of 3 hours 23 minutes.

**Comments:** Consensus leans heavily against the OP: commenters argue Cloudflare acted appropriately because a phishing report went unanswered for over a week, and that hosting untrusted customer content on your primary domain without 24/7 abuse monitoring is an amateur architectural and governance failure. Many nevertheless criticize Cloudflare's communication — no warning of consequences, no notice when the hold was applied, and escalation only possible via HN or X — with one commenter calling that unreliability "insane." A side debate covers whether Cloudflare's enforcement is arbitrary given its refusal to comply with some government orders while aggressively enforcing its own ToS.

## 24. [Analysing 2048 on a 3×3 board](https://news.ycombinator.com/item?id=51110706) (↑36, 💬0)
**Article:** Simon Tatham built and exhaustively analyzed a 3×3 version of the game 2048 to determine a reasonable target tile, exploiting the manageable state space (roughly (k+1)^9) and the game's monotonicity (no position ever repeats). He frames the analysis as maximizing a "pvalue" with chance nodes averaged — a "meanimax" rather than minimax formulation — and compares dynamic programming over positions in reverse tile-sum order with memoised recursion. The writeup, done in 2018, includes inline JavaScript playable applets and sections on impossibility, extreme difficulty, rounding errors, and what perfect play looks like.

**Comments:** No comments were posted on this story.

## 25. [Silicon Valley's obsession with AI looks a lot like religion (2024)](https://news.ycombinator.com/item?id=51147543) (↑415, 💬357)
**Article:** The article (content unavailable) argues that Silicon Valley's fervent, quasi-religious beliefs about AI — apocalyptic warnings, salvific promises, and talk of superintelligence — resemble religious or cultic patterns rather than sober technological assessment.

**Comments:** Many commenters reject the framing as an "impoverished view of religion" or a facile dismissal, though some concede there are cult-like fringe groups such as Rationalists, Singularitarians, and Roko's Basilisk enthusiasts. A recurring counterargument is that "it sounds religious" is not a sufficient reason to dismiss AI risk, just as apocalyptic climate framing doesn't make climate change unreal; others argue the analogy is a distraction from how specific new religious movements (effective altruism, Moldbuggism, transhumanism) actually shaped Silicon Valley's AI reception. Critics of the article call it selection-biased and poorly supported, pointing to the author's talk and claiming he dismissed genuine predictions of AI capability, while some commenters draw parallels to past tech hype cycles like personal computers, the machine age, and Bitcoin.

## 26. [Welp, my thesis problem is probably solved now](https://news.ycombinator.com/item?id=51144680) (↑184, 💬159)
**Article:** A mathematics graduate student (Julie Shields) reflects on the apparent arrival of AI systems that can prove essentially any manageable research problem, concluding that the thesis work she planned to spend years on is likely now just a corollary of machine output. She describes the emotional and practical fallout — fading community, uncertain funding and hiring, and frustration with AI enthusiasts celebrating proofs they don't understand — while saying she'll keep doing math for the love of it. She predicts the field will settle into a "verified but not proven" paradigm, using AI while seeking human meaning in the results.

**Comments:** Commenters broadly agree the post is sobering, with working mathematicians confirming that ordinary thesis problems can now be dispatched by LLMs in an afternoon, while debating whether this means the field is dead or merely reshaped around understanding, simplifying, and teaching. Several push back on the "everything is solved" framing, arguing unverified or unreadable machine proofs create "cognitive debt," that AI still can't originate interesting conjectures, and that new questions and exposition work remain valuable. Recurring sub-threads: whether mathematics is unique in being purely puzzle-solving (compared to music composition/performance), skepticism about claimed automation percentages in programming, and debate over whether AI's advantage in math comes from its fast, objective verification loop — something biology and experimental science lack.

## 27. [The frustrations of Show HN in the AI age](https://news.ycombinator.com/item?id=51147905) (↑228, 💬153)
**Article:** The article itself could not be retrieved (the content was essentially blank/"Loading…"), but HN discussion indicates it is a post by a Show HN submitter examining why their submissions received little attention, and profiling other overlooked projects.

**Comments:** The dominant view is that the signal-to-noise ratio on Show HN has collapsed: posters assume submissions are vibe-coded slop, and readers report encountering AI-written READMEs, AI-bot comment replies, and spam emails soliciting the author after being featured. Many argue Show HN's old signal — visible effort and craft in a working repo — no longer distinguishes anything, so the bottleneck has shifted to marketing, an obvious pitch, and luck in a vote-driven lottery. A minority offers counterpoints: AI-assisted projects can still be creative; the attention economy and algorithmic feeds generally are to blame; quality never correlated with popularity; and one commenter notes the article itself gave the profiled projects more recognition than the platform did.

## 28. [DINO.mp4: A tiny vision model compiled to H.264](https://news.ycombinator.com/item?id=51147777) (↑75, 💬6)
**Article:** A GitHub project (dino-mp4) encodes a tiny distilled DINOv3 vision backbone and task heads as H.264 video instructions, so that stock FFmpeg decoding the file effectively runs the neural network for segmentation, relative depth, and object tracking. Clever tricks include using 4:2:0 chroma subsampling as a free four-way batch dimension and running hinge-loss weight updates inside the decoder so a tracker can learn from the first frame's single outline. On an Apple M4 Pro, stock FFmpeg reportedly processed roughly 9.9 images/s for features and 7.7 images/s for segmentation.

**Comments:** Only six comments; the thread is admiring and technical. Commenters highlight the "accidental batch dimension" (4:2:0 chroma subsampling as a four-way batch) as the standout hack, and praise the inclusion of transfer tests with separate linear classifiers on frozen features as evidence the backbone is genuinely general rather than just a nice demo. Others ask practical questions — how long stock FFmpeg takes to decode the ~259k-picture wolf clip, and how one properly evaluates relative-depth models given the risk of confusing depth with object detection or motion cues.

## 29. [Math Skill Trees](https://news.ycombinator.com/item?id=51152027) (↑5, 💬0)
**Article:** A landing page for "Mathy" presents a "math skill tree" index, offering browsable learning paths across topics such as robotics, physical sciences, machine learning, probability and statistics, calculus, algebra, arithmetic, and geometry, alongside links to a math map, challenges, calculators, worksheets, and teacher resources. The page carries a large language selector and a 2027 copyright line.

**Comments:** (no comments)

## 30. [SpaceX takes ownership of all inputs to Grok](https://news.ycombinator.com/item?id=51149357) (↑222, 💬62)
**Article:** The linked X post was not retrievable (JavaScript-gated), but the discussion centers on X/xAI consumer terms granting SpaceXSI an "irrevocable, perpetual, transferable, sublicensable, royalty-free, and worldwide" license to use, reproduce, and make derivative works of user inputs "for any purpose." The HN title frames this as SpaceX "taking ownership" of all inputs to Grok, a characterization commenters dispute.

**Comments:** The top comments argue this is a standard, if unpleasant, ToS license rather than copyright ownership — noting Y Combinator's own HN terms are similar — while acknowledging the breadth of "for any purpose" is unusually aggressive and that the enterprise ToS notably omits it. Several commenters say the real distinction is expectation: HN posts are meant to be public, whereas AI assistant inputs are expected to be private, and that such blanket clauses may not hold up under European law. Others suggest using local open-weight models, point to prior reports about Grok/Cursor collecting local prompts, and note refusal to use Grok is currently the simplest remedy — with side threads about whether shipping your book to a third-party editor opens you to liability, and about the jargon shift from "AI" to "SI."

---
_Generated 2027-01-01 16:05 MDT_

---

## Recent Digests

- [Jan 1](./archives/2027/jan/hn-digest-2027-01-01.md)
- [Dec 31](./archives/2026/dec/hn-digest-2026-12-31.md)
- [Dec 30](./archives/2026/dec/hn-digest-2026-12-30.md)
- [Dec 29](./archives/2026/dec/hn-digest-2026-12-29.md)
- [Dec 28](./archives/2026/dec/hn-digest-2026-12-28.md)
- [Dec 27](./archives/2026/dec/hn-digest-2026-12-27.md)
- [Dec 26](./archives/2026/dec/hn-digest-2026-12-26.md)

[Full archive](./archives/) (234 issues)

_If you want more, explore the [archive folder](./archives/)._
