# TRUEPRINT changelog

What we built, and when. Newest first.
We only list what is live or clearly marked as building – no announcements dressed up as releases.

TRUEPRINT -- Independent Blockchain Intelligence · Proof, not hype. · [trueprint.xyz](https://trueprint.xyz) · [@TruePrintSeal](https://x.com/TruePrintSeal)

---

## December 2026

### 28 Dec

- **How we build: towards independently verified multi-agent engineering (internal milestone, in progress)** -- TRUEPRINT is moving from manually coordinated AI development to a role-based process in which no work package counts as done until it has been independently verified. **What exists today:** an implementing agent (Anthropic's Claude) builds each work package on a local copy; an independent reviewing agent (OpenAI models) reads the actual code, runs its own counter-tests and accepts or rejects the package; a separate architecture audit looks at the design; and a human decides at every critical point -- every upload, every cost and every change to the live system. Nothing is deployed automatically. Every fix needs a regression test that fails before the fix and passes after it.
- **What failed, and what we changed** -- four days of almost nonstop development included several execution runs that stopped early or produced work that did not survive review. We investigated them, documented them and fixed them. Rules that used to be instructions are now enforced in code: a run cannot report "finished" while approved tasks are still open, spending limits are reserved before a paid request is sent, and a missing answer is never stored as a negative result. Independent review also found defects that our own tests had missed -- mostly in the safeguards themselves, for example what happens when a check, a rollback or a cost reconciliation fails halfway. Each of them now has its own test.
- *Building -- not yet running unattended:* **Orchestrator and watchdog** -- an orchestrator that coordinates the sequence plan, build, test, independent review and correction, and a dedicated watchdog that monitors execution and recovery, exist as locally tested work packages. Unattended multi-hour operation is a development goal, not a current capability. Today the hand-over between the agents is still done by a human, and the extended autonomous operation announced on 23 Dec remains in testing.
- **Where the product is going** -- our goal is to give members a genuine informational edge based on verifiable on-chain data. We keep what is live strictly apart from what we are still building:
  - *Identify potential scams and token risks* -- **live:** token check with Risk Score on [trueprint.xyz](https://trueprint.xyz), with "UNKNOWN" shown wherever data is incomplete. **Building:** Data Confidence next to the score.
  - *Verify calls, claims and historical signal performance* -- **live:** sealed fingerprints, the open [seal verifier](https://github.com/TrueprintSeal/seal-verifier), the public [seal archive](https://github.com/TrueprintSeal/seal-archive), signals revealed 30 days after they were sent. **Building:** outcome tracking across sealed calls.
  - *Build your own independent on-chain research skills* -- **live:** the Learn glossary and the published methodology and papers. **Building:** the Academy.
  - *Discover new token opportunities earlier* -- **in development.** Depends on our own launch and wallet history, which is complete for block data on Robinhood Chain and Elysium but still being built up for the views derived from it.
  - *Track smart money and successful wallets* -- **in development.** Not offered as a finished public feature yet.
  - *Uncover hidden creator and wallet connections* -- **in development.** The wallet graph behind it is still being filled and validated.
- **What this is not** -- none of the goals above is a promise of results, and nothing here is financial advice. TRUEPRINT observes and documents; it does not trade. Building intelligence is engineering, testing, failing, learning and improving -- and we will keep documenting that here, including what goes wrong. Product first. Token later.

### 24 Dec

- **Roadmap page now has a Blockchain Intelligence Model tab** – the roadmap page is split into tabs: Roadmap, Blockchain Intelligence Model, Tokenomics and Whitepaper. The new tab holds the model behind TRUEPRINT: one infrastructure with several products, the Intelligence Cycle, the umbrella brand, the Transparency Center and the revenue model. Content that was already public was moved, not changed. Planned items stay marked as planned.

### 23 Dec

- **Chain coverage on the new server** -- the block-level history of both supported chains, Robinhood Chain and Elysium, is now fully read and kept current as new blocks arrive. This is the foundation for token and wallet checks that use our own data instead of live look-ups. Derived views on top of it are still being built up and are not complete yet.
- **Honest status wording** -- where data is still being collected, TRUEPRINT shows "UNKNOWN" instead of an empty or zero result. A gap is never presented as safe.
- **Multi-agent development infrastructure (internal milestone)** -- TRUEPRINT has developed its own multi-agent orchestration system, currently integrating AI models from OpenAI and Anthropic. The system coordinates planning, implementation, testing, independent review and automated correction. Initial development cycles have been successfully completed, with extended autonomous operation now entering its testing phase.
- **Shared project intelligence (internal milestone)** -- both AI agents now work with a shared project knowledge base, documented architectural decisions, versioned development rules and defined safety boundaries. Persistent task tracking, budget controls and sequential task execution have been implemented and initially tested.

### 22 Dec

- **Server move completed** – TRUEPRINT now runs on a new, more powerful dedicated bare metal server with mirrored NVMe storage and more memory. All data was copied and checked file by file with SHA-256 fingerprints before the switch. The website was unavailable for 4 h 48 min during the cutover (21 Dec evening to 22 Dec early morning, UTC). Saved indexing checkpoints were kept – nothing was re-read from block 0.
- **Whitepaper tab on the roadmap** – the Whitepaper, the Technical Paper and the Founder's Journal (v0.1.1) can now be read and downloaded directly on [trueprint.xyz/roadmap](https://trueprint.xyz/roadmap#whitepaper), with the checksum file. The files are identical to those in [methodology/papers](https://github.com/TrueprintSeal/methodology/tree/main/papers/v0.1.1) (SHA-256 verified).
- **Roadmap wording tightened** – token-related plans are written clearly as plans; the Research Leaderboard text now says credit goes to your X handle; the x402 note links to its section; the "Hold to access" idea is no longer on the public roadmap.
- **Intelligence Cycle on the roadmap** – a new diagram shows how TRUEPRINT is built: independent blockchain data → historical data & wallet graph → the TRUEPRINT Intelligence Engine (Risk, Wallet and Smart Money Intelligence) → research, signals, API and reports → sealed evidence & outcome tracking → validation, which feeds back into the engine. It is a target architecture; the components are at different stages of development. Live on [trueprint.xyz/roadmap](https://trueprint.xyz/roadmap).
- **Roadmap restructured** – five phases, the TRUEPRINT umbrella structure (Platform, Intelligence API, Academy, Data & Licensing, Enterprise), a "Revenue Model & Planned Business Lines" overview without any figures, and a proposed Transparency Center. The brand line now reads "Independent Blockchain Intelligence".
- **Scans that take long no longer disappear** – if a deep scan needs more time, the check page shows a visible "scan not finished yet" card and updates itself, and the result is still there when you come back. Telegram checks now use the same pipeline as the website.
- *Building – not yet live:* **Data Confidence** next to the Risk Score, a separate measure of how complete the data behind a score is. Concept only; the calculation is still being developed and tested.

### 21 Dec

- **Launch target, corrected** – earlier entries (17 and 19 Dec) named January 2027. The product launch is now targeted for **Q1 2027** (a target, not a promise). Token launch is planned after the product launch; no official launch date has been announced and there is no TRUEPRINT token yet.
- **Strategic roadmap in four phases** – Platform (in development), Intelligence API (planned), Data & Licensing (long-term), Enterprise Intelligence (strategic vision). Summary: [methodology/roadmap.md](https://github.com/TrueprintSeal/methodology/blob/main/roadmap.md). Product first. Token later.
- **Official links** – the website's [official page](https://trueprint.xyz/official) lists the official channels. *Building – not yet live on the website:* an explicit line "Token contract address: TBA (To be announced)".
- **Data origin, copyright and privacy** – new page [data-and-copyright.md](https://github.com/TrueprintSeal/methodology/blob/main/data-and-copyright.md).

### 19 Dec
- **Papers v0.1.1 published** – Whitepaper, Technical Paper and Founder's Journal (Markdown and PDF), plus a Whitepaper edition without token details. Planned items are marked as planned; every function is labelled Public, Internal, Local or Planned. [methodology/papers/v0.1.1](https://github.com/TrueprintSeal/methodology/tree/main/papers/v0.1.1) · SHA-256 of `SHA256SUMS.txt`: `11fc68415c8adbd8213c665bf2eb4c434a8f0def7812c163a7a6430e2ea0e9f5`
- **Corrections to earlier wording** – we tightened claims that were stronger than what a fingerprint can show. A matching SHA-256 fingerprint shows that supplied data equals the data behind a fingerprint; it is not an independent proof of time, authorship, truth or completeness. The time in a seal is the capture time recorded by our system; an independent proof of time is planned. Updated in [seal-verifier](https://github.com/TrueprintSeal/seal-verifier), [seal-archive](https://github.com/TrueprintSeal/seal-archive) and [methodology](https://github.com/TrueprintSeal/methodology). Older entries below stay unchanged for the record.
- **Token timing, corrected** – the entry of 17 Dec said the token was planned for January 2027 together with the platform. Correct is: the platform is independent of the token. A separate token launch is planned shortly after the product launch, targeted for January 2027, subject to separate technical and legal approval. No token date, price or supply is fixed, no token exists and no contract address is published.
- **Quantum Check** – describes the documented quantum-readiness of a project. It is an assessment, not a security guarantee. (Earlier wording that suggested projects are verified as quantum-safe is superseded.)
- **Learn** – 262 terms today; the "250 terms" in the 12 Dec entry was the count on that day.
- **Seal verifier** – added synthetic test vectors and an offline self-test (`python3 verify.py --selftest`); Python and the browser page give identical results on all vectors.
- **Seal archive – known limitation, schema v1** – Solana addresses are case-sensitive, but v1 fingerprints were computed from the lower-cased address. Published fingerprints are not changed; a case-preserving, versioned format is being prepared.

### 17 Dec
- **Official links on every page** – a short line at the top of trueprint.xyz lists our only official channels: X @TruePrintSeal, trueprint.xyz and our support mail. Telegram opens for members at launch. We never DM you first asking for money. [trueprint.xyz/official](https://trueprint.xyz/official)
- **$TRUEPRINT on the roadmap** – our own token comes together with the platform in January 2027. There is no TRUEPRINT token yet: no presale, no whitelist, no early address. Any "TRUEPRINT" token before launch day is not ours. The date and the one official contract address will be announced only on trueprint.xyz/official and @TruePrintSeal. [Token details](https://trueprint.xyz/roadmap#token)
- **Roadmap: X check on Robinhood Chain** – at the January start: tag @TruePrintSeal with "check" under a post with a contract address and get our on-chain check as a reply, sealed with a fingerprint. Free: 1 a day. Members: 15 a day.

### 13–16 Dec
*Built – open to everyone at launch in January 2027:*
- **Rug or Run?** – the daily community game: guess how a real launch ended.
- **BTC predictions** – sealed calls checked against the real price for 90 days.
- **Quantum Check** – which projects are really quantum-safe, and which only say so.
- **Projects** – actively building projects on new chains, with real pools and contract checks.
- **Clear tool names** – Wallet History, Creator Track Record, Bot Attack Check, Rug Alerts, Sealed Calls, Warnings That Came True, Coin Lifespan, Rug Map.
- **Install as an app** – TRUEPRINT on your phone's home screen, no app store, no account.
- **Roadmap** – public, with what is done and what comes next, dated on every change. [trueprint.xyz/roadmap](https://trueprint.xyz/roadmap)

### 12 Dec
- **Open seal verifier** – anyone can recompute a Screenshot me fingerprint, in the browser or with Python. [seal-verifier](https://github.com/TrueprintSeal/seal-verifier)
- **Public seal data** – every reviewed seal can be downloaded as data for checking.
- **Seal archive** – signal fingerprints are now archived on GitHub every week, before anyone knows how the coins will do. [seal-archive](https://github.com/TrueprintSeal/seal-archive)
- **Methodology** – our rules in plain words: risk score, signals and seals, scam database, projects. [methodology](https://github.com/TrueprintSeal/methodology)
- **Learn: 250 terms** – new sections on reading contracts and pools, judging a project, tokenomics, new chains and DeFi basics. Every card with a longer explanation and an example.
- **Screenshot me** – unlimited on the website; on X, 2 free seals per account per day by replying `@TruePrintSeal`.
- *Building:* project pages for new chains – roadmap vs. what really shipped, real usage and contract checks.

### 11 Dec
- **Cleaner market data** – market cap and launch time now come only from pools with real liquidity and real trading. Tiny "dust pools" can no longer show a fake market cap.
- **No score for stablecoins and wrapped copies** – their price follows something else, so a memecoin score would mislead.

### 8 Dec
- **Seal from X** – reply `@TruePrintSeal` under a post to seal it, with an automatic reply and fingerprint.
- **Share cards** – every seal can be downloaded as an image.
- **Find a seal** by fingerprint or account.
- **Signals are now revealed 30 days after they were sent** – late runners count too, winners and losers.

### 6 Dec
- **Signal score v0** – a public formula from what we measured at the moment of the signal. Only coins with a score of 60 or more become signals.
- **Screenshots in seals** – an uploaded screenshot becomes part of the fingerprint.

### 5 Dec
- **Screenshot me** – seal any post on X with a time stamp and a public SHA-256 fingerprint.
- **Learn as flip cards** – every term with a short and a long explanation.

### 1 Dec
- **Live sealing of signals** – every signal is fingerprinted the second it is sent; fingerprints are posted every Sunday.

### 30 Nov
- **Track record starts** – every signal saved from now on, winners and losers. It goes public with our launch.

---

Observation, not advice. We never trade for you and never hold your money.
