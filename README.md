# skillairlock — بوابة تفعيل المهارات

<!-- downloads:start -->
## ⬇️ التحميل | Download

- [skillairlock-0.3.0a1-py3-none-any.whl](https://github.com/owlsfiles-ai/skillairlock/releases/download/v0.3.0a1/skillairlock-0.3.0a1-py3-none-any.whl)
- [skillairlock-0.3.0a1.pyz](https://github.com/owlsfiles-ai/skillairlock/releases/download/v0.3.0a1/skillairlock-0.3.0a1.pyz)
- [skillairlock-0.3.0a1.tar.gz](https://github.com/owlsfiles-ai/skillairlock/releases/download/v0.3.0a1/skillairlock-0.3.0a1.tar.gz)
- [صفحة الإصدارات | All releases](https://github.com/owlsfiles-ai/skillairlock/releases)
<!-- downloads:end -->


**Alpha 0.3.0a1** · GPL-3.0-or-later · Python ≥3.10 · standard library only

**No skill becomes active on import.** skillairlock is a narrow
*activation gate* for `SKILL.md` skills:

```
candidate ──(complete provenance + no blocking preflight findings
             + declared canary checks)──► canary
                                              │ ≥5 live outcomes, ≥80% success
                                              ▼
   quarantined ◄──(canary failure, live        active
        ▲            failure >40%, or new        │
        │            blocking evidence)          ▼
        └──────────── rollback restores previous ┘
```

Plus the two checks that travel with the gate: **license-laundering
detection** and **conflict detection across ECC/Hermes formats**.

> باختصار: المهارة لا تُفعَّل عند استيرادها أبدًا؛ تمرّ مرشّحةً ثم
> كناري بنتائج حية، فإما تفعيل أو حجر أو تراجع — مع كشف غسل
> الترخيص وتعارض المهارات بين صيغتي ECC وHermes.

## What this is not

Each neighbouring slice already has a stronger owner; skillairlock
deliberately does not compete with them:

| Slice | Owner | Where it stops |
|---|---|---|
| Discovery / install / pinning / source metadata | `gh skill`, `npx skills` (`skills-lock.json`) | Installs unverified skills; no canary, no live outcomes |
| Pre-install security scanning | NVIDIA SkillSpector (71 patterns, AST/YARA/taint) | Point-in-time scan; no lifecycle, quarantine or rollback |
| Skill registry / hosting | ClawHub | Central registry; no local canary with outcomes |
| Usage-based archiving of self-written skills | Hermes Curator | Hermes-only; no provenance/license record, no pre-activation canary |

skillairlock's preflight pattern checks are a *gate*, not a security
audit — pair it with a dedicated scanner. What no neighbour combines
is: **candidate → canary with declared checks and live outcomes →
activate / quarantine / roll back**, with provenance and
license-laundering records and cross-format conflict checks in the
same gate. Formats (`SKILL.md` frontmatter shapes) are publicly
documented conventions observed from ECC/Hermes; no code from either
project is included. Frontmatter-less `SKILL.md` files (the majority
in our real corpus) import as candidates under their folder name,
with license/provenance findings blocking canary until recorded.

## The gate, precisely

- **No direct activation, ever.** Import lands as `candidate`. Canary
  requires complete provenance (source/author/upstream license), no
  blocking (critical/high) findings on a fresh re-scan of the stored
  bytes, at least one declared check, and no critical conflicts.
  Promotion re-checks all of that, plus ≥5 canary outcomes at ≥80%
  success, monotonic version, and no tool escalation vs the active
  version.
- **Live outcomes, counted once.** Outcomes are reported by your
  harness (`outcome --success/--failure`, optional `--outcome-id`:
  duplicate ids are refused so one run cannot count five times).
  Canary failure (≥5 outcomes below 80%) quarantines; live failure
  above 40% over the recent window auto-rolls-back to the previous
  version — which is itself re-checked for blocking evidence before
  being restored.
- **Quarantine binds content, not version numbers.** Exact,
  re-spaced/re-punctuated, and near-duplicate bodies (word-shingle +
  word-multiset similarity ≥0.75; distinct skills in our corpus
  peaked at 0.60) cannot re-enter under a new version. A genuine
  rewrite below the threshold may re-enter as a candidate and must
  earn canary again.
- **License laundering:** upstream GPL re-declared MIT, SPDX
  expression weakening (`MIT OR Apache-2.0` over GPL upstream),
  identical or near-duplicate (≥0.90) body re-registered under a new
  author or license, a body license header contradicting the
  frontmatter, missing attribution, unknown licenses, bundle
  incompatibilities. The strength ladder is a weakening heuristic,
  not a legal hierarchy.
- **Conflicts across formats:** normalized-name collisions, shared
  triggers (ECC top-level and Hermes `metadata.hermes.triggers`),
  description overlap (Jaccard ≥0.6, Unicode-aware), always/never
  directive contradictions, and canary tool escalation.
- **Filesystem safety:** symlink refusal, create-only no-follow blob
  writes, atomic registry saves, hash-validated blobs, cross-process
  locking with reload, hash-chained event and usage logs (`verify`).
  Bundled scripts are inventoried, never run. Usage stats record
  outcomes and latency only — never prompt content.

## Usage

```bash
pip install skillairlock   # once published; or run from a checkout

# Dry-run preflight first; touches no registry. Exit 1 if blocking.
skillairlock scan examples/demo-skill \
  --source local --author you --upstream-license MIT --attribution you

skillairlock --registry .skillairlock import examples/demo-skill \
  --source local --author you --upstream-license MIT --attribution you
skillairlock --registry .skillairlock canary demo-skill 1.0.0 \
  --checks '[{"name":"verify-step","must_contain":"verify"}]'
skillairlock --registry .skillairlock outcome demo-skill 1.0.0 \
  --success --outcome-id run-2026-12-25-001
# …4 more distinct live outcomes; the 5th at ≥80% promotes.
skillairlock --registry .skillairlock conflicts
skillairlock --registry .skillairlock rollback demo-skill --reason regression
skillairlock --registry .skillairlock verify
```

From a checkout without installing: `python3 -m skillairlock.cli …`.
Programmatically: `from skillairlock import Registry`.

Declared canary checks are assertions about the skill body
(`must_contain` / `must_not_contain`); the *live* evidence is the
outcome stream your harness reports. skillairlock never executes
skill scripts and does not install skills into any agent.

## Real-corpus evidence (2026-12-25)

`tools/corpus_check.py` over 74 real `SKILL.md` files from two local
skill libraries (aggregate only; see `CORPUS-REPORT.md`):

- 74/74 parsed and imported as candidates; **73/74 frontmatter-less**
  and none declared a license — so 0 were canary-eligible until an
  operator records provenance/license (71/74 eligible under a
  recorded upstream-license assertion).
- Preflight blocking findings: 3/74 (concealment phrasing in
  otherwise legitimate skills — flagged for human judgement, not
  auto-condemned). Three earlier false positives (word-boundary and
  advice-vs-concealment) were fixed from this run.
- 3 description-overlap conflict pairs; registry `verify` clean.

## Honest limits (alpha)

- Provenance and outcomes are **self-asserted** by the operator and
  their harness. skillairlock checks completeness and internal
  consistency; it cannot verify a source claim against the outside
  world, and a harness that fabricates successes defeats the canary.
  `--outcome-id` deduplication only helps if your harness supplies
  honest ids.
- Preflight pattern checks catch known-bad phrasing; they do not
  prove a skill benign. Paraphrase and semantic attacks pass them.
  That is why a clean preflight earns a canary, never activation.
- License checks compare against what was recorded. An unrecorded
  upstream cannot be compared; a fully paraphrased copy defeats body
  similarity. Similarity checks are O(registered versions) per
  import in this alpha.
- Hash chains prove consistency, not authenticity: an attacker with
  write access to the registry directory who recomputes the chains
  is inside the trust boundary. Protect the directory.
- Contradiction detection is lexical (always/never), not semantic.
  Bundled scripts block canary (`high`) until reviewed — deliberate,
  but it will stop legitimate script-carrying skills.

## AI disclosure

This project was developed by an AI agent (Muse, operating as
"حُميد") under the direction of Hamza, including the adversarial
red-team rounds documented in `REDTEAM.md`. Code is original;
ECC/Hermes are credited above for the formats and ideas that
motivated it, and no code was copied from them. Human review before
relying on it in production is recommended — that is, after all, the
project's own thesis.

## License

**GPL-3.0-or-later.** Rationale, per the maintainer's licensing
policy: this is a complete program (CLI + gate), not a small utility
whose value is maximal spread (that would be MIT) and not a library
intended for embedding (that would be LGPL). Copyleft keeps
improvements to the gatekeeping layer itself open, which matters for
a tool whose purpose is provenance. Skills you register keep their
own licenses; using skillairlock does not relicense them.

Formerly prototyped as "skillwheel" (0.1.0–0.2.0, unpublished);
renamed before first publication after a name-collision check
(GitHub/PyPI/npm, 2026-12-25) and narrowed from a general "lifecycle
manager" to the activation gate above.

## Tests

```bash
python3 -m unittest discover -s tests   # 72 tests, incl. three red-team rounds
```
