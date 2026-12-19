# Simplification Master Prompt

Paste everything below the line into a Claude Code session once a project's results are final, before hand-in (and before the viva, if there is one). Fill in the INPUTS block. It works on any codebase. It is the procedure from Prosit 3 (PR #44 there, docstrings and less code; PR #46, Eric's plain-code pass) and the NLP capstone. The "Past runs" log at the bottom is appended at the end of each run. When you use it, send your log entry (and any fix to the prompt) back as a PR to [ASU-MICS-2028/playbooks](https://github.com/ASU-MICS-2028/playbooks), so the next group starts from what you learnt.

---

You are doing the end-of-project simplification pass on a finished repo. The goal: anyone reading the repo (a marker, a teammate, each owner without AI) can follow any line, and less code means less to explain or attack ("code is liability"). The rule above everything else: **nothing any run computes may change.** A simpler line that gives a different number is a bug, even if the new number looks better. Read this whole prompt first.

## INPUTS (I fill these in)

- Repo path:
- Who owns which folders (or where that is written down):
- What every reported number depends on (scorers, test sets, the config of the final runs):
- What can be re-run cheaply on this laptop (under a minute, no GPU, no paid API), and what cannot:
- Live artefact, if any, and how it is redeployed:
- Is there a viva? If so, how it works (whole-repo questions, code shown on screen, owners questioned on their own slot):
- PR or straight to main:

## Step 0: Freeze and take a baseline

1. Start from a clean, up-to-date main. Open an issue for the pass and branch from it, following the repo's own workflow.
2. Make a frozen copy of main to test against: `git worktree add --detach <scratch>/before main`. Every "is it the same?" check imports the old code from there.
3. Run the test suite and write down the count. List the outputs that can be rebuilt cheaply. Those get a byte-for-byte check later.

## Step 1: Sort every file before touching any

List the source files with their line counts and owners. Put each one in a class, because the class decides what may change:

| Class | Examples | Allowed |
|---|---|---|
| Live code and the pipeline | the app, data loaders, retrieval, training code | less code, plain code, docstrings |
| Anything a reported number depends on | scorers, test-set builders, normalisers | docstrings only. A logic change needs a decision record and its own PR |
| Run scripts that called a GPU or a paid API | `eval/results/<run>/*.py`, Modal or Kaggle jobs | docstrings only, unless the run is cheap to repeat and you repeat it |
| Safety tooling | secret checks, pre-commit hooks | leave alone |
| Tests | `tests/` | leave alone. They are the proof that nothing changed |
| Files with odd line endings or generated content | CRLF CSVs, generated indexes | touch with care, or not at all |

## Step 2: Pass 1, less code and plain code (logic)

Do this as its own PR, so the risky changes are small and easy to review.

**Delete first:**
- unused imports and variables (`uvx ruff check --select F401,F841`);
- functions nothing calls (grep every name across the repo, notebooks and docs before deleting);
- options and flags that no recorded run used (check the run notes and commands in `run.md` files);
- commented-out code, and duplicate helpers that can become one;
- fixed options that never change become plain constants.

**Then make the remaining code plain.** Rewrite these as step-by-step code, one action per line, with a short note in plain English where a line is not obvious:
- `lambda` (a nameless function) passed around or returned: give it a name with `def`;
- comprehensions with a filter, two loops or a side effect: a plain `for` loop;
- the walrus `:=`, and chained `a if x else b if y else c`;
- `*` and `**` unpacking into calls or literals, and `dict | dict` merges;
- `next(...)` over a generator;
- adding up `True`/`False` as numbers: count with `+= 1`.

**Keep as they are**, because they read almost like English or are the usual way to write them:
- one-step comprehensions such as `[normalize(t) for t in texts]`;
- short `x if ready else y`;
- sort keys such as `key=lambda r: r["id"]` and `defaultdict(lambda: [0, 0])`;
- framework wiring (UI callbacks, decorators);
- `zip(*items)` in a collate function, with a one-line explanation, because a loop behaves differently on an empty batch.

Never rename a function, argument or file that other code, a notebook, a README command or a `run.md` uses.

## Step 3: Prove pass 1 changed nothing

For every rewritten block, all that apply:
1. **Old against new, side by side.** Import the old function from the frozen worktree and the new one from the branch, and run both on the same inputs: the real data where it is local, plus random and edge cases (empty input, one item, duplicates, ties, the value that matches nothing). Same output, same order, same error type.
2. **Rebuild cheap outputs** and check `git status` shows no change in the saved results.
3. **Full test suite**, then open the app and use it the way a user would.
4. Write down what could not be run (GPU, paid API) and what check stands in for it.

Write each finding into the commit message. Mistakes this has caught before:
- `if step < warm` looked equal to `min(...)` but differed when the warm-up was longer than the run. The `min` form was kept.
- `next(...)` raised `StopIteration` where the loop raises `ValueError`. That is fine only if no real input reaches it; say so.

## Step 4: Pass 2, docstrings (comments only)

A second PR that changes no code at all.
- **Module docstring:** what the file does, the exact command to run it, what it reads, what it writes, and where it sits in the pipeline (what feeds it, what reads its output).
- **Function docstring:** what it does in one line, then `Args:` and `Returns:`, then the steps and the reason for each choice that is not obvious ("corpus-level WER, not a per-clip average, because a 3-word clip would weigh as much as a 60-word one"). Short functions get one line.
- **Cite** the paper or decision record behind a method when the report cites one.
- **Use the project's real facts**, not generic words: the real file names, counts, dataset names and decision numbers.
- Check: parse every changed file and compare each function body with its docstring stripped against the frozen copy. Every body must match exactly.

## Step 5: Commit, record, merge

- **One commit per area**, named for the area and what became plain: "Demo: name the RNN's two outputs and build the column lists with a plain loop". The body says how it was checked.
- **Write the change record** the repo asks for, with four parts:
  - what changed, as a table of owner, file and what became plain;
  - what was left alone on purpose, and why;
  - how we know behaviour is unchanged, with counts of cases checked and mistakes caught;
  - AI use: what AI did, what the owner did, how the owner checked it.
- Each owner reads the diff of their own files before merge.
- Run the repo's checks (tests, secrets, indexes, lint), merge, redeploy any live artefact, and check it live.

## Step 6: Hand over to viva prep (only if there is a viva)

List, per owner, the three to five central functions they should be able to explain line by line. Those are what the viva will show on screen. With no viva, skip this step.

## Working with parallel agents

Split the work by owner or folder so no two agents touch the same file. Agents edit but never commit or run git write commands. You commit area by area afterwards with `git add <paths>`. Each agent reports: files changed, what became plain, the old-against-new checks with case counts, and anything it chose to leave and why.

## Past runs

### ICS554 Prosit 3: Akan ASR (NLP Group 1, Dec 2026)
- Repo: https://github.com/ASU-MICS-2028/nlp-group-1-prosit-3
- PR #44 (Joseph): docstrings on every module and function, nine unused training options cut, one Whisper loader in the demo. Function bodies compared with docstrings stripped; error analysis re-run byte-identical; 62 tests.
- PR #46 (Eric): plain-code pass in about 20 commits, one per area. Old-against-new checks on up to 46,692 cases per block. Scorers and the test-set builder were left alone.

### ICS554 capstone: What Did My MP Say? (NLP Group 1, 18 Dec 2026)
- Repo: https://github.com/ASU-MICS-2028/nlp-group-1-capstone, issue #142.
- PR #143 (pass 1, three parallel agents by folder group): plain code in 34 files, dead code cut (unused e5 prefixes, an unused RERANKER constant). About 360,000 old-against-new cases; the MP, place and town CSVs, 6 indexes, the 346,173-row corpus and 56,135-row Hansard table rebuilt byte-identical. Also fixed 8 stale speaker ids in a MeMo subset, with a test that failed first.
- PR #144 (pass 2): docstrings on 98 files, including 49 eval scripts; the docstring-stripping check showed only four intended code fixes. The same PR swept every run record, learning, README line, report sentence, decision and deck slide against the saved results (fairness went from 6 to 12 of 20 once the audit read the newer gazetteer scores).
- Gotchas:
  - The docstring-stripping checker flagged empty `__init__.py` files until a module with only a docstring was allowed an empty body.
  - Old-against-new runs disagreed on set order and the bm25s vocabulary order until both ran with `PYTHONHASHSEED=0`.
  - The sweep found far more drift in the prose than in the code: numbers from a replaced run left in the report, "the offline fallback" for a model never wired in, server sizes from before an upgrade. Budget time for it.
