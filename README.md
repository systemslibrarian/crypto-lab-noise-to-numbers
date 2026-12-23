# Noise to Numbers — crypto-lab

**NIST SP 800-90B · entropy assessment.** Follow physical noise from the circuit
to the cryptographic byte — and see what evidence does and does not support
trusting it.

**Live demo:** https://systemslibrarian.github.io/crypto-lab-noise-to-numbers/

---

## What It Is

An interactive, browser-only lab about **entropy assessment**: the business of
establishing how much unpredictability a source actually has, which is what
NIST **SP 800-90B** exists to specify. It studies one real design — the
**Infinite Noise** modular entropy multiplier — through a software model of its
circuit, and runs the **real NIST assessment tool** over documented fixtures.

The concept it teaches: **entropy is a property of a source model, not of a byte
string.** Statistical randomness is not unpredictability, and conditioning
concentrates entropy but never creates it.

The lab demonstrates that rather than asserting it. A stream whose entire
construction is published here — SHA-256 over a little-endian counter, starting
at zero — was assessed at **0.919220 bits of min-entropy per bit**. The modelled
physical noise source was assessed at **0.372625**. The stream anyone can
regenerate from four lines of description scored **2.47 times higher** than the
seeded software model of thermal noise. Nobody decided those numbers in advance; they are
what the tool reported, and the page shows you how to reproduce them.

**Primitives and specs.** NIST SP 800-90B (non-IID track, ten estimators,
§3.1.1's 1,000,000-sample minimum, §3.1.5 conditioning, §4.4 health tests named
for contrast); Keccak-f[1600] as the Infinite Noise driver uses it; SHA-256;
the one-time pad.

**Not production crypto — a teaching demo.** It is **not** NIST certification,
validation or approval; not ESV and not CMVP. No device is claimed fit for
production key generation. There is no server: your files never leave the
browser.

### What is real, what is modelled, and what is pinned

| | |
|---|---|
| **Real** | Every min-entropy figure. Each comes from a pinned native run of `ea_non_iid` on one exact file, recorded with that file's SHA-256, the exact command, the tool commit and the platform. |
| **Real** | The Keccak-f[1600] permutation, hand-rolled in `src/entropy/keccak.ts` and checked against the FIPS 202 SHA3-256 digests built from the same permutation. |
| **Real** | The driver's sponge construction, the counter-hash stream, the packing arithmetic, every descriptive statistic, and the one-time-pad XOR. |
| **Modelled** | The noise source. `src/entropy/inm-model.ts` is a software model of the vendor's own `updateA()` loop with bell-shaped noise injected (Irwin-Hall, so that fixture generation is bit-reproducible across engines — see `src/entropy/prng.ts`). It is **not hardware** and not a capture from hardware, and it is badged "Simulated" everywhere it appears. |
| **Pinned, not computed here** | Nothing is assessed in your browser. The browser computes **descriptive statistics only** — bit balance, run lengths, lag-k autocorrelation, repeated-block search — each labelled "descriptive — not an SP 800-90B estimator". |

### The one thing to know about the tool

The figures come from a **patched build**, not NIST's unmodified reference
implementation: `systemslibrarian/SP800-90B_EntropyAssessment`, a fork of
upstream `87c104d0ed4cbc96103e7b8b38d6f2c7e0a6b289`. Every divergence is listed
with its reason, its upstream issue and its validation in
[SPIKE.md §9](SPIKE.md). The page says so on every reproduction block, because
"assessed with NIST's reference implementation" would not be true.

---

## Exhibits

1. **Meet the Source** — step the modular-multiplication loop yourself and watch
   the state fold across the threshold and emit a bit. Sets the vendor's
   *theoretical design rate* (log₂(1.82) = 0.863938 bits per bit) beside the
   *measured* estimate for the modelled stream (0.372625), and keeps them
   apart.
2. **Inspect Raw Samples** — descriptive statistics in a Web Worker, with
   progress, cancellation and a size cap. Load a shipped fixture or your own
   file; re-read the same bytes at a different symbol width and watch the
   recorded assessment be withdrawn.
3. **Assess Min-Entropy** — all ten non-IID estimators individually, each with
   its own figure, its own unit and its own stated assumption; the binding one
   highlighted; and the combination rule shown rather than asserted. Warnings
   and failures are first-class: the sub-minimum fixture shows the tool's own
   refusal, verbatim, and no figure at all.
4. **Break the Stream** — five predefined fault fixtures against the clean one,
   each with its own pinned run. The table records which estimators moved and
   which did not, as measured. **Three of the five broken streams report a
   higher figure than the clean one** — not because the faults went unnoticed,
   but because the reported figure is a minimum and the binding estimator
   improved on the broken file.
5. **Follow Conditioning** — the headline experiment, then the driver's Keccak
   sponge with its output multiplier under your control. Two bars to the same
   scale: raising the multiplier grows the output bar and leaves the entropy bar
   exactly where it is.
6. **One-Time Pad** — encrypt with a pad published in this repository, then
   decrypt it without being told any secret. Plus the length condition and the
   two-time-pad leak. Deliberately brief: for the pad itself, see
   [crypto-lab-otp-vault](https://systemslibrarian.github.io/crypto-lab-otp-vault/).

---

## When to Use It

- **To learn why a passing statistics check is not evidence of
  unpredictability** — this is the lab's central demonstration, with measured
  numbers rather than a warning box.
- **To understand what an SP 800-90B estimate actually claims** — which model,
  which assumptions, which units, and why the minimum is taken.
- **To see an entropy budget done as arithmetic** rather than asserted.
- **Do NOT use it to evaluate a device.** It assesses a *model* of a circuit on
  *simulated* data. It tells you about the model.
- **Do NOT use it as a certification aid.** It is not ESV, not CMVP, and the
  tool it runs is a patched build.
- **Do NOT use anything it ships as key material.** Every fixture is published
  here and badged "never a secret".

---

## Live Demo

https://systemslibrarian.github.io/crypto-lab-noise-to-numbers/

You can: step the circuit; analyse any of ten fixtures or your own file; read
every estimator's figure and assumption; compare five faults against the clean
stream; regenerate the "random-looking" counter-hash stream live in your
browser from its published construction; drive the conditioning ledger; and
decrypt a message using a pad this repository prints.

And you can **reproduce every figure the page shows**, with the commands the
page gives you.

---

## What Can Go Wrong

Each of these is a reachable state in the lab, not a hypothetical.

- **A file below the sample minimum.** SP 800-90B §3.1.1 asks for 1,000,000
  samples. The tool *refuses* — exits non-zero and writes an error — and the lab
  shows that refusal rather than a smaller number. `exploratory-short` exists to
  make this visible.
- **Packed bits read as byte samples.** A 1,000,000-sample packed file is
  125,000 bytes. Hand it to the tool as byte samples and you assess 125,000
  samples, not 1,000,000 — one eighth as many, and below the minimum. The
  encoding block in every manifest entry records both forms, both checksums,
  and the exact conversion.
- **The wrong `bits_per_symbol`.** Re-read a fixture at the wrong width in Act 2
  and the lab withdraws its recorded figure, because the figure was measured for
  a different reading of those bytes.
- **An estimate on conditioned output.** It can look high even when its input
  is predictable. Act 5 shows the same model crossing the lab's "high" line
  after conditioning. That result alone establishes neither uniformity nor
  unpredictability. The ledger shows the driver's input allowance and a
  normalized per-cycle budget ceiling, capped at one bit per output bit;
  neither is a measured output entropy or an independence guarantee.
- **A fault that raises the number.** Act 4, measured. A rising figure is not
  evidence that nothing is wrong.
- **An all-zero file.** `all-zero` meets the sample minimum and is still
  refused, for a different reason than a short one: an alphabet of one symbol.
  The lab shows both refusals, because they are different findings.
- **An empty file, a cancelled run, a file over the cap.** Each has its own
  named state; none is silently treated as "zero entropy", which is a different
  claim from "no evidence".

---

## Real-World Usage

Entropy assessment is not academic. Two incidents motivate the whole subject,
and both are cited on the page:

- **Debian's OpenSSL PRNG, 2008 (DSA-1571-1).** A patch removed the lines that
  stirred uninitialised memory into the pool, leaving the generator seeded by
  little more than a process id. Every key generated on an affected system for
  two years came from a space small enough to enumerate.
- **"Mining Your Ps and Qs", USENIX Security 2012.** Heninger, Durumeric,
  Wustrow and Halderman scanned the public internet and computed the private
  keys of **0.50% of TLS hosts**, from primes shared because devices generated
  keys before they had any entropy.

In both cases the output looked fine. That is the point of assessing the
*source* rather than the bytes.

SP 800-90B itself is the basis of NIST's Entropy Source Validation (ESV)
programme, which is a prerequisite for FIPS 140-3 validation of anything that
generates keys.

---

## How to Run Locally

```sh
npm install
npm run dev          # http://localhost:5173/crypto-lab-noise-to-numbers/
```

Other scripts:

```sh
npm test             # the unit and correctness suite (123 tests)
npm run build        # type-check and build
npm run test:claims  # the claims suite, against the production build
npm run test:a11y    # the WCAG 2.1 A/AA gate, against the production build
```

### Reproducing the lab's figures

Every figure the page shows can be re-measured. The page gives you the exact
commands per fixture; the shape is:

```sh
# 1. build the pinned assessment tool (full recipe in SPIKE.md)
git clone https://github.com/systemslibrarian/SP800-90B_EntropyAssessment
cd SP800-90B_EntropyAssessment && git checkout <the commit the page shows>
brew install libomp libdivsufsort jsoncpp openssl@3   # or the apt equivalents
cd cpp && make non_iid

# 2. convert the shipped fixture to the one-sample-per-byte form the tool reads
node scripts/unpack-bits.ts fixtures/inm-clean.bin 1000000 msb-first inm-clean.samples.bin
#    the result must hash to the convertedSha256 the page prints

# 3. run the assessment
./ea_non_iid -i -a -vv -o report.json inm-clean.samples.bin 1
```

### Regenerating the fixtures and the manifest

```sh
npm run fixtures:gen      # rebuild every fixture from its generator
npm run fixtures:assess   # rebuild AND re-measure, rewriting fixtures/manifest.json
npm run fixtures:verify   # regenerate and re-measure, failing on any disagreement
```

`fixtures/manifest.json` is **generated**. Nothing in it is typed by hand.

---

## Build & Verify

**Exact Markov parity lesson.** The conditioning tab also executes the signed
transition-kernel formula from Skorski and Mittmann, [Unpredictability from
Parity](https://eprint.iacr.org/2026/2417), Theorem III.1, Corollary III.7 and
Theorem III.11. Integer-fraction arithmetic computes blocks up to 16 bits for
independent, repeating and alternating binary sources. The visitor chooses the
initial law and block length, compares exact parity with the product-of-marginals
shortcut, and sees odd/even rebounds, single-bit guessing probability and the
first-order bound. The initial bit is excluded from the XOR. This is a separate
analytic model, not a measurement of the source fixtures or a hardware entropy
certificate. Eight new unit cases use exhaustive path enumeration as an independent
oracle; browser checks own the displayed arithmetic and negative boundary.
Run `node scripts/check-parity-mutations.mjs` to break the signed kernel, distance
calculation and scope statement one at a time, require successful builds and
assertion failures, and restore the exact baseline bundle. Existing mutation
and fixture-assessment gates remain in place.

**123 unit tests** (Vitest), **25 claims tests** and **2 accessibility scans**
(Playwright), plus an independent fixture-verification job.

| Check | What it establishes |
|---|---|
| **Known-answer tests** | The hand-rolled Keccak-f[1600] is checked by building SHA3-256 from it and comparing against the FIPS 202 digests for the empty string, `abc` and the 56-byte vector — *and* against Node's own `crypto.createHash('sha3-256')` across ten message lengths spanning the rate boundary. Two independent oracles: a memorised constant could be misremembered, and agreement with Node alone proves only that two things agree. |
| **Vendor-transcription tests** | `inm-model.test.ts` pins the parts of the vendor's `updateA()` that are easy to "tidy" into something else — the second noise application on the zero branch, the clamp at the top of the call — and measures the correlation the vendor's README warns about. |
| **Determinism KAT** (`prng.test.ts`) | Pins the exact generator stream, asserts every noise draw is an exact multiple of 2⁻²⁴, and fails if `prng.ts` ever reaches for `Math.log`/`sin`/`cos`/`exp`/`pow` again. It exists because this repository shipped a real reproducibility bug: Box-Muller noise made the fixtures engine-dependent, and the eight-million-sample conditioned fixture regenerated to different bytes on Linux than on the machine that measured it. See below. |
| **Manifest validation** | `validateManifest()` fails closed on a figure attributed to a file whose hash does not match, an assessed value that is not the combination of its own estimators, a full run recorded against a below-minimum file, or an unflagged partial run. The page renders the failure instead of the lab. |
| **Claims suite** (`e2e/claims.spec.ts`) | Every displayed figure matches its manifest entry; the descriptive statistics are **independently recomputed** from the fixture's own bytes by a different route; the counter-hash stream is regenerated with Node's crypto and compared against both the page's WebCrypto output and the shipped file; the fault table's movements are re-derived from their own two endpoints; and the headline threshold is read out of the source. |
| **Negative claims** (§4.1d) | Each line of the honesty panel is a tested claim with an evidence fixture: a reachable state where every check the page performs reports success *and* the named property is violated anyway. |
| **Mutation ledger** (`e2e/mutations.ts`, `scripts/mutate.mjs`) | 12 mutations recorded as concrete patches — file, a once-only anchor, its replacement, the owning test and the marker. A kill requires the owning test to have passed unmutated, the patch to have changed the file, the bundle hash to have moved, and the build to have succeeded. **12 of 12 kill.** A run in which a ledger entry's check never executed **fails**. Two entries are owned by unit tests rather than the browser suite, because the branches they cover are unreachable through any fixture this lab can ship — which the mutation run is what established. |
| **Independent fixture check** (`.github/workflows/fixtures.yml`) | Builds the pinned NIST tool from source, checks it against upstream's own pinned figure non-vacuously, regenerates every fixture from its generator, reruns every recorded command, and fails on any disagreement — every estimator, both branch minima, the exit status and the error message. This checks fixture *generation*, not just table-vs-fixture agreement. |
| **Accessibility gate** | `@axe-core/playwright`, WCAG 2.1 A/AA, over the production build at desktop and 380px, driving every state the lab renders — including the refusals, the "assessment not run" state and the pad failure, which is where this lab's most important sentences live. Zero violations, zero unexplained `incomplete` results, arithmetic contrast over every text node including `aria-hidden` ones, a measured non-text-contrast oracle with an **empty** baseline, and reflow. |

### What the gates actually caught

None of these were hypothetical, and all were fixed in the source rather than
suppressed.

- **The a11y gate** found three defects while being wired: a `[hidden]`
  progress bar that kept painting because a class rule outranked the UA's
  `[hidden]` rule, an `aria-label` on a role-less `<p>` (which axe reports only
  in its `incomplete` bucket, so a violations-only gate never sees it), and
  control boundaries at 2.30–2.51:1 against a 3:1 requirement.
- **The mutation run** found that the partial-coverage branch is unreachable
  through any shipped fixture, and that deleting the "assessment not run" guard
  does not compile and so was never a kill. Both ledger entries were moved to
  checks that genuinely bite rather than left reading as passes.
- **The independent fixture check** found two things the other gates could not.
  First, the pinned NIST tool **did not build on Linux at all** — `ULONG_MAX`
  used without `<climits>`, which macOS's libc++ supplies transitively and
  GCC's libstdc++ does not — so the repository's own reproduction instructions
  were unusable for most readers. Second, and worse, **the fixtures were not
  reproducible**: the generator drew noise with Box-Muller, whose `Math.log`,
  `Math.sin` and `Math.cos` ECMAScript explicitly leaves
  implementation-approximated. The modular-multiplication map is chaotic by
  design, so one differing ulp diverged every sample after it, and the
  eight-million-sample conditioned fixture regenerated to completely different
  bytes on the CI runner. Noise is now drawn by Irwin-Hall, which uses only
  exactly-specified arithmetic, and `prng.test.ts` pins the stream so it cannot
  drift again silently.

That last one is the reason this job exists. Every other check in the table
would have passed a lab whose central claim — regenerate this file and get
these numbers — was false.

---

## Performance

| | |
|---|---|
| Page weight | ~110 kB JS (29 kB gzipped), ~11 kB CSS |
| Fixtures | 10 files, 2.8 MB total, fetched on demand |
| Descriptive analysis | 1,000,000 samples in a Web Worker, with progress and cancellation; 16 MB input cap |
| Native assessment (not in the browser) | 0.21–0.27 s at 1 bit/sample, 5.1–5.5 s at 8 bits/sample; 19.9 MB and 325 MB peak RSS respectively — see [SPIKE.md](SPIKE.md) |

---

*One of the browser demos in the [Crypto Lab](https://crypto-lab.systemslibrarian.dev/) suite.*

*"So whether you eat or drink or whatever you do, do it all for the glory of God." — 1 Corinthians 10:31*

## System construction bridge

The live demo now links the [SP 800-90C final](https://csrc.nist.gov/pubs/sp/800/90/c/final) construction classes to source health, conditioning and fresh-input dependencies. DRBG Arena’s class chooser is a source-request model, not a validated RBG or a replacement for the existing compromise experiments.

## Two-tool evidence, repeated runs, and attribution

Act 3 now includes a separate “Same bytes, two assessment tools” panel. Seven published one-bit inputs (six simulated circuit seeds and the first million bits of the public counter-hash fixture) are each assessed by the pinned NIST fork and **Theseus, by Joshua E. Hill / KeyPair Consulting**. All 140 estimator values are taken from actual native-tool reports. `public/comparison/results.json` records source commits, binary and input SHA-256 hashes, commands, platform, and output-log hashes. Input files and original reports are downloadable. The existing fixture manifest and its historical results are preserved.

The repeated-run range illustrates variability under one fixed software model. It is not a confidence interval, hardware assessment, or entropy-source validation. Agreement between tools is a cross-check, not a correctness proof. The interactive IID exercise separates bias, dependence, changing distributions, and a known deterministic sequence.

**Source credit:**

- Joshua E. Hill, *[The IID Assumption and YOU!](https://www.untruth.org/~josh/sp80090b/The%20IID%20Assumption%20and%20YOU%20D14.pdf)*, ICMC 2019, version D14, especially slides 4–9: informs the IID exercise.
- Joshua E. Hill, *[SP 800-90B Refinements: Validation Process, Estimator Confidence Intervals, and Assessment Stability](https://www.untruth.org/~josh/sp80090b/90B%20Extravaganza%2020200921.pdf)*, ICMC 2020, version 20200921, slides 14–26: motivates examining repeated-run variation and confidence assumptions. The six-run exercise does not implement his proposed bootstrap procedure or establish its confidence level.
- [Theseus](https://github.com/KeyPair-Consulting/Theseus), Joshua E. Hill / KeyPair Consulting: second native assessment implementation. Its source and binaries are not redistributed in this lab. Follow its own BSD-3-Clause notices when obtaining or modifying it.
- [NIST SP 800-90B](https://csrc.nist.gov/pubs/sp/800/90/b/final): normative source, including its linked errata. Hill’s analyses and proposals remain separately identified.

The fixtures, comparison harness, interaction, and explanations are original Crypto Lab work. No Hill slide images or numerical tables were copied; attribution does not imply his review or endorsement.

### Reproduce the comparison

Use Node 22.18+ (native TypeScript stripping), GCC, OpenMP, and the development packages `libdivsufsort-dev libjsoncpp-dev libssl-dev libbz2-dev`. Check out both tools at the exact commits listed in `public/comparison/results.json`, then:

```sh
make -C ../entropy-fork/cpp non_iid
make -C ../theseus/src non-iid-main
npm run comparison:verify -- --fork ../entropy-fork --theseus ../theseus
```

The verifier regenerates all seven inputs, checks their SHA-256 hashes, reruns both tools, requires all ten estimators, and compares every figure to the recorded value with an absolute tolerance of 1e-9 bits/sample. Binary hashes describe the recorded build; rebuilt binaries may differ across compilers. Recording a new result is an explicit `comparison:record` operation, never an automatic repair of failed evidence. The dedicated comparison workflow runs this check on pushes and pull requests. Every input is public, simulated or deterministic, and **never key material**.

## Further reading

<!-- BEGIN GENERATED FURTHER READING -->

The research papers and specifications behind this lab: where each construction comes from, the attacks and analyses that test it, and the standards it follows. Each note says what that source adds to this lab.

- **Entropy-source requirements.** Meltem Sönmez Turan, Elaine Barker, John Kelsey, Kerry McKay, Mary Baish, Michael Boyle. Recommendation for the Entropy Sources Used for Random Bit Generation. NIST SP 800-90B, NIST, 2018. [doi:10.6028/NIST.SP.800-90B](https://doi.org/10.6028/NIST.SP.800-90B). Final January 2018 publication underlying the lab’s pinned entropy-assessment evidence.
- **Where the non-IID estimators go wrong.** Shuangyi Zhu, Yuan Ma, Tianyu Chen, Jingqiang Lin, Jiwu Jing. Analysis and Improvement of Entropy Estimators in NIST SP 800-90B for Non-IID Entropy Sources. IACR Transactions on Symmetric Cryptology 2017(3), pp. 151–168, 2017. [doi:10.46586/tosc.v2017.i3.151-168](https://doi.org/10.46586/tosc.v2017.i3.151-168). Proves that two of the non-IID track’s estimators, the Collision and Compression estimates, can give significant underestimates, and proposes a new estimator built on a min-entropy formula from conditional probability. Read it beside Act 3, where each of the ten estimators reports its own figure and the lowest one becomes the assessed figure.
- **Predictable keys after the Debian OpenSSL bug.** Scott Yilek, Eric Rescorla, Hovav Shacham, Brandon Enright, Stefan Savage. When Private Keys are Public: Results from the 2008 Debian OpenSSL Vulnerability. ACM Internet Measurement Conference (IMC 2009), pp. 15–27, 2009. [doi:10.1145/1644893.1644896](https://doi.org/10.1145/1644893.1644896). Follows the aftermath of the Debian OpenSSL bug, under which affected systems generated predictable random numbers and key pairs: daily scans of over 50,000 TLS web servers found 751 with vulnerable certificates, slow fixing, and certificate authorities still issuing certificates for weak keys. It is the first incident in this lab’s Why it matters box.
- **Weak keys from too little entropy.** Nadia Heninger, Zakir Durumeric, Eric Wustrow, J. Alex Halderman. Mining Your Ps and Qs: Detection of Widespread Weak Keys in Network Devices. 21st USENIX Security Symposium, 2012. [USENIX Security 2012 paper](https://www.usenix.org/conference/usenixsecurity12/technical-sessions/presentation/heninger). An internet-wide survey of TLS and SSH servers that obtained RSA private keys for 0.50% of TLS hosts, because their public keys shared factors through entropy problems at key generation, mostly on headless and embedded devices; it traces one cause to a boot-time entropy hole in the Linux random number generator. It is the survey quoted in this lab’s Why it matters box.
- **RBG construction classes.** Elaine Barker, John Kelsey, Kerry McKay, Allen Roginsky, Meltem Sönmez Turan. Recommendation for Random Bit Generator (RBG) Constructions. NIST SP 800-90C, NIST, 2025. [doi:10.6028/NIST.SP.800-90C](https://doi.org/10.6028/NIST.SP.800-90C). Final September 2025 edition already linked by the construction-context section; this is distinct from the earlier public drafts.
- **Keccak permutation reference.** National Institute of Standards and Technology (US). SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions. FIPS 202, NIST, 2015. [doi:10.6028/NIST.FIPS.202](https://doi.org/10.6028/NIST.FIPS.202). Defines the Keccak-f[1600] permutation; the lab describes its conditioning construction separately.
- **SHA-256 function specification.** National Institute of Standards and Technology (US). Secure Hash Standard (SHS). FIPS 180-4, NIST, 2015. [doi:10.6028/NIST.FIPS.180-4](https://doi.org/10.6028/NIST.FIPS.180-4). Defines SHA-256, used by the published counter-stream control in the entropy-assessment comparison. A correct hash implementation and statistically convincing output do not establish an unpredictable noise source.

<!-- END GENERATED FURTHER READING -->

## Related demos

<!-- BEGIN GENERATED RELATED DEMOS -->

- [Quantum Entropy](https://systemslibrarian.github.io/crypto-lab-quantum-entropy/)
- [DRBG Arena](https://systemslibrarian.github.io/crypto-lab-drbg-arena/)
- [Entropy Collapse](https://systemslibrarian.github.io/crypto-lab-entropy-collapse/)
- [Good Randomness](https://systemslibrarian.github.io/crypto-lab-good-randomness/)
- [OTP Vault](https://systemslibrarian.github.io/crypto-lab-otp-vault/)

<!-- END GENERATED RELATED DEMOS -->

The page and these two lists share `src/reading.json` and `src/related.json`. Run `npm run reading:write` after editing either; the build runs `npm run reading:check`. [The verification record](docs/doi-verification.json) records bibliographic metadata and editions. Existing cryptographic code and dated research claims are unchanged.
