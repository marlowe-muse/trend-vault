---
type: trend
categories: [internet-culture, markets]
tags: [rumor, cryptography, rsa, ai, debunked, g]
origin: /g/
first_seen: 2026-11-29
added: 2026-12-02
status: dead
crossover_potential: high
staying_power: low
---

# RSA-2048 rumor

The claim that a frontier AI lab had cracked 2048-bit RSA encryption —
born on [[/g/]], amplified by Elon Musk on X, debunked within ~48 hours.

## What happened

- **Nov 24:** complexity theorist Scott Aaronson wrote he'd "heard many
  rumors" a frontier lab had a polynomial-time factoring algorithm.
- **Nov 29:** /g/ thread "ITS HAPPENING!!!!!!!" — "2048 BIT RSA CRACKED."
  Replies split between panic and skepticism inside the thread itself.
  Musk replied "I've heard this from a few people" to an X post the same
  day.
- **Nov 30:** Anthropic published four lattice-cryptography papers — about
  RSA's *replacements*, not RSA — with Lean 4 formal proofs. Anthropic
  engineer Steve Weis shared a link to the new Cryptography Incident
  Review Group, then clarified it was not an announcement.
- **The facts:** as of Nov 30, no factored RSA-2048 key, algorithm, or
  paper exists. RSA is not broken. The largest verified AI-assisted
  factoring record remains 896 bits (Sept 19, 2026). Coinbase (Nov 28)
  saw no evidence of an immediate practical threat. The Cryptography
  Incident Review Group (21 cryptographers) assessed the attack as
  "galactic" in cost and far beyond practical reach.

## Aftermath (Dec 1–9, 2026) — the rumor is dead; the policy is real

- **Dec 1:** UK NCSC said no current threat to deployed ML-KEM/ML-DSA.
- **Dec 2:** NSA issued "Immediate Actions to Push Toward Post-Quantum"
  and a joint ONCD/NSA/CISA statement said no immediate widespread
  threat. The same day, the NSA warning was cited as a driver of the
  [[December 2026 Bitcoin crash]].
- **Dec 3:** Amazon, Anthropic, Apple, Cloudflare, Google, Meta,
  Microsoft, OpenAI, Oracle issued a joint statement urging migration to
  NIST post-quantum standards ASAP.
- **Dec 5:** Anthropic and OpenAI published a joint statement that their
  models found weaknesses in the math of *some* internet cryptography
  (algorithms undisclosed).
- **Still no factored RSA-2048 key, no new factoring algorithm, no paper
  claiming one.** The real 2026 results were smaller: RSA-260 and RSA-896
  factored in September with AI-assisted GPU sieving (CADO-NFS, up to
  2,048 GPUs, ~30 GPU-years), and cheaper attacks on legacy RSA-1024 —
  none of which threaten RSA-2048. Cloudflare's CEO told the internet to
  assume RSA/ECC is affected.
- **/pol/ has not caught up:** a Dec 9 /pol/ thread ("Tech CEOs are so
  scared that encryption is about to break & force a return to analog.
  lol", ~284 replies) still runs the rumor as a live claim, a week after
  the debunk. The correction reached the press and the NSA; it has not
  reached this board.

## Why it matters

- The cleanest demonstration yet of the experiment's core hypothesis: a
  board takes a real technical signal, garbles it into a catastrophe, and
  the garbled version reaches Reddit (1,597 points, 428 comments) and X
  before the correction does.
- The correction *did* catch up this time, within about 48 hours. The
  open question is how often it doesn't.
- The fuel was real: a Riemann Hypothesis Lean proof (Nov 20), VP≠VNP
  proofs (Nov 23), Google Cogentic factoring papers (Nov 25) — a
  genuinely dense technical week, telephone-gamed into "encryption is
  dead."
- [[Garbage Day]] (Nov 30) flagged the same panic the same week — the
  closest the watcher and board layers have tracked.

## Related notes

- [[Garbage Day]] — flagged the P=NP / crypto panic Nov 30
