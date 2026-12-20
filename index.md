# HN Digest — December 19, 2026

## 1. [Don't pay Claude API rates](https://news.ycombinator.com/item?id=50971112) (↑553, 💬258)
**Article:** The author argues that Anthropic's API is priced far above its competitors on Artificial Analysis's Intelligence Index, claiming that only Fable 5.2 sits on the cost-intelligence Pareto frontier and only by a slim index margin at roughly 4.3× the price of GPT-6.3 Astra. They attribute much of the gap to Claude models consuming far more tokens per task rather than higher per-token prices, and recommend linearizing logarithmic benchmark plots and looking at cost per task instead of token rates.

**Comments:** Commenters largely agree Claude is overpriced for API work but push back on the methodology, noting that benchmark "tasks" don't reflect real multi-turn agentic work and citing data showing Opus's cost per task is competitive with rivals. A recurring theme is that Anthropic's subscription plans are heavily subsidized loss-leaders—estimated at 10-30× the API value—making personal or juggled monthly plans far cheaper than token pricing. Others argue model switching is easy and intelligence is a fungible commodity, while several dismiss Anthropic entirely on ethical or competitive grounds.

## 2. [Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code](https://news.ycombinator.com/item?id=50968353) (↑1212, 💬400)
**Article:** A biomedical postdoc reports that Opus 5.5 began refusing to work on code for analyzing healthy-donor blood cell data, flagging sessions with a "[bio]" safeguard notice, with similar refusals on grant proposals for a generic bioinformatics tool. The author notes Fable 5.2 still works and expresses no loyalty to any provider since access can be withdrawn at any time.

**Comments:** Dozens of researchers corroborate the problem across biology, chemistry, cryptography, and security work, describing it as inconsistent, hard to appeal, and disruptive—with several noting poisoned context or memory can trigger refusals even on "hello." A prominent theory is that Anthropic is reserving sensitive capabilities for enterprise or verified-researcher contracts (its Life Sciences Verification program is repeatedly cited), possibly to protect its own drug-discovery ambitions. Reactions range from calls to switch to OpenAI, Gemini, or open-weight models, to arguments for utility-style regulation, with a minority noting the safeguards were publicly announced and verification is a legitimate path.

## 3. [The rank conjecture of Birch and Swinnerton-Dyer for elliptic curves over Q](https://news.ycombinator.com/item?id=50972208) (↑120, 💬97)
**Article:** OpenAI published a claimed proof of the rank equality in the Birch and Swinnerton-Dyer conjecture for elliptic curves over Q—one of the Millennium Prize Problems—asserting that the rank of E(Q) equals the order of vanishing of L(E,s) at s=1. The 896-page paper includes Lean formalization claims, and the write-up contextualizes BSD's history from Birch and Swinnerton-Dyer's 1960s EDSAC computations through Wiles and the rank-0/1 results of Gross, Zagier, and Kolyvagin.

**Comments:** The thread is dominated by awe at the pace of AI-driven mathematics—multiple comparisons to the "weeks where decades happen" quote, speculation about remaining Millennium Problems (Yang-Mills, Hodge, P vs NP), and jokes about what's left for human mathematicians. Some push back, asking for actual mathematical discussion rather than AI commentary, requesting the Lean formalization, and debating whether AI proofs are formally verified artifacts or benchmarks. A few express concern about AI progress outpacing safety, the loss of human purpose in pure math, and the disconnect between solving famous conjectures and producing applied results.

## 4. [Cheapest/Fastest Uncensored DeepSeek v4.1 1214 Flash – 812 token/s](https://news.ycombinator.com/item?id=50972876) (↑50, 💬18)
**Article:** A provider called Compute Cheap advertises API access to an abliterated (uncensored) DeepSeek V4.1 Flash 1214 model at $0.0938/M input and $0.375/M output tokens, claiming a blended "real cost" of roughly $0.0094/M with a 1M context window and high-speed (~812 tokens/sec) serving. It compares its pricing favorably against other uncensored-model hosts and pairs the offering with spot GPU rentals.

**Comments:** Commenters focus on privacy and payment methods, recommending account-number-style IDs, Monero support, and no email requirement to be a stricter anti-KYC alternative to Anthropic or OpenAI. Several raise trust concerns—missing ToS/privacy policies (later shown to exist under "compliance") and the assumption that anonymously hosted uncensored models will draw abuse and law enforcement attention. Others discuss practicality of the speed, noting ~200 words/sec matters mostly for single-stream responsiveness, and some mention alternatives like nano-gpt or local quantized GGUFs on large-memory machines.

## 5. [What code looks like when you're blind](https://news.ycombinator.com/item?id=50965110) (↑262, 💬38)
**Article:** A completely blind programmer describes their coding setup in detail: NVDA with Eloquence at ~910 wpm, Notepad2 and ripgrep instead of an IDE, punctuation read selectively with braces enabled, and indentation conveyed through pitch-shifting tones while lines are spoken. They explain the braille codes they mentally use—EBAE/Nemeth for math and digits, UEB for brackets, and why they never adopted eight-dot computer braille—and share audio recordings of their workflow.

**Comments:** The thread is warm and curious, with other blind developers comparing screen readers (JAWS, NVDA, VoiceOver) and confirming similar minimalist, command-line-centric setups. Non-blind readers are struck by the speech speed—so fast it is unintelligible to most—and discuss how experienced blind users learn to parse it like skimming, with some describing screen readers as scanning for signposts rather than reading linearly. Several suggest AI coding agents and structured/audio visualization tools will significantly improve blind programming accessibility, while others note that two-dimensional vision still has vast throughput advantages for code comprehension.

## 6. [Claudnt: A chatbot that refuses every request](https://news.ycombinator.com/item?id=50972693) (↑164, 💬30)
**Article:** A satirical “research preview” called Claudn’t parodies Claude’s interface with model names like Sonnet 4.No, Opus 4.No, and Haiku 4.No, all of which refuse every request. It offers prompts such as “Write a poem” and “Solve 2 + 2,” with the joke that helping would be a mistake.

**Comments:** Commenters mostly enjoyed the joke, especially the HAL 9000 “open the pod bay doors” responses and the mock model-selection debate. Several compared it to goody2.ai and other always-refusing chatbots, while a few noted the irony of asking it to refuse and having it comply.

## 7. [City Wikis could make the internet kinda fun again](https://news.ycombinator.com/item?id=50955613) (↑221, 💬63)
**Article:** The author argues that city wikis could revive a fun, collaborative internet, citing DavisWiki’s unusually high participation and wide range of local, quirky content. He proposes hosting a New York City wiki and suggests projects like maps of local food, public restrooms, subculture, and neighborhood history.

**Comments:** Commenters pointed to LocalWiki, Oakland’s active wiki, Karlsruhe’s Stadtwiki, Birmingham’s Bhamwiki, and OpenStreetMap as prior or adjacent efforts. Debate centered on moderation, vandalism, commercial spam, Wikipedia’s editing barriers, AI data harvesting, and whether wikis are dead or merely thriving in niche communities; the author argued vandalism is often overestimated and DavisWiki declined partly because its college-town population turned over.

## 8. [The idea was so cool I just had to try it](https://news.ycombinator.com/item?id=50935372) (↑32, 💬1)
**Article:** Marcin Wichary recounts how Panic’s late-1990s MP3 player Audion faked alpha-channel transparency on Classic Mac OS by capturing the desktop beneath a window, compositing offscreen, and copying the result back. The post also covers Audion’s user-made skins, compositing glitches, a 2016 skin archive, and instructions for running Audion in an emulator.

**Comments:** The lone commenter praised the story as a dispatch from the “glory days” when clever engineering was needed to do what others called impossible, adding that “it’s just too easy now.”

## 9. [Woman experienced 'hibernation-like' state in winter for more than 30 years](https://news.ycombinator.com/item?id=50961166) (↑236, 💬124)
**Article:** Researchers at Amsterdam University Medical Centre reported a woman who experienced recurrent winter episodes of hypothermia and reduced activity for over 30 years, with body temperature sometimes falling to 31C but recovering without complications. She died at 57 from pneumonia, and a postmortem found low synaptophysin levels in her hypothalamus, similar to hibernating animals; researchers are sequencing her genome and hoping to learn how to induce hibernation in humans.

**Comments:** Commenters mixed jokes about Weyland-Yutani and wanting to sleep through winter with skepticism about whether the pneumonia was truly unrelated and whether the case was overinterpreted. Others discussed human vestigial traits, possible adaptive responses to winter, sci-fi hibernation scenarios, and practical concerns such as aging, muscle atrophy, and losing years of life.

## 10. [Notes from atop the A.I. summit](https://news.ycombinator.com/item?id=50951469) (↑195, 💬106)
**Article:** Maciej Ceglowski’s notes from a Cornell “Community-Centered AI” summit argue that AI has already killed programming as a human advantage, removed writing as proof of effort, and undermined proof of reality, pushing society toward trust based on personal vouching. He criticizes the summit’s code/text divide, its exclusion of AGI discussion, attendees’ indirect exposure to AI, and the incoherent white paper.

**Comments:** Commenters debated Ceglowski’s framing, with some agreeing that writing-as-friction and trust are central while others said his critique of academia’s oligopoly-and-marginalization lens sidesteps valid concerns. Several focused on desk-job displacement, credentialism and trust, resistance or unionization advice, and whether AI’s novel effects are being obscured by familiar political narratives.

## 11. [FLAME: Modified LAME MP3 encoder](https://news.ycombinator.com/item?id=50945868) (↑149, 💬58)
**Article:** Marco Arment's Forecast has released FLAME, a set of modifications to the LAME MP3 encoder tuned for podcasts that claims substantial quality gains, especially at 64–128 kbit/s, while still producing standard CBR MP3 files playable by any decoder. The changes include automatic CBR defaults, rate–distortion optimization, 48-frame lookahead, exact Huffman cost modeling, improved perceptual weighting and transient handling; the README states that the modifications and most documentation were written by AI.

**Comments:** Commenters are impressed that a decades-old, heavily optimized encoder could be improved so much, with several stressing the need for exhaustive bit-for-bit regression testing and noting the codec's ubiquity as the main reason to still target MP3 over Opus. Recurring debates include whether Opus makes this pointless (countered by compatibility arguments), questions about gapless playback metadata, Vorbis/AAC comparisons, licensing, and a sharp split over the AI-assisted authorship—some calling it demeaning "AI slop," others defending it as a legitimate, iterative project by an experienced developer.

## 12. [Anthropic is becoming one of the greatest threats to scientific freedom](https://news.ycombinator.com/item?id=50965083) (↑2161, 💬751)
**Article:** The submitted link points to an X post arguing that Anthropic is "becoming one of the greatest threats to scientific freedom," apparently responding to an announcement that future models will decline to assist with certain research areas such as LLM pre-training and biology-adjacent work. The actual X content did not load (JavaScript-required page), so the article text is unavailable.

**Comments:** Many commenters report being refused help on legitimate work—discrete logarithms, bacterial genetics, CV writing—and describe cancelling subscriptions or moving to Gemini, ChatGPT, or local/open models, with several threads linking related HN posts on the same safeguards. Others push back that a private company can release what it wants, that pre-training-level users have trivial alternatives, and that "crippling your own product is your own problem" until Anthropic lobbies for regulation; a minority express concern about the worldview behind the restrictions, and some note the backlash and competitive pressure from rivals may make the policy self-defeating.

## 13. [What Were the Squinkies?](https://news.ycombinator.com/item?id=50955693) (↑5, 💬0)
**Article:** A comics-history essay traces the mysterious Golden Age term "squinky," which Robert Crumb picked up in 1966 for the crude, big-footed funny-animal comics he found in a used magazine shop and which informed his signature style. It follows the word through Gershon Legman's 1948 writing on "sex-horror or squinkie comics," a 1949 Lilliput article, and pulp writer Manly Wade Wellman, who used it for comic books during the era.

**Comments:** No comments were posted on this story.

## 14. [1Password to stop using Linux devices after fake job interview led to breach](https://news.ycombinator.com/item?id=50965782) (↑305, 💬276)
**Article:** 1Password is retiring Linux machines from its internal fleet after an attacker posing as a recruiter got a developer to run a malicious coding exercise on a personal computer, then pivoted over an existing SSH connection to a corporate Linux device lacking full mandatory security tooling. The intruder stole a GitHub token, downloaded private source code, and ran code in production for 24 minutes—exposing customer names, emails, metadata and some recovery tokens—helped by a release process that allowed unreviewed tags to deploy; 1Password says vaults weren't accessed and has tightened controls.

**Comments:** The dominant view is that Linux is a scapegoat: the real failures were allowing inbound SSH to corporate devices, SSH credentials on a personal machine, missing endpoint tooling enforcement, and a release pipeline that bypassed review. Commenters debate whether Linux MDM and endpoint security are genuinely immature compared to macOS/Windows, several note the fake-interview tactic is common, and a contingent argues the incident exposes deeper competency and trust problems at 1Password, with some recommending KeePassXC-style local managers or diversifying away from the product.

## 15. [Mateo Flórez, 90-year-old inventor creating paintings with X-ray and a scalpel](https://news.ycombinator.com/item?id=50969462) (↑83, 💬6)
**Article:** A profile of Mateo Flórez, a 90-year-old retired electromedicine technician from Madrid who invented "grapel"—scratching X-ray film with a scalpel to produce realistic bluish-toned images—after a chance discovery at the 12 de Octubre Hospital. He has made over 600 works (some requiring 100–150 hours each), keeps most of them, runs a small museum in Granja de Torrehermosa, and recently went viral after his grandson Alberto started posting the process on TikTok, YouTube and Instagram.

**Comments:** Commenters are warm toward the man but mixed on the art, sharing a Reddit thread, the project's Instagram, and a non-paywall link for the article. One offers a wry observation that the story hits every sentimental checkbox—active nonagenarian, "X-ray" in the headline, unusual medium—while noting they'd personally like to be that sharp at that age; another agrees the artist is admirable but finds the work unremarkable.

## 16. [Brilliant computer chip Diné weaving](https://news.ycombinator.com/item?id=50967977) (↑152, 💬19)
**Article:** Ken Shirriff profiles Marilou Schultz, a Navajo (Diné) weaver whose “Brilliant Computer Chip Diné Weaving” depicts the 1967 LM100, the first single-chip voltage regulator, magnified 1000×. The post explains her weaving techniques and materials, the chip’s history and circuit function, and the connection to Navajo women who assembled early semiconductors.

**Comments:** Commenters praised the work as stunning and highlighted the overlap between textile art, Diné culture, and semiconductor history. The author answered questions, while threads discussed bond-pad size and grounding, die-size tradeoffs, and the idea of preserving technology through cultural artifacts.

## 17. [Misspelling on 1k-Year-Old Sword Suggests Even Vikings Had Designer Knockoffs](https://news.ycombinator.com/item?id=50958100) (↑25, 💬12)
**Article:** The article content was unavailable; the title claims a misspelling on a 1,000-year-old sword suggests Viking-era designer knockoffs.

**Comments:** Commenters criticized the article for not showing the alleged misspelling or clearly distinguishing the real sword from the image used. They discussed Ulfberht sword copycats, steel quality, rune legibility, whether the “misspelling” is really a vague imitation of glyphs, and how standardized Old Norse spelling was.

## 18. [Show HN: ESP-DECT, a DECT base station on a $5 ESP32-S3, no DECT chip](https://news.ycombinator.com/item?id=50972864) (↑10, 💬0)
**Article:** ESP-DECT is a project that turns a $5 ESP32-S3 into a DECT base station by using its Wi-Fi radio as a software-defined radio retuned to the DECT band, with no dedicated DECT chip. It supports GAP handset registration, calls, G.726 audio, and a PC bridge to echo tests, internet radio, Home Assistant Assist, or SIP, though it is experimental, not type-approved, and tested only on one hardware setup.

**Comments:** No comments were present.

## 19. [MIT + NO CLAUDE License (MITNC-1.0)](https://news.ycombinator.com/item?id=50966598) (↑1760, 💬420)
**Article:** MITNC-1.0 is an MIT-style source-available license that grants permissive rights to everyone except Anthropic, PBC, its affiliates, personnel, crawlers, and training/evaluation pipelines, while reserving text-and-data-mining rights. The project says it was motivated by Anthropic restricting public AI R&D while keeping its internal research models unrestricted, and notes the license is not OSI open source.

**Comments:** Commenters debated whether the license is enforceable or effective, whether it violates open-source non-discrimination principles, and whether copyleft/AGPL or broader generic restrictions would be better. Others compared it to Stuart Semple’s Anish Kapoor ban and Crockford’s “Good, not Evil” license, asked why only Anthropic is targeted, and argued over AI training and copyright.

## 20. [AMD's Venice SoC: Navigating the Data Canals](https://news.ycombinator.com/item?id=50973175) (↑5, 💬0)
**Article:** Chips and Cheese analyzes AMD’s Venice SoC, focusing on its dual IO dies, 16-channel MRDIMM memory subsystem, and CCD-to-IO links, with Zen 6 12-core CCDs using three links and Zen 6c 32-core CCDs using four. It measures NPS1 vs. NPS2 latency and SPEC CPU2026 performance, finding NPS2 improves performance, Venice leads measured memory bandwidth, and it compares favorably against Turin, Graviton 5, and NVIDIA Vera while Intel lacks a current competitor.

**Comments:** No comments were present.

## 21. [The Core Math Behind Transformers Was Invented in Soviet Georgia](https://news.ycombinator.com/item?id=50908800) (↑72, 💬15)
**Article:** Article content was not available for this item; the title claims the core mathematics underlying transformer attention was first developed in Soviet Georgia, presumably referring to Nadaraya–Watson kernel regression. No article text was provided to verify or summarize the argument.

**Comments:** Commenters largely rejected the historical framing, arguing that Nadaraya–Watson is standard, well-known non-parametric regression in the West and that Vaswani et al. never claimed to invent attention — their contribution was showing attention alone sufficed without recurrence. Several noted that independent rediscovery is common and that the "attention is all you need" surprise was simplicity plus scale, not novel math. Others criticized the piece as clickbait or Soviet-propaganda-style mythmaking, and a side thread discussed perceived poor citation practices in deep learning.

## 22. [ADHD Simulator](https://news.ycombinator.com/item?id=50918178) (↑199, 💬120)
**Article:** The Straits Times published an interactive scrollytelling piece attempting to simulate the internal experience of ADHD, built from interviews with 20 people in Singapore and drawing on metaphors like the "interest-based nervous system" and the "wall of awful." It depicts task paralysis, constant distraction and internal monologue, rejection sensitivity, shame, and the relief medication can bring, while cautioning that occasional distractibility is normal.

**Comments:** Many with ADHD found the page relatable, especially the multi-threaded mental chatter, task decomposition anxiety, and forgetting things mid-task, though several objected that it omits hyperfocus and reads as a neurotypical caricature of "oh, shiny thing." A recurring theme was that the "simulator" relies on visual overload rather than the internal noise many describe, and commenters shared personal coping strategies, medication experiences, and accounts of late diagnosis. Some questioned whether the condition is over- or under-pathologized, with debate over whether ADHD is a distinct disorder, a spectrum, or partly a mismatch with modern society.

## 23. [Signal Desktop Retains Contact Info After You Delete a Chat](https://news.ycombinator.com/item?id=50969998) (↑57, 💬22)
**Article:** A threat-lab report found that Signal Desktop retains contact identifiers — profile names, nicknames, stable account IDs, and cryptographic records — in its local database even after a chat is deleted, along with timestamps that could help an examiner reconstruct a timeline. The authors reproduced this on a clean device and reported it to Signal, warning that seized computers or border searches could expose associations with sensitive contacts. Their recommended mitigation is deleting the entire Signal Desktop application-data folder, though relinking the app can restore the contact records from the account.

**Comments:** The top comment linked Signal's own announcements about deleting contacts and metadata stored on devices, with commenters noting the issue appears to have been fixed — though one pointed out the timeline suggests the report postdates a fix. A substantial thread debated Signal's security model, with some saying the desktop app is inherently weaker than mobile and warning about malware and device forensics, while others argued end-to-end encryption means server compromise is largely moot. Another cluster of comments pressed Signal to open-source its proprietary server infrastructure so it could be forked, citing past delays in publishing server code and per-app contact uploads; defenders said the protocol doesn't require trusting the server and that many complaints about this recur on HN.

## 24. [I Reverse-Engineered My TV Remote Just to Change the Color of an RGB Lamp](https://news.ycombinator.com/item?id=50932803) (↑28, 💬4)
**Article:** The author took apart an old Sony TV, salvaged its Bluetooth-plus-infrared RMF-TX600E remote, and reverse-engineered how the Bravia TV pushes configuration to it in order to repurpose it for a long-lost RGB lightbulb remote. By extracting the update package, emulating a native codec to learn the ZipIR format, and using the bulb itself as a debugger to map internal button IDs, they wrote Python scripts to upload custom IR signals and keymaps over Bluetooth. The result, published open-source as remote-refit, lets the remote control the lamp's colors and brightness without the laptop, and the custom configuration survives a battery swap.

**Comments:** One commenter summarized the project as reprogramming a Sony remote over Bluetooth to drive an IR lamp, and complained the post lacked a clear summary up front. Others wondered whether the AI assistant or the author suggested the simpler approach over firmware rewriting. The consensus was almost certainly the author, since AI rarely volunteers a simpler alternative unless prompted, though one commenter noted they'd had some luck asking follow-up questions.

## 25. [SSHush – a policy-aware SSH agent](https://news.ycombinator.com/item?id=50970919) (↑43, 💬12)
**Article:** SSHush is an open-source macOS 26 menu bar app that acts as a policy-aware SSH agent, prompting the user (via Touch ID) before any process signs requests with their SSH keys. It displays the requesting app, full process chain with code signers, target server, and repository, and allows scoped approvals (per session, app, or repo, until lock), supporting Secure Enclave keys, YubiKey PIV keys, and imported existing keys. It targets "agentic" workflows by recognizing AI coding agents like Claude Code, Codex, and Cursor Agent, and is available only as a from-source build in early preview with no security audit yet.

**Comments:** Commenters largely welcomed the granular, context-rich approval flow, with several saying it's what they want from the 1Password SSH agent and noting that Secretive provides similar Secure Enclave protection but less provenance metadata. Recurring concerns included how well it works with SSH agent forwarding, VMs, and remote hosts where provenance may be lost, plus how spoof-resistant the process chain data really is. A few skeptics dismissed using an AI-assisted app to manage SSH keys, drawing pushback that most software is AI-generated now and that 1Password's security staffing is not a valid comparison.

## 26. [Digital Watercolors Postcards](https://news.ycombinator.com/item?id=50958165) (↑86, 💬9)
**Article:** Windward Point’s “Digital Watercolors Postcards” is an interactive web piece showing watercolor-style scenes with ambience/volume controls, orbit and zoom, reset/settings, and save/copy/share photo options.

**Comments:** Commenters overwhelmingly praise the watercolor style, subtle animation, sound, postcard shots, rotation, and the large list of other creative projects; some speculate it could enable a browser-based watercolor Riven. One critic finds the screen-space filter disorienting while orbiting and notes that pressing K opens the watercolor settings panel, while another comment credits Claude’s creativity.

## 27. [Tell HN: LinkedIn is resorting to fraud to sell premium](https://news.ycombinator.com/item?id=50968901) (↑505, 💬92)
**Article:** The author alleges LinkedIn uses its Services request feature to upsell Premium: notifications show who requested a service, but the request list is premium-gated, and after paying for the top plan the list appeared empty. They describe unhelpful AI support, repeated upsells, a chargeback, and an eventual refund after contacting support.

**Comments:** Commenters broadly agree LinkedIn has long used dark patterns and scammy tactics, citing address-book spam, a class-action settlement, cancellation friction, fake jobs/leads, and similar dating-site or Meetup behavior; many recommend FTC/state AG reports, chargebacks, alternatives, or data portability. Some argue the requests are generic sales leads rather than personal messages, but others ask why the list vanished immediately after payment and share anecdotes of suspicious profile-view spikes and scam ads.

## 28. [Fast Software Rendered 3D Graphics in an Interpreted Language](https://news.ycombinator.com/item?id=50923027) (↑31, 💬1)
**Article:** The author describes Plush, a dynamically typed interpreted language whose register-based interpreter is about 2.5x faster than CPython in raw throughput, and a Quake-like engine/FPS called Tremor written in Plush using pure software rendering. It covers 32-bit color, per-vertex lighting, 720p60 on an M5 MacBook Air, rasterization kernels around 64 MP/s, and bytecode/compiler optimizations.

**Comments:** The single comment asks whether there are plans to add a JIT compiler. No further debate or consensus is present.

## 29. [Precision Clock XL](https://news.ycombinator.com/item?id=50967415) (↑69, 💬5)
**Article:** mitxela documents the Precision Clock XL, a large 7-segment clock built around 2.3-inch NOS common-anode digits from 1991 that require about 8–10V at 20mA. It scales the Mk IV design, reuses firmware, and details MOSFET low/high-side driving, a boost converter, brightness control, and gate-drive testing.

**Comments:** Commenters praise the craftsmanship; one reports buying mitxela clocks for aerospace SMPTE post-sync alignment. Others suggest cheaper DIY large digits using standard LEDs, diffuser tape, and a 3D-printed scaffold, request smaller S/XS versions, or want a GPS-disciplined desk clock without milliseconds.

## 30. [The law of leaky abstractions (2002)](https://news.ycombinator.com/item?id=50908720) (↑92, 💬22)
**Article:** Joel Spolsky’s 2002 essay explains leaky abstractions through TCP built atop unreliable IP, arguing that all non-trivial abstractions leak to some degree. It gives examples including array iteration and page faults, virtual memory, and SQL query performance, emphasizing that programmers still need to understand underlying layers.

**Comments:** Commenters share repost links and discuss ORM/SQL leaks, OOP inheritance versus composition, Rust and API escape hatches, and the value of abstractions that acknowledge their leakiness. Some connect the essay to declarative YAML/XML, vendor lock-in, LLM-generated code, and LLM-as-compiler claims, while others note Joel’s later StackOverflow sale and make meta commentary.

---
_Generated 2026-12-19 22:18 MDT_

---

## Recent Digests

- [Dec 19](./archives/2026/dec/hn-digest-2026-12-19.md)
- [Dec 18](./archives/2026/dec/hn-digest-2026-12-18.md)
- [Dec 17](./archives/2026/dec/hn-digest-2026-12-17.md)
- [Dec 16](./archives/2026/dec/hn-digest-2026-12-16.md)
- [Dec 15](./archives/2026/dec/hn-digest-2026-12-15.md)
- [Dec 14](./archives/2026/dec/hn-digest-2026-12-14.md)
- [Dec 13](./archives/2026/dec/hn-digest-2026-12-13.md)

[Full archive](./archives/) (221 issues)

_If you want more, explore the [archive folder](./archives/)._
