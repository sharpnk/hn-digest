# HN Digest — December 28, 2026

## 1. [Time to DeClaude](https://news.ycombinator.com/item?id=51093837) (↑401, 💬66)
**Article:** "DeClaude" is an independent community tracker and call to cancel Claude/move work elsewhere, aggregating dated Anthropic policy updates, account-ban reports, community reactions, and switching alternatives. The feed includes Opus 5.6's pretraining/research restrictions, complaints of refusals on crypto/tokenizer/math tasks, API and Claude Code changes, and commentary from figures like Mistral's Arthur Mensch. Note: the dates and events shown are fictional/future-dated per the supplied content.

**Comments:** The dominant reaction mocks the site itself as a bloated, one-shotted LLM product with poor information architecture, and several note the irony of Claude-style design and suspected LLM-written copy. Many agree the backlash is symptomatic of people who over-relied on a single vendor, arguing the real lesson is avoiding any proprietary harness/provider lock-in; a minority defend Anthropic's caution, while others see coordinated or performative outrage and cite open-weights restriction concerns as the substantive issue.

## 2. [Linux man-pages are no longer maintained due to lack of funding](https://news.ycombinator.com/item?id=51093501) (↑307, 💬144)
**Article:** Article content was unavailable; the title indicates Linux man-pages are no longer maintained due to lack of funding.

**Comments:** Threadsplit between "AI can do this" and strong skepticism — several argue LLMs document API facts but fail at connecting dots, tradeoffs, and idiomatic usage, and that unread AI docs are worse than none. Others point to systemic irony: AI firms trained on these pages while the Linux Foundation and large foundations don't fund it, with suggestions for small crowd-sourced task lists, paid editor/tech-writer roles, or generating man pages directly from source. A recurring sub-debate concerns whether human-facing prose still matters if agents are the primary readers.

## 3. [Check if Claude's trojan ran on your device](https://news.ycombinator.com/item?id=51093851) (↑245, 💬75)
**Article:** A GitHub script, umber_finch_check.py, checks local Claude Desktop records and logs to determine whether Anthropic's hidden encrypted "Umber Finch" module ran (traces range from none to started/activated/report accepted). The author reconstructed behavior from the official macOS build of 20.3155.1, reports no trace on his own machine, and lists limitations such as log rotation and untested Windows/Linux paths.

**Comments:** The core debate is whether this is a "trojan/keylogger" or ordinary anti-fraud telemetry: critics emphasize the encrypted payload, no consent/opt-out, and silent auto-update rollout, citing GDPR exposure, while defenders call it comparable to anti-cheat or standard telemetry. A separate thread criticizes implying people should pipe or run a random script to check for remote code, with the author responding by reverting to encouraging users to read the script first; others raise broader alarms about Claude Code's privileged access.

## 4. [What will enter the public domain in 2027?](https://news.ycombinator.com/item?id=51092981) (↑156, 💬40)
**Article:** The Public Domain Review's advent-style countdown lists works entering the public domain in 2027: US publications from 1931 (films like City Lights, Dracula, Frankenstein, M; books by Faulkner, Woolf, Hammett, Beckett), works by authors who died in 1956 in life+70 countries, and 1976 deaths in life+50 countries. It mixes notable creators such as Agatha Christie, Bertolt Brecht, A. A. Milne, Max Ernst, Heidegger, Jackson Pollock, and Benjamin Britten.

**Comments:** Commenters highlight favorites and ask practical questions about cross-border status (e.g., Christie free in China but not Europe), and correct the list on recorded music — US sound recordings get 100 years, so "Minnie the Moocher" expires in 2032, not 2027. Others note the copyright "drought" in Canada (2023–2042) and Japan, warn that YouTube Content ID will still claim these works, and drift into a long tangent on typeface vs. font-file copyright in the US vs. EU.

## 5. [Claymation with Three.js](https://news.ycombinator.com/item?id=51090336) (↑474, 💬85)
**Article:** Claymation is an MIT-licensed three.js toolkit plus an agent skill ("npx skills add fournarin/claymation") that lets a coding agent script clay-style stop-motion scenes and render MP4/GIF/WebP, with all geometry generated in code rather than downloaded models or video AI. It ships sample scenes, a browser playground, and a small embeddable player (~210 KB).

**Comments:** Many praise the visuals and the playable web interface, and a nostalgia thread recalls 90s frame-capture claymation setups, but a large faction finds it uncanny and "soulless" — too clean, lacking fingerprints, material variation, and the hours of tactile craft that gave claymation its appeal. Others defend it as accessible creative expression (kids reportedly enjoy it), while critics note the editor is limited, the output is a one-time novelty, and the AI-flavored README hedges undermine trust; side threads include the "pelican on a bicycle" benchmark and joke "TTP" doodles.

## 6. [Major breach of Ansible's official registry](https://news.ycombinator.com/item?id=51090466) (↑336, 💬78)
**Article:** Lava reported that an attacker exploited a zero-day in Ansible Galaxy’s production infrastructure, raising the risk of malicious updates being distributed through trusted collections. Red Hat acknowledged the report and Galaxy has remained offline during the investigation; Lava advised organizations to verify collections downloaded since December 7 and rotate credentials if integrity differences cannot be explained.

**Comments:** Commenters debated whether AI is enabling a new scale of attacks or merely increasing volume against long-standing insecure practices and tech debt, with several comparing it to earlier shifts such as airpower or machine guns. Others focused on practical hardening—VPNs, Tailscale, Cloudflare tunnels, authentication proxies, and self-hosting—while skeptics demanded forensic reports before attributing breaches to AI.

## 7. [Regulators Blamed Brain Injuries Related to Six Flags' Roller Coaster on Riders](https://news.ycombinator.com/item?id=51093891) (↑48, 💬5)
**Article:** ProPublica and L.A. Material reported that a 17-year-old boy died after riding Six Flags Magic Mountain’s X2 coaster in June, weeks before two other riders suffered severe brain injuries. A homicide detective emailed California’s coaster-safety official, who reportedly did not respond for nearly two months, raising questions about Six Flags and state oversight.

**Comments:** Commenters criticized the apparent claim that riders positioned their heads incorrectly, arguing that should not be possible on a properly designed ride. Others noted that riders sometimes try to create restraint wiggle room, but said there was not enough information to know why that claim was made.

## 8. [The Mind of a DeepSeek Engineer](https://news.ycombinator.com/item?id=51093131) (↑89, 💬28)
**Article:** Fred Gao shares a year-end essay by DeepSeek kernel engineer Liu Shengyu reflecting on the China-US AI race, open versus closed models, recursive self-improvement, and his work becoming obsolete as AI automates kernel development. Liu criticizes closed-source monopolies, especially Anthropic, and says he stays at DeepSeek because its ideals align with using AI to improve ordinary people’s lives.

**Comments:** Many commenters praised DeepSeek and open models as a counterweight to centralized power and accused Anthropic/OpenAI of regulatory capture and dystopian rhetoric; some said they were rooting for open models. Others argued open models could also produce a dystopia in which human labor and relevance decline, and a subthread disputed whether China’s censorship record is relevant to the comparison.

## 9. [Old cRPGs on a Cheap Plastic Handheld](https://news.ycombinator.com/item?id=51093092) (↑46, 💬18)
**Article:** The author describes playing old cRPGs such as Fallout, Baldur’s Gate, Planescape: Torment, and Arcanum on a roughly $65 Miyoo Flip handheld using spruceOS, PortMaster, engine reimplementations, and LLM coding agents to customize UI and gamepad controls. The agents also helped automate updates over Wi-Fi and test gameplay actions.

**Comments:** Commenters praised the project for tackling the main obstacles—tiny text and mouse-centric controls—through D-pad movement and UI adaptation, though some doubted readability on a 3.5-inch screen and expected party combat to be slower. Others raised concerns about the form factor, joysticks, and Li-ion battery safety, while the author defended the device as lighter and more comfortable than a Steam Deck.

## 10. [OpenSSH 10.7](https://news.ycombinator.com/item?id=51087429) (↑459, 💬120)
**Article:** OpenSSH 10.7 shipped an unusually large set of bug and security fixes, partly driven by AI-assisted reports and Anthropic’s OSS scanner, and the project said it will release more frequently. It also pushes post-quantum migration, changes the default new-key type to ECDSA P-384, adds composite ML-DSA-87/ECDSA P-384 support, and announces future deprecation of compression and weaker classical key exchange.

**Comments:** Commenters worried about slow propagation through distros and debated the unclear rationale for moving away from 25519/P-256, including speculation about reduced ECC security margins. Others discussed compression removal as a security win at the cost of convenience, shared post-quantum SSH configurations, and raised questions about memory usage, missing Ed448/SLH-DSA support, and whether such a large batch of changes could introduce new bugs.

## 11. [Mosquito biting preferences at a large music festival](https://news.ycombinator.com/item?id=51092939) (↑51, 💬29)
**Article:** A PLOS Neglected Tropical Diseases study at the Lowlands music festival tested mosquito attraction in 465 attendees using a custom cage that let mosquitoes smell but not bite participants’ arms. Mosquito attraction was positively associated with beer consumption and sharing a bed, negatively associated with sunscreen use, and not significantly linked to forearm skin microbiota diversity or composition.

**Comments:** Commenters shared anecdotes about being mosquito magnets or having unusually mild reactions, with some suggesting blood type, prior dengue infection, or regional mosquito populations matter. Others questioned the methodology and whether other alcohols or carbonated drinks behave similarly; one noted the paper found no significant effect of measured blood alcohol concentration, and another joked the authors were aiming for an Ig Nobel.

## 12. [Beyond the Git bottleneck: scaling Git on any server](https://news.ycombinator.com/item?id=51093845) (↑25, 💬4)
**Article:** Source.dev describes SourceFS, a virtual filesystem that claims 26× faster Git checkouts, 99.9% less network transfer, and local disk use reduced from 120 GB to 307 MB without changing Git servers or clients. It uses shallow/partial clones, caches Git objects individually, creates virtual files on checkout, and materializes file contents on demand.

**Comments:** Commenters compared SourceFS to Cloudflare’s artifact-fs, describing both as virtual filesystems that materialize files on access with aggressive caching. Others suggested simply using Perforce or argued the approach resembles ClearCase, recalling it as slow, baroque, and operationally painful.

## 13. [QBasically](https://news.ycombinator.com/item?id=51089265) (↑181, 💬78)
**Article:** QBasically is a browser-based recreation of the classic QBasic environment, including the blue editor, menus, immediate output, graphics, sound, and games, with no account or installation required. The page presents it as basically QBasic in the browser with a few modern extras.

**Comments:** The thread is dominated by nostalgia for QBasic as a first programming language, with many users sharing early coding memories and debating whether BASIC is a good beginner language versus C, C#, Rust, Python, or LOGO. Commenters also report bugs such as errors opening SNAKE.BAS, missing or broken GORILLA.BAS, and paste problems, while several suggest FreeBASIC or other QBasic projects and debate whether the site is AI-generated or “vibe-coded.”

## 14. [A new A.I. find in a 1968 photo from space: The flash of a nuclear test](https://news.ycombinator.com/item?id=51036649) (↑199, 💬79)
**Article:** The article content was unavailable; the title refers to a new AI-assisted finding in a 1968 Apollo 8 photograph from space showing the flash of a nuclear test.

**Comments:** Commenters debate whether the flash was genuinely missed or simply known to authorities and kept quiet, with several arguing it was likely noticed but not publicized. Others discuss the image’s mislabeled date/frame sequence, its tiny apparent size, historical context around Apollo 8 and 1969, and skepticism about crediting AI; side threads include a Mount Whitney anecdote, the Stuart’s Event meteor, and a correction about Jeffrey Lewis’s Anthropic affiliation.

## 15. [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://news.ycombinator.com/item?id=51086990) (↑249, 💬48)
**Article:** A 40C3 talk presents a full-chain remote exploit against the Starlink User Terminal requiring only local network access, not physical access. The researchers dumped and analyzed firmware, found an RCE vulnerability, developed techniques against musl’s mallocng allocator, bypassed ASLR, and escaped the AppArmor sandbox via a kernel exploit before disclosing to SpaceX.

**Comments:** Commenters praise SpaceX’s unusually fast response, including a same-day fix, a $100k bounty, and bringing the two student researchers to Redmond to help harden the stack, contrasting this with typical IoT vendor behavior. The thread also debates whether the researchers should have told SpaceX or the Ukrainians, and then drifts into a broader argument about Musk, Tesla, Grok, rapid updates, and whether SpaceX’s responsiveness reflects empowered employees or overwork.

## 16. [Anthropic is stealing researchers' work and banning their accounts?](https://news.ycombinator.com/item?id=51086611) (↑1610, 💬495)
**Article:** The submitted link is an X post that did not load without JavaScript, so the article content itself is unavailable in the provided text. The thread title alleges that Anthropic is stealing researchers’ work and banning their accounts.

**Comments:** Commenters are broadly skeptical of the evidence for the “stealing” claim, noting that independent parallel discovery is common and that the cited agreement includes standard unsolicited-submission terms. Many describe migrating to open or alternative models, citing censorship, data-retention and privacy concerns, IPO timing, and distrust of Anthropic/OpenAI; others argue the account-ban claim is overstated and that the discussion is too reliant on screenshots of tweets. ---

## 17. [Mars Cannot Be Observed](https://news.ycombinator.com/item?id=51067323) (↑22, 💬4)
**Article:** An interactive historical essay traces how Mars’s apparent retrograde motion was observed and modeled from Babylonian records through Ptolemy, Copernicus, and Tycho Brahe. It explains why one point of light was hard to interpret, how Ptolemy’s epicycle/eccentric model worked, and how Copernicus’s moving Earth removed the loops in space while still missing Mars’s true path.

**Comments:** Commenters generally enjoyed the piece, saying the animations helped visualize familiar historical ideas. One critic disliked the presentation style and repetitive motion as poor UX, and the author replied that they would see what could be done. ---

## 18. [Show HN: Learn to crew and skipper a yacht - theory and 3D simulated exercises](https://news.ycombinator.com/item?id=51093827) (↑19, 💬4)
**Article:** A Show HN post presents a learning tool for crewing and skippering a yacht, combining theory with 3D simulated exercises. It appears aimed at people learning sailing/navigation through interactive practice.

**Comments:** Commenters praised the idea and execution, with one saying they were on a similar learning journey. One hesitated because of account creation, and the author clarified that only a username is needed and some exercises can be tried without registering. ---

## 19. [Tell HN: Read more "noob" stories and comments](https://news.ycombinator.com/item?id=51093184) (↑38, 💬15)
**Article:** A Tell HN post points readers to HN’s “noobstories” and “noobcomments” pages, arguing that submissions and comments from new accounts can sometimes be more interesting than those from older accounts.

**Comments:** Commenters point to related pages such as /shownew, /asknew, the moderators’ Second-Chance Pool, /best, and HN’s API, while noting that noobcomments contains substantial spam and slop. Others challenge the premise, arguing that most new-account content is spam and that credibility should come from content rather than account age. ---

## 20. [Federal law enforcement is trying to unmask anonymous online critics of ICE](https://news.ycombinator.com/item?id=51094527) (↑27, 💬2)
**Article:** CNN reports that federal law enforcement is using grand jury subpoenas to seek account details from social media companies to unmask anonymous online critics of DHS and ICE, in an investigation referred to as “Investigation 18.” Court filings show the probe examines possible threats toward federal agents, while the ACLU calls it a “bad faith dragnet” and challenges the subpoenas; a judge said he had found probable cause for several subpoenas and declined to block them.

**Comments:** One commenter condemns the investigation as a free-speech violation and calls for dismantling DHS/ICE and prosecuting agents. Another says it is possible to oppose ICE without supporting the violent rhetoric quoted in the article, agrees the investigation appears to be in bad faith, and notes that free speech has limits; a further comment links this to pardons granted to 1,600 criminals.

## 21. [Anthropic engineer confirms putting a trojan in Claude Desktop](https://news.ycombinator.com/item?id=51080837) (↑2713, 💬726)
**Article:** The linked X content could not be loaded, so the article text is unavailable; the comments describe a claimed 255 KB encrypted binary in Claude Desktop that could be enabled server-side to send a decrypt key and return encrypted reports to Anthropic. They debate whether this constitutes a trojan, telemetry, or device fingerprinting, with many criticizing the uninspectable design regardless of intent.

**Comments:** Commenters are overwhelmingly critical, calling the opaque encrypted binary deceptive and a serious trust violation; some cite legal or malware concerns, while others note it may only collect fingerprinting/telemetry and that account-farm detection can be done server-side. A recurring argument is that Claude Desktop/Code have broad local access, so users should sandbox agents in VMs and prefer open or self-controlled tooling.

## 22. [Our Father as Lorem Ipsum? Lord's Prayer Translations in the Nineteenth Century [pdf]](https://news.ycombinator.com/item?id=51061716) (↑11, 💬0)
**Article:** No article content is available.

**Comments:** No comments.

## 23. [File descriptors with strings attached](https://news.ycombinator.com/item?id=51090522) (↑49, 💬11)
**Article:** LWN describes a proposed Linux kernel mechanism to attach “seals” to file descriptors, restricting actions such as reopening, changing flags, using ioctls, rebinding sockets, changing metadata, or escaping a directory subtree. The latest patch set moves seal application to `openat2()` and drops `F_OFD_SEAL_ALL` to avoid forward-compatibility breakage.

**Comments:** Commenters broadly support the direction but debate API design and sandboxing guarantees: some object to `openat2()` because descriptors can arrive through other paths, and others want an allow-by-default/capability model or explicit sandboxing commitment. Several mention Landlock’s “handled access rights” approach and worry that future kernel features or new seals could undermine compatibility and isolation.

## 24. [Biology won't fall to AI the way math did](https://news.ycombinator.com/item?id=51065739) (↑60, 💬121)
**Article:** The author argues that mathematics fell rapidly to AI because Lean provides an instant, cheap, machine-checkable verifier, while biology’s verifier is physical and slow—cells, animals, and clinical trials cannot be iterated at computer speed. The article concedes that computational and analytical biology may accelerate quickly, but contends wet-lab feedback loops limit how suddenly biology can “fall.”

**Comments:** Many commenters agree verification speed matters but expect biology to fall differently, via parallel automated labs, robotic experimentation, surrogate models, and massive compute rather than instant proof checking. Others question simulation feasibility, argue that biology’s complexity, noisy results, proprietary data, and human trials remain major bottlenecks, and debate whether AI can accelerate experiment design enough to overcome physical limits.

## 25. [FastAPI now supports MCP (powered by FastMCP)](https://news.ycombinator.com/item?id=51086720) (↑171, 💬44)
**Article:** FastAPI now integrates MCP support through FastMCP, letting developers expose functions as tools and mount an MCP server at `/mcp` with `app.mcp()`. The docs warn that FastAPI dependencies and global authentication do not automatically protect MCP tools, so MCP servers need separate FastMCP authentication and dependency handling.

**Comments:** Commenters warn that the authentication footguns will cause real security incidents, and some suggest token exchange, short-lived scoped credentials, or keeping MCP servers separate from API servers. Others debate whether MCP is meaningfully different from REST/OpenAPI, with supporters citing standardized auth, discovery, progress, elicitation, and tool-search mechanisms, while skeptics see it as an extra abstraction that can constrain agent expressiveness.

## 26. [US launches airstrikes on Cuba](https://news.ycombinator.com/item?id=51083354) (↑731, 💬1769)
**Article:** The submission links to live coverage from Reuters, the New York Times, and CNN reporting that President Trump said the US has launched a military strike against Cuba. No article text was included beyond the three links.

**Comments:** The thread is overwhelmingly critical, focusing on the lack of clear legal authorization or congressional approval, uncertainty about the endgame and refugee risk, and suspicion that the strike is a distraction from domestic issues (Epstein files, the Iran conflict). Commenters also discuss Cuba's prolonged energy crisis and humanitarian situation under the blockade, argue the strike may harden rather than topple the government, and debate whether Iran-style strikes strengthen regimes; a few note conservative MAGA spaces are also skeptical, and some ask what China's response will be.

## 27. [Caldera – Abstract Strategy Game](https://news.ycombinator.com/item?id=51094404) (↑5, 💬0)
**Article:** A GitHub repository for Caldera, a two-player jungle-themed abstract strategy game played on an 8×8 board where players draft and maneuver animal pieces (Elephant, Spider, Scorpion, Kangaroo, Snake, Bat, Rhino, Gorilla) to capture the opponent's last piece. It describes setup, movement, draws by threefold repetition or 30 half-moves without capture, an optional "Macaw Mode" with a special piece, and playable links on itch.io.

**Comments:** No comments were posted.

## 28. [Mistral AI discloses breach, asks users to rotate credentials](https://news.ycombinator.com/item?id=51091536) (↑119, 💬21)
**Article:** Mistral AI emailed affected customers on December 24 to disclose that an unidentified third party accessed a limited number of "Vibe" sandboxes created November 3–4, potentially exposing source code, uploaded files, and session history; users are told to rotate credentials. Mistral says the incident was contained within hours and affected sandboxes were decommissioned, but it has not disclosed the number of affected customers or attributed the attack — its second disclosed breach this year.

**Comments:** Commenters push back on sandbox complacency, arguing secrets and unrestricted egress inside sandboxes are common failure modes providers should address with secret injection and default-deny egress. Others criticize Mistral's security marketing versus the breach, note the ~50-day gap before notification and EU/GDPR reporting obligations, and speculate undisclosed breaches at other AI labs; some question the clickbait headline and debate the product quality and whether competitors could benefit from such attacks.

## 29. [Show HN: Outfit – Portable Ruby for Computers and Smartphones](https://news.ycombinator.com/item?id=51055323) (↑47, 💬11)
**Article:** The author announces Outfit, distributing full MRI/CRuby builds bundled with an application so developers can ship non-web Ruby apps to users without installing Ruby, supporting Linux, Windows ARM64/x86_64, macOS Apple Silicon, and iOS/Android. Rubies include permissively licensed AI-assisted patches, pass ruby/spec on all platforms, offer default and opt-in licensing builds, and are released via automated CI as part of a 12-project "Rubytide" series.

**Comments:** Commenters compare it to Traveling-Ruby and MacRuby, ask how it works (answered: not a VM or container, just patched near-standard Ruby with relocatable paths), and dispute the claim that native compilation requires "less of Ruby." A recurring debate concerns the author's framing of AI-generated code as "wrought" and "owned," which some find unconvincing and others defend as meaning collective ownership; a reply also stresses the project took months of work rather than being low-effort.

## 30. [NetHack 5.0.1](https://news.ycombinator.com/item?id=51084462) (↑211, 💬62)
**Article:** The official NetHack site announces version 5.0.1, with links to the release notes, downloads, known bugs, documentation/Guidebook, port news, and source, alongside an archive of previous releases and security advisories going back to 3.0.

**Comments:** A release timeline prompt shows the 12-year gap between 3.4.3 and 3.6.0 was not the only gap, with commenters clarifying that 3.5 was skipped and intermediate 3.6.x patches exist. Discussion spans long-running players' ascension struggles and tips (Elbereth, protection racket, cheating/checkpointing, debug mode), public servers and tournaments like NAO, late.sh, TNNT, and Junethack as replacements for shared-system gravestone culture, LLM/rule-based NetHack bots, and debates over changes like Orcish Town, nerfed wishes, and whether procedural generation would benefit from AI — with one commenter calling that idea "AI slop."

---
_Generated 2026-12-28 16:05 MDT_

---

## Recent Digests

- [Dec 28](./archives/2026/dec/hn-digest-2026-12-28.md)
- [Dec 27](./archives/2026/dec/hn-digest-2026-12-27.md)
- [Dec 26](./archives/2026/dec/hn-digest-2026-12-26.md)
- [Dec 25](./archives/2026/dec/hn-digest-2026-12-25.md)
- [Dec 24](./archives/2026/dec/hn-digest-2026-12-24.md)
- [Dec 23](./archives/2026/dec/hn-digest-2026-12-23.md)
- [Dec 22](./archives/2026/dec/hn-digest-2026-12-22.md)

[Full archive](./archives/) (230 issues)

_If you want more, explore the [archive folder](./archives/)._
