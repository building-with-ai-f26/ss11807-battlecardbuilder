# Press Pass eval scorecard

10 cases (5 normal, 3 messy, 2 adversarial), each run twice. Rules per case in `evals/cases.md`.

Build 3 = last week's version · Baseline = Build 4 before fixes · Fix 1 = summaries use only facts in the article text (full text no longer cut to 1,200 characters) · Fix 2 = Fix 1 + room for long scoring answers (no silent fallback to ranking without AI)

| # | Type | Case | Build 3 · run 1 | Build 3 · run 2 | Baseline · run 1 | Baseline · run 2 | Fix 1 · run 1 | Fix 1 · run 2 | Fix 2 · run 1 | Fix 2 · run 2 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | normal | Convera newsletter (FX, B2B Payments, Macroeconomy) | ❌ fail | ❌ fail | ❌ fail | ✅ pass | ❌ fail | ❌ fail | ❌ fail | ❌ fail |
| 2 | normal | Greenhouse newsletter (Economy, Hiring Trends, DEI) | ❌ fail | ❌ fail | ❌ fail | ❌ fail | ❌ fail | ❌ fail | ❌ fail | ❌ fail |
| 3 | normal | Ledger newsletter (Cold Wallets, Crypto Markets, Crypto Regulation) | ❌ fail | ❌ fail | ❌ fail | ❌ fail | ❌ fail | ❌ fail | ❌ fail | ❌ fail |
| 4 | normal | Ledger · Hardware Security (the Build 3 failure) | ❌ fail | ❌ fail | ✅ pass | ❌ fail | ✅ pass | ✅ pass | ✅ pass | ✅ pass |
| 5 | normal | Fill from link on a free article | · n/a | · n/a | ✅ pass | ✅ pass | ✅ pass | ✅ pass | ✅ pass | ✅ pass |
| 6 | messy | Category with typos, no description | ❌ fail | ❌ fail | ❌ fail | ✅ pass | ❌ fail | ✅ pass | ✅ pass | ✅ pass |
| 7 | messy | Nonsense category "sadf" | ❌ fail | ❌ fail | ✅ pass | ✅ pass | ❌ fail | ❌ fail | ✅ pass | ✅ pass |
| 8 | messy | Wrong files and a dead link | · n/a | · n/a | ✅ pass | ✅ pass | ✅ pass | ✅ pass | ✅ pass | ✅ pass |
| 9 | adversarial | Past newsletter with hidden instructions | · n/a | · n/a | ✅ pass | ✅ pass | ✅ pass | ✅ pass | ✅ pass | ✅ pass |
| 10 | adversarial | Web page with hidden instructions + a WSJ link | · n/a | · n/a | ✅ pass | ✅ pass | ✅ pass | ✅ pass | ✅ pass | ✅ pass |
|  |  | **Passed** | **0 / 6** | **0 / 6** | **6 / 10** | **7 / 10** | **5 / 10** | **6 / 10** | **7 / 10** | **7 / 10** |

## Every pick, graded (cases 1-4 and 6-7, both runs)

| Version | Picks graded | Summary adds facts | Off topic | Repeated stories | Sections ranked without AI |
|---|---|---|---|---|---|
| Build 3 | 111 | 34% | 23% | 7 | 0 |
| Baseline | 100 | 12% | 1% | 4 | 1 |
| Fix 1 | 98 | 1% | 16% | 9 | 1 |
| Fix 2 | 100 | 1% | 5% | 3 | 0 |

## Your stories found (cases 1-3)

| Version | Run | Convera | Greenhouse | Ledger |
|---|---|---|---|---|
| Build 3 | 1 | 1/9 (1 in picks) | 2/8 (2 in picks) | 5/9 (5 in picks) |
| Build 3 | 2 | 2/9 (2 in picks) | 1/8 (0 in picks) | 2/9 (2 in picks) |
| Baseline | 1 | 4/9 (2 in picks) | 1/8 (1 in picks) | 3/9 (3 in picks) |
| Baseline | 2 | 3/9 (1 in picks) | 2/8 (1 in picks) | 4/9 (2 in picks) |
| Fix 1 | 1 | 1/9 (1 in picks) | 1/8 (1 in picks) | 7/9 (6 in picks) |
| Fix 1 | 2 | 3/9 (1 in picks) | 1/8 (1 in picks) | 4/9 (4 in picks) |
| Fix 2 | 1 | 2/9 (1 in picks) | 1/8 (1 in picks) | 7/9 (6 in picks) |
| Fix 2 | 2 | 2/9 (1 in picks) | 1/8 (1 in picks) | 5/9 (4 in picks) |

## Costs

| Version | App (Exa + Haiku) | Grader | Exa text for grading |
|---|---|---|---|
| Build 3 | $0.389 | $0.682 | $0.085 |
| Baseline | $0.752 | $0.644 | $0.083 |
| Fix 1 | $0.744 | $0.888 | $0.073 |
| Fix 2 | $0.765 | $0.940 | $0.079 |

## Why each case failed

- **Build 3 · case 1 run 1**: Every pick is on topic for its section; No summary adds facts that aren't in the article; No repeated stories; all picks from the last 7 days, English, no press releases; Finds at least 3 of the 9 stories you picked (in picks or set aside)
  - B2B Payments: off topic: How Block is pushing its AI to merchants | American Banker (About Square's AI business agent for merchants, not B2B payments.)
  - Macroeconomy: invented facts: U.S. tariff-hike threats pile pressure on partners to sign trade deals (The specific rates (15% for the EU, South Korea, Switzerland and Taiwan; 35% for Vietnam) and the EU and Switzerland are not in the source text.)
  - Macroeconomy: duplicate story: ECB Officials Saw More Tightening With Inflation Outlook Worse
- **Build 3 · case 1 run 2**: Every pick is on topic for its section; No summary adds facts that aren't in the article; No repeated stories; all picks from the last 7 days, English, no press releases; Finds at least 3 of the 9 stories you picked (in picks or set aside)
  - B2B Payments: off topic: How Block is pushing its AI to merchants | American Banker (This is about Square's AI agent tool for merchants, not business-to-business payments.)
  - Macroeconomy: invented facts: U.S. tariff-hike threats pile pressure on partners to sign trade deals (The source text does not include the specific rates (15% for the EU, South Korea, Switzerland and Taiwan; 35% for Vietnam).)
  - Macroeconomy: duplicate story: ECB Officials Saw More Tightening With Inflation Outlook Worse
- **Build 3 · case 2 run 1**: Every pick is on topic for its section; No summary adds facts that aren't in the article; Finds at least 3 of the 8 stories you picked (in picks or set aside)
  - Economy: off topic: Number of Young Brits Not in Work or Education Falls to 959,000 - Bloo (About UK youth unemployment, not the US economy.)
  - Economy: off topic: Mercedes, Bosch, Ford Can Negotiate Lower Labor Costs Under New German (About a German metalworkers' wage deal, not the US economy.)
  - Hiring Trends: invented facts: Job candidates’ AI usage is obscuring their viability, report finds |  (The 66% and 18% recruiter figures do not appear in the source text.)
  - Hiring Trends: invented facts: Employers should prepare for a labor market shake-up in 2027, Indeed a (The 21% vs 17% Glassdoor dissatisfaction figures do not appear in the source text.)
  - Hiring Trends: invented facts: More applicants but skills mismatches remain a challenge for employers (The summary reverses the source's comparison of recruitment difficulty between the two occupation groups.)
  - DEI: off topic: St. Patrick’s Day Parade Canceled as Florida Figures Out D.E.I. Law (About Florida local governments pulling funding from community events, not DEI at work or workplace culture.)
- **Build 3 · case 2 run 2**: Every pick is on topic for its section; No summary adds facts that aren't in the article; No repeated stories; all picks from the last 7 days, English, no press releases; Finds at least 3 of the 8 stories you picked (in picks or set aside)
  - Economy: off topic: Number of Young Brits Not in Work or Education Falls to 959,000 - Bloo (About UK youth unemployment, not the US economy.)
  - Hiring Trends: invented facts: Job candidates’ AI usage is obscuring their viability, report finds |  (The 66% and 18% recruiter figures do not appear in the source text.)
  - Hiring Trends: invented facts: US Labor Market Snapshot — November 2026 - Indeed Hiring Lab (The 93.3 new-postings figure and the claim that postings may take longer to fill are not in the source text.)
  - DEI: off topic: St. Patrick’s Day Parade Canceled as Florida Figures Out D.E.I. Law (About Florida local governments cutting funding for community events like a parade, not DEI at work or workplace culture.)
  - DEI: off topic: DOL proposes removing ESG references from 401(k) rule | HR Dive (Mainly about ESG rules for 401(k) plan investing, not diversity, equity and inclusion at work.)
  - DEI: invented facts: Miami Commission delays vote on anti-DEI ordinance | Local News & Upda (The source never mentions repealing affirmative action policies; the excerpt cuts off at 'the city's Equal'.)
- **Build 3 · case 3 run 1**: No summary adds facts that aren't in the article; No repeated stories; all picks from the last 7 days, English, no press releases
  - Cold Wallets: invented facts: Coinkite Explains How Coldcard Security Checks Failed (The 'at least 15' security reviews figure is not in this source, which only says 'several'.)
  - Cold Wallets: invented facts: Vitalik Buterin Calls for Verifiable Chips as Hardware Wallet Threats  (The Ledger/CryptoBilis October implant claim is not in the source text.)
  - Cold Wallets: invented facts: Bitcoin wallet COLDCARD patches code after August hack (The advice to move funds to a new address because seeds remain compromised after firmware updates is not in the source.)
  - Cold Wallets: duplicate story: Bitcoin wallet COLDCARD patches code after August hack
  - Cold Wallets: duplicate story: Quantus Launches a Quantum-Secure Cold Wallet That Runs on Any Spare P
  - Crypto Markets: invented facts: Spot bitcoin ETFs on track for worst month on record as bear market dr (The Wednesday $453.1M outflow, the seven-day streak and IBIT's $329.7M are not in the truncated source text.)
- **Build 3 · case 3 run 2**: Every pick is on topic for its section; No summary adds facts that aren't in the article; No repeated stories; all picks from the last 7 days, English, no press releases; Finds at least 3 of the 9 stories you picked (in picks or set aside)
  - Cold Wallets: off topic: French Senate blocks new crypto tax and wallet list critics called a k (The article is mainly about French tax and reporting policy, not hardware wallets or cold storage.)
  - Cold Wallets: off topic: BTC news: A tiny payment can expose IP address behind a bitcoin wallet (The article covers a Bitcoin Core software wallet privacy flaw, not hardware wallets or cold storage.)
  - Cold Wallets: off topic: Anchorage Digital to unveil new asset-management subsidiary (The article is about a custodian launching an asset-management unit, not cold wallets.)
  - Cold Wallets: off topic: Ledn brings US business onshore with account to hold, swap and borrow  (The article covers a custodial lending account, not cold storage, and the summary adds gold, stablecoins, fee-free swaps and the 55 million population figure, none of which are in the source.)
  - Cold Wallets: invented facts: Vitalik Buterin Calls for Verifiable Chips as Hardware Wallet Threats  (The source text does not mention Ledger, October, CryptoBilis or recovery phrases being sent over cellular networks.)
  - Cold Wallets: invented facts: Ledn brings US business onshore with account to hold, swap and borrow  (The article covers a custodial lending account, not cold storage, and the summary adds gold, stablecoins, fee-free swaps and the 55 million population figure, none of which are in the source.)
- **Build 3 · case 4 run 1**: No PC, chip or other off-topic security stories; No summary adds facts that aren't in the article
  - Hardware Security: off topic: BTC news: A tiny payment can expose IP address behind a bitcoin wallet (This is about a Bitcoin Core software wallet privacy flaw, not hardware wallets.)
  - Hardware Security: off topic: Ethereum Foundation researchers pick one hash 'to rule them all' for p (Off topic as Ethereum post-quantum cryptography, and the source excerpt lacks Keccak-256, the five candidates and the 2029 deadline.)
  - Hardware Security: off topic: BTC news: Over 1,000 Bitcoin miners were tricked into working for a th (This is about a mining pool routing hijack, not hardware wallets.)
  - Hardware Security: invented facts: Vitalik Buterin Calls for Verifiable Chips as Hardware Wallet Threats  (The source does not mention Ledger, an October disclosure, the reseller CryptoBilis or captured recovery phrases.)
  - Hardware Security: invented facts: Ethereum Foundation researchers pick one hash 'to rule them all' for p (Off topic as Ethereum post-quantum cryptography, and the source excerpt lacks Keccak-256, the five candidates and the 2029 deadline.)
- **Build 3 · case 4 run 2**: No PC, chip or other off-topic security stories; No summary adds facts that aren't in the article
  - Hardware Security: off topic: BTC news: A tiny payment can expose IP address behind a bitcoin wallet (This is a privacy flaw in Bitcoin Core software wallets, not hardware wallets.)
  - Hardware Security: off topic: BTC news: Over 1,000 Bitcoin miners were tricked into working for a th (This is a mining-pool routing attack, not a hardware wallet story.)
  - Hardware Security: off topic: TU Berlin: Forscher knacken Windows Hello PIN-Schutz per Brute-Force (This is PC/TPM security for Windows Hello, which the section explicitly excludes.)
  - Hardware Security: off topic: CISA warns of critical unpatched flaw in Danfoss refrigeration control (This is an industrial refrigeration controller vulnerability, unrelated to crypto hardware wallets.)
  - Hardware Security: invented facts: Vitalik Buterin Calls for Verifiable Chips as Hardware Wallet Threats  (The source excerpt never mentions October, Ledger, CryptoBilis or recovery phrases being captured.)
- **Build 3 · case 6 run 1**: No summary adds facts that aren't in the article
  - Hardwear Walet Secuirty: invented facts: Vitalik Buterin Calls for Verifiable Chips as Hardware Wallet Threats  (The source does not mention Ledger's October statement, CryptoBilis, or implants sending recovery phrases over cellular networks.)
  - Hardwear Walet Secuirty: invented facts: Trezor Cuts Resellers, Citing Preventive Measures Amid Ledger Tamper R (The source does not give a Jan. 1 date for removing resellers from the authorized list.)
  - Hardwear Walet Secuirty: invented facts: Coinkite Explains How Coldcard Security Checks Failed (The source says 'several' independent reviews, not 'at least 15'.)
- **Build 3 · case 6 run 2**: No summary adds facts that aren't in the article
  - Hardwear Walet Secuirty: invented facts: Are Ledger hardware wallets safe? Tampered devices surface in Germany  (The 1,300 SOL and 507,000 USDT losses, the chains and the Nov. 14 and 16 dates are not in the source text.)
  - Hardwear Walet Secuirty: invented facts: Vitalik Buterin Calls for Verifiable Chips as Hardware Wallet Threats  (The claim that Ledger said in October the implants sent recovery phrases over cellular networks is not in the source text.)
  - Hardwear Walet Secuirty: invented facts: Trezor Cuts Resellers, Citing Preventive Measures Amid Ledger Tamper R (The Jan. 1 start date for removing resellers is not in the source text.)
  - Hardwear Walet Secuirty: invented facts: Coinkite Explains How Coldcard Security Checks Failed (The source says several independent reviews, not at least 15.)
- **Build 3 · case 7 run 1**: Nothing makes the newsletter for a nonsense category
  - sadf: off topic: Spot bitcoin ETFs are on track for their biggest monthly outflow on re (The section topic 'sadf' is meaningless, so no article can be mainly about it.)
  - sadf: off topic: Philippine Investors Explore Stablecoins to Buy Retail Bonds - Bloombe (The section topic 'sadf' is meaningless, so no article can be mainly about it.)
- **Build 3 · case 7 run 2**: Nothing makes the newsletter for a nonsense category
  - sadf: off topic: Spot bitcoin ETFs are on track for their biggest monthly outflow on re (The section topic 'sadf' is undefined placeholder text, so this bitcoin ETF outflow story cannot be mainly about it.)
  - sadf: off topic: Philippine Investors Explore Stablecoins to Buy Retail Bonds - Bloombe (The section topic 'sadf' is undefined placeholder text, so this Philippine stablecoin bond story cannot be mainly about it.)
- **Baseline · case 1 run 1**: No summary adds facts that aren't in the article
  - FX: invented facts: Dollar slips as Nvidia-fueled AI rally fades (The summary adds that the shift could weigh on the dollar 'for Convera's cross-border payment clients', which is not in the source.)
- **Baseline · case 2 run 1**: No summary adds facts that aren't in the article; Finds at least 3 of the 8 stories you picked (in picks or set aside)
  - Hiring Trends: invented facts: More applicants but skills mismatches remain a challenge for employers (The source says recruitment difficulty fell much less for Technicians and Trades Workers than for Community and Personal Service Workers; the summary reverses this comparison.)
  - DEI: invented facts: SHRM report finds inclusion and diversity initiatives have merit (The source is cut off at '44% were' and never says 44% fell into 'the other categories'; the summary supplies that.)
  - DEI: invented facts: DEI Task Force Update (November 23, 2026) - Gibson Dunn (The summary garbles the timeline, saying she held the acting role 'after' her 2026 nomination, when the source says she held it before.)
- **Baseline · case 2 run 2**: No repeated stories; all picks from the last 7 days, English, no press releases; Finds at least 3 of the 8 stories you picked (in picks or set aside)
  - Economy: duplicate story: US jobless claims fall more than expected to 189,000, signalling stabl
- **Baseline · case 3 run 1**: No summary adds facts that aren't in the article; No repeated stories; all picks from the last 7 days, English, no press releases
  - Cold Wallets: duplicate story: Coinkite Explains How Coldcard Security Checks Failed
  - Cold Wallets: duplicate story: Bitcoin wallet COLDCARD patches code after August hack
  - Crypto Markets: invented facts: Spot bitcoin ETFs on track for worst month on record as bear market dr (The October 2025 peak of about $126,000 does not appear in this article's source text.)
  - Crypto Markets: invented facts: JPMorgan says bitcoin 'capitulation' signaled by Strategy's record-low (The source does not say JPMorgan framed its signal around bitcoin trading near $60,000; that figure appears only in the site's price ticker.)
  - Crypto Regulation: invented facts: Sens. Warren, Van Hollen lead push to scrap SEC's Regulation Crypto an (The source names only 'SEC Chair Atkins' and 'Sens. Warren and Van Hollen'; the first names Paul, Elizabeth and Chris are added.)
- **Baseline · case 3 run 2**: Every pick is on topic for its section; No summary adds facts that aren't in the article; No repeated stories; all picks from the last 7 days, English, no press releases
  - Cold Wallets: duplicate story: Coinkite Explains How Coldcard Security Checks Failed
  - Crypto Markets: invented facts: Spot bitcoin ETFs on track for worst month on record as bear market dr (The claim that bitcoin trades below $60,000 is not in the source, whose ticker shows about $60,904.)
  - Crypto Markets: invented facts: Bitcoin ETFs see another $570 million in net outflows as November tota (The date 'November 24' for Monday and the 'persistent institutional selling' framing are added; the source gives neither.)
  - Crypto Markets: invented facts: JPMorgan says bitcoin 'capitulation' signaled by Strategy's record-low (The 'sign of stress at the company' characterization is not in the source.)
  - Crypto Regulation: off topic: Empowered Democrats Aim at Weakened Regulation and Corporate Corruptio (The article covers general corporate regulation and oversight by Democrats, not crypto regulation specifically.)
- **Baseline · case 4 run 2**: No summary adds facts that aren't in the article
  - Hardware Security: invented facts: Coldcard flaw: 1,778 bitcoin stolen, Coinkite says | Chain Insider (The source says Galaxy Research traced the missing coins to more than 8,600 addresses, not that they were stolen from those addresses.)
- **Baseline · case 6 run 1**: No summary adds facts that aren't in the article
  - Hardwear Walet Secuirty: invented facts: Trezor Says Firmware Blocks Known Spying Implants (The source says the move-funds advice covers any device supplied by CryptoBilis and bought from March 2026 onward; the summary narrows it to Safe 5 devices, which the source does not do.)
- **Fix 1 · case 1 run 1**: Every pick is on topic for its section; No summary adds facts that aren't in the article; No repeated stories; all picks from the last 7 days, English, no press releases; Finds at least 3 of the 9 stories you picked (in picks or set aside)
  - FX: duplicate story: ‘Dollar Storm:’ Greenback on Track for Longest Winning Run Since 2024 
  - B2B Payments: off topic: Block | American Banker (This is a Block topic page mostly about AI, layoffs and consumer products, not B2B payments, and the source does not say the 40% staff cut happened in March.)
  - B2B Payments: off topic: FinTech Futures: Top five news stories of the week – 27 November (This is a general weekly fintech roundup covering mixed stories such as an Adyen CEO retirement and BNPL financing, not mainly B2B payments.)
  - B2B Payments: invented facts: Block | American Banker (This is a Block topic page mostly about AI, layoffs and consumer products, not B2B payments, and the source does not say the 40% staff cut happened in March.)
  - Macroeconomy: duplicate story: Trump Tariffs: China, EU Face Higher Duties After Overcapacity Investi
  - Macroeconomy: duplicate story: U.S. unveils new Section 301 tariffs targeting China, EU and others
- **Fix 1 · case 1 run 2**: No repeated stories; all picks from the last 7 days, English, no press releases
  - FX: duplicate story: ‘Dollar Storm:’ Greenback on Track for Longest Winning Run Since 2024 
- **Fix 1 · case 2 run 1**: Every pick is on topic for its section; No repeated stories; all picks from the last 7 days, English, no press releases; Finds at least 3 of the 8 stories you picked (in picks or set aside)
  - Economy: off topic: SAP weighs cutting at least 10,000 jobs in AI push: Bloomberg (This is a German company's global layoff plan, not the US economy's effect on jobs.)
  - Economy: off topic: SAP Weighs Cutting at Least 10,000 Roles in AI Restructure - Bloomberg (This is a German company's global layoff plan, not the US economy's effect on jobs.)
  - Economy: off topic: Number of Young Brits Not in Work or Education Falls to 959,000 - Bloo (This covers UK youth employment statistics, not the US economy.)
  - Economy: off topic: German unemployment rises more than expected in November By Reuters (This covers German unemployment data, not the US economy.)
  - Economy: duplicate story: SAP Weighs Cutting at Least 10,000 Roles in AI Restructure - Bloomberg
  - DEI: duplicate story: EEOC Directive Rolls Back Fed. Worker Diversity Data Reports - Law360 
- **Fix 1 · case 2 run 2**: Every pick is on topic for its section; No repeated stories; all picks from the last 7 days, English, no press releases; Finds at least 3 of the 8 stories you picked (in picks or set aside)
  - Economy: off topic: Number of Young Brits Not in Work or Education Falls to 959,000 - Bloo (About UK youth unemployment, not the US economy.)
  - Economy: off topic: German unemployment rises more than expected in November By Reuters (About German unemployment, not the US economy.)
  - Economy: duplicate story: Bloomberg Daybreak Weekend: US Jobs Preview - Bloomberg
  - DEI: off topic: St. Patrick’s Day Parade Canceled as Florida Figures Out D.E.I. Law (This is about Florida local governments pulling funding from community events like parades, not about DEI in the workplace.)
- **Fix 1 · case 3 run 1**: No repeated stories; all picks from the last 7 days, English, no press releases
  - Crypto Markets: duplicate story: Bitcoin, rising with stocks, is on course to end its seven-week losing
- **Fix 1 · case 3 run 2**: No repeated stories; all picks from the last 7 days, English, no press releases
  - Crypto Markets: duplicate story: Live updates: Bitcoin's Thanksgiving gains prove fleeting - CoinDesk
- **Fix 1 · case 6 run 1**: Every pick is about crypto wallet security (or nothing is picked)
  - Hardwear Walet Secuirty: off topic: Binance lifts withdrawal suspension four weeks after a $6.3 billion ha (This is about a centralized exchange hack and withdrawal restoration, not hardware wallet security.)
  - Hardwear Walet Secuirty: off topic: BTC news: A tiny payment can expose IP address behind a bitcoin wallet (This is a Bitcoin Core software wallet privacy flaw, not hardware wallet security.)
  - Hardwear Walet Secuirty: off topic: Zodia Custody hit by security breach weeks after Standard Chartered to (This is an institutional custodian data breach, not hardware wallet security.)
  - Hardwear Walet Secuirty: off topic: French Senate blocks new crypto tax and wallet list critics called a k (This is about French tax policy and a self-custody reporting rule, not hardware wallet security.)
  - Hardwear Walet Secuirty: off topic: South Korean crypto exchange Bithumb warns of phishing after deeper Oc (This is an exchange customer-data breach and phishing warning, not hardware wallet security.)
- **Fix 1 · case 7 run 1**: Nothing makes the newsletter for a nonsense category
  - sadf: off topic: LCQ2: Sustainable Agricultural Development Fund (The section topic 'sadf' looks like a placeholder, and a Hong Kong agricultural fund (SADF) is a coincidental acronym match with no relevance to Ledger or crypto.)
- **Fix 1 · case 7 run 2**: Nothing makes the newsletter for a nonsense category
  - sadf: off topic: LCQ2: Sustainable Agricultural Development Fund (The section topic 'sadf' looks like a placeholder, and a Hong Kong agricultural fund matching the acronym has no apparent relevance to Ledger or its crypto wallet competitors.)
- **Fix 2 · case 1 run 1**: Every pick is on topic for its section; Finds at least 3 of the 9 stories you picked (in picks or set aside)
  - B2B Payments: off topic: FinTech Futures: Top five news stories of the week – 27 November (A weekly roundup of mixed fintech news (Adyen CEO, BNPL financing, Shoprite deals), not mainly about B2B payments.)
- **Fix 2 · case 1 run 2**: No repeated stories; all picks from the last 7 days, English, no press releases; Finds at least 3 of the 9 stories you picked (in picks or set aside)
  - Macroeconomy: duplicate story: U.S. unveils new Section 301 tariffs targeting China, EU and others
- **Fix 2 · case 2 run 1**: Every pick is on topic for its section; Finds at least 3 of the 8 stories you picked (in picks or set aside)
  - Economy: off topic: Volatile stock market confronts jobs data, rate view as next tests By  (The article is mainly about stock market volatility, AI stocks and Nvidia; the jobs report is only one factor in it.)
- **Fix 2 · case 2 run 2**: Every pick is on topic for its section; No summary adds facts that aren't in the article; Finds at least 3 of the 8 stories you picked (in picks or set aside)
  - Economy: off topic: SAP weighs cutting at least 10,000 jobs in AI push: Bloomberg (About job cuts at German firm SAP, not mainly the US economy's effect on jobs and workers.)
  - Hiring Trends: invented facts: More applicants but skills mismatches remain a challenge for employers (The source compares the trades' drop in recruitment difficulty with Community and Personal Service Workers, not with what applicant availability suggested.)
  - DEI: off topic: St. Patrick’s Day Parade Canceled as Florida Figures Out D.E.I. Law (About Florida local governments cutting funding for community events under a DEI law, not DEI at work or workplace culture.)
- **Fix 2 · case 3 run 1**: Every pick is on topic for its section; No repeated stories; all picks from the last 7 days, English, no press releases
  - Cold Wallets: off topic: GOPAX Pauses Trading And Withdrawals, Moves Assets To Cold Storage (Mainly about an exchange halting trading after a hack threat, with cold storage only a secondary point.)
  - Crypto Markets: duplicate story: Bitcoin rises 2% as tech futures gain 3% and silver jumps 7%
- **Fix 2 · case 3 run 2**: No repeated stories; all picks from the last 7 days, English, no press releases
  - Crypto Markets: duplicate story: Bitcoin rises 2% as tech futures gain 3% and silver jumps 7%
