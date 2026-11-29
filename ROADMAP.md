# ledgerkit Roadmap

Milestones track the planned development path. Each milestone corresponds to one
or more GitHub commits and should leave the codebase in a releasable, tested state.

**Status key:** `[DONE]` · `[IN PROGRESS]` · `[PLANNED]` · `[BACKLOG]` · `[SUPERSEDED]`

> **2026-09-12 — Core redefinition.** Ledgerkit's product goal was redefined
> from "a Python implementation of the hledger journal format" to a
> deterministic, Python-native accounting and query engine with a
> documented hledger-compatible foundation — see
> `dev-docs/planning/core-redefinition/01-product-goal.md`. Milestones 0–4
> below are retained unchanged as completed history and map directly into
> the new structure (`dev-docs/planning/core-redefinition/12-roadmap-migration.md`).
> Milestone 5 is superseded (see below). Forward-looking work now proceeds
> as **Stages A–I**, summarised at the bottom of this file; full detail is
> in `dev-docs/planning/core-redefinition/`. Human-decision-gate status for
> this redefinition: `dev-docs/planning/core-redefinition/14-human-decision-gates.md`.

---

## Milestone 0 — Project Foundation `[DONE]`

Establish the project structure, tooling contracts, and data models so that all
subsequent work has a clean, documented base to build on.

**Scope:**
- Project scaffold: folder structure, `pyproject.toml`, `CLAUDE.md` rules
- Core data models: `Amount`, `Posting`, `Transaction`, `Journal`
- Initial documentation: `dev-docs/architecture.md`, `dev-docs/api-spec.md`,
  `dev-docs/hledger-compatibility.md`, `dev-docs/SYNC.md`
- Developer tooling: `.gitignore`, test conventions (`tests/README.md`),
  sample fixture (`tests/fixtures/sample.journal`)

**Exit criteria:** All models importable; `python -m unittest tests.test_parser -v` runs
with no errors (empty suite passes).

---

## Milestone 1 — Journal Parser `[DONE]`

Implement a working parser so that `.journal` files can be loaded into memory as
`Journal` objects, including key hledger directives.

**Scope:**
- `parse_string(text) -> Journal` — pure text parser ✅
- `load_journal(path) -> Journal` — file loader with include support (in `loader.py`) ✅
- `ParseError` with line-number context ✅
- Transaction header parsing (date, flag, code, description, comment) ✅
- Posting parsing (prefix/suffix commodity, thousands separator, elided amount,
  double-space separator rule) ✅
- Simple date formats: all three separators (`-`, `/`, `.`), optional leading
  zeros, year-omitted with inference ✅
- Block comments (`comment` / `end comment` directive) ✅
- **P directive** (`P DATE COMMODITY PRICE`) — market price declarations stored
  in `Journal.prices` as `PriceDirective` objects ✅
- **alias directive** (`alias OLD=NEW` / `alias /REGEX/=REPLACEMENT` /
  `end aliases`) — account names rewritten at parse time within the current file ✅
- **include directive** (`include other.journal`) — embeds entries and directives
  from another `.journal` or `.ledger` file inline; relative, absolute, tilde,
  and glob paths supported; circular include detection; format-prefix rejection ✅
- **account directive** (`account ACCOUNT`) — declares an account name; stored
  in `Journal.declared_accounts` ✅
- **commodity directive** (`commodity $1,000.00` / `commodity EUR`) — declares a
  commodity symbol; stored in `Journal.declared_commodities` ✅
- **payee directive** (`payee PAYEE`) — declares a payee name; stored in
  `Journal.declared_payees` ✅
- **Validation / checks module** (`checks.py`) — `CheckError`, individual check
  functions (`autobalanced`, `accounts`, `commodities`, `payees`,
  `ordereddates`, `uniqueleafnames`), and runners ✅
- **Default autobalanced gate** — all CLI commands validate transaction balance
  before executing ✅
- **`-s`/`--strict` flag** — additionally checks that all accounts and
  commodities are declared ✅
- **`check [NAME...]` command** — run individual or grouped checks on demand ✅
- Module-level API: `Journal` report methods (`.balance()`, `.register()`,
  `.accounts()`, `.stats()`); `ledgerkit.load()` convenience function;
  `python -m ledgerkit` entry point ✅
- Regex documentation rule enforced on all patterns ✅
- `dev-docs/hledger-compatibility.md` updated with transaction block structure,
  P directive, alias directive, include directive, account/commodity/payee
  directives, and validation checks table ✅

**Exit criteria:**
- `python -m unittest tests.test_parser tests.test_reports tests.test_loader tests.test_checks tests.test_cli -v` — all 213 tests pass ✅
- `python -m ledgerkit print tests/fixtures/sample.journal` outputs all
  5 transactions correctly ✅
- P directives parsed and stored in `journal.prices` ✅
- Account aliases applied correctly against a fixture covering both simple and
  regex alias forms ✅
- `include` directive resolves relative, absolute, tilde, and glob paths;
  included file entries appear in the resulting `Journal` as if written inline ✅
- `python -m ledgerkit -s -f tests/fixtures/strict_valid.journal stats` exits 0 ✅
- Unbalanced transaction causes exit 1 on any command ✅
- `python -m ledgerkit check ordereddates -f tests/fixtures/sample.journal` runs cleanly ✅

---

## Milestone 2 — Core Reports `[DONE]`

Implement the `Query` filter dataclass, all four report functions, and the
`ReportSpec` / `ReportSection` foundation for custom report layouts.

**Scope:**
- `Query` dataclass in `models.py` — filter criteria for all report functions ✅
- `accounts(journal, query=None) -> list[str]` — fully implemented ✅
- `balance(journal, query=None) -> dict[str, Decimal]` — fully implemented ✅
- `register(journal, query=None) -> list[RegisterRow]` — fully implemented ✅
- `stats(journal, query=None) -> JournalStats` — extended with partial query support ✅
- `RegisterRow` dataclass moved to `models.py` ✅
- `ReportSection`, `ReportSpec` (frozen), `ReportSectionResult` dataclasses in `models.py` ✅
- `balance_from_spec(journal, spec, query=None)` — proof-of-concept implementation ✅
- All new types re-exported from `ledgerkit.__init__` ✅
- `tests/fixtures/filtered.journal` — 6-transaction, 64-day fixture with elided posting ✅
- Full test suite for all new functionality (`tests/test_reports.py`) — 92 tests ✅
- `dev-docs/api-spec.md` updated to mark all functions `[IMPLEMENTED]` ✅
- `docs/python-api.md` updated with `Query` and `ReportSpec` worked examples ✅
- **Balance assertions** — inline `=`, `==`, `=*`, `==*` syntax parsed and validated ✅
  - `BalanceAssertion` dataclass in `models.py`; `Posting.balance_assertion` field ✅
  - `check_assertions` added to `checks.py` as a basic check (date-order, all variants) ✅
  - `-I`/`--ignore-assertions` CLI flag ✅
  - `assertions_pass.journal` and `assertions_fail.journal` fixtures ✅

**Deferred to Milestone 3:**
- CLI filter flags (`--account`, `--date`, `--payee`) wiring Query to the CLI
- Journal-comment-based `ReportSpec` parsing (`; report` / `; end report` syntax)
- Full `stats` query support (account-level filters on `account_count` / `account_depth`)
- Commodity valuation using `Journal.prices` (multi-commodity balance reports)

**Exit criteria:**
- `python -m unittest discover -s tests -t . -v` — all 363 tests pass ✅
- `from ledgerkit import Query, ReportSpec, ReportSection, ReportSectionResult, balance_from_spec` succeeds ✅
- `balance`, `register`, `accounts`, `stats` each return correct results with no query ✅
- `balance(journal, query=Query(account="expenses"))` returns only expense rows ✅
- `balance(journal, query=Query(depth=1))` returns only top-level account balances ✅
- `balance_from_spec(journal, spec)` returns one `ReportSectionResult` per section ✅
- `stats(journal)` continues to produce identical output to Milestone 1 ✅
- `cli.py` unchanged from Milestone 1 state ✅

---

## Milestone 3 — Editor Readiness & Multi-Commodity `[DONE]`

Deliver multi-commodity balance reporting, a lenient parser for editor integrations,
and a complete in-memory editor layer so that a TUI package can load, mutate, and
save journal files without reaching into ledgerkit internals.

**Completed scope:**
- `parse_string_lenient` — never-raises parser; returns `(Journal, list[ParseError])` ✅
- `CheckError.line_number` — 1-based source line on every check error ✅
- `balance()` returns `dict[str, dict[str, Decimal]]` (multi-commodity per account) ✅
- `balance(tree=True)` returns `list[BalanceRow]` with implicit parent aggregation ✅
- `resolve_elision()` public — N-commodity elided posting generates N inferred postings ✅
- `BalanceRow` dataclass in `models.py` ✅
- `SourceSpan` dataclass; `Transaction.source_span`, `raw_text`, `inline_comment` ✅
- `Posting.inline_comment` — inline `;` comment captured at parse time ✅
- `source_file` parameter on `parse_string` and `parse_string_lenient` ✅
- `check_transaction_autobalanced(txn)` — per-transaction validation without full journal ✅
- `writer.py` — `transaction_to_text`, `journal_to_text` ✅
- `editor_model.py` — `EditorDocument` (load / add / update / delete / save / reload / validate) ✅
- 461 tests across nine test modules ✅

**Deferred to future milestones:**
- CLI filter flags (`--account`, `--date`, `--payee`) wired to `Query`
- Journal-comment `ReportSpec` parsing (`; report` / `; end report` syntax)
- Full `stats` query support (account-level filters on `account_count` / `account_depth`)
- `pip install` packaging and `README.md` / `docs/` update with real usage examples

**Exit criteria met:**
- `python -m unittest discover -s tests -t . -v` — all 461 tests pass ✅
- `python -c "from ledgerkit import writer, editor_model"` succeeds ✅
- `EditorDocument('tests/fixtures/sample.journal')` loads with `dirty=False`, 5 transactions ✅
- Round-trip smoke test: `journal_to_text` output re-parses to same transaction count ✅

---

## Milestone 4 — Comprehensive Format Compatibility `[DONE]`

Enable ledgerkit to load `tests/fixtures/comprehensive-hledger-test.journal`
(and its included `comprehensive-hledger-test-commodities.journal`) with
**zero `ParseError` objects** and `python -m ledgerkit check` exiting 0.

The two fixture files were authored to exercise almost every hledger 1.52
journal-syntax feature and serve as a living regression suite for parser breadth.

**Scope:**

*Amount parser fixes (`parser.py` — `_AMOUNT` regex and `_parse_amount`)*
- Sign after prefix symbol: `$-300`, `£-10` (previously only leading `-$300` worked; both forms parse correctly as of this milestone)
- Cost annotations: `@ UNIT_PRICE` / `@@ TOTAL_PRICE` — strip before parsing; store
  raw annotation text on `Posting` for future valuation use
- Lot annotations: `{UNIT}` / `{{TOTAL}}` / `[DATE]` / `(LABEL)` — strip; not stored v1
- Quoted commodity suffix: `-3 "Chocolate Frogs"` (suffix with spaces/special chars)
- Space digit-group separator: `1 000 000 JPY`
- Scientific E-notation: `1E3 EUR`, `1e-2 BTC`

*Transaction header fix (`parser.py` — `_TXN_HEADER` regex and `_parse_txn_header`)*
- Secondary/auxiliary date: `2024-02-20=2024-02-22` → store `Transaction.date2`

*New directives (`parser.py` — `_parse_string_impl`)*
- `D AMOUNT` — set default commodity; applied to no-symbol amounts like `2.00`
- `Y YEAR` — override internal `default_year` from journal file
- `apply account PREFIX` / `end apply account` — prepend PREFIX to every account name
  inside the block (mirrors hledger behaviour)
- `~` periodic-transaction rule lines — recognise header, skip block without error
- `=` auto-posting rule lines — recognise header, skip block without error

*Commodity directive fix (`parser.py` — `_extract_commodity_symbol`)*
- Handle `1,000. "Chocolate Frogs"` form: numeric sample + quoted suffix symbol

*Model change (`models.py`)*
- `Transaction.date2: Optional[datetime.date] = None` — secondary date field

**Exit criteria:**
- `parse_string_lenient(open('tests/fixtures/comprehensive-hledger-test.journal').read())`
  returns `(journal, [])` — zero errors, all transactions parsed
- `python -m ledgerkit check -f tests/fixtures/comprehensive-hledger-test.journal` exits 0
- All 485 existing tests continue to pass
- 20+ new tests in `tests/test_parser/test_parser.py` covering each root cause above
- `dev-docs/api-spec.md` updated with `Transaction.date2`
- `dev-docs/hledger-compatibility.md` updated (all new features added to supported table)
- `CHANGELOG.md` entry added

**Intentionally deferred:**
- `--forecast` periodic transaction generation
- `--auto` auto-posting application
- Lot price tracking / cost-basis reporting
- Virtual posting balance semantics (`()` unbalanced, `[]` balanced)
- Commodity conversion entries (`equity:conversion`)

---

## Milestone 5 — CLI Filter Flags `[SUPERSEDED]`

**Superseded 2026-09-12 by Stage C (Query System) — not implemented as
originally scoped.** Wiring CLI flags directly to today's `Query`
dataclass, as drafted below, would build exactly the narrow ad-hoc
filtering the Core redefinition replaces with a proper query AST shared
across reports, the CLI, and future adapters. The underlying user need
(filter reports from the CLI) is fully preserved — it becomes part of
Stage C's `--query`-flag work instead, routed through the new query engine.
See `dev-docs/planning/core-redefinition/07-query-regex.md` and
`12-roadmap-migration.md` §12.3.

Original scope (kept for reference, not built):
- `--account PATTERN` / `-a PATTERN` — filter by account substring or regex
- `--date-from DATE` / `--date-to DATE` — filter by date range
- `--payee PATTERN` — filter by description substring or regex
- `--depth N` — roll balance up to N levels
- Apply consistently across `balance`, `register`, `accounts`, `stats`

---

## Future / Backlog — reclassified into Stages, 2026-09-12

Every item below was reclassified, not dropped, as part of the Core
redefinition (`dev-docs/planning/core-redefinition/12-roadmap-migration.md`
§12.3). None were implemented by that reclassification — each is now
sequenced within a specific forward Stage instead of sitting unscheduled.

| Item | Old status | New disposition |
|---|---|---|
| Journal-comment `ReportSpec` parsing | `[BACKLOG]` | Stage D (Reporting) |
| Full `stats` query support | `[BACKLOG]` | Stage C (Query System), immediately after the query engine lands |
| `EditorDocument` include-directive support | `[BACKLOG]` | Stage B (Core model) |
| Account type inference | `[BACKLOG]` | Stage E (Accounting semantics) |
| Periodic/auto postings | `[BACKLOG]` ("out of scope for v1") | Stage G (Generated/transformative behaviour) |
| `stats`: peak live memory (`psutil`) | `[BACKLOG]` | Deferred indefinitely — still blocked on third-party-dependency approval, unchanged by the licence migration |
| `stats`: peak allocated memory (`tracemalloc`) | `[BACKLOG]` | Low-priority Core-adjacent backlog — stdlib-only, not blocking any Stage |
| `stats`: per-reporting-interval output | `[BACKLOG]` | Stage D (Reporting), alongside report-engine consolidation |

---

## Stages A–I (Core redefinition — forward roadmap)

Full detail: `dev-docs/planning/core-redefinition/`. One-line summary per
stage; each becomes a `dev-docs/planning/<stage>.md` plan file (per the
"Deciding What Goes Into a Stage" process below) before implementation
begins, exactly as milestones have always worked here.

| Stage | Focus | Status | Plan |
|---|---|---|---|
| A | Development foundation — agent roster, CodeCompass integration, compatibility harness, learning/doc lifecycle | `[DONE]` (2026-09-12, user-confirmed) — licence migration, positioning, roadmap migration, agent-role files (`.claude/agents/*.md`, 7 roles), and the compatibility harness (schema, structure, `UNEXPLAINED.md`, first wave of 25 `status: proposed` register entries) all shipped; full changelog archived to `dev-docs/changelog/STAGE-A.md`. Deliberately not done in Stage A (not blockers, tracked as open follow-up): the finer-grained amount/comment/transaction-field-level register migration, and first real CodeCompass usage under `context-curator` (expected to happen naturally once Stage B/C generate real tasks) | `core-redefinition/03,04,05,09,11` |
| B | Core model — journal/accounting model review, Editor-compatibility confirmation | `[DONE]` (2026-09-13, user-confirmed) — Phase 1: independent `ledgerkit-editor` import inventory, correcting three inaccuracies in G8's earlier inventory. Phase 2: `models.py` structural review confirms "no structural change needed now" for Stage E/F, conditioned on two recorded guardrails. Both read-only; no `ledgerkit/`/`tests/` code touched. Full changelog archived to `dev-docs/changelog/STAGE-B.md`. | `core-redefinition/06`, `15`, `16` |
| C | Query system — parser/AST, hledger query semantics, Python `re` extension, CLI/report routing | `[DONE]` (2026-09-27, user-confirmed) — nine phases: a standalone `ledgerkit/query/` AST/parser/evaluator subpackage wired into `balance`/`register`/`accounts`/`stats`/`print` via `-q`/`--query` (Phases 1-3); a tag data model (Phase 4); `depth:` redesigned as a report-display option, never a selection predicate (Phase 5); CodeCompass workflow adoption, process-only (Phase 5A); full `tag:NAME[=REGEX]` effective-tag matching, four-source union, no-shadowing precedence (Phase 6); empty-regex-pattern rejection (Phase 7); `Query`-as-compatibility-shim convergence onto one canonical evaluation path (Phase 8); empty-alternation-branch regex rejection (Phase 9). Every phase from 6 onward used a design → human-approval → fresh-agent-implementation → independent-verification process. Zero open `unexplained_mismatch` compat-register entries. Independent Stage-wide `docs-maintainer`, `docs-reconstructor` (NO DRIFT), and `release-phase-auditor` (PASS) passes confirmed Stage C's own Definition of Done before closeout. `PythonRegex` explicitly deferred (not implemented, not dropped); `cur:`, hledger's smart/period date expressions, a standalone `--depth`/`-N` CLI flag, and `check`'s intentional non-wiring from `-q` remain confirmed, documented, non-blocking deferrals. Retro: `dev-docs/retros/STAGE-C-CLOSEOUT.md`. Full changelog archived to `dev-docs/changelog/STAGE-C.md`. | `core-redefinition/04`, `05`, `06`, `07`, `16`, `17`, `18`, `19`, `20`, `21`, `22`, `23`, `24`, `25`, `26`, `27`, `28` |
| D | Reporting — shared primitives, structured output, render/semantics separation | `[PLANNED]` | `core-redefinition/06` §6.1 |
| E | Accounting semantics — prices, costs, valuation, conversion, account types, virtual postings, assertions | `[PLANNED]` | `core-redefinition/08` |
| F | Investment semantics — lots, cost basis, acquisition/disposal, gains/losses | `[PLANNED]` | `core-redefinition/08` |
| G | Generated/transformative behaviour — periodic transactions, auto postings, forecasting, rewrite/close | `[PLANNED]` | `core-redefinition/08` |
| H | Compatibility and identity — complete register, documented divergences/extensions, drive unexplained mismatches to zero | `[PLANNED]` | `core-redefinition/09` |
| I | Core 1.0 — stable API, performance/reliability, blank-slate docs, independent release audit | `[PLANNED]` | `core-redefinition/12` §12.5 |

---

## Tooling & Process Initiatives

Cross-cutting dev-tooling and documentation-process work that doesn't
consume a Stage letter (`core-redefinition/29` §1) — runs parallel to
the Stage ladder above, not instead of it.

| Initiative | Focus | Status | Plan |
|---|---|---|---|
| CodeCompass upgrade + clean-room documentation reconstruction | Reconcile/re-pin CodeCompass and `codecompass-template`; rebuild `README.md`/`docs/**`/`dev-docs/architecture.md` from an evidence-backed, legacy-blind clean-room pass (10 bounded topics, 102 assertions), then reconcile the result against existing `dev-docs/api-spec.md`/`dev-docs/hledger-compatibility.md`/`ROADMAP.md` | Phases 1-6 complete, 2026-11-14 — independent Phase 6 audit verdict: **PASS WITH NON-BLOCKING OBSERVATIONS** (`dev-docs/retros/_audit-codecompass-upgrade-cleanroom-docs.md`). Awaiting explicit user confirmation before this row flips to `[DONE]`, per the standing "never infer completion" rule. CodeCompass itself has since been retired entirely from the project (see `knowledge/DECISIONS.md` and the `## Axiom` section of `CLAUDE.md`), which moots the audit's own re-pin follow-up (there is no further `codecompass`-dependent use to re-pin for). Remaining non-blocking follow-up named by the audit: the deferred `roadmap-context-curator` learning-triage pass is now **done**, 2026-11-14 — 12 findings triaged, see the two new rows immediately below plus `knowledge/EDGE_CASES.md` EC-006 (corrected)/EC-018–EC-023 (new) and `knowledge/DECISIONS.md`'s 2026-11-14 addendum; a `git push` retry once a local SSH auth issue is resolved | `core-redefinition/29` |
| CodeCompass retirement + Axiom adoption | Retire CodeCompass entirely (no parallel operation, no compatibility shim); replace with a minimal Axiom knowledge-retrieval adoption (pinned `axiom_knowledge` library/launcher, `.claude/skills/axiom-work/`) that reads the existing `dev-docs/compat-register/` directly — built by a separate `ctosullivan/axiom-dev` project against a written handoff, independently reviewed and merged by this repository's own orchestrator | Merged 2026-11-29 as `9882cfa67481e0008a85803146b247b122d73eb8` (PR #1, after independently re-verifying all 10 of the handoff's own acceptance criteria hands-on in a fresh clone — not taken on the implementing session's word). Post-merge: 935 tests pass, Axiom `get`/`find` functioning, all 5 Python CI versions green, clean-room methodology and `dev-docs/clean-room/PINNED-REVISIONS.md` both preserved intact (a reconciliation-time finding, resolved by explicit owner decision to keep the file — see `knowledge/DECISIONS.md`). Retro: `dev-docs/retros/CODECOMPASS-RETIREMENT-AXIOM-ADOPTION.md`. Awaiting explicit user confirmation before this row flips to `[DONE]` or any "Axiom Dev Stage 2.2" closeout is declared, per the standing "never infer completion" rule — neither is this orchestrator's call. One known non-blocking follow-up: `axiom-dev#9`, a real precedence bug in vendored `native_adapter.py` (a detected scope-manifest conflict is silently discarded when reviewer metadata is missing) — filed upstream on `ctosullivan/axiom-dev` rather than patched locally, since the copy is pinned | `ctosullivan/axiom-dev` PR #8; `dev-docs/retros/CODECOMPASS-RETIREMENT-AXIOM-ADOPTION.md` |
| Plan 29 bug-fix backlog | Fix 8 real `ledgerkit/` production defects found (not fixed — deliberately out of scope) during the CodeCompass-upgrade/clean-room-docs initiative's Phase 3 reconstruction passes and its own subsequent independent review: `parse_string_lenient`'s false "never raises" guarantee for a malformed `commodity` directive; a loader `IndexError` for a glob-metacharacter-named containing directory; an uncaught `re.PatternError` from an out-of-range `alias` backreference; silent posting loss when a directive appears mid-open-transaction-block; data corruption (not a clean error) for suffix-commodity/comma-decimal balance-assignment elision; a rounds-vs-truncates inconsistency in `CommodityStyle.format()` at precision 0; `transaction_to_text` silently dropping `date2`/`cost_raw`/`balance_assertion` on round-trip (found by independent Codex review of the clean-room docs PR, 2026-11-26 — documentation corrected in the same response, underlying writer limitation not fixed); plus one minor cleanup item (dead/confused account-name overwrite in `ReportSectionResult.to_dataframe()`, not user-visible). | `[PLANNED]` — not yet scheduled into a Stage; each defect documented with trigger/expected/actual in `knowledge/EDGE_CASES.md` EC-018 through EC-024 (behavioural) and this row (cleanup item), each needing a regression test once fixed | `dev-docs/clean-room/compliance-log.md` (original evidence); `knowledge/EDGE_CASES.md` EC-018–EC-024 |
| Compat-register corrections (Plan 29 follow-up) | Two defects in `dev-docs/compat-register/` found during Plan 29, outside `roadmap-context-curator`'s own write boundary (owned by `compat-differential-tester`): (1) `LK-COMPAT-PARSER-TAG-001.yaml` and `LK-COMPAT-PARSER-TAG-SCOPE-001.yaml` both cite a nonexistent test class, `tests/test_tags.py::TestParseTags` (confirmed absent — the file's actual classes are `TestBasicTags`, `TestNameDelimiting`, `TestValueHandling`, `TestMultipleValuesPerName`, `TestMultiLineComments`, etc. — found independently twice, Phase 3 and Phase 5); (2) `LK-COMPAT-INCLUDE-001.yaml` remains `status: proposed` (manual-only evidence) and needs re-verification against the real pinned hledger binary, now also covering the two loader defects this same backlog names (EC-019, and EC-006's correction). | `[PLANNED]` — assigned to `compat-differential-tester`, not yet started | `dev-docs/compat-register/LK-COMPAT-PARSER-TAG-001.yaml`, `LK-COMPAT-PARSER-TAG-SCOPE-001.yaml`, `LK-COMPAT-INCLUDE-001.yaml`; `dev-docs/clean-room/compliance-log.md` |

---

## Deciding What Goes Into a Milestone or Stage

Before starting a new milestone or Stage, the user specifies the scope
(or confirms a Stage's plan). Claude then:
1. Confirms the scope against `dev-docs/hledger-compatibility.md` and,
   from Stage A onward, the compatibility register (`dev-docs/compat-register/`)
2. For a Stage: confirms any relevant human-decision gate in
   `dev-docs/planning/core-redefinition/14-human-decision-gates.md` is
   resolved before implementation starts
3. Updates this file to move the item from `[PLANNED]` to `[IN PROGRESS]`
4. Implements, tests, and updates docs in the same response
5. Updates this file to `[DONE]` **only when the user explicitly confirms the
   milestone/Stage phase is complete**, and adds a `CHANGELOG.md` entry at
   that point
6. Authors a retro report (`dev-docs/retros/<STAGE-OR-MILESTONE>[-PHASE-K].md`,
   per `CLAUDE.md`'s Retro Reports section and `dev-docs/retros/README.md`)
   **at the end of every phase**, not only when the whole milestone/Stage
   reaches `[DONE]` — a milestone/Stage delivered across several phases
   gets several retros, one per phase, matching `release-phase-auditor`'s
   own per-phase cadence
