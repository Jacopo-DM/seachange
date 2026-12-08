# Plan

format: plan-tree 1

## Goals

### G0 upkeep

Work that no goal planned: known problems and small repairs.

- done: 0 since 2026-12-08
- G0T1 convert JSON values when they are assigned
  - status: proposed
  - priority: 2
  - check: `uv run --locked pytest -q --no-cov tests/test_individual.py -k json_assignment && uv run --locked pytest -q && uv run --locked mypy .`
  - files: src/seachange/individual.py, src/seachange/codecs.py, tests/test_individual.py, tests/test_codecs.py, tests/functional/genotypes.ipynb, CHANGELOG.md
  - cost: one to two hours
  - note: was T33 and the first known problem, decided by the user on 2026-10-23 for 0.2 (DESIGN.md Decisions), and the user asked on 2026-10-25 to have it in the next plan. Today a tuple in a JSON genotype or in tags comes back from the database as a list, and the key of `{1: "a"}` as a string. The `genotype` and `tags` setters will turn tuples into lists and dict keys into strings, recursively, so a value never changes on its way through the database. `JSONIterable` and the dict alias narrow to match. A Hypothesis test checks that a JSON value reads back equal right after assignment and after a save. It changes behaviour, so the CHANGELOG gets a 0.2 entry. The docstring of `JsonCodec`, `test_json_codec_turns_tuples_and_number_keys_into_json` in tests/test_codecs.py and the Conclusions of genotypes.ipynb describe today's behaviour.
- G0T2 stamp rows that a user loads through their own session
  - status: proposed
  - priority: 2
  - check: `uv run --locked pytest -q --no-cov tests/test_saving.py -k own_session && uv run --locked pytest -q`
  - files: src/seachange/individual.py, tests/test_saving.py
  - cost: an hour
  - note: was T39 and the second known problem, found 2026-10-24 by a review, and the user asked on 2026-10-25 to have it in the next plan. Rows that a user loads with their own SQLModel `Session` carry no file stamp (`Individual._stored_in`), so in another run's population they count as that run's rows. One whose id is a dead row there overwrites it silently (a review's test set run B's row 3 to `fitness_` 999.0), and one whose id is a living row raises `InvalidRequestError`. `Archive` and `EA` stamp or clear what they load, but a session of the user's own cannot. The fix is to stamp rows in the `load` event from the connection's file. The plain `Individual` of G14 would make the problem go away.
- G0T3 measure ea.py again and propose a split
  - status: proposed
  - priority: 3
  - check: user. Read the proposed split of `src/seachange/ea.py` and accept or reject it.
  - files: src/seachange/ea.py
  - cost: half a day
  - note: was a Tier 3 item. `ea.py` is 807 lines (498 at goal 10, whose skip S3 kept it whole, 742 after goals 11 and 12), and 8 files are over 400 lines, leaving out the two template tools (2026-10-25). `/zz-1-03-restructure-codebase` measures it.
- G0T4 split generators/sampling.py into an integer and a float module
  - status: proposed
  - priority: 3
  - check: `test ! -e src/seachange/generators/sampling.py && grep -q generators.sampling CHANGELOG.md && uv run --locked pytest -q`
  - files: src/seachange/generators/sampling.py, CHANGELOG.md
  - note: was goal 10's skip S1, to do later (user, 2026-10-22). The file has 416 lines, and the mutators are already split this way. It changes the import path `seachange.generators.sampling`, which ARIEL's copy shares, so it needs a CHANGELOG line and fits best when ARIEL switches to seachange (G15).
- G0T5 type a Sequence[int] size correctly
  - status: dropped 2026-12-08
  - priority: 3
  - check: `uv run --locked pytest -q --no-cov tests/test_generators.py -k sequence_size && uv run --locked mypy .`
  - files: src/seachange/generators/sampling.py, tests/test_generators.py
  - note: was a Tier 3 item. A numpy shape as `size` gives nested lists. No caller in this repo uses it.
- G0T6 store genotypes in less space
  - status: dropped 2026-12-08
  - priority: 3
  - check: user. Accept the measured size of a run and its restart with the new storage.
  - files: src/seachange/codecs.py
  - note: was a Tier 3 item, measured 2026-10-21 and left out of goal 8 (DESIGN.md Rejected approaches). Two ways are open. Storing a child as its difference from its parent takes 14% of the raw size when mutation touches 10% of the weights, and 73% when it touches all of them. An opt-in float16 codec takes half the size and loses precision.
- G0T7 measure the warnings of user runs
  - status: dropped 2026-12-08
  - priority: 3
  - check: user. Read the count of `-W default` warnings from a run outside the tests.
  - note: was a Tier 3 item. Goal 5 covers the tests only. Users close a run with `close()` or `with`.
- G0T8 bring the uv version in CLAUDE.md up to date
  - status: proposed
  - priority: 3
  - check: `! grep -q "uv 0\.13\.1\. " CLAUDE.md`
  - files: CLAUDE.md
  - note: was in Current state. CLAUDE.md names uv 0.13.1, and it was to follow once the user had upgraded the local uv to the 0.13.4 that CI and the commit hook use.

### G13 batch-writes

A generation of small genomes costs seachange 10 ms or less, with behaviour unchanged. It is partly met: 37.0 ms came down to 17.0 ms, merged on 2026-10-24. The multineat planning session asked for it, because NEAT's fitness is nearly free. The spec is in DESIGN.md Specs.

- kind: improvement
- status: approved, partly met
- added: 2026-10-24
- check: user. Run the measure on the quiet Lenovo. The seachange median is 10 ms per generation or less, and `uv run --locked pytest -q` passes.
- measure: `TMPDIR=/var/tmp uv run --no-sync python tools/bench_small_genomes.py`
- repeats: 5
- baseline: 37.0 ms per generation (5 runs, 36.88 to 37.06) on 640ab32, the quiet Lenovo, 2026-10-23

#### G13S1 ten-milliseconds

seachange's median in the benchmark is at most 10 ms per generation.

- status: approved
- check: user. Run the measure of G13 on the quiet Lenovo. The seachange median is 10 ms per generation or less.

- G13T1 bring a generation from 17 ms toward 10 ms
  - status: proposed, on hold since 2026-10-24 and waits for the user to lift it
  - priority: 1
  - check: user. Run the measure of G13 on the quiet Lenovo and judge the median.
  - files: src/seachange/ea.py, src/seachange/individual.py
  - serves: the check of G13S1
  - note: was T38. At 289160b a step is the commit 7.1 ms (2 ms of it SQLite's own commit, the rest SQLAlchemy Core's per-statement work, JSON encoding of tags and genotypes, and about 1,500 `inspect()` calls), the children 5.6 ms (150 `Individual()` at 16.8 us) and the fetch 3.2 ms. Even a free commit leaves about 12 ms, so 10 ms also needs individuals built without SQLModel's constructor and a fetch without ORM loading. Prototypes (DESIGN.md Results, goal 13 follow-up prototypes) reached 13.0 ms with the population in memory, and 11.1 ms with `time_of_death` also written only at death. The multineat brief proposes G14 as the next step. When the target is met, tell the multineat session.

### G14 plain-individual

`Individual` becomes a plain mutable pydantic model, and the living population stays in memory between steps. A generation of small genomes would take an estimated 6 to 9 ms. The user put it on hold on 2026-10-24. The draft is in DESIGN.md Specs.

- kind: new behaviour
- status: proposed, on hold (user, 2026-10-24)
- added: 2026-10-24
- check: user. Run `tools/bench_small_genomes.py` on the quiet Lenovo. The seachange median is 9 ms per generation or less, and files written by earlier seachange open unchanged.

### G15 ariel-switch

ARIEL drops its own `ariel.ec` engine and imports seachange. The old plan says that this pays off first of the work after 0.1. CHANGELOG.md is already written as the migration guide. ARIEL has the fixes of goals 1, 2 and 5 but not the interface changes of goal 6, which it takes when it switches.

- kind: new behaviour
- status: proposed
- added: 2026-10-21
- repo: 205_ariel
- check: user. ARIEL has no `ariel.ec` engine of its own, and its test suite passes on seachange.

#### G15S1 ariel-tests-explained

ARIEL's test suite passes before the switch, or each test that does not has a known cause.

- status: proposed
- check: user. Read the cause of each ARIEL test that does not pass.

- G15T1 find out why 3 of ARIEL's tests did not pass
  - status: proposed
  - priority: 2
  - repo: 205_ariel
  - check: user. Read the cause of each of the 3 tests.
  - serves: the check of G15S1
  - note: was in the After 0.1 list. ARIEL's session reported 1448 of 1451 tests passing on 2026-10-21 without the cause. Ask it before the switch.

### G16 robot-genotypes

ARIEL's robot genotypes (tree, CPPN and NDE) move to seachange. The user left this out until 0.1.

- kind: new behaviour
- status: proposed
- added: 2026-10-21
- check: user. A seachange run evolves each of the three genotypes.

### G17 storage-backend

A run can be stored in a database other than SQLite. HDF5 for large arrays is a candidate (DESIGN.md Rejected approaches). The user left this out until 0.1.

- kind: new behaviour
- status: proposed
- added: 2026-10-21
- check: user. A run stored in the second backend restarts and answers `Archive` queries.

### G18 release-0.2

A researcher who installs seachange from PyPI gets version 0.2.0, with goal 13's speed-up and the two known problems fixed (G0T1 and G0T2). The rest of the speed work (G13T1 and G14) is not part of it.

- kind: new behaviour
- status: proposed
- added: 2026-12-08
- check: user. In an empty folder, `uv init` and `uv add seachange` install 0.2.0, and `examples/a1_one_max.py` prints `best fitness 20.0 of 20` there.

#### G18S1 dependencies-current

The locked dependencies have no known security problem.

- status: proposed
- check: `osv-scanner scan --lockfile uv.lock`

- G18T1 take in the waiting dependency updates
  - status: proposed
  - priority: 1
  - check: `osv-scanner scan --lockfile uv.lock && uv run --locked pytest -q && uv run --locked mypy .`
  - files: uv.lock, .pre-commit-config.yaml, .github/workflows/ci.yml, .github/workflows/docs.yml
  - risk: low, because CI passes on all three pull requests
  - cost: no new dependency
  - serves: the check of G18S1
  - note: Dependabot's pull requests 3 (setup-uv), 4 (uv-pre-commit) and 8 (11 Python packages), and the uv version in ci.yml set to the one of uv-pre-commit, as its comment asks. Pull request 8 leaves three packages with six open alerts (2026-12-08), which need their own update in uv.lock. They are soupsieve (one, high, fixed in 4.0.0), filelock (four, fixed in 4.3.0) and tornado (one, fixed in 6.6.1). None of the three is installed for users of seachange.

#### G18S2 published

Version 0.2.0 is on PyPI.

- status: proposed
- check: `curl -sf -o /dev/null https://pypi.org/pypi/seachange/0.2.0/json`

- G18T2 prepare version 0.2.0
  - status: proposed
  - priority: 1
  - needs: G0T1, G0T2, G18T1
  - check: `grep -q "^## 0.2.0" CHANGELOG.md && uv run --locked pytest -q && uv build --offline && test -e dist/seachange-0.2.0-py3-none-any.whl`
  - files: pyproject.toml, uv.lock, CHANGELOG.md, CLAUDE.md
  - risk: low
  - cost: about 20 lines, no new dependency
  - serves: the check of G18S2
  - note: The CHANGELOG's Unreleased entry becomes 0.2.0. The Clean install command in CLAUDE.md names the new wheel and is run.
- G18T3 publish 0.2.0
  - status: proposed
  - priority: 1
  - needs: G18T2
  - check: `curl -sf -o /dev/null https://pypi.org/pypi/seachange/0.2.0/json && git rev-parse -q --verify refs/tags/v0.2.0`
  - risk: medium, because a version on PyPI cannot be replaced
  - cost: no code
  - serves: the check of G18S2 and the check of G18
  - note: The user publishes. Then the commit that it was built from gets the tag v0.2.0.

## Current state

seachange 0.1.0 is on PyPI since 2026-10-23, and the tag `v0.1.0` marks the commit that it was built from (ee9f910). Goals 1 to 12 are done. Goal 13's speed-up and the later fixes are on `main` and not in a release. The repository is public at github.com/Jacopo-DM/seachange, with its docs site built by GitHub Actions and Dependabot security alerts on.

## Baseline

2026-10-21, rechecked on branch `setup-audit`: ruff format and check pass (33 files), mypy passes (34 files), pytest 187 passed at 100% branch coverage in ~1 s with 79 warnings, pre-commit passes, ty 3 diagnostics, the Sphinx docs build fails (fixed since by T1). ty's 3 diagnostics are fixed since by T6.

Goal measurements, 2026-10-21, Linux (host `johnny-dm`), Python 3.13, uv 0.13.1:

- Goal 3: `uv run --no-sync sphinx-build -W --keep-going -b html docs docs/_build/html` fails, 1 error (`Unknown directive type "todo"`, `optimizers/revde.py` module docstring). Pass or fail, no noise. Fixed by T1.
- Goal 4: no test runs `examples/`. Run by hand, `a1_one_max.py` takes 0.49 to 0.51 s (3 runs) and prints `best fitness 20.0 of 20`. After T4 the test runs it; with `num_steps=1` it fails (`best fitness 12.0 of 20`, checked once, then restored).
- Goal 8, 2026-10-21, a scratch script (T26 makes it `tools/bench_genotypes.py`): 100 individuals of 10,000 float32 weights stored as lists, 20 generations, each replacing every parent by a mutated child. 0.570 s per generation, of which the mutation itself is about 0.05 s, so genotype storage is about 0.52 s; the database reaches 435 MB for 2,100 individuals (207 KB each, against 40 KB as raw float32). Projected to 1,000 generations: about 9 minutes of storage and 21 GB. Confirmed by `tools/bench_genotypes.py` (T26), which times each `step()` minus the mutation: 0.530, 0.530 and 0.531 s of storage per generation and 435 MB in its 3 runs, about 36 s in all.
- Goal 5: `uv run --no-sync pytest -q -p no:cacheprovider -W default` reports 73 warnings in 4 of 5 runs and 79 in 1 (median 73, range 73 to 79), all `ResourceWarning: unclosed database`. They come from three test files: `test_archive.py` (31 when run alone), `test_ea.py` (14) and `test_ea_restart.py` (11). The count varies with garbage-collection timing; the target is 0, so the noise does not matter. With `-W error::ResourceWarning` alone the suite still passed (83 warnings, checked after T2), so that flag does not measure this. After T3: 0 warnings in 3 runs, and the `pytest.ini` filter fails the suite when one leaking `create_engine` call is put back (checked once, then restored).

Goal 10, 2026-10-22, `uv run --no-sync python tools/measure_structure.py` on `main` at 8e022c8 (branch `restructure`):

- 46 tracked Python files, 8,955 lines: `src` 18 files 4,148 lines, `tests` 22 files 3,370, `examples` 3 files 265, `tools` 3 files 1,172 (before `tools/measure_structure.py` itself).
- Files over 400 lines: 6, not counting the two template copies `tools/compress_images.py` (483) and `tools/run_notebooks.py` (495): `src/seachange/archive.py` 590, `src/seachange/ea.py` 498, `src/seachange/codecs.py` 460, `src/seachange/generators/sampling.py` 416, `src/seachange/population.py` 403, `tests/test_archive.py` 527.
- Modules importing more than 5 other seachange modules: 3. `seachange` (the package `__init__.py`, 9: it is the entry point), `seachange.archive` 6 and `seachange.ea` 6. The largest module, `archive.py`, imports 6.
- Imports past another package's entry point: 3, all of `seachange.generators._shared` for its random generators: from `archive.py` and `population.py` (`py_rng`) and `crossover.py` (`rng`). CLAUDE.md allows them today.
- jscpd over `src` (`--min-lines 8 --min-tokens 70`): 2 clones, 0.58% of lines duplicated.
- After goal 10 (2026-10-22, 795ee75): 48 files, 9,204 lines (`src` 19 files 4,173 lines, `tools` 4 files 1,396 with `measure_structure.py`); files over 400 lines 6 (unchanged); modules importing more than 5: 3 (unchanged; `archive.py` still 6); imports past another package's entry point 0; jscpd 0 clones, 0%.

Goal 13, 2026-10-23, the Lenovo (16 cores, NVMe disk, `TMPDIR` on disk), quiet machine:

- `tools/bench_small_genomes.py` on 640ab32, before any engine change: native in memory 1.32 ms, native with one batched SQLite write 2.59 ms, seachange 37.0 ms per generation (5 runs, 36.88 to 37.06).
- Parts of one step on 338a454, timed by a scratch script (median of 60 steps): fetch 8.45 ms, the operations building 150 children 6.55 ms, retiring 0.33 ms, the commit 21.33 ms (about 10 ms of it the disk sync); `Individual()` alone 28 µs.
- After the batched save, before WAL (still quiet): the commit 16.77 ms, the fetch 8.20 ms, children 6.26 ms. The timings after WAL and T36 are in DESIGN.md Results (goal 13, 2026-10-24).

## Open questions

- G14: are in-place changes to tags and JSON genotypes saved? Saving them costs 2 to 4 ms a generation. Without it, the next generation sees changes that the file lacks, and survivors' in-place changes stay unsaved, as on `main`.
- G14: is keeping the population in memory behind a flag that is off by default, as the user asked? The recommendation was always on if the in-place comparison is cheap, because the commit still writes every generation and no history is lost.
- G14: is the pydantic `Individual` prototyped before the goal is planned?

## Old records

The text of the plan before 2026-12-08, as it stood, with its old labels.

### Finished goals

Users: researchers who install seachange from PyPI, and later ARIEL itself, once ARIEL drops its own `ariel.ec` engine and imports seachange instead. The public interface may change before 0.1, but each change needs the user's approval.

Order (approved 2026-10-21): 1 to 5 first, because they are small and fix or pin behaviour that the API cleanup (6) would otherwise have to carry along. 1 and 6 both touch `ea.py`. 7 comes last, because it checks the result of all the others.

| # | Name | Goal | Kind | Success measure | Status | Added |
|---|---|---|---|---|---|---|
| 1 | restart-guard | Done 2026-10-21 by T5 (5d76998): `EA` raises `ValueError` when the restart source and the target database are the same file, in both `db_handling` modes, before opening either. | new behaviour | met: 3 new tests in `tests/test_ea_restart.py`; the 10 existing restart tests pass unchanged | done 2026-10-21 | 2026-10-21 |
| 2 | floats-size-none | Done 2026-10-21 by T6 (04a07fc): the float generators return a plain `float` for `size=None`, and typing overloads on all six generators say so. | new behaviour | met: 5 new tests in `tests/test_generators.py` (3 with Hypothesis); `known bug` ignores removed; `ty check` 0 diagnostics | done 2026-10-21 | 2026-10-21 |
| 3 | docs-build | Done 2026-10-21 by T1 (b297c86) (`sphinx.ext.todo` loaded); the `docs.yml` command exits 0. | improvement, behaviour unchanged | met | done 2026-10-21 | 2026-10-21 |
| 4 | examples-tested | Done 2026-10-21 by T4 (7f47999): `tests/test_examples.py` runs `examples/a1_one_max.py` and checks `best fitness 20.0 of 20`; the empty `a0_hello_world.py` was deleted. | improvement, behaviour unchanged | met | done 2026-10-21 | 2026-10-21 |
| 5 | close-connections | The engine and tests close every SQLite connection they open. | improvement, behaviour unchanged | Corrected and re-approved 2026-10-21: `pytest` with `-W error::ResourceWarning -W error::pytest.PytestUnraisableExceptionWarning` passes every test (now set in `pytest.ini`). The approved measure, `-W error::ResourceWarning` alone, passed even before the fix: a leak found during garbage collection reaches pytest as `PytestUnraisableExceptionWarning`. | done 2026-10-21 by T2 and T3 (268f909, 9eb3b0b) | 2026-10-21 |
| 6 | api-cleanup | Done 2026-10-21: audit T7 (712a685) found 12 candidates; all approved and made as T12 to T23 (a97a1c7 to 0e91eae). Each change and its ARIEL migration step is a row in DESIGN.md Results, for the CHANGELOG (T9). | new behaviour | met: every approved change has tests and a migration line; rejected options are in DESIGN.md | done 2026-10-21 | 2026-10-21 |
| 7 | release-0.1 | Done 2026-10-21: licence (T8), CHANGELOG (T9), build-and-install check (T10), repository URL (T11), plus T24 and T25 (3a16170 to 6b75c98). | new behaviour | met: `uv build` makes both archives; a throwaway environment installs the wheel and the one-max example prints `best fitness 20.0 of 20`; docs build with `-W`; no placeholders in the README; CHANGELOG lists every change | done 2026-10-21 | 2026-10-21 |
| 8 | genotype-storage | Done 2026-10-21 by T26 to T32 (48d30ed to the T32 commit): a genotype comes back as the type it went in (numpy arrays keep dtype and shape), arrays are stored as raw bytes through codecs, and the genotype type reaches every engine class. Spec in DESIGN.md. | new behaviour | met 2026-10-21: (a) round trips through `EA`, `EA.restart` and `Archive` pass for numpy arrays (Hypothesis), JSON values and a user codec; (b) `tools/bench_genotypes.py`: 0.015 s of storage per generation (target 0.05 s, was 0.52 s) and 86 MB (target 90 MB, was 435 MB), 3 runs alike; (c) a database with the pre-codec table opens in `Archive` and restarts | done 2026-10-21 | 2026-10-21 |
| 9 | functional-notebooks | Notebooks in `tests/functional/` that show each feature area working: a tutorial, a picture or table to judge by eye, and a smoke test run by `tools/run_notebooks.py` (pre-commit runs the staged ones, pre-push all). Six approved 2026-10-22: engine, archive, genotypes, generators, crossover, revde; matplotlib added as a dev dependency (user, 2026-10-22). Brought up to the conventions on 2026-10-23 (f3d6656 to cdb6d46, user's yes after the audit): every heading had lost one `#` since the first commit, so the titles read as body text, and the three that measure (generators, genotypes, archive) gained a Conclusions cell. | improvement, behaviour unchanged | met 2026-10-22: every public module has a row in `tests/functional/README.md` naming one of the six notebooks (none says none yet), held by `tests/test_functional_notebooks.py`; all six PASS in `tools/run_notebooks.py` (about 13 s) | done 2026-10-22 | 2026-10-22 |
| 10 | restructure | Done 2026-10-22 (61aacb6 to the commit recording it): the mutators share `swap_genes` and `cut_points`, the random generators moved to `seachange._rng`, RevDE's empty docstring sections and `sphinx.ext.todo` went, each package has a README; then, as its own behaviour change, `scramble` lost its throwaway shuffle. Numbers in Baseline, results in DESIGN.md. | improvement, behaviour unchanged (the scramble commit excepted) | partly met: clones 2 to 0 (0.58% to 0%), imports past an entry point 3 to 0, all 270 tests unchanged; files over 400 lines (6) and modules importing more than 5 (3) unchanged, by the confirmed skips S1 to S4 | done 2026-10-22 | 2026-10-22 |
| 11 | restart-and-keep | Build the storage design decided 2026-10-23 (DESIGN.md Decisions) before 0.1.0 (user, 2026-10-23): `EA.restart` stores the survivors as the restart generation, copies the source's history up to it, and a `keep_genotypes` setting (`"all"`, or a subset of best, median and worst per generation) decides which genotypes outlive their individual. | new behaviour | (a) a run restarted from 10 for 20 steps ends at generation 30 and its generation 10 survivors keep their ids; (b) a restarted file holds every individual born by the restart generation, with the genotypes the source kept, so `Archive` answers from it alone; (c) with `keep_genotypes=["best"]` a run keeps the living population plus one genotype per generation, and reading a dropped genotype raises a clear error; (d) the default `"all"` stores what it stores today; all tests and notebooks pass, docs and CHANGELOG say what changed | done 2026-10-23 (7c91c85, 422454f, 06ead60): met, numbers in DESIGN.md Results | 2026-10-23 |
| 12 | genotype-table | Store genotypes in a `genotype` table of their own (individual id to codec bytes) in the same SQLite file, decided 2026-10-23 (user) after the layout measurement (DESIGN.md Results): the engine loads the living population's genotypes with it, `Archive` loads a genotype when it is first read, and `keep_genotypes` deletes genotype rows. Files with genotypes in the row (earlier seachange, ARIEL) still open unchanged. Before 0.1.0. | new behaviour | (a) with `keep_genotypes=[]` at the goal 8 sizes the file stays near its `VACUUM` size (about 10 MB after 200 generations, against 91 MB in the row); (b) `Archive.by_generation` over a run reads no genotype it is not asked for; (c) a step is no slower than in the row; (d) every existing test of reading old files, restarts and `keep_genotypes` passes; docs and CHANGELOG say what changed | done 2026-10-23: (a), (b), (d) met; (c) met for `[]` (65 to 56 ms), `"all"` 2% slower (40.9 to 41.6 ms); numbers in DESIGN.md Results | 2026-10-23 |
| 13 | batch-writes | Cut seachange's own cost per generation for small genomes, asked for by the multineat planning session (2026-10-23), whose NEAT runs have near-free fitness, and approved by the user the same day with WAL: each generation's new and changed individual rows and genotype rows go in one batched SQLAlchemy Core statement per table, the living population is fetched without per-row ORM tracking, and databases open with `journal_mode=WAL` and `synchronous=NORMAL`. Ids come out exactly as today. When it is met, tell the multineat session (`local_57e6d8c6-2caf-44f3-b222-9ba841732f9a`, "Project setup" on the Mac). | improvement, behaviour unchanged (WAL changes durability: a power cut can lose the last commit or two) | multineat's loop benchmark, kept as `tools/bench_small_genomes.py` (150 children a generation of a 5-node, 10-link genome, 100 generations, 5 runs, median), from 35.9 ms to 10 ms or less per generation on the Lenovo; all existing tests pass unchanged; the target is checked after the first batched write lands, since building SQLModel objects alone costs several ms | partly met, 2026-10-24: 37.0 to 17.0 ms per generation (DESIGN.md Results), all existing tests pass with one changed to the ORM's error type; 10 ms not reached. T34 to T36 done, T38 waits on the user | 2026-10-24 |

Row 13 is the old text of G13, which is still open.

Non-goals until 0.1: robot genotypes, databases other than SQLite.

### Old current state

Phase: 0.1.0 released 2026-10-23; goals 1 to 12 done, goal 13 (batch-writes) partly met and merged 2026-10-24 (17 ms of the 10 ms target, T38 waits on the user); goal 8 (genotype-storage) was measured and met on 2026-10-21 (T32), the last storage goal before the release. The release had waited for goal 8 (user: the storage format should be settled before anyone has a 0.1 database). A Python-standard compliance pass followed on 2026-10-21 (commits 6d3ecd1 to e440ac4): 20 of its 21 checks met the standard; the one left, whether the settings should be frozen, was decided on 2026-10-21 (they are; DESIGN.md Decisions). That count missed check 15 (CI gates without `--locked`), which the audit found the same day (D1/E3; closed 2026-10-23, below). A rerun on 2026-10-23, with 22 checks after the standard added check 22 (VS Code files), found 20 meeting: check 9 (`cut_points` returned a `(lo, hi)` tuple) was fixed in 0314c42, so 21 of 22 met, with check 15 left. Check 15 closed the same day: the user's `~/Functions` session added `--locked` to the template's gates (b4091bc) and a Dependabot config (00a5ff3, 9b5c531; audit E5), and both files were copied here by hand (`rsync-sync pull python` would also overwrite the approved `pytest.ini` and add the application template's `main.py`). The default branch was renamed from `master` to `main` on 2026-10-21 (user, after the audit), so the CI and docs workflows, which trigger on `main`, will run once pushed. The 15 merged feature branches were deleted on 2026-10-21 (user); `main` is the only branch. Nothing is uncommitted. `/zz-11-audit` ran twice on 2026-10-21 (record: `~/.claude/state/audits/-home-jmdm-projects-seachange.json`): the second run found 38 checks meeting, 6 mismatches and 4 not run (no remote, so no CI run or GitHub Pages to check; the README example writes `__data__/`). D7 and D11 were fixed since (d8d1374); D8 waits for the release (below); D1/E3 and E5 were template questions, closed 2026-10-23 (above). The fresh clone installs, tests and builds; gitleaks, osv-scanner and vulture found nothing real. Goal 9 (functional notebooks) was added and met on 2026-10-22 (merged, branch deleted): six notebooks in `tests/functional/`, run by `tools/run_notebooks.py` and the pre-commit and pre-push hooks; writing them found one behaviour question, the restart numbering (decided and built in goal 11), and nothing else wrong in the library. Goal 10 (restructure) followed on 2026-10-22: clones and imports past an entry point went to 0; the large files stay, by the confirmed skips (S1, splitting `generators/sampling.py`, is in Tier 3 for later).

2026-10-23, a round of checks with nothing pushed: `/zz-11-audit` (record replaced in `~/.claude/state/audits/-home-jmdm-projects-seachange.json`) found no blocker; the fresh clone installs, passes 270 tests at 100% coverage, builds and runs the one-max example. Its mismatches were then cleared by `/zz-08-python-compliance` (21 of 22 checks meet; `cut_points` returns a slice, 0314c42), `/zz-09-python-docs` (14 of 15; the About link was set), `/zz-10-functional-notebooks` (every notebook heading had lost one `#`; fixed, and three notebooks gained a Conclusions cell) and `/zz-01-project-setup` (CLAUDE.md and CODEMAP.md corrected, 89cad35). Left from that audit: D8 (README install and docs link, after publishing). D1/E3 and E5 are closed (above), and the latest CI run passed after the push. While verifying CLAUDE.md, the old Clean install command (run from the repo root) replaced `__data__/database.db` there; the file it replaced (2026-10-21 22:41, 106,496 bytes, the size this command writes) was very likely an earlier output of the same command, and the user has been told. `dist/` was rebuilt on 2026-10-23 after the last code change; build it again right before publishing.

Done 2026-10-22 by the user: github.com/Jacopo-DM/seachange exists (public, empty, `origin` set in this clone), and its Pages source is GitHub Actions (`gh api repos/Jacopo-DM/seachange/pages` reads `build_type` `workflow`, `html_url` https://jacopo-dm.github.io/seachange/). `main` was pushed on 2026-10-23 (user's yes), at 73eaa58: the first CI run (40003065520, 36 s) and Docs run (40003065527, 42 s) both passed, and https://jacopo-dm.github.io/seachange/ returns 200.

The name is settled: seachange stays (user, 2026-10-23; DESIGN.md Decisions). The storage design decided on 2026-10-23 was built before 0.1.0 as goals 11 and 12 (user, 2026-10-23), so the format is settled. 0.1.0 is on PyPI (published by the user 2026-10-23 22:49 UTC; the wheel and sdist on PyPI have the SHA-256 of the `dist/` files built from ee9f910, and the wheel holds goal 12's code). The README now says `uv add seachange` and links the docs site (audit finding D8, the wording approved 2026-10-21). The annotated tag `v0.1.0` marks ee9f910, the commit the release was built from, pushed 2026-10-23 (user's yes). Checked 2026-10-23: `uv add seachange` in a fresh project installs 0.1.0 from PyPI and runs the one-max example (`best fitness 20.0 of 20`). Dependabot security alerts are on (user's yes, 2026-10-23; 0 alerts). The user upgrades the local uv from 0.13.1 to 0.13.4, the version CI and the commit hook use; CLAUDE.md's uv version follows once that is done. Where goal 13 stands (2026-10-24): partly met, 37.0 to 17.0 ms per generation on `tools/bench_small_genomes.py` (DESIGN.md Results); its branch passed two fresh-eyes reviews, whose eight findings are fixed with tests, and is merged and pushed. The same day's house-keeping fixed the docs workflow's `pages` group (1f4d2fc), locked `virtualenv` 21.14.13 for Dependabot alert 1 (db1ac33; GitHub's dependency graph shows 21.14.13, the alert had not closed yet when checked), and made `Archive` draws seed new runs (732148b to 6f4f549, user's decision, three review rounds); `main` was pushed at 6f4f549 (user's yes) and CI and Docs passed; `main` is the only branch. 323 tests pass at 100% coverage. The note to the multineat session with the result is text the user forwards (from the Lenovo this session cannot reach sessions on the Mac). T38 and goal 14 are on hold (user, 2026-10-24). The three Known problems found by goal 13's and the Archive change's reviews were fixed the same day (1da05a5 to dfc4408, user's choice, one more review round); one older problem the last review found (rows loaded through a user's own session) is in Known problems. Main was pulled on 2026-10-25 with four commits sessions on the Mac pushed: the multineat brief in `briefs/per-generation-speed.md` (cf168db) and a README with the house layout and `docs/logo.svg` (466b16e to 028773c); the reply to the brief is `briefs/goal-13-result.md` (6fd0f02), which the user still has to forward to the multineat session. CI and Docs passed on 028773c; Dependabot shows no open alert. Next step (user, 2026-10-25): plan the next goal with `/zz-02-project-plan`, and put two tasks in that plan: T39 (the session-stamp Known problem) and T33 (JSON values convert on assignment). ARIEL moving to seachange heads the After 0.1 list; goal 14 (Tier 3, on hold) is the other candidate. After goal 13, choose the next goal with `/zz-02-project-plan` from the After 0.1 list above (ARIEL switching to seachange pays off first, CHANGELOG.md is its migration guide; robot genotypes; WAL for parallel designs). A decision waiting on the user: the JSON aliases Known problem. Each later push needs the user's yes.

### Finished tasks

Approved 2026-10-21. One task per commit.

#### Tier 1: goal 8, approved and done 2026-10-21

- T26 `tools/bench_genotypes.py`: the goal 8 benchmark (100 individuals of 10,000 float32 weights, 20 generations, mutate-all), printing seconds per generation for genotype storage and the database size. Run before T28 to confirm the 0.52 s and 435 MB baseline. Status: done 2026-10-21 (see Baseline).
- T27 `seachange/codecs.py`: the `GenotypeCodec` protocol (`name`, `handles(genotype) -> bool`, `encode(genotype) -> bytes`, `decode(bytes) -> genotype`), the list of automatic codecs with `register_codec`, and two codecs, `json` (today's values) and `numpy` (dtype and shape, then the raw bytes). Unit and Hypothesis tests. No change to `EA` yet. Status: done 2026-10-21.
- T28 Storage: `genotype_` becomes a bytes column whose values start with their codec's name (not a `RunInfo` table, and no `codec=`; DESIGN.md Decisions); each genotype is encoded when SQLAlchemy writes it and decoded when it reads it; an assigned numpy genotype is marked read-only. Status: done 2026-10-21; the benchmark meets goal 8's targets (DESIGN.md Results).
- T29 Reading files: T28's column already makes `EA.restart` and `Archive` decode each row by its stored codec name and read JSON text from older files. Left: a test that a database written before codecs (JSON text genotypes, as today's ARIEL writes) opens in `Archive` and `EA.restart` with equal genotypes, and one that a file stored with a user codec opens once the reader registers that codec and names the missing codec when it does not. Status: done 2026-10-21 (`tests/test_reading_files.py`).
- T30 Typing: `Individual` generic over its genotype type (`Individual[NDArray[np.float32]]`), so mypy knows `ind.genotype` exactly; the crossover functions follow. If SQLModel's table classes cannot take it cleanly, stop and ask the user. Status: done 2026-10-21; it reached `Population`, `Operation`, `EAOperation`, `EA`, `Archive` and the crossover functions (DESIGN.md Results).
- T31 Docs and CHANGELOG: a docs page on codecs with a PyTorch codec as an example (no torch dependency), README note, CHANGELOG entries, and the ARIEL migration step. Status: done 2026-10-21 (`docs/genotypes.md`, `examples/a3_numpy_genotypes.py`, README Genotypes section, CHANGELOG "Moving from `ariel.ec`").
- T32 Measure goal 8 with T26 and record it in DESIGN.md Results. Status: done 2026-10-21 (all three parts met).

#### Tier 1: goal 13, approved 2026-10-23

- T34 `tools/bench_small_genomes.py`, multineat's loop benchmark, typed, with a CLAUDE.md command row. Status: done (640ab32); baseline 37.0 ms per generation (see Baseline).
- T35 Batched save and WAL: `individual.save_individuals` (one `executemany` insert of new individuals with ids assigned as SQLite would, one `UPDATE` per set of changed columns), genotypes and kept records through Core on the same connection, `EA._commit` in one `engine.begin()` transaction; `ea_database.setup_database` sets `journal_mode=WAL` and `synchronous=NORMAL` on each connection and removes an old database's `-wal` and `-shm`. Status: done (982f562); 21.77 ms per generation (DESIGN.md Results).
- T36 Lighter fetch and cheaper `Individual()`: after T35 the commit is about 9 ms, but the fetch (`EA._fetch` plus `load_genotypes`, about 8 ms) and the operations building 150 children (6 to 7 ms, of which `Individual()` is 28 µs each: SQLModel's `__init__` with pydantic validation and SQLAlchemy state) keep a generation near 23 ms. Reaching 10 ms needs the fetch to read rows with one Core query and build individuals without per-row ORM tracking, and probably a cheaper constructor. Behaviour must not change (ids, `Archive`, restarts, the change tracking `save_individuals` reads). Status: done in part (4ee999a, b47cd3f): the profile showed SQLModel's `__setattr__` and pydantic's `validate_json` costing more than the ORM's row loading, so those went first and the fetch still loads rows through the ORM; 17.00 ms per generation, with two rounds of review fixes (d944994, 289160b).
- T37 Move goal 13's timings to DESIGN.md Results, merge `batch-writes`, and tell the multineat session the result (the user forwards it; see Current state). Status: timings recorded 2026-10-24; merge and note in progress.

#### Tier 3: finished items

- Porting fixes back to ARIEL's copy: done in the ARIEL repo on 2026-10-21 for goal 1 (T5), goal 2 (T6) and the restart engine disposal (T2), ARIEL commits 6d8797d, 462f7af and a29589b on its `main` (not pushed). The goal 6 interface changes are not ported; ARIEL takes them when it switches to seachange.
- Two exact clones found by jscpd during the audit (2026-10-21, `jscpd --min-lines 8 --min-tokens 70 src`), 24 lines, 0.58% of `src/`: `generators/float_mutator.py` 232-242 with `generators/integer_mutator.py` 128-138, and `generators/integer_mutator.py` 157-169 with 194-206. Too small to justify `/zz-03-restructure-codebase` on their own; the code also keeps ARIEL's shape until ARIEL switches.

### Old open questions

Goal 8's three questions were answered on 2026-10-21 (DESIGN.md Specs, goal 8).
