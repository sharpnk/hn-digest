# HN Digest — December 24, 2026

## 1. [OpenAI Codex now refuses to compose original music via MIDI, notation, and code](https://news.ycombinator.com/item?id=51042083) (↑249, 💬79)
**Article:** A GitHub issue against openai/codex reports that after the new "Sound" plugin integration, models refuse to compose original music via MIDI, notation, or code — even with no copyrighted material involved — instead pushing users toward generated audio. The reporter argues WAV output is not a substitute for editable MIDI/notation workflows, notes that disabling Sound via config.toml doesn't lift the prohibition, and multiple users with different models and DAWs confirm the same regression.

**Comments:** Commenters split between seeing this as deliberate copyright-risk mitigation (music copyright being far more litigious than code) and as an anti-competitive up-sell toward a segmented audio product; several report an OpenAI employee confirmed it was intentional, while another claims a staffer said they're "working on it." Workarounds were shared (prompting a DAW "production skill," using metered API endpoints instead of the Codex endpoint), alongside a broader consensus that such restrictions accelerate adoption of open-weight and Chinese models. A side thread debated claims that a "deaf" audio-less model could still compose music, and another questioned the irony of LLM-written complaints about features the LLM provider removed.

## 2. [Open-source AI backers are organizing for a Washington fight](https://news.ycombinator.com/item?id=51027595) (↑648, 💬260)
**Article:** Semafor reports that a loose coalition of open-source AI advocates — including researchers, nonprofits, Hugging Face's Clément Delangue, Mozilla, the Finney Foundation (formerly the Bitcoin Policy Institute), and the DeFi Education Fund — is organizing to educate the incoming Congress and oppose bills like the TRACE Act, which would require identity verification for downloads of models from US adversaries. The piece frames this as building a counterweight to well-funded frontier labs, notes Nvidia's Jensen Huang has been the strongest open-weights ally but is distracted by congressional scrutiny, and observes the White House appears more sympathetic than Capitol Hill.

**Comments:** The thread is largely supportive but divided, with some framing it as this generation's Crypto Wars and calling for organized collective funding of fully open AI, while others ask skeptical questions about how enforcement would actually work, whether the US even leads in open-weight models, and how to prevent misuse of capable open models. Several skeptics argue open-source AI is really about Nvidia selling more datacenter hardware rather than genuine openness, and others warn the restriction fight will extend beyond the US and into GPU/hardware classification. Notable recurring themes: distrust of both frontier labs and crypto-adjacent lobbyists, calls for a bottom-up GNU-style movement (with doubts about the enormous compute cost), and a few commenters pointing to existing efforts like AI2's Olmo, CurrentAI, and CrowdGPT.

## 3. [Getting Started with Open Models](https://news.ycombinator.com/item?id=50991550) (↑349, 💬46)
**Article:** A GitHub gist by abalashov offers an opinionated quick-start guide to open-weight models, distinguishing local from frontier-class models, explaining the interchangeable components of harness / model / inference API server, and recommending OpenRouter for hosted access, Hugging Face for downloads, OpenCode and Goose as harnesses, and LM Studio for local inference. It includes rough hardware cost estimates, a "state of the art" model test-drive section, and notes on sandboxing and remote access.

**Comments:** Commenters offered heavy practical supplementation — recommending alternative runtimes and backends (Strata, Basalt, Splash, Unsloth Desktop, llama.cpp's built-in web UI), correcting model recommendations (Qwen 4 35B A3B vs. Qwen 3.8 27B), and debating quantization, prefill bottlenecks, MoE context limits, and inference speed versus wall-clock effectiveness. A recurring debate concerned cost: several argued open models aren't actually cheaper than Claude/OpenAI subscriptions unless you pay API rates, while others reported spending very little with DeepSeek. Moderation side-notes appear too, with a moderator explaining that writeups shouldn't be tagged "Show HN," and a commenter advising readers to enable "show dead" to see flaggable-but-useful comments.

## 4. [An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs](https://news.ycombinator.com/item?id=51039008) (↑347, 💬163)
**Article:** Jeff Geerling describes booting macOS 27 natively on Arm hardware without Apple Silicon — a System76 Thelio Astra with a 128-core Ampere Altra Max and a Raspberry Pi 5 — using the Pectin and Project Malum projects plus his LLM-assisted "Windfall" Metal driver for AMD GPUs (including RDNA3). He reports kernel hacks to exceed Apple's hardcoded 64-core limit (126 cores at 1.6 TFLOPS FP64), PCIe bandwidth comparisons versus Thunderbolt 5 eGPUs, Geekbench Metal and llama.cpp results, and caveats: no Apple support, SIP disabled, no Apple TV/Messages/Apple Music, and slower app launches on the weaker Arm cores.

**Comments:** Reactions ranged from enthusiasm for the technical work and for the broader Hackintosh revival (including mentions of iDroid running accelerated macOS on phones and a Claude-assisted XNU/tvOS port to a Pi 4) to skepticism about the point of running macOS on non-Apple hardware. Several commenters argued the real desire is the inverse — first-class Linux on Apple Silicon — while others defended macOS's native frameworks as a genuine productivity advantage over Electron/web stacks. Recurring side debates covered Apple's closed ecosystem and recent UI restrictions, macOS telemetry/privacy concerns, upgradeable RAM and SFP28 networking versus soldered Apple hardware, and debate over whether hackintosh users are a minority or whether people simply want the OS at lower cost.

## 5. [Backdoor in upstream anacron since Dec 2025](https://news.ycombinator.com/item?id=51041924) (↑72, 💬7)
**Article:** The linked oss-security post title reports a backdoor in upstream anacron present since December 2025; the retrieved page content is mostly site navigation boilerplate, so the full mailing-list message text isn't available here.

**Comments:** Commenters scoped the exposure, noting that only versions 2.3-46 through 2.3-53 are affected and that Debian stable (trixie at 2.3-43) is unaffected, while Ubuntu 26.10 and Kali Linux did ship the vulnerable package. Others questioned whether Ubuntu was the real target, and noted the suspicious author "Henri P" appears nowhere else online — one commenter speculated about an intentionally placed NOBUS backdoor in a major distro, and another drew a comparison to the Jia Tan/xz incident.

## 6. [Roc is sans-io](https://news.ycombinator.com/item?id=51042528) (↑39, 💬8)
**Article:** The article explains Roc’s sans-io design, where pure logic and state machines handle events while all IO comes from a host platform; effectful functions are compiler-marked with `!`, and platforms expose narrow IO interfaces. It argues this makes deterministic simulation testing and swapping real/mock hosts easier, and compares the approach to Zig’s `std.Io` and libraries like `http` and `roc-pg`.

**Comments:** Commenters mostly discuss Roc’s uniform lambda-style function syntax, with one clarifying that named functions are variables assigned lambdas and can also be called in functional or object-style forms. Others question why WASM requires a platform shim despite its similar host-interface model, while one commenter calls the language nice after trying it.

## 7. [The CIA Station in Mexico: The Last JFK Assassination Records Secrets](https://news.ycombinator.com/item?id=51040075) (↑144, 💬58)
**Article:** The National Security Archive reports that the CIA still withholds substantial portions of its Mexico City station history, including material on covert operations against student groups before the 1968 Tlatelolco massacre and operations after it. The article highlights remaining redactions involving Miguel Nazar Haro, labor/campesino targets, PRI liaison relationships, and calls for full declassification under JFK records and FOIA law.

**Comments:** The thread is sharply divided: many commenters describe the CIA as an unaccountable criminal or imperial organization and debate secrecy, SAPs, oversight, and whistleblowing, while others defend Cold War intelligence operations as necessary anti-communist pushback. There are also book recommendations, references to contemporary Mexico/CIA reporting, and side debates about whether democratic governments can keep any secrets.

## 8. [Dutch court orders Meta to halt sales of smart glasses in the Netherlands](https://news.ycombinator.com/item?id=51036098) (↑559, 💬954)
**Article:** The linked article reports that a Dutch court ordered Meta to halt sales of its smart glasses in the Netherlands, with commenters adding that the Amsterdam court also imposed an immediate GDPR-related ban on processing recordings traceable to people in the Netherlands and scheduled the sales ban to begin January 18. The reported reasoning centers on bystanders’ inability to know whether ordinary-looking glasses are recording them, undermining a sense of privacy and security.

**Comments:** Commenters debate why smart glasses are singled out when phones, security cameras, action cameras, and dashcams also record in public, while others argue the glasses uniquely burden bystanders and threaten privacy. Several welcome the ruling and hope for EU-wide action, some raise accessibility benefits for blind users and existing-user questions, and others question the court’s authority or note the ruling applies to sales/processing rather than possession or use.

## 9. [The hard problem of consciousness doesn't correlate with anything](https://news.ycombinator.com/item?id=51030842) (↑106, 💬150)
**Article:** Scott Alexander tests whether psychological traits and conditions predict people’s views on the hard problem of consciousness using ACX survey data, finding largely null results for depression, PTSD, aphantasia, gender, politics, IQ, autism, and mood. The main correlates were spirituality and general anxiety/response bias, with younger respondents slightly more likely to find the problem mysterious; he treats the overall result as negative.

**Comments:** Commenters argue that “consciousness” is used for many different concepts—wakefulness, sensory awareness, selfhood, qualia, sentience—so discussions often talk past each other, with some invoking Advaita Vedanta, Wittgenstein, or Chalmers’s narrower technical framing. Others debate whether the hard problem is meaningful, whether AI/LLMs or neuroscience will dissolve it, and whether the survey measures understanding rather than opinion; several criticize the poll as uninformative or ill-defined.

## 10. [Show HN: Say Sans – see how English sounds](https://news.ycombinator.com/item?id=51028540) (↑113, 💬54)
**Article:** “Say Sans” is a free, open-licensed font that overlays English pronunciation hints on text, using colored letters and small labels to show sounds, silent letters, and stress without moving the underlying text. The project says it targets American English, works in browsers and some Mac apps, handles context-dependent stress such as “record,” and reports a 0.3% error rate on a 24,000-word Wikipedia sample.

**Comments:** Commenters debate why the font uses English-based hints like “oo” instead of IPA, with some saying IPA is too specialist and others arguing English hints fail for nonnative learners and non-English spellings. Users report useful applications for learners and dyslexia, but also errors/ambiguity with homographs such as “read,” “Polish,” “hyperbole,” and context-dependent pronunciations; some suggest HTML `<ruby>`/furigana and note the site’s AI-generated copy.

## 11. [For decades, he unclogged Mexico City's sewers. No one wants to replace him](https://news.ycombinator.com/item?id=51028723) (↑88, 💬47)
**Article:** A New York Times profile describes a Mexico City sewer diver who has for decades cleared blockages in the city’s drains, often at personal risk and for a monthly salary of about $1,025. The article frames him both as a celebrated essential worker and as evidence of institutional failure, since no one is willing or able to replace him.

**Comments:** Commenters overwhelmingly view the situation as a straightforward wage shortage: if the city cannot find a replacement, it should pay more, especially given the hazardous work and the lack of backup. Several note that commercial hazmat diving is a specialized, better-paid field, while others criticize the government’s failure to invest in infrastructure or succession planning; side debates touch on free markets, immigration, and whether his low pay is altruistic or harmful.

## 12. [Cutting files is a broken abstraction](https://news.ycombinator.com/item?id=51021064) (↑27, 💬2)
**Article:** The author argues that “cutting” files is a broken abstraction because file managers cannot reliably delete the source file after a paste into another application, and deletion timing differs from text editing. The piece suggests macOS’s copy-only model with explicit “move here” paste and NeXTSTEP-style shelves as more coherent alternatives.

**Comments:** One commenter agrees with the critique but defends choosing move-versus-copy while looking at the source file, since that matches muscle memory. Another says the article confirmed their intuition that macOS avoids file-cut for this reason.

## 13. [I built a live commentator for my kids' table hockey game](https://news.ycombinator.com/item?id=51035762) (↑57, 💬12)
**Article:** Simon Edwardsson describes TinyRink, an iPhone app that uses computer vision to track players and the puck in table hockey, generates live commentary, and produces a highlight reel. The post details homography and optical-flow tracking, a small CNN for puck detection, score detection, and pre-generated TTS commentary to avoid network dependence.

**Comments:** Commenters praise the project as a charming, creative use of AI and ask about latency and applicability to foosball; the author says commentary is pre-generated and essentially instant after event detection. Others highlight the humorous 0–2 scoring error, the cost-of-error approach to goal detection, and the idea that AI is best used by creators rather than businesspeople.

## 14. [The IBM mainframe: How it runs and why it survives (2023)](https://news.ycombinator.com/item?id=51032936) (↑73, 💬20)
**Article:** Ars Technica’s explainer covers the IBM mainframe’s history, scale, and continued relevance, emphasizing built-in redundancy, hot-swappable components, logical partitions, parallel sysplex, and five-nines uptime for critical financial workloads. It argues that mainframes remain cost-effective and more reliable than commodity clusters for many high-volume transaction systems.

**Comments:** Commenters note that mainframes still run critical government and financial workloads and that IBM Power systems share some resilience features, while debating whether Kubernetes is reinventing mainframe concepts or pursuing a fundamentally different, stateless-oriented model. Others discuss whether LLMs could accelerate COBOL migration, IBM’s failure to make mainframes more accessible, and the historical reinvention of IBM’s VM/VM/CMS ideas.

## 15. [Shellvetica](https://news.ycombinator.com/item?id=51025885) (↑1314, 💬163)
**Article:** Shellvetica is a portable, Unix-like “operating system” implemented entirely inside a TrueType font using shaping rules, with commands like `ed`, `cut`, and `grep`, a virtual filesystem, and no JavaScript. It runs in text editors and some browsers, though long sessions can exceed editor memory limits.

**Comments:** Commenters are amazed that a font can behave like a reactive shell, noting that editing earlier commands updates later output and that it uses a hard-coded virtual filesystem rather than real system calls. Several discuss the security implications of Turing-complete fonts and font-based exploits, compare it to `llama.ttf`, and ask how TrueType shaping enables the implementation.

## 16. [NitroUI builds native iOS and Android apps with React and TypeScript](https://news.ycombinator.com/item?id=51041036) (↑36, 💬19)
**Article:** Margelo's NitroUI (MIT-licensed, ~2k stars) is a new framework for building native iOS and Android apps with React and TypeScript, rendering real UIKit and Android views synchronously on the main thread. It calls Swift and Kotlin through typed bindings generated from a TypeScript spec, lays out via Lynx Starlight or Yoga, and pre-compiles core packages into Static Hermes Units/FFI. Quick start is via `bunx create-nitro-ui`, with iOS requiring an Apple Silicon Mac and Xcode 27.

**Comments:** The dominant thread questions how NitroUI differs from React Native and whether frameworks/abstractions are still worthwhile when LLMs can plausibly write native apps per platform. Roughly half the commenters defend abstractions — shared business logic, type guarantees, linting, and avoiding triple maintenance across web/iOS/Android — with several citing real projects where the multi-platform approach won. Sceptics poke at "native" marketing, point out main-thread rendering under a 16.6ms/8.3ms vsync deadline is a risky design, and note adoption of Lynx's layout engine without its multithreaded architecture.

## 17. [An Ode to Header Files](https://news.ycombinator.com/item?id=51041097) (↑75, 💬53)
**Article:** Josh Haberman argues that C/C++-style header files are an undervalued practice worth reviving in modern languages, even though they're technically obsolete for the compiler. His case: separating the public interface into its own file makes the API contract explicitly reviewable, diffable, and versioned — something doc generators like rustdoc/Javadoc can't provide since they aren't source files. He proposes modern, hygienic, module-based headers generated by the compiler, free of implementation details, plus optional separate ABI headers for tracking ABI stability.

**Comments:** A large debate splits between "we need explicit interface artifacts" and "headers are legacy tech debt." Critics argue that Java interfaces, Rust traits, OCaml .mli files, F#/Swift signature files, and doc generators already cover this ground, and that maintaining two files in lockstep is a productivity drag; several note that a class's private members and object size really *are* part of the public ABI, making the separation genuinely hard. Supporters — many with OCaml, Ada, or C library experience — praise authoring interfaces first, note tooling like C#'s PublicApiAnalyzers and Swift's .swiftinterface, and argue headers remain the reason C has a practical, portable, decade-stable ABI while other languages don't.

## 18. [Jensen Huang says Nvidia will now be a frontier AI model company](https://news.ycombinator.com/item?id=51036170) (↑995, 💬613)
**Article:** In his first interview since being reinstated — on the No Priors podcast with Gavin Baker — Nvidia CEO Jensen Huang said Nvidia "is gonna be a frontier AI model company," claiming frontier status in physical AI, robotics, biology, and driving, and aiming to be "close" in language models where OpenAI, Anthropic, Gemini, and Grok lead. The strategy relies on open model lines (Nemotron, Cosmos, Groot, Alpamayo, BioNeMo) that partners like Mistral and Perplexity post-train, plus a shift to renting rather than selling chips wherever end-use questions exist. The interview also addressed his personal scandal, an "interim chief operating team," a new chief compliance officer, and hiring intelligence-community veterans for chip tracking.

**Comments:** The most-discussed point is the "rent, not sell" pivot, read either as a clever way to turn export-control pressure into a recurring-revenue hardware-as-a-service model or as implausible given resale and shell-company loopholes. Many see the chips-as-a-service, vertical integration move as rational given that Google, Amazon, OpenAI, Anthropic, and China are all building their own silicon — a "commoditise your complements" play — while others warn it puts Nvidia in direct competition with its biggest customers and may cool the consumer GPU market. Several sceptics dismiss the "frontier" claim, noting Mistral 5 isn't actually frontier and that Nvidia lacks the talent and alignment culture of the leading labs; a few see it as net-positive for open-model advocacy and more competition.

## 19. [A surgery could help prosthetics feel like a natural extension of the body](https://news.ycombinator.com/item?id=51031019) (↑35, 💬0)
**Article:** A small study published in Science Translational Medicine, led by MIT Media Lab's Hugh Herr, reports that a surgical procedure reconnecting paired muscles severed during above-the-knee amputation improved prosthetic "embodiment" in two participants who had undergone standard amputations years earlier. The surgery at Brigham and Women's Hospital was followed by six months of recovery and a week of prosthesis training; brain MRI, questionnaires, and interviews showed improved phantom limb sensation, greater ability to localize phantom joints, and increased activity in brain regions tied to the missing limb. The authors acknowledge the two-person sample limits broader conclusions but suggest the procedure could assist people seeking amputation revisions.

**Comments:** No comments were posted on this story.

## 20. [Tell HN: Merry Christmas](https://news.ycombinator.com/item?id=51039205) (↑644, 💬194)
**Article:** This is a Tell HN holiday thread whose post is a reconstructed 64-word melody ROM dump for the virtual UM66T chip (the 1980s Christmas-tune chip reverse-engineered by Ken Shirriff), decoding three tunes — Jingle Bells, Santa Claus Is Coming to Town, and We Wish You a Merry Christmas — into 6-bit pitch/duration codes plus an LFSR-derived scale table with cents-offset tuning data.

**Comments:** The thread is overwhelmingly festive ASCII art Christmas trees, greetings in multiple languages (Russian, Portuguese, Greek, Hebrew), Bible verses, and well-wishes, interspersed with technical engagement on the ROM dump. One commenter offers a Strudel live-coding port of the melodies, another posts a musically corrected arrangement pointing out rhythmic and melodic errors in the reconstructions, and a third links a substantial chip-tune "Jingle Bytes" project. A handful of comments question the surprisingly religious tone of the thread, and one posts an unrelated request for study-Bible recommendations.

## 21. [New technology can diagnose four deadly diseases in an hour with little blood](https://news.ycombinator.com/item?id=51035653) (↑199, 💬90)
**Article:** University of Notre Dame researchers led by Hsueh-Chia Chang developed a diagnostic platform that detects four diseases—colorectal cancer, glioblastoma, pancreatic cancer, and Alzheimer's—from 10 microliters of blood in about an hour. The method uses "immunojanus" particles (beads with an antibody-coated half and a fluorescent half) that bind to disease-specific exosome proteins; bound beads rotate more slowly, and Brownian motion analysis detects the signal. In a blind test on 87 plasma samples the platform achieved 90–99% accuracy per disease, and the study was published in Nature Biomedical Engineering with NIH funding.

**Comments:** Thread is dominated by Theranos jokes and skepticism, though a top comment walks through the legitimate chemistry and notes the enrichment-free approach is a "needle in a haystack" problem. Several commenters raise the Bayesian base-rate fallacy—rare diseases mean many false positives regardless of stated accuracy—and ask for specificity/sensitivity rather than "90–99% accurate," while others defend the technique, note it's a generalizable platform, and debate whether the small blood volume even matters clinically.

## 22. [Tell HN: Merry Christmas](https://news.ycombinator.com/item?id=51042923) (↑23, 💬2)
**Article:** A short holiday-season "Tell HN" post wishing the community a Merry Christmas, reflecting on an intense year dominated by AI news cycles and encouraging readers to step away from screens and spend time with family, friends, or themselves. It thanks HN for another year of interesting conversation.

**Comments:** Only two comments: one points readers to a parallel front-page discussion thread, and another notes it's easy to dwell on the year's negatives but acknowledges there were ups too, closing with holiday wishes.

## 23. [How Paul Dirac Discovered His Famous Equation](https://news.ycombinator.com/item?id=51019439) (↑40, 💬3)
**Article:** A historical account of how 25-year-old Paul Dirac, working at Cambridge in late 1927, sought to reconcile quantum mechanics with special relativity by demanding an equation first-order in both time and space. Taking a "square root" of Einstein's energy–momentum relation forced him to use anti-commuting 4×4 matrices rather than numbers, which naturally produced electron spin, the g=2 magnetic moment, and negative-energy solutions that led to his 1931 prediction of the positron—confirmed by Carl Anderson in 1932. The piece emphasizes Dirac's faith in mathematical beauty as a guide to physical truth, which earned him a share of the 1933 Nobel Prize.

**Comments:** Commenters push back mildly on the framing of Dirac's mathematical-beauty approach as "unusually bold," noting Einstein and others shared that attitude. One makes a subtler point: physicists come to perceive an established theory as beautiful, so the method can be described in hindsight as seeking beauty even when it wasn't the actual path. Another notes the irony that Einstein dismissed "matters of elegance" while crafting famously elegant theories.

## 24. [Show HN: I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti](https://news.ycombinator.com/item?id=51035998) (↑183, 💬77)
**Article:** A Show HN project reconstructing 5.3 km of the Berlin Wall's western side as it looked in June 1984, complete with 3D geometry and its graffiti placed where it originally stood, browsable in the browser. The author positioned it as capturing a vanished cityscape and its street art.

**Comments:** The dominant complaint is that the graffiti is simplified/algorithmically reconstructed rather than using original photographs, which commenters argue strips meaning and character; the author explains he dropped the photo-based version over image-rights concerns, and commenters debate German "Panoramafreiheit" (freedom of panorama) law and point out the copyright issue concerns the photos, not the graffiti. A parallel argument targets the framing of "I built" for what appears to be a Claude-generated project, with comparisons to human labor and libraries, while others defend the project's value—including poignant reactions about the wall's length making the "cage" tangible, and personal memories of Berlin. Secondary threads cover jittery camera movement, z-fighting paving stones, and a broken back button (read by some as apt symbolism).

## 25. [Show HN: Wikimile: Pokémon Go for Wikipedia](https://news.ycombinator.com/item?id=51034656) (↑34, 💬16)
**Article:** Wikimile is a Pokémon Go–style walking game for iPhone and Android that turns Wikipedia articles about real places into collectible cards which can only be opened by physically visiting the location. Walking earns miles (2,000 steps per mile) that purchase card openings, with rarer cards for better-known places, daily free openings on-site, city maps that fill in as you collect, and weekly friend leaderboards; Android is currently distributed as an APK pending Google Play review.

**Comments:** Commenters are enthusiastic about the concept, praising the gamification of Wikipedia's "Nearby" feature and drawing comparisons to Ingress and Pokémon Go, with suggestions to add manual/AI curation, bug-collecting-inspired mechanics, and more gameplay depth beyond collecting. The main friction is privacy: multiple users say they abandoned the download over location-data permissions, and the developer responds that location is used for anti-cheating with a per-card permanent "print" of how it was collected, offering to store data on-device. Others express discomfort with any app compiling a database of people's movements and argue cheating isn't a problem worth solving for a casual collecting game.

## 26. [Ask HN: Anyone here run A/B tests in physical stores?](https://news.ycombinator.com/item?id=51018893) (↑25, 💬29)
**Article:** An HN user asks how A/B testing can be done in physical stores or restaurants, since unlike websites you cannot easily split walk-in visitors into treatment and control groups. They ask practitioners how it was actually implemented and whether anyone used the results.

**Comments:** Commenters describe randomizing at the store or region level, using difference-in-differences, regression/observational controls, clustered standard errors, and accounting for spillovers and low statistical power. Examples include a museum’s free-entry Tuesday experiment, retail customer holdouts, Costco merchandising changes, and Lowe’s layout testing; some debate consent and ethics, and others note in-store placement is often paid for by brands.

## 27. [Einstein and Gödel, Reversed](https://news.ycombinator.com/item?id=51018510) (↑33, 💬5)
**Article:** Mike Caulfield describes an AI-assisted fact-check that challenged an Institute for Advanced Study archive note claiming the famous Einstein–Gödel photo is widely circulated in reverse. Visual cues such as pocket pens and Einstein’s wristwatch suggest the archive’s print is the reversed copy, which he uses to argue LLMs can perform grounded visual reasoning rather than merely parrot text.

**Comments:** Commenters suggest the reversal likely originated as a darkroom/negative-orientation mistake and ask whether the AI considered that possibility. Others discuss C2PA/metadata adoption for photo provenance, joke about the reversed names, and debate whether the example really refutes the “stochastic parrot” critique or reflects confirmation bias.

## 28. [Anatomy of a Shakespeare Discovery](https://news.ycombinator.com/item?id=51015581) (↑34, 💬9)
**Article:** Folger paleographer Heather Wolfe recounts how historian Benjamin Breen found 1593 and 1594 National Archives court records naming Shakespeare in debt suits, located through Glyph Machina machine transcriptions of the AALT legal archive. The records provide rare insight into Shakespeare’s financial troubles and professional uncertainty before the Lord Chamberlain’s Men.

**Comments:** Commenters connect the suits to Shakespeare’s risky borrowing to buy into the Lord Chamberlain’s Men and note his later wealth; others praise paleographers, link the discoverer’s write-up, and discuss OCR/transcription challenges with variant spellings. One long comment explores possible Seymour/Dudley/Hertford connections, while another notes Glyph Machina’s transcriptions are still error-prone.

## 29. [Oracle's cloud division faces 100-hour weeks,pay complaints and departures](https://news.ycombinator.com/item?id=51042275) (↑22, 💬5)
**Article:** Business Insider reports a leaked Oracle Cloud Infrastructure memo told its 10,000-plus employees to pause other development and prioritize security, operations, and region builds, initially demanding 24x7 work before reducing it to 14x7 after backlash. Insiders say some region projects were behind schedule, and the report also cites scrutiny of the unit’s culture, lawsuits, and speculation about a Pentagon cloud contract.

**Comments:** Commenters argue such schedules will cause burnout, lower productivity, and increase attrition, with some noting labor protections exist in other countries. Others make cynical remarks about executive bonuses and “freedom” in the US, and one references H1B visas as more than a wage-suppression tool.

## 30. [White-tailed deer glow under UV light, generating photoluminescence](https://news.ycombinator.com/item?id=51010047) (↑49, 💬13)
**Article:** A University of Georgia study found white-tailed deer photoluminesce under UV light, especially on tails, toe glands, and hind-leg glands, with brightness peaking in fall and increasing with age. Researchers suggest the glow may aid breeding communication and visual signaling during escape or danger, published in Scientific Reports.

**Comments:** Commenters discuss hunting camouflage and UV brighteners, animal UV vision in fish, birds, and spiders, and Ed Yong’s “An Immense World.” Others propose dirt/fungi as an alternative explanation, share anecdotes of glowing deer tails, compare it to laundry brighteners, and note UV lights also reveal pet urine and that military signature management focuses more on IR/NIR.

---
_Generated 2026-12-24 16:04 MDT_

---

## Recent Digests

- [Dec 24](./archives/2026/dec/hn-digest-2026-12-24.md)
- [Dec 23](./archives/2026/dec/hn-digest-2026-12-23.md)
- [Dec 22](./archives/2026/dec/hn-digest-2026-12-22.md)
- [Dec 21](./archives/2026/dec/hn-digest-2026-12-21.md)
- [Dec 20](./archives/2026/dec/hn-digest-2026-12-20.md)
- [Dec 19](./archives/2026/dec/hn-digest-2026-12-19.md)
- [Dec 18](./archives/2026/dec/hn-digest-2026-12-18.md)

[Full archive](./archives/) (226 issues)

_If you want more, explore the [archive folder](./archives/)._
