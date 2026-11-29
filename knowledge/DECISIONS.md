# Decisions

Non-obvious judgment calls made during development. Each entry explains what was chosen, why, and what was rejected.

---

## 2026-11-26 — CodeCompass retired entirely; replaced by a minimal Axiom knowledge adoption

**Decision:** CodeCompass (the code-comprehension/context tool adopted
Stage C Phase 5A, re-pinned Plan 29 Phase 1) is retired completely from
Ledgerkit's active development environment, in one coherent migration
with no parallel operation, no compatibility shim, and no permanent
fallback. It is replaced by a minimal adoption of Axiom
(`ctosullivan/axiom-dev`'s `axiom_knowledge` library), a small
read-only knowledge-retrieval CLI that classifies existing
`dev-docs/compat-register/` claims by evidence status without ever
writing to the register itself.

**Why:** CodeCompass had not demonstrated enough value in Ledgerkit to
justify its ongoing maintenance (vendored dependency digests, a
generated context graph, pin-tracking, a dedicated `context-curator`
agent role and its own findings store) — an owner-level architectural
call, not re-opened by this migration. The replacement is deliberately
smaller in surface area: no generated state, no pin-enforcement
script, no dedicated findings directory. It reads
`dev-docs/compat-register/` — Ledgerkit's own pre-existing,
authoritative compatibility evidence — directly, rather than
maintaining a second, duplicate knowledge store.

**What moved:**
- Removed: `.claude/agents/context-curator.md`, `validation/codecompass/`
  (whole directory), `dev-docs/clean-room/check_codecompass_pin.sh`,
  the `## CodeCompass` section and its generated marker block in
  `CLAUDE.md`, and the folder-structure diagram's CodeCompass-specific
  entries.
- **Not removed, reconsidered during PR reconciliation**:
  `dev-docs/clean-room/PINNED-REVISIONS.md`. Originally listed for
  removal alongside `check_codecompass_pin.sh` on the assumption it was
  CodeCompass-specific; by the time of reconciliation it had also
  accumulated a second, unrelated pin record (the `editor-surface`
  clean-room snapshot's external `ledgerkit-editor` research-clone
  citation, added by Plan 29's own later phases) plus two recovery-
  event notes, cited from 8 other retro/planning documents. The
  repository owner, presented with this during reconciliation, chose
  to keep the file intact rather than delete it or split it — it is
  general clean-room audit trail, not CodeCompass-dependent, despite
  its original removal listing.
  `vendor.toml`, `context-graph.db`, `.claude/skills/codecompass/`, and
  `.claude/commands/discovery.md` were already git-untracked
  (gitignored) local-only generated files, never part of Git history —
  removing them is a local filesystem action with zero history impact,
  not a change this PR's diff can show.
- Preserved, unchanged: `dev-docs/compat-register/` (53 real entries),
  this knowledge base, the clean-room methodology
  (`dev-docs/clean-room/`'s general-purpose scripts/templates — not
  CodeCompass-dependent), `compat-differential-tester`'s independent
  differential-testing practice against the pinned real `hledger`
  binary, and Ledgerkit's own 935-test `unittest` suite.
- Added: `.claude/skills/axiom-work/SKILL.md` (adapted to invoke the
  launcher via an explicit, quoted, repository-root-relative path — no
  `PATH` export required), the pinned `axiom_knowledge` library and its
  launcher at `dev-docs/tools/axiom_knowledge/` (with its own dedicated,
  gitignored Python 3.13 + PyYAML virtualenv, bootstrapped on first
  run — entirely separate from Ledgerkit's own zero-mandatory-dependency
  runtime), `knowledge/README.md` (register discovery marker),
  `knowledge/wiki/README.md` (four real claims explained, linking to
  their register entries, not duplicating them), and one genuinely
  independently reviewed scope manifest at
  `knowledge/scope-manifests/LK-COMPAT-PARSER-TAG-COMMODITY-001.yaml`.

**What was rejected:** keeping CodeCompass running alongside Axiom
during a transition period (explicitly ruled out by the authorising
decision — this must reduce operational complexity, not add a second
tool); adding `axiom-knowledge` to `pyproject.toml`'s
`[project.scripts]` (it is development tooling, not part of the
installed `ledgerkit` package, and `pyproject.toml` is out of scope for
this migration entirely); authoring a fifth scope manifest or a fifth
wiki claim beyond the four/one already specified (would duplicate
authoritative register content for no demonstrated need).

**Left open, not decided here** (for Ledgerkit's own repository owner):
whether to also remove the historical CodeCompass-adoption planning and
retro records from the active tree (`dev-docs/planning/core-redefinition/
04-,18-,22-,29-codecompass-*.md`, `dev-docs/retros/CODECOMPASS-*`,
`STAGE-C-PHASE-2*`, `STAGE-C-PHASE-5A*`) — this migration retains them
in place as permanent decision history, consistent with their own
Git-recoverable "historical only" classification; and whether to
confirm the `ROADMAP.md` "CodeCompass upgrade + clean-room documentation
reconstruction" row `[DONE]` — this migration only removed that row's
now-moot CodeCompass-re-pin follow-up clause, leaving the `[DONE]`
confirmation itself for the owner's own explicit decision, per the
standing "never infer completion" rule.

---

## 2026-11-14 — Addendum: the 2026-05-03 "Balance assignments deferred" entry below misdescribes current behaviour; corrected here, not edited in place

**Finding:** the 2026-05-03 entry ("Balance assignments deferred (not
validated in Milestone 2)") states the parser "stores `posting.amount =
None` and `posting.balance_assertion` as normal" for balance-assignment
elision syntax. This does not match as-built code. Actual behaviour,
confirmed during Plan 29 Phase 3's implementation-reconstruction
(journal-parsing topic) and Phase 5's `knowledge/DECISIONS.md`
reconciliation pass, `dev-docs/clean-room/compliance-log.md`: for a
**prefix**-commodity assertion (e.g. `= $100.00`), the parser raises a
clean `ParseError` — it does not gracefully defer and store `None`. For
a **suffix**-commodity or comma-decimal assertion (e.g.
`= 100,00 EUR`), it silently **corrupts** the data instead — the literal
`=` is absorbed into the commodity symbol, producing a wrong `Amount`
value with the assertion dropped, no error raised at all. Neither
outcome is "stored as-is with `amount=None`." See
`knowledge/EDGE_CASES.md` EC-022 for the corruption case in detail.

**Why this is an addendum, not an edit:** `knowledge/*.md` entries are
append-only per `CLAUDE.md`/`11-documentation-lifecycle.md` §11.2 — the
original entry's content is preserved below, unchanged, as a historical
record of what was believed true in 2026-05-03 (apparently describing an
intent or an earlier parser state that no longer holds, not re-verified
since).

**Follow-up:** fixing the underlying parser bug (EC-022) and then, once
fixed, writing an accurate replacement decision describing the actual
resulting behaviour is tracked in `ROADMAP.md`'s "Plan 29 bug-fix
backlog" row — not attempted here, since this entry is a documentation
correction only, not a code change.

---

## 2026-09-16 — Stage C Phase 2's query/report integration is internal-only this phase; no new public API surface

**Decision:** `reports.py`'s `accounts`/`balance`/`register`/`stats`
gain a **private**, leading-underscore keyword parameter
(`_query_ast: ledgerkit.query.QueryNode | None = None`) rather than a
new public `query_ast=` parameter. `cli.py`'s new `-q`/`--query` flag
parses text to a `QueryNode` via `ledgerkit.query.parse` and passes it
through this private parameter. `dev-docs/api-spec.md` is **not**
updated this phase — the private parameter is explicitly not part of the
documented, stable contract those four functions carry.

**Why:** per `18-stage-c-phase-2-codecompass-adoption-plan.md` §6.1's own
decision criteria — prefer the option with the smallest committed public
surface absent a concrete reason otherwise. No known caller needs
`QueryNode` at the public `reports.py` level today: `ledgerkit-editor`'s
confirmed usage (Stage B Phase 1 finding) is `Query`-only, and no other
external consumer of `reports.py` is known to exist. Adding a new public
parameter (or widening `query`'s existing type) now would commit to an
API shape before any real caller has demonstrated needing it — exactly
the "temporary second public query interface" risk the plan's own
amendment (2026-09-16) was written to avoid. A leading-underscore keyword
avoids both the Journal-copying/elision-resolution risk a CLI-side pre-
filtering approach would have introduced (filtering postings out of a
transaction *before* `resolve_elision` runs would corrupt elided-amount
inference, since elision needs the full, unfiltered posting set) and the
premature-public-surface risk of a fully public new parameter — it
reuses each report's existing per-posting loop exactly where the
existing `Query`-based `_posting_matches` check already sits.

**What was rejected:**
- **A new public `query_ast=` parameter** (the original plan draft's
  default) — rejected per the amendment's own finding 1; no demonstrated
  caller need yet.
- **Overloading `query`'s existing type** to `Query | QueryNode` — same
  objection; still a public signature change committed without a
  demonstrated need, and risks `isinstance`-dispatch bugs for the sake of
  avoiding a second parameter name that isn't otherwise a real problem at
  private-parameter scope.
- **CLI-side pre-filtering of the Journal/transaction list** before
  calling the unchanged public report functions — rejected specifically
  because it would filter postings out of a transaction before
  `resolve_elision(txn)` runs, corrupting elided-amount inference for any
  query that excludes some but not all of a transaction's postings; the
  in-loop private-parameter approach avoids this because filtering still
  happens per-posting, after elision resolution, exactly where the
  existing `Query` check already happens.

**Follow-up:** if a real public, library-level need for `QueryNode`-based
filtering at the `reports.py` level surfaces (e.g. `ledgerkit-editor`
adopting the new query engine directly, or another consumer), promoting
`_query_ast` to a documented public parameter — or resolving §6.1's
options A/B properly — is a natural, evidence-backed follow-on, not a
reason to revisit this decision speculatively now.

---

## 2026-09-13 — Pinned hledger reference binary confirmed and formally recorded as the compat-differential-tester target

**Decision:** `/home/cormac/.local/bin/hledger` (`hledger
1.52.4-g33fa849e7-20260910, linux-aarch64`, sha256
`c212db5f25daddf82f5767011ae73d3b7329c244db617e010fafe481cd07d747`) is
the pinned `hledger` executable `compat-differential-tester` runs
against, matching `09-compatibility-system.md` §9.1's `1.52.4` baseline
exactly. Confirmed to build from the same commit
(`33fa849e7ae841968bd21c427094c4fb4a4ec38d`, tag `1.52.4`) as the local
source clone at `/home/cormac/projects/hledger` that `hledger-researcher`
already used for the Stage C Phase 1 semantics brief — binary and source
are the same pinned build, not two independently-tracked versions.

**Why:** prior sessions repeatedly recorded "no pinned hledger binary
exists in this environment" as an open blocker (Stage A closeout,
`CONTEXT.md` across Stage B and Stage C Phase 1) — that was checked
directly with `which hledger`/`hledger --version` and found to be no
longer true (or possibly never re-checked after the binary was installed
separately from this project's own sessions). Recording the exact
version/commit/hash here, rather than just noting "a binary exists,"
matches `10-source-assisted-development.md` §10.5's requirement that the
executable used for differential testing be recorded specifically, never
"whatever `hledger` resolves to on PATH" without pinning which version
that was.

**What this unblocks, and what it doesn't:** `compat-differential-tester`
can now actually perform executable verification — moving register
entries from `status: proposed` to `status: verified` by running real
comparisons, which was previously impossible in this environment. **This
decision does not itself run any differential test or change any register
entry's status** — it only confirms and pins the reference binary; the
verification work is a separate, not-yet-started task.

**What was rejected:** none — this is a confirmation of existing
environment state, not a choice among alternatives.

---

## 2026-09-13 — Standing pre-authorisation for commit/push at logical intervals and phase end

**Decision:** added a "Commit & Push Cadence" section to `CLAUDE.md`
(between Retro Reports and Commit Message Format) that pre-authorises
Claude to commit and push **without asking each time**, on this project
specifically. Two distinct triggers, deliberately not conflated: (1)
**commit** at a *logical interval* — any coherent, self-contained,
internally-consistent unit of change (tests passing, docs synced per the
same-response Documentation Sync Rules) — which may be more granular than
a whole phase; (2) **push** at the end of each *successful phase* (the
same granularity `dev-docs/retros/` already uses) — exit criteria met,
tests passing, retro written. A failed or incomplete phase gets neither.
Force-pushes, history rewrites, and branch deletion are explicitly carved
out as still requiring a per-instance ask.

**Why:** the user directed it explicitly, updating the durable project
instructions rather than asking case-by-case — this is precisely the
"authorised in advance in durable instructions like CLAUDE.md files"
exception the top-level tool guidance names for skipping a normally-required
confirmation on a hard-to-reverse, others-visible action (a push). Tying
the push trigger to the existing phase/retro granularity (rather than
inventing a separate cadence) means no new concept for future sessions to
learn, and keeps "was this phase pushed" checkable by the same
`release-phase-auditor` DoD pass that already checks the retro exists —
both are now audit items 8 and 9 on that checklist.

**What was rejected:**
- **A single "commit and push together" trigger** — rejected; commits are
  useful at a finer grain than pushes (several small commits within one
  phase are better version-control hygiene than one giant commit), while
  pushing every commit individually would spam the remote with
  intermediate, possibly-inconsistent states mid-phase.
- **Push at Stage/Milestone `[DONE]` instead of per-phase** — rejected;
  that event is coarser and still explicitly user-confirmed
  (`CLAUDE.md`'s existing Changelog & Roadmap Rules), and holding pushes
  back that long would mean long-lived unpushed local work, the opposite
  of what "logical intervals" was asked for.
- **Extending the standing pre-authorisation to force-push/rebase/branch
  deletion too** — explicitly rejected; those remain governed by the
  existing "Executing actions with care" guidance regardless of this
  change, since they're a different risk class (rewriting shared history
  vs. adding to it).

---

## 2026-09-13 — Account-type semantics (Stage E) must extend the model additively, never retype `declared_accounts`

**Decision:** when Stage E implements account-type semantics (parsing the
`account` directive's `type:` tag, currently stripped/ignored in
`parser.py`), the parsed type must be stored in a **new** field —
e.g. `Journal.account_types: dict[str, AccountType]` or a richer
`Journal.account_declarations: list[AccountDeclaration]` — kept alongside
the existing `Journal.declared_accounts: list[str]`, never by changing
that field's element type to something richer than a plain string.

**Why:** `Journal.declared_accounts` is documented in `dev-docs/api-spec.md`
as `list[str]`, and is a **confirmed real runtime dependency** of
`ledgerkit-editor`'s `utils/journal_index.py` (verified by reading its
actual source — `dev-docs/planning/core-redefinition/
15-editor-compat-inventory.md`, extended by the Stage B Phase 2 model
review, `16-model-review.md` §16.3). Retyping it would silently break that
consumer and violate the frozen-v1-API-surface commitment
`06-core-architecture.md` §6.5 already makes. Every other Stage E/F
model extension reviewed in the same phase (costs, lots, virtual postings,
valuation) is achievable as a pure new-field addition with no existing
field needing to change shape — `declared_accounts` was the one place a
naive implementation might reach for changing an existing field instead,
so it's recorded explicitly rather than left to be discovered the hard way
when Stage E actually starts.

**What was rejected:** changing `declared_accounts` to carry richer
per-account data directly (e.g. `list[AccountDeclaration]` in place of
`list[str]`) — rejected because it's an avoidable breaking change to a
verified-live consumer, when an additive alternative exists at no real
cost.

---

## 2026-09-12 — Adopted a per-phase retro report process, modelled on the sibling codecompass project

**Decision:** added `dev-docs/retros/` (README + TEMPLATE) and a "Retro
Reports" section in `CLAUDE.md`: at the end of every **phase** (a discrete
unit of implementation work with its own `ROADMAP.md`-relevant scope —
sometimes a whole small Milestone/Stage, sometimes one of several phases
within a larger one, per the existing `Milestone 4 Phase 1`…`Phase 5`
precedent in `dev-docs/changelog/MILESTONE-4.md`), Claude authors
`dev-docs/retros/<STAGE-OR-MILESTONE>[-PHASE-K].md` in that same response,
using the template's fixed sections (where we are, goal, scope delivered
vs planned, what worked/didn't, lessons learnt, process-improvement
feedback, learnings filed, where we're going, time/cost). This is **not**
tied only to a Milestone/Stage reaching `[DONE]` — it fires at the same
per-phase cadence `release-phase-auditor` and `docs-reconstructor` already
use (`dev-docs/planning/core-redefinition/03-agent-led-development.md`
§3.4's fresh-session workflow). `release-phase-auditor` now checks the
retro exists and is substantive for that phase as part of its
Definition-of-Done audit; `roadmap-context-curator` authors retros at
phase-end and reads them during its existing learning-triage job.

**Why:** the sibling `codecompass` project (`/home/cormac/projects/
codecompass`) runs this exact convention per-phase
(`decisions/0050-phase-retros-and-per-phase-docs-drift-audit.md`,
`planning/retros/`), for two reasons that apply equally here: process
friction (unclear agent boundaries, a step that added nothing, a dropped
handoff) previously had nowhere to go except ad hoc mention in
conversation, and nothing accumulates evidence for later questions like
"is this agent roster still earning its keep" without dated records to
review in bulk. Ledgerkit already had the other half of codecompass's
ADR 0050 independently (a dual-mode `docs-reconstructor` doing per-phase
drift audits, and a `roadmap-context-curator`/`release-phase-auditor` pair
already operating per-phase) — the retro report itself was the one piece
missing, and it belongs at the same per-phase granularity those roles
already use, not a coarser one. (A first draft of this decision scoped
retros to Milestone/Stage completion only — corrected within the same
session, before anything was committed, once it was noticed that this
undershot the cadence the rest of the roster already runs at.)

**What was rejected:**
- **Folding retro content into `CONTEXT.md`** — rejected because
  `CONTEXT.md` is overwritten each session (`CLAUDE.md`'s Context File
  rule); retros need to accumulate as a running, reviewable narrative.
- **Scoping retros to Milestone/Stage completion only** — rejected (see
  above); it would fire far less often than `release-phase-auditor`'s own
  per-phase Definition-of-Done audits, leaving most phases' process
  friction uncaptured.
- **Retroactively writing retros for Milestones 0–4** — rejected as
  unnecessary busywork; their full detail, including their own internal
  phase breakdown, already lives in `dev-docs/changelog/MILESTONE-{0..4}.md`.
  The convention starts with the phase(s) that made up Stage A, the most
  recently completed work at adoption time (mirroring codecompass's own
  "not retroactive before the phase it was adopted in" precedent).
- **A new dedicated agent for this** — rejected; `roadmap-context-curator`
  already owns learning triage and `ROADMAP.md`/`CONTEXT.md` reconciliation
  at phase boundaries, so authoring the retro is the same concern at the
  same trigger point, not a new role.

**Follow-up:** Stage A's retro (`dev-docs/retros/STAGE-A.md`) was written
in this same response as a single file covering the whole stage — Stage A
had already completed by the time this process was adopted, so it wasn't
practical to reconstruct separate per-sub-phase retros after the fact.

---

## 2026-09-12 — Stage A compat-register migration scoped to a representative first wave, not full transcription

**Decision:** when closing out the rest of Stage A (agent-role files +
compatibility harness), the register migration described in
`dev-docs/planning/core-redefinition/09-compatibility-system.md` §9.5
("every In-Scope/Out-of-Scope row becomes an entry") was scoped down, on
the user's explicit choice among three offered options, to: directive
entries (11 + 1 newly identified divergence), validation-check entries
(8), and the genuinely-unsupported-feature entries (5) — 25 entries total.
The finer-grained rows (date formats, amount formats, comment forms,
account-name rules) were **not** migrated in this pass.

**Why:** a full mechanical migration would have been ~57 individual YAML
entries, each needing a real `implementation:`/`tests:` citation grepped
from the code — a large batch with real per-entry effort, not pure
transcription. Rather than either quietly doing a fraction of the literal
instruction or unilaterally expanding scope to all 57, the choice was put
to the user directly (three options: full migration, representative first
wave, harness-only). This is not a re-scoping of the underlying plan —
§9.5 already anticipated migration happening incrementally ("verified as
Stage A's compatibility-harness work runs through them"), so remaining
rows are still fully in scope, just not yet done.

**What was rejected:** doing all ~57 entries in this session (rejected by
the user for cost/thoroughness tradeoff reasons) and doing harness-
scaffolding-only with zero new entries (rejected in favour of getting real,
citable content into the register now).

**Follow-up:** the remaining In-Scope-table rows (Transactions, Account
Names, Amounts, Comments sections of `dev-docs/hledger-compatibility.md`)
are still unmigrated — this is tracked in `ROADMAP.md`'s Stage A row and
`CONTEXT.md`, not silently dropped.

## 2026-09-12 — Relicensed MIT → GPL-3.0-or-later

**Decision:** ledgerkit moves from the MIT License to GPL-3.0-or-later,
effective from the first release after this date. Already-published
releases (through `1.0.0`/`1.0.0.dev1`) remain MIT.

**Why:** hledger itself is GPL-3.0-or-later (confirmed from `license:`
fields in `hledger.cabal`/`hledger-lib.cabal`, not inferred from the
`LICENSE` file text alone). Matching it allows Ledgerkit development to use
hledger's documentation, source, and test suite directly as compatibility
evidence, with recorded provenance, instead of maintaining a self-imposed
clean-room separation. See
`dev-docs/planning/core-redefinition/02-licence-migration.md` and
`10-source-assisted-development.md` for the full reasoning, including the
important nuance that *reading* GPL source was never restricted by
licence mismatch — what actually changes is that Ledgerkit can now
lawfully host directly-translated hledger expression, should that ever
occur, which it could not under MIT.

**Known consequence, accepted deliberately:** `ledgerkit-editor` imports
`ledgerkit` in-process (not via subprocess) — confirmed by inspecting its
actual source (`ledgerkit.Query`, `ledgerkit.EditorDocument`,
`ledgerkit.parse_string_lenient`, `ledgerkit.{models,reports,checks,parser,
commodity_style}`, `ledgerkit.{load,journal_to_text,transaction_to_text}`
are all used directly, most substantially in `filter_popup.py` and
`query_match.py`) — so a GPL library embedded in-process inside an MIT
application is not a stable long-term combination. **`ledgerkit-editor`'s
own relicensing is an explicit separate decision, made in that
repository, on its own timeline — not bundled into this change.** Any
*other* third party embedding `ledgerkit` in-process faces the same
constraint going forward; this was weighed explicitly (see the licence
migration doc's options table) and accepted in favour of exactly matching
hledger's licence family, rather than choosing LGPL for library-friendliness.

**Rejected alternatives:** LGPL-3.0-or-later (library-friendly, but doesn't
literally match hledger's licence); restructuring `ledgerkit-editor` to a
subprocess boundary instead of relicensing it (disproportionate rewrite of
its editor-integration layer, which exists specifically for in-process
access); dual-licensing (ongoing administrative overhead not justified for
a single-maintainer project).

**Applies to:** `LICENSE`, `NOTICE`, `THIRD-PARTY-NOTICES.md`,
`pyproject.toml`, `README.md`, `CONTRIBUTING.md`, `dev-docs/versioning.md`,
`ledgerkit/__init__.py`, and (separately) the `ledgerkit-editor` repository.

**Addendum, 2026-09-12 (same day, CI-driven correction):** the initial
commit used a PEP 639 `license = "GPL-3.0-or-later"` SPDX string, verified
only locally, which broke CI's Python 3.8 job. Reverted to the classic
`license = {text = "GPL-3.0-or-later"}` form (kept alongside the `License ::`
classifier), which is exactly the pattern the prior MIT declaration used
successfully across the full 3.8–3.12 matrix. See
`knowledge/ANTIPATTERNS.md` — "PEP 639 `license` string-expression while
still supporting Python 3.8".

---

## 2026-04-15 — Parser silently accepts unbalanced transactions

**Decision:** `parse_string` does not validate that postings sum to zero. Unbalanced transactions are stored as-is and only rejected later by `checks.py`.

**Why:** The parser's job is to produce a structural model from text. Balance validation is a semantic check that belongs at the reports/checks layer, where the caller can decide whether to enforce it.

**Rejected alternative:** Raising `ParseError` in the parser when postings don't balance.

**Applies to:** `ledgerkit/parser.py`, `ledgerkit/checks.py`

---

## 2026-04-15 — Posting indentation is conventional, not required

**Decision:** The parser does not enforce 2-space or tab indentation on posting lines. Any non-header line inside an open transaction block is treated as a posting.

**Why:** hledger 1.52 documents indentation as conventional. Enforcing it would reject valid journals and contradict the compatibility spec.

**Rejected alternative:** Strict `line.startswith("  ") or line.startswith("\t")` gate (was the original implementation; removed).

**Applies to:** `ledgerkit/parser.py`, `dev-docs/hledger-compatibility.md`

---

## 2026-04-17 — Only `.journal` and `.ledger` file formats supported

**Decision:** `load_journal()` and the `include` directive only accept `.journal` and `.ledger` extensions. All other hledger format families (`.csv`, `.timeclock`, `.timedot`, `.rules`, `.prices`, `.ledger-json`) raise `ParseError`.

**Why:** The other formats require fundamentally different parsers. Supporting them is a future milestone, not v1.

**Rejected alternative:** Silently ignoring unsupported formats or accepting any extension.

**Applies to:** `ledgerkit/loader.py`, `dev-docs/hledger-compatibility.md`

---

## 2026-04-17 — File I/O extracted to `loader.py`; `parser.py` is pure text-only

**Decision:** `parse_file()` was removed from `parser.py`. All file reading, include resolution, and glob expansion live in `loader.py`. `parse_string()` is the only public entry point in `parser.py`.

**Why:** Separates concerns cleanly. The parser is a pure function (text → Journal); the loader handles I/O, paths, and multi-file merging. Easier to test each in isolation.

**Rejected alternative:** Keeping `parse_file()` in `parser.py` alongside `parse_string()`.

**Applies to:** `ledgerkit/parser.py`, `ledgerkit/loader.py`

---

## 2026-04-xx — `alias` directive is file-scoped at parse time

**Decision:** Aliases apply to account names within the file they are declared in, processing them at parse time. They are not propagated to including files.

**Why:** Matches hledger 1.52 semantics. Applying aliases globally would cause surprising account rewrites in unrelated included files.

**Rejected alternative:** Accumulating aliases across all included files and applying them in a post-processing pass.

**Applies to:** `ledgerkit/parser.py`, `dev-docs/hledger-compatibility.md`

---

## 2026-04-xx — `decimal-mark` directive only applies forward, not retroactively

**Decision:** A `decimal-mark` directive only affects amount parsing for postings that appear *after* it in the file. Postings before the directive use the previous decimal mark (default: period).

**Why:** This matches hledger's streaming-parse model. Retroactive application would require a two-pass parser.

**Rejected alternative:** Applying the decimal mark to all transactions in the file regardless of position.

**Applies to:** `ledgerkit/parser.py`

---

## 2026-04-27 — `assert amt is not None` over `self.assertIsNotNone()` for type narrowing

**Decision:** In tests, bare `assert x is not None` is used (not `self.assertIsNotNone(x)`) immediately after extracting a `Posting.amount` field.

**Why:** Pylance recognises bare `assert` as a type-narrowing guard and eliminates `reportOptionalMemberAccess` warnings. `self.assertIsNotNone()` does not narrow the type in Pylance's analysis.

**Rejected alternatives:** `cast()`, `# type: ignore`, `if x is None: self.fail(...)`.

**Applies to:** `tests/test_parser/test_parser.py`, `tests/test_directives/test_directives.py`

---

## 2026-04-27 — Minor version bump (0.2.0) for new milestone

**Decision:** Version bumped from `0.1.2` → `0.2.0` when starting Milestone 2.

**Why:** Minor version increments mark the start of a new milestone (new user-visible feature area). Patch versions are used for fixes and admin changes within a milestone.

**Rejected alternative:** Continuing to bump patch version (0.1.3, 0.1.4, …) indefinitely.

**Applies to:** `ledgerkit/__init__.py`, `pyproject.toml`

---

## 2026-04-27 — Test subdirectories require `__init__.py`

**Decision:** Every test subdirectory (`test_parser/`, `test_directives/`, etc.) has an explicit `__init__.py`.

**Why:** Python 3.13's `unittest discover` silently skips namespace-package subdirectories (those without `__init__.py`). Without the file the tests are simply not found, with no warning.

**Rejected alternative:** Using namespace packages (no `__init__.py`).

**Applies to:** `tests/` subdirectories

---

## 2026-05-03 — `assertions` added to `BASIC_CHECK_NAMES` (not `OTHER_CHECK_NAMES`)

**Decision:** The `assertions` check runs automatically (basic tier) on every CLI command, not as an opt-in named check.

**Why:** hledger treats balance assertions as automatic — they are enforced at journal-load time rather than requiring explicit invocation. Adding them to `OTHER_CHECK_NAMES` would mean users could silently ignore assertion failures unless they explicitly ran `check assertions`, which defeats the purpose.

**Rejected alternative:** `OTHER_CHECK_NAMES` placement, which would match the existing pattern for `payees`, `ordereddates`, etc.

**Applies to:** `ledgerkit/checks.py`, `dev-docs/hledger-compatibility.md`

---

## 2026-05-03 — Balance assignments deferred (not validated in Milestone 2)

**Decision:** The parser accepts `= AMOUNT` syntax with no preceding posting amount (balance assignment — where the assertion implies the posting amount). It stores `posting.amount = None` and `posting.balance_assertion` as normal, but `check_assertions` does not infer the elided amount from the assertion.

**Why:** Balance assignments are a distinct feature from balance assertions. Implementing them correctly requires inferring the posting amount (affecting `check_autobalanced`) and potentially the order of check evaluation. Scoped out to keep Milestone 2 focused.

**Rejected alternative:** Raising a `ParseError` when a balance assignment is encountered (too strict — valid hledger files should load without error even if the assignment isn't validated).

**Applies to:** `ledgerkit/parser.py`, `ledgerkit/checks.py`

---

## 2026-09-17 — Tag/date-override resolution as pure functions, not a `Posting.transaction` back-reference

**Decision:** `Posting.date_override`/`date2_override` resolve against their
owning `Transaction`'s dates via free functions, `tags.effective_date(txn,
posting)` and `tags.effective_date2(txn, posting)`, taking both objects as
arguments. No `Posting.transaction` back-reference field was added.

**Why:** Ledgerkit's existing model design has no back-references anywhere
(`Posting` doesn't point to its `Transaction`; `Journal` doesn't get
pointed to by anything it contains). Adding one back-reference for this
one feature would be an inconsistent one-off, would break `Posting`
equality/hashing (a cycle, or a field that would need `compare=False` and
`repr=False` special-casing), and isn't needed — every call site that has
a `Posting` also has the `Transaction` it came from (transactions are
always iterated as `(txn, posting)` pairs in `parser.py`, `checks.py`,
`reports.py`).

**Rejected alternative:** `Posting.transaction: Transaction` back-reference
field, proposed in `dev-docs/planning/core-redefinition/
20-tag-parsing-syntax-brief.md` §7 as an open question for the lead to
decide; rejected by the user via `AskUserQuestion` in favour of the
pure-function form.

**Applies to:** `ledgerkit/tags.py`, `ledgerkit/models.py`

---

## 2026-09-17 — New `ledgerkit/tags.py` module rather than adding to `parser.py`

**Decision:** Tag-extraction logic (`parse_tags`, `_parse_comment_line_tags`,
`_tag_name_before_colon`) and date-override resolution
(`effective_date`/`effective_date2`) live in a new `ledgerkit/tags.py`
module. `parser.py` imports and calls into it; it contains no
tag-extraction logic of its own beyond wiring the results onto model
fields at the point a comment is fully assembled.

**Why:** `parser.py` was already 1547+ lines, over the 300–500 line
module-size signal in `CLAUDE.md`. Adding a self-contained, independently
testable unit of logic (pure functions, no shared state with the parser's
state machine) as a new module avoids growing the already-oversized file
further, without requiring the user-approval-gated "split `parser.py`"
refactor that the size signal would otherwise call for.

**Rejected alternative:** Adding the functions directly to `parser.py` as
private helpers (would have pushed the file further over threshold for no
structural benefit, since the logic doesn't share state with the parser's
line-by-line state machine).

**Applies to:** `ledgerkit/tags.py`, `ledgerkit/parser.py`

---

## 2026-09-17 — `tags.parse_tags` is an adapted implementation, not directly translated material

**Decision:** `ledgerkit/tags.py`'s `parse_tags`/`_parse_comment_line_tags`
is recorded as an **adapted implementation** of hledger's tag-extraction
grammar (`commentlinetagsp`/`commenttagsanddatesp` in
`hledger-lib/Hledger/Read/Common.hs`), not directly translated material,
per the categories in `dev-docs/planning/core-redefinition/
10-source-assisted-development.md` §10.3.

**Why:** The Python implementation is an independent iterative
scan-and-split loop over a comment line, verified against hledger's
*observable* grammar (its manual, doctests, and `check-tags.test`) rather
than transcribed from the Haskell parser-combinator source. It does not
mirror `commentlinetagsp`'s recursive combinator structure, uses no
Haskell-specific idioms, and was written by reasoning about output
behaviour on test cases (e.g. the `Data.Text.split isSpace` vs Python
`str.split()` trailing-empty-token difference was reasoned through
explicitly, not copied). This determination was required by the brief
itself (`20-tag-parsing-syntax-brief.md`, "directly-translated-material
assessment"), which flagged the risk and asked the lead to make and record
the call rather than leaving it implicit.

**Rejected alternative:** Recording it as directly translated material
(would require a `THIRD-PARTY-NOTICES.md` entry and `directly_translated:
true` in the relevant compat-register entries) — rejected because the
implementation shape genuinely differs, per the reasoning above.

**Applies to:** `ledgerkit/tags.py`, `dev-docs/compat-register/
LK-COMPAT-PARSER-TAG-001.yaml`

---

## 2026-09-17 — `depth:` modelled as a `DepthSpec` report option, never a `QueryNode`

**Decision:** `ledgerkit.query.ast.Depth` (Stage C Phase 1's pure boolean
exclusion predicate) is removed from the selection-predicate AST
entirely. `depth:N`/`depth:REGEX=N` in a `-q` query string produce a
`ledgerkit.query.depth.DepthSpec` on `QueryPlan.depth` instead — a
report-display clipping/aggregation option consumed by `reports.py`, not
something `ledgerkit.query.eval.matches_posting`/`matches_transaction`
ever sees.

**Why:** a full trace of every hledger command that consumes a `Query`
(`MultiBalanceReport.hs`, `PostingsReport.hs`, `EntriesReport.hs`,
`Accounts.hs`, `AccountTransactionsReport.hs`) found every one strips
`Depth`/`DepthAcct` out of the query used to select postings *before*
selection happens, and re-derives a `DepthSpec` purely for display
truncation/aggregation. `depth:` is never a real selection predicate in
any hledger command's actual behaviour, despite the `Depth` constructor's
own `matchesAccount` function existing and being real — Phase 1 mistook
"this function exists and is unit-tested" for "this function is what a
user's `depth:` query actually does." See `dev-docs/planning/
core-redefinition/21-stage-c-phase-5-depth-and-verification-plan.md` §1.3
for the full source citations and live-binary confirmation.

**Rejected alternative:** keeping `Depth` as the string-grammar's
`depth:` handler and accepting the divergence as `intentional_divergence`
(the Phase 2-4 status quo) — rejected because a real fix was available
and the divergence provided no offsetting value; nothing depended on the
old exclusion behaviour (shipped only days earlier, no external users).

**Applies to:** `ledgerkit/query/ast.py`, `ledgerkit/query/parser.py`,
`ledgerkit/query/eval.py`, `ledgerkit/query/depth.py`, `ledgerkit/reports.py`

---

## 2026-09-17 — `Query.depth`/`ReportSection.depth` stay flat-only; the richer `DepthSpec` is not retrofitted onto them

**Decision:** the pre-existing public `models.Query.depth: int | None`
and `models.ReportSection.depth: int | None` fields are **not** retyped
to `DepthSpec`. The richer custom-`REGEX=N`/multi-term form is reachable
only via the `-q` CLI string grammar and `ledgerkit.query.depth`
directly, not through the older Python-API `Query`/`ReportSection`
dataclasses.

**Why:** retyping a currently-shipped public field is a breaking change
to existing callers for no demonstrated need — nothing in this phase's
scope required `Query.depth` to grow regex support, and the two
mechanisms (legacy flat `Query.depth`, newer `-q`-driven `DepthSpec`) can
coexist: `reports._effective_depth_spec` already reconciles them (prefers
`_query_depth` when supplied and non-empty, else wraps `query.depth` as
`DepthSpec(flat=query.depth)`).

**Rejected alternative:** retyping `Query.depth`/`ReportSection.depth`
to `DepthSpec` directly, unifying the two representations — rejected as
unnecessary API churn; can be revisited if a real need for regex-depth
via the Python `Query` API surfaces.

**Applies to:** `ledgerkit/models.py`, `ledgerkit/reports.py`

---

## 2026-09-17 — Old exclusion-predicate `Depth` kept as `MaxAccountLevel`, Python-API-only, no `-q` string syntax

**Decision:** the removed `ast.Depth` node is not deleted outright — it's
renamed to `MaxAccountLevel` and kept as a disclosed, Ledgerkit-native
boolean predicate, reachable only by constructing the `QueryNode` object
directly in Python. `ledgerkit.query.parser.parse()` never produces one —
there is no `-q` string spelling for it at all, `depth:` included.

**Why:** the underlying predicate ("is this posting at or shallower than
depth N") is a real, independently useful primitive with no other
spelling in the AST, and deleting working, tested code purely because its
name collided with hledger's own token would be needlessly destructive.
But keeping it reachable under the literal `depth:` string — even as a
documented divergence — was rejected: reusing hledger's own exact token
for different semantics is a durable trap for anyone who reasonably
assumes `depth:` means what it means everywhere else, and fails the
register schema's own `extension_requires_explicit_syntax` bar
structurally (an extension must be reachable only via syntax that
doesn't collide with upstream).

**Rejected alternatives:** (a) delete `Depth` entirely — rejected, see
above; (b) give it a new non-colliding string token (e.g. `levelmax:N`)
reachable from `-q` — rejected as unnecessary complexity for a primitive
that, so far, has no demonstrated Python-API caller at all; can be
revisited if one appears.

**Applies to:** `ledgerkit/query/ast.py`, `ledgerkit/query/eval.py`

---

## 2026-09-17 — No standalone `--depth`/`-N` CLI flag this phase

**Decision:** Stage C Phase 5 fixes `-q "depth:N"`'s semantics but does
not add a standalone `--depth`/`-N` CLI flag independent of `-q` (which
hledger itself treats as equivalent: `depth:2` ≡ `--depth=2` ≡ `-2`).

**Why:** the phase's approved scope was correcting `depth:`'s semantics,
not expanding CLI surface area; `-q "depth:N"` already gives full access
to the corrected behaviour (general and custom-regex forms alike) without
a new flag. Keeps this phase's diff focused on the actual defect.

**Rejected alternative:** adding `--depth`/`-N` in the same phase —
deferred as a named, explicitly-scoped follow-on instead
(`21-stage-c-phase-5-depth-and-verification-plan.md` §9, gate G-DEPTH-4).

**Applies to:** `ledgerkit/cli.py`

---

## 2026-09-17 — `stats`'s depth-exclusion quirk replicated exactly, not treated as a divergence

**Decision:** `reports.stats()`'s `account_count`/`account_depth` fields
use `ledgerkit.query.depth.account_excluded_by_depth` — a genuine
EXCLUSION rule — rather than `clip_account_name` (the clipping rule every
other depth-aware report function here uses).

**Why:** hledger's own `Ledger.hs:ledgerFromJournal`, which `stats`
alone (of the commands Ledgerkit tracks) builds its account list from,
has a doc-comment stating plainly: "If the query includes a depth limit,
the ledger's journal will be depth limited [excluded], but the ledger's
account tree will not [clipped]." This is a real, narrow, source-
confirmed exception specific to `stats` — verified live against the
pinned 1.52.4 binary on two independent scenarios (a single custom-regex
depth, and a mixed custom+general combination), both reproducing
hledger's exact `Accounts: N (depth D)` output. Choosing NOT to replicate
this quirk (i.e. clipping `stats`' counts too, for internal Ledgerkit
consistency) was considered and rejected: the whole point of this phase
was matching hledger's actual observable behaviour, and this is
observable, real, and now verified — treating it as "too weird to bother
matching" would have been arbitrary.

**Rejected alternative:** clipping `stats`' account_count/account_depth
like every other depth-aware function, for internal consistency across
Ledgerkit's own reports — rejected in favour of hledger-accuracy, given
the exception is real and now confirmed, not speculative.

**Applies to:** `ledgerkit/query/depth.py`, `ledgerkit/reports.py`

---

## 2026-09-25 — `tag:` matches hledger's complete four-source effective-tag semantics (Option A), not a disclosed own-tags-only subset (Option B)

**Decision:** Stage C Phase 6's `tag:NAME[=REGEX]` implements hledger's
full, verified effective-tag semantics: a posting's own literal comment
tags, its transaction's own tags, its account's declared-and-inherited
tags (walking every ancestor, not just the exact declared account), and
its main amount's commodity's declared tags — unioned with **no
shadowing/exclusion logic**, per `23-tag-query-matching-design.md` §2.7's
executable finding that hledger's manual "posting tags override account
tags override commodity tags" wording does not mean exclusion for
query-matching: same-named, differently-valued tags from every source
remain simultaneously, independently matchable. This required building a
genuinely new commodity-tag substrate (`Journal.declared_commodity_tags`,
mirroring `declared_account_tags`'s shape; `commodity` directive comment
capture in `parser.py`, mirroring the existing `account`-directive
tag-capture code path) alongside the account-inheritance computation.

**Why:** Option B (own-tags-only, no account inheritance, no commodity
propagation) would have shipped faster but left a real, disclosed gap
covering **two** of the four sources real hledger journals commonly use
— materially bigger than a single-source gap, with no evidence either
missing source was individually more tractable to defer. The commodity-
tag substrate work is structurally a close parallel to Phase 4's own
already-successful `account`-directive tag-capture work (same shape:
capture same-line + follow-on comment tags, store in a
`dict[str, list[tuple[str, str]]]`), not novel risk. See design §9.1's
own recommendation, unchanged in direction from its original framing.

**Rejected alternative:** Option B — a disclosed Ledgerkit-native subset
(own tags only), mirroring the `MaxAccountLevel` precedent. Rejected
because the resulting gap (two missing sources, not one) was judged too
large relative to the marginal implementation cost of doing it properly,
and the commodity substrate work was not genuinely separable risk.

**Applies to:** `ledgerkit/models.py`, `ledgerkit/parser.py`,
`ledgerkit/tags.py`, `ledgerkit/query/ast.py`, `ledgerkit/query/eval.py`

---

## 2026-09-25 — Evaluator API shape: `journal: Journal | None = None`, not a context object or pre-materialised storage

**Decision:** `matches_transaction`/`matches_posting` (`ledgerkit/query/
eval.py`) each gained one new parameter, `journal: Journal | None = None`
— a real default, so every existing caller that never constructs a `Tag`
node keeps compiling and running unchanged. A `Tag` node evaluated with
`journal=None` raises `ValueError` (not `TypeError` — deliberately
distinguishing "caller's fault, journal context was available and should
have been passed" from a genuine internal correctness bug), never
silently narrowing to own-tags-only.

**Why:** all four existing call sites (`reports.py`'s
`balance`/`register`/`accounts`/`stats`, `cli.py`'s `print`) already had
`journal` in their own enclosing scope, so a plain optional parameter is
the least invasive of the three candidates design §9.1 raised (a
`journal` parameter; a bundling context object; pre-materialised
effective-tag storage computed before evaluation runs). A context object
would have been justified only if more cross-cutting evaluator needs were
anticipated beyond this one; none are. Pre-materialising into new storage
was considered (it would avoid touching `matches_transaction`/
`matches_posting`'s signatures at all) but rejected as needless indirection
for a computation (`ledgerkit.tags._effective_tags`) that is already cheap
and pure — there is no performance or architectural reason to precompute
and cache it separately.

**Rejected alternatives:** a context-object parameter (deferred — no
second cross-cutting need exists yet to justify the extra abstraction);
pre-materialised effective-tag storage computed once before query
evaluation (rejected — needless indirection over an already-cheap pure
computation, and would have broken the on-demand-computation style
`ledgerkit/tags.py` already established for `effective_date`/
`effective_date2`).

**Applies to:** `ledgerkit/query/eval.py`, `ledgerkit/reports.py`,
`ledgerkit/cli.py`

---

## 2026-09-25 — `accounts -q "tag:X"` replicates hledger's narrower visibility, not uniform matching

**Decision:** `ledgerkit.reports.accounts` dispatches `Tag` nodes through
a private `ledgerkit.query.eval._matches_posting_for_accounts` wrapper
instead of the ordinary `matches_posting` — using
`ledgerkit.tags._accounts_effective_tags` (transaction-own +
account-inherited tags only, excluding posting-own and
commodity-propagated tags) rather than the full four-source
`_effective_tags` every other command uses. Every other `QueryNode` type
behaves identically either way; `balance`/`register`/`print`/`stats` are
completely unaffected by this wrapper's existence.

**Why:** design §2.5/§9.2 found this is a real, source-confirmed hledger
quirk (`journalPostingsKeepAccountTagsOnly` composed with
`postingAllTags`'s unconditional `++ ttags`), now four-way executable-
confirmed, and narrow to implement — one command, one matching-mode
substitution, no `DepthSpec`-style side-channel needed (unlike `depth:`'s
own Phase 5 redesign). The design's original recommendation favoured
uniform matching for internal consistency; that recommendation was
explicitly reconsidered and reversed before implementation planning,
on the grounds that "avoid a second special case" is not, by itself, a
strong enough reason to choose a disclosed, easily-avoidable divergence
from real hledger behaviour over a small, well-understood amount of extra
matching logic that directly reuses machinery (`_inherited_account_tags`)
the full computation already needs.

**Rejected alternative:** uniform matching — `accounts` using the same
`_effective_tags` as every other command, disclosed as an
`intentional_divergence`. Rejected once the design's own re-assessment
found the divergence avoidable at low, well-understood cost.

**Applies to:** `ledgerkit/reports.py`, `ledgerkit/query/eval.py`,
`ledgerkit/tags.py`

---

## 2026-09-25 — `effective_tags` implemented as private `_effective_tags` (small judgment call resolving a naming inconsistency between design and plan)

**Decision:** the fourth new `ledgerkit/tags.py` helper is named
`_effective_tags` (leading underscore), not the unprefixed `effective_tags`
that both `23-tag-query-matching-design.md` §9.3's own illustrative naming
and `24-tag-query-matching-implementation-plan.md`'s file-by-file section
literally wrote.

**Why:** design §9.3's own resolution text is explicit and unambiguous —
"keep **all** new inheritance/commodity helpers **private** initially
(leading-underscore...)" — and separately names `effective_tags` itself
as one of the three helpers that resolution covers. The implementation
plan's file-by-file section lists four functions under a header reading
"All three new helpers **private**," with three of the four
(`_inherited_account_tags`, `_commodity_tags`, `_accounts_effective_tags`)
already spelled with a leading underscore and the fourth
(`effective_tags`) spelled without one — read most plausibly as the
plan simply carrying forward the design's own illustrative (pre-decision)
spelling for that one name rather than a deliberate reversal of §9.3's
express "all new helpers" resolution, since the plan states no rationale
for singling out exactly this one helper as the sole public exception,
and doing so would contradict the plan's own stated Unauthorised-Change-
Rule discipline against adding undisclosed public API surface. Treated
as the smallest reasonable resolution of a naming inconsistency between
two already-approved documents, not a new design decision — flagged in
the Stage C Phase 6 implementation retro per this project's standing
ambiguity-handling instruction.

**Applies to:** `ledgerkit/tags.py`, `ledgerkit/query/eval.py`

## 2026-09-25 — Empty-regex-pattern rejection is a breaking change, not backward-compatible, made pre-1.0

**Decision:** `ledgerkit.query.regex.validate_hledger_regex("")`/
`compile_hledger_regex("")` now raise `UnsupportedRegexConstructError`
instead of validating/compiling successfully. Documented explicitly as
an **intentional, behaviourally breaking compatibility/correctness
correction** made while Ledgerkit is still at `1.0.0.dev1` (pre-`1.0.0`),
not as "no public API change" or "backward-compatible" — both framings
were used in an earlier draft of the design document and corrected on
review before implementation (`dev-docs/planning/core-redefinition/
26-query-regex-empty-pattern-design.md`).

**Why:** real hledger 1.52.4 rejects an empty regex pattern at parse
time for every prefix that accepts one (`acct:`, `desc:`, `tag:`'s
name/value halves, `depth:`'s REGEX half); Ledgerkit previously accepted
an empty pattern as "matches anything, including empty" — a real,
independently-verified divergence (`LK-MISMATCH-QUERY-TAG-EMPTYVALUE-
001`). The function signatures and `UnsupportedRegexConstructError`
itself are genuinely unchanged (so this is not a protected-surface
change under the Unauthorised Change Rule's signature-based definition),
but the documented *accepted-input behaviour* of two public functions
is changing — a call that used to succeed now raises. Calling that "no
API change" would be inaccurate; calling it "backward-compatible" would
be actively misleading, since existing code passing `""` intentionally
will now get an error where it previously got a match-everything
pattern. No version bump was made for this change — `dev-docs/
versioning.md`'s new "Breaking changes during the `1.0.0.dev1`
pre-release" section explains why: no stable `1.0.0` contract has
shipped yet for a MAJOR bump to signal against; the eventual `1.0.0`
release absorbs every pre-release breaking correction into one settled
contract. The rejection is scoped narrowly — only the literal empty
pattern **string** is rejected, not any pattern whose semantics merely
admit an empty match (`.*`/`a*`/`^$`/`()` all remain accepted) — a
broader "semantically admits empty" check was considered and explicitly
rejected as wrong, since real hledger accepts all four of those.

**Rejected alternative:** describing this as backward-compatible because
no released version ever depended on the old behaviour. Rejected because
"nothing has shipped yet" is not the same claim as "this doesn't change
documented behaviour" — the two are orthogonal, and conflating them
would set a bad precedent for how future pre-1.0 breaking changes get
described in `api-spec.md`/`CHANGELOG.md`.

**Applies to:** `ledgerkit/query/regex.py`, `dev-docs/api-spec.md`,
`dev-docs/versioning.md`

## 2026-09-25 — Compatibility-register mismatch resolution: rename-and-link, never an in-place `kind:` flip

**Decision:** resolving a `kind: unexplained_mismatch` compat-register
entry (once a fix lands and is independently verified) creates a **new**
entry under the settled `kind`/`KIND`-prefixed id it resolved into,
rather than editing the mismatch entry's own `kind:` field in place. The
original mismatch entry is retained untouched (never deleted or
overwritten) with a new `resolved_into`/`resolved_date` pair added, and
cross-linked from the new entry's `resolves:` field. Schema and process
documented generally in `dev-docs/compat-register/schema.md`'s
"Resolution lifecycle" section and `09-compatibility-system.md` §9.7 —
not specific to any one entry.

**Why:** the register's own filename/id convention
(`LK-<KIND>-<AREA>-<NNN>`, `KIND` tracking the `kind:` field directly,
`09-compatibility-system.md` §9.3) means a `MISMATCH`-prefixed id
classified `compatible` (or any other settled state) would contradict
itself — the id claims "still open," the field claims "resolved." An
earlier draft of the Stage C Phase 7 design proposed exactly this
in-place flip; caught and corrected on review before implementation.
Retaining the original entry (rather than deleting it) preserves the
historical record of what was actually observed, when, and by whom —
useful evidence if the same area ever regresses, and consistent with
this project's general "never rewrite history, only add" discipline
(already applied to retros).

**Also corrected in the same pass**: `implementation`/`tests` may be
empty for `kind: unexplained_mismatch` entries too (previously the
schema said "only for `kind: unsupported`," which didn't reflect that a
fresh mismatch, by definition, has no fix yet to cite). Never fabricate
a reference to satisfy the schema — an honest empty list is correct.

**Applies to:** `dev-docs/compat-register/schema.md`,
`dev-docs/compat-register/UNEXPLAINED.md`,
`dev-docs/planning/core-redefinition/09-compatibility-system.md`

## 2026-09-26 — `Query`-as-compatibility-shim convergence (Stage C Phase 8): Option A, and the corrected blast-radius conclusion

**Decision:** `ledgerkit.models.Query`'s `account`/`not_account`/`payee`
fields now route through `compile_hledger_regex` exactly like `acct:`/
`desc:` (Option A — full `HledgerRegex` convergence), rather than keeping
the old permissive, Python-native `_matches_pattern`/`_posting_matches`
heuristic (Option B). Full detail and the two-round review that produced
it: `dev-docs/planning/core-redefinition/
27-query-shim-convergence-design.md`.

**Why:** `07-query-regex.md` §7.2 (written at Core-redefinition planning
time) already specified this exact end state — "`Query` becomes a
compatibility constructor that compiles to a `QueryAST`... no report
function embeds its own filtering logic." Option B would have left two
permanently-different regex dialects live depending on which entry point
a caller used for what is supposed to be the same underlying concept
(matching an account name) — the exact architectural debt this phase
existed to remove. No known **external** consumer is affected
(`ledgerkit-editor` never reaches `reports.py`'s matching code at all —
it reimplements its own predicate independently, confirmed by
`15-editor-compat-inventory.md`).

**Blast-radius conclusion, corrected mid-design (recorded here since it
is the kind of finding future passes should not have to re-derive):**
the original draft claimed an "empty"/effectively-zero blast radius,
based only on grepping direct `Query(...)` test construction. That
undersold it. The accurate conclusion: no *external* consumer is
affected, but three *internal* Ledgerkit paths needed explicit migration
handling, each found only by building a complete inventory of every
`Query`-accepting function rather than trusting a "no test constructs a
bad pattern" grep: (1) `Journal.balance`/`.register`'s deprecated
`accounts=[...]` shim, which synthesized `Query.account` via `(?:...)`
non-capturing-group alternation internally — an `HledgerRegex`-excluded
construct nobody wrote directly in a test, produced by the wrapper's own
code; (2) `balance_from_spec`'s and `ReportSection`'s separate inline
`_matches_pattern` reliance; (3) `stats`'s pre-existing `account`/
`not_account`-ignored gap, closed as an intentional side effect of
convergence rather than separately-scoped feature work.

**The deprecated `accounts=[...]` shim's `Or`-based fix, all three cases
explicit:** `len(accounts) == 0` stays "no filter" (query/`_query_ast`
both left unset — **not** routed through `Or(())`, which is `any(())` =
`False`, i.e. matches nothing, the exact opposite of "no filter"; this
exact bug was introduced by an intermediate draft's own fix and caught
on the design's own second review round before any code was written).
`len(accounts) == 1` is unchanged: `Query(account=accounts[0])`, a raw
regex passthrough, now `HledgerRegex`-validated like any other
`Query.account` value. `len(accounts) >= 2` builds
`Or(tuple(Acct(_validated("account", re.escape(a))) for a in accounts))`
directly via the private `_query_ast` parameter, bypassing `Query`
entirely — simpler and more obviously correct than re-deriving a
`(?:...)`-free string-joining scheme, and each `re.escape`d literal is
still explicitly validated via `_validated` even though `re.escape`
output is expected to always be `HledgerRegex`-safe (the standing
"never construct an AST node from unvalidated text, even when reasoned
safe elsewhere" invariant this phase establishes project-wide).

**Module placement:** the translator (`_query_to_ast`/`_validated`/
`_exclusive_end`) lives in a new module, `ledgerkit/query/compat.py`,
not `ledgerkit/models.py`. `ledgerkit/query/eval.py` already imports
`from ledgerkit.models import Journal, Posting, Transaction` — a
top-level import the other direction (`models.py` importing
`query/compat.py`'s dependencies) would be genuinely circular.
`compat.py` avoids even a runtime import of `ledgerkit.models.Query`
(it only does attribute access, so a `TYPE_CHECKING`-guarded import
suffices for the type hint) — this sidesteps the circularity question
entirely rather than merely reasoning it away. `models.py`/`reports.py`
reach `compat.py` via a lazy, in-function import, mirroring the existing
pattern `models.py` already used to reach `reports.py` itself.

**`balance_from_spec`'s outer query converges too** (not left on
`_matches_pattern`, as an intermediate draft had it): `query.account`/
`.not_account`/`.payee`/dates are translated once via `_query_to_ast`
and evaluated per-posting via `matches_posting` — the same path
`balance`/`register`/`accounts`/`stats` use. `ReportSection.accounts`/
`.exclude` is the **one** remaining deliberately separate construct
(its own OR-across-`accounts`/exclude-across-`exclude` combination
logic has no `Query` equivalent) — `_matches_pattern` is retained, not
retired, but its *implementation* is refactored to route through
`compile_hledger_regex`/`.search()` instead of the old ad hoc
metacharacter-sniffing heuristic, so it shares the same dialect as
everything else. Full `ReportSpec`/`ReportSection` AST convergence
(rebuilding its own combination logic as `QueryNode`/`Or`/`Not` terms)
is a named non-goal — a distinct, larger, not-yet-scoped item.

**Implementer judgment calls made during this phase, not fully
specified by the design (recorded per this project's ambiguity-handling
convention):**
- `_posting_matches` was **deleted outright**, not merely left unused.
  The design's own required test only asks for "zero remaining
  importers," which a dead-but-present function would also satisfy —
  but CLAUDE.md's general dead-code-removal instruction (given
  explicitly for `_REGEX_META` in the same design) generalises cleanly
  to this case too: a fully unreferenced private helper is dead code,
  not a preserved API surface, and this project's convention is to
  remove it rather than let it accumulate.
- `_matches_pattern`'s refactored implementation raises
  `UnsupportedRegexConstructError`/`re.error` directly from
  `compile_hledger_regex`, **not** wrapped in `QueryParseError` via
  `_validated`. The design's exception-type decision (§5.1a/§12 item 4)
  is scoped explicitly to "a `Query`/deprecated-shim field's invalid
  regex" — `ReportSection.accounts`/`.exclude` are a different public
  surface with no `Query` equivalent, so extending that same wrapping
  to them was judged an unforced scope extension, not a requirement.

**Applies to:** `ledgerkit/query/compat.py` (new), `ledgerkit/models.py`,
`ledgerkit/reports.py`, `dev-docs/api-spec.md`,
`dev-docs/architecture.md`, `dev-docs/hledger-compatibility.md`,
`dev-docs/compat-register/LK-COMPAT-QUERY-SHIM-001.yaml`

---

## 2026-09-26 — An independently-verified compat-register entry can still overclaim; verification checks the claims tested, not every claim written

**Decision:** no code or process change — this is a recorded process
lesson from Stage C Phase 8. `LK-COMPAT-QUERY-SHIM-001` reached
`status: verified` (a genuinely separate `compat-differential-tester`
dispatch, real fixture, real commands) with one sentence in its `reason:`
field still overclaiming: "public behaviour is preserved for every input
the wrapper could previously accept without raising." The first
verification dispatch never specifically tested a single-account,
Python-only-regex value (`accounts=[r"\d+"]`) against the deprecated
`Journal.balance`/`.register(accounts=[...])` wrapper — it verified the
zero/one/many cases and the multi-account literal-OR behaviour, all of
which held, but the broader "every input" claim was never itself an
individual test target. A later review caught the mismatch between what
was written and what was actually true; a second, targeted independent
re-verification confirmed the corrected, narrower claim and closed a
real gap in test coverage the first pass had also missed
(`test_balance`/`test_register_one_account_excluded_construct_now_raises`).

**Why this matters:** `status: verified` certifies that the claims a
dispatch actually tested are true, not that every sentence in the
entry's prose is true — a broad summary sentence ("preserved for every
input") is itself a claim that needs its own explicit test, not an
inference from several narrower passing tests. The gap here was not a
failure of independence (the dispatch was genuinely separate and did
real work) — it was a gap in what the dispatch's own brief asked it to
check.

**Implication:** when writing a compat-register entry's `reason:` field,
avoid unfalsified summary claims ("preserved for every X") unless a
specific test/differential run actually targets that exact claim: prefer
naming the specific cases verified (e.g. "zero accounts: no filter;
ordinary single account: unchanged; two-or-more accounts: OR-matching")
over a single broad sentence that sounds like it covers more ground than
was actually tested. When dispatching `compat-differential-tester` for
verification, enumerate the exact claims to check rather than a general
"confirm this entry is accurate" brief — a broad brief is more likely to
under-specify the input space a broad written claim implies.

**Applies to:** `dev-docs/compat-register/schema.md` (the `reason:`
field's own guidance), `09-compatibility-system.md` §9.6 (verification-
dispatch brief-writing practice)

---

## 2026-09-27 — `PythonRegex` extension syntax: deferred, not implemented or dropped, as part of Stage C closeout

**Decision:** `PythonRegex` (the full-power Python `re` escape hatch
planned in `dev-docs/planning/core-redefinition/07-query-regex.md`
§7.3/§7.4, alongside the canonical `HledgerRegex` dialect) remains
**deferred** — not implemented as part of Stage C, and not dropped from
the roadmap either. This resolves the item explicitly, closing an
ambiguous "someday" backlog line into a recorded, reasoned disposition.

**Why:** direct review of `07-query-regex.md` §7.4 found the feature was
never fully specified to begin with — its own text says the invocation
syntax ("exact syntax decided at Stage C implementation... not fixed
here") was deliberately left open at planning time, pending a real
implementation need. Confirmed by grep: no code anywhere in `ledgerkit/`
implements it (`ledgerkit/query/__init__.py`/`regex.py`'s own module
docstrings both describe it as "Stage C follow-on work," unchanged since
Stage C Phase 1); no test references it; no compat-register entry exists
for it beyond the single `LK-EXT-QUERY-001.yaml` under `dev-docs/
compat-register/examples/`, itself explicitly marked "ILLUSTRATIVE...
not yet implemented," drafted only to prove the schema shape during
Core-redefinition planning, not a live register entry; and no known
consumer (`ledgerkit-editor` per `15-editor-compat-inventory.md`, or any
other) has ever asked for full Python-regex query power. The canonical
`HledgerRegex` path is now a mature, independently-verified, stable
subsystem (Stage C Phases 1-8) — `PythonRegex` is an optional Ledgerkit-
only extension layered *on top of* that stable foundation, not a
prerequisite for it, and per `07-query-regex.md`'s own architecture
(§7.2/§7.3), it was always meant to arrive after the compatible core was
solid, not alongside it.

**What was rejected:**
- **Implementing it now, to "finish" Stage C's query-language work
  completely** — rejected: there is no concrete present consumer need,
  the invocation syntax was never decided (implementing it now would
  mean inventing that syntax under time pressure to close out a Stage,
  not in response to a real requirement), and speculative feature work
  is explicitly the kind of scope this project's own process (Phase 6/7/
  8's design-approval gates) exists to avoid.
- **Dropping it from the roadmap entirely** — rejected: it remains a
  legitimate, already-designed extension point (`07-query-regex.md`
  §7.3's own architecture diagram already reserves the shape for it,
  and `LK-EXT-QUERY-001`'s illustrative entry already shows how it would
  be classified in the compat-register once built) — there is no reason
  to discard a sound, low-cost-to-defer design just because it isn't
  needed yet.

**Follow-up:** if a real consumer need for full Python-regex query power
surfaces (e.g. a `ledgerkit-editor` filter feature, or a direct user
request), scoping and implementing `PythonRegex` — including finally
deciding its invocation syntax (`pyre:` prefix vs. a `Query(...,
regex_dialect=...)` keyword vs. something else, per §7.4's own open
candidates) — is a natural, evidence-backed Stage C-or-later follow-on
phase, following this project's standard design → approval → implement
→ verify process, not a reason to have blocked Stage C's own closeout.

**Applies to:** `dev-docs/planning/core-redefinition/07-query-regex.md`,
`ledgerkit/query/regex.py`, `ROADMAP.md`'s Stage C row

---

## 2026-09-27 — Empty-alternation-branch detection: a dedicated scanning function, not an extension of `_EXCLUDED_CONSTRUCT`'s single regex

**Decision:** `ledgerkit.query.regex._has_empty_alternation_branch`
(Stage C Phase 9, resolves `LK-MISMATCH-QUERY-REGEX-EMPTYALT-001`) is a
new, separate, hand-written linear scan function — not a new named
alternative folded into `_EXCLUDED_CONSTRUCT`'s existing single compiled
`re.compile()` pattern, and `_EXCLUDED_CONSTRUCT`'s own regex/branches
were left completely untouched.

**Why:** the detection rule (`knowledge/DOMAIN_RULES.md`'s "empty
alternation branch" entry) requires telling a real, unescaped `|`/`(`/
`)` apart from an escaped `\|`/`\(`/`\)` — which means knowing whether
the character immediately before a given position is preceded by an
*even* number of consecutive backslashes (unescaped) or an *odd* number
(escaped). Python's `re` module supports only **fixed-width**
lookbehind (`(?<=...)`); there is no way to express "an even-length run
of backslashes precedes this position" as a lookbehind assertion,
because that run's length is unbounded and variable. `_EXCLUDED_
CONSTRUCT`'s own existing backreference branch (`\\[1-9]`) already
accepts this exact limitation for a *different* construct — its own
comment says false positives are safe there, false negatives are the
real risk, and a double-backslash-then-digit case is explicitly not
handled correctly. That tolerance was acceptable for backreferences (a
rare, easily-avoided false-positive), but is not acceptable here: this
family's own accept-list includes precisely-escaped patterns like
`a\|\|b`, `\(|a`, `a|\)` that **must not** be rejected, so a
false-positive-tolerant heuristic regex would actively break real,
must-stay-accepted test cases, not just theoretically risk it.

**What was rejected:**
- **A single `re.compile()` regex, same style as `_EXCLUDED_CONSTRUCT`**
  — rejected: cannot correctly express the escape-parity condition at
  all (see above), and even an approximate version would misclassify
  the exact escaped-pipe/paren cases the design's own accept-list
  requires to stay accepted.
- **Reusing `_EXCLUDED_CONSTRUCT`'s existing false-positive-tolerant
  style for this new construct** — rejected: that tolerance is
  appropriate for backreferences (where a false positive just means
  rejecting a pattern nobody sane writes) but not here, where the
  accept-list's escaped-pipe patterns are exactly the shape a naive scan
  would misfire on.
- **Nesting-depth tracking (a stack, counting group nesting)** —
  considered and rejected as unnecessary complexity: the rule is
  provably local (each `|`'s own immediate neighbours, independent of
  anything else in the pattern — verified against all 31 patterns in the
  design's matrix), so a single-character-adjacency linear scan with one
  character of lookback/lookahead state suffices; no stack or depth
  counter is needed.

**Verification note:** the design document's own algorithm (`28-empty-
alternation-regex-design.md` §3.1) was independently re-verified,
character-for-character, against all 18 must-reject and all 13
must-accept patterns before being copied into `ledgerkit/query/
regex.py` — it was found correct as written, with zero discrepancies;
no algorithm bug was found or needed fixing.

**Applies to:** `ledgerkit/query/regex.py`
