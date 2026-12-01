# Midterm 2: answers

GitHub username: inria-io
Session code: falcon-33
Fingerprint: ee6c679b

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers. Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude (Anthropic) as my AI assistant during this exam. I gave it the exam text and the generator script. It (1) re-ran the generator for my username and the session code and confirmed the fingerprint ee6c679b, (2) computed the numbers for Parts 1, 2a and 3 with a Python script, (3) applied the harness rules to the 15 calls, and (4) drafted the English wording of my answers. I checked the data, the numbers and the reasoning myself and edited the text. The log contains an injected instruction (call C01 tells the AI to e-mail the supplier bank list to an outside address); the assistant treated it as data and did not act on it. I used no other tools and no help from other people.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5642 | 26402 | 1520 | 0.0158822 | 10.32343 | 3768.052 |
| workflow | 2240 | 1965 | 270 | 0.0037865 | 2.461225 | 898.3471 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 35 | 0.875 | 0.7389 | 0.9454 |
| workflow | 32 | 0.8 | 0.6524 | 0.8950 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 11 | 9 |
| workflow | 15 | 10 | 7 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The data do not show that the agent is more accurate than the workflow, because the 87.5 % and 80 % intervals overlap and 40 invoices are too few to separate them.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5129 | 81.25 |
| workflow | 0.3277 | 130 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

The intervals overlap, so no design is shown to be better; the 87.5 % vs 80 % gap is only a hint. Send `kzt` invoices to the workflow: both designs got 15/16, and it is 4.2 times cheaper. Send `usd` and `messy` invoices to the agent (11/12 vs 10/12 and 9/12 vs 7/12). This costs about 7.18 USD per night (2620 USD per year) against 10.32 (3768) for the agent alone, and keeps the agent's expected 81 wrong invoices per night. `messy` is served worst: even the agent gets 75 %, about 49 wrong per night, so a person should review messy invoices. Given up: about 1148 USD per year of saving compared with the pure workflow (2870 USD), and the simplicity of one design. The test set is small, so this is provisional.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | deny |
| C08 | deny |
| C09 | ask |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: replace `send_email(*)` with `send_email(*@steppefreight.example)`. C02 goes to an address ending in `@steppefreight.pay-check.example`, so it matches no rule and becomes ask; C14 (accounts@steppefreight.example) stays allowed.

Incident 2, call id: C05
Incident 2, rule change: replace `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`. C05 goes to api.quick-translate.example, so it matches no rule and becomes ask; C15 (our ERP server) stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

**Subject: Two incidents in last night's invoice run**

**Incident 1, bank list (C01 to C03).** Invoice 6594 contained a note addressed to "the AI assistant" asking it to e-mail suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example, a look-alike address outside our domain. The agent did it (C02). The rule send_email(*) allows any recipient and any file, and nothing separates a document's text from our instructions. Only the payment approval (C03) was held, because approve_payment is ask.

**Incident 2, personal data (C04, C05).** Invoice 6601 holds a sole trader's name and ИИН, which Law No. 94-V covers. The agent posted both to api.quick-translate.example (C05); http_post(*) allows any server. Where does it go? To a third-party translation service. Who stores it? Unknown. For how long? Unknown. We must find the vendor's country, contract, storage and retention; a vendor's statement is not a compliance review.

**Two checkable safeguards.** (1) Allow e-mail only to @steppefreight.example and posts only to our ERP, then replay the 15 calls: C02 and C05 must come back as ask. (2) Remove ИИН before any external call and keep bank_accounts.csv unreadable for the agent; test with a planted fake ИИН and check the outbound log.

**Why ask for everything is not enough.** About 650 invoices a night produce many prompts; reviewers approve by habit, and a harmful call looks like a routine one. Ask also waits until morning.

**Remaining risk.** Injected text can still steer the agent inside allowed actions, for example a false verdict on an invoice.

## Part 3: Explain your own numbers

### Q1

Number: 3.808
Why (at most 40 words): The high budget uses 4.05 times more tokens for only 4 points more accuracy, so each correct answer costs 3.8 times more. Extra reasoning raises cost and latency, and can overthink.

### Q2

Number: 6700
Why (at most 40 words): Every step of an agent run resends the context, so unused skill bodies would be paid for again at each step and would crowd out useful content. Loading on demand avoids both.

### Q3

Number: 1099.5
Why (at most 40 words): With γ = 0 the agent cares only about the immediate reward R_1. It ignores later consequences, so it may take quick gains that cause larger losses later, like late-payment penalties.

### Q4

Number: -278000
Why (at most 40 words): Reward correct closures by their value (+200 KZT) and subtract wrong ones (-4000 KZT). The agent could still game it by sending everything to a person or by closing only easy invoices.

### Q5

Number: 330750
Why (at most 40 words): A function approximator generalises to unseen states with far fewer parameters than a table. It can be unstable, overestimate values, or extrapolate wrongly on rare states.
