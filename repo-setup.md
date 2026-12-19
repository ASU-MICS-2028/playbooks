# Repo Setup Master Prompt

Paste everything below the line into a Claude Code session on day 1 of any group project, before anyone writes code. Fill in the INPUTS block. It sets up the repo so that every task, choice, finding, result and use of AI is written down as the work happens, and nobody has to rebuild the story at the end. It is the setup from the NLP capstone (decision 0004 there), which was a lighter version of Prosit 3's and the MLE capstone's. It pairs with [`final-readme.md`](final-readme.md) (the front page at the end) and [`simplification.md`](simplification.md) (the code clean-up at the end). The "Past setups" log at the bottom is appended at the end of each run. When you use it, send your log entry (and any fix to the prompt) back as a PR to [ASU-MICS-2028/playbooks](https://github.com/ASU-MICS-2028/playbooks), so the next group starts from what you learnt.

---

You are setting up a new repo for a university group project. People will work in parallel, each with their own AI assistant. At the end we must be able to show who did what, how AI was used, why each choice was made, and where every reported number came from. Each record must be cheap enough to write that people actually write it. Read this whole prompt first.

## INPUTS (I fill these in)

- Course, code, project title, deadline(s) and what is handed in:
- The brief (file or link) and the AI-use policy:
- Members: full names, GitHub logins, and how slots will be split:
- Public or private repo, and the GitHub organisation:
- Language and tools (for Python: `uv`):
- Data sources and their licences (what must never be committed):
- Compute and money: GPU source, API keys, budget:
- Where shared files live outside the repo (Drive folder for decks, data, models):

## Step 0: Read before building

1. Read the brief and the AI policy. Write a summary to `knowledge/sources/<brief>.md`, and keep the raw PDF out of the repo if it is not ours to share.
2. List what is handed in and how it is marked. Every folder below must serve one of those.

## Step 1: The skeleton

Create this layout. Each folder holds one kind of record, and each has a `README.md` whose index part is generated.

| Path | What goes in it | One file per |
|---|---|---|
| `AGENTS.md` | The rules for people and every AI assistant. `CLAUDE.md`, `GEMINI.md` and `.github/copilot-instructions.md` each just say "read AGENTS.md" | (one file) |
| `knowledge/` | What everyone should know: course ideas, tool facts, the data. `knowledge/team.md` holds names, logins, slots, and where things live | idea |
| `knowledge/sources/` | Summaries of lectures, papers, the brief, meetings. Raw transcripts are never committed | source |
| `learnings/` | What we found while building: a comparison, a failure, a number, **with the options that lost** | finding |
| `docs/decisions/` | Numbered decision records `NNNN-slug.md`: context, at least two options, the choice, consequences. Never edit an old one away; write a new one that supersedes it | decision |
| `docs/changes/` | What each PR changed, who did it, how AI was used. **Generated from the PR body** | PR |
| `docs/meetings/` | `YYYY-MM-DD.md`, summary only | meeting |
| `eval/` | The fixed test sets and scorers, one per stage | stage |
| `eval/results/<run>/` | Every saved result: predictions, `scores.json`, logs, and a `run.md` (what was run, the exact command, the cost, the headline number) | run |
| `common/` | The shared contract: the data formats every stage reads and writes, with a checker | (one module) |
| `scripts/` | `check_secrets.py`, `build_indexes.py`, `pr_to_change.py` | tool |
| `tests/` | Tests, run by CI on every push | module |
| `report/` | The report source and its build script | (one folder) |

Every note, finding, decision and change starts with frontmatter that has at least `title:` and `ai-use:`. Keep each record short. If people skip writing a record, make it cheaper to write; don't drop it.

## Step 2: The tools that keep it honest

1. **`scripts/check_secrets.py`:** blocks keys (Anthropic, OpenAI, Google, GitHub, Hugging Face, AWS, private keys), `.env`, `data/`, licensed corpora, PDFs, model weights, audio and video, archives, and any file over 5 MB. It has two modes: `--staged` (pre-commit) and `--all` (CI).
2. **`scripts/build_indexes.py`:** rebuilds each folder's `README.md` below an `<!-- index -->` marker from the files' frontmatter. `--check` fails if an index is stale. Nobody edits below the marker by hand.
3. **`.gitattributes`:** `merge=union` on every generated index, so two PRs that each add a row don't conflict.
4. **`.githooks/pre-commit`:** runs the secrets check and the index check. Each clone turns it on once with `git config core.hooksPath .githooks`, and `AGENTS.md` tells assistants to check that it is on.
5. **`.github/workflows/checks.yml`:** secrets `--all`, index `--check` and the tests, on every push and PR.
6. **`scripts/pr_to_change.py <PR#>`:** writes `docs/changes/<branch>.md` from the PR body. It refuses if "What changed", "Who did it" or "AI use" is empty. Writing the PR and writing the change record become one step.
7. **`.gitignore`:** `data/`, `.env`, model folders, caches.

## Step 3: Issues, branches and PRs

- **Every piece of work is a GitHub issue,** from `.github/ISSUE_TEMPLATE/task.yml` with these fields: Goal, Slot, **Plan** (steps, the alternatives worth comparing on the same test set, the failure cases worth testing, the expected GPU or API cost), Blocked by, and **Done when** (a checklist where each item can be checked by running something). The plan lives in the issue, not in a separate file.
- **One branch per issue:** `<issue#>-<slug>`, merged by PR.
- **The PR template** has these sections: `Closes #N`, What changed, Who did it, AI use (one-line summary first, then what AI did, what I did myself, and how I checked the AI's part), Produced (links to learnings, decisions, results), and a checklist (numbers saved in `eval/results/`, indexes rebuilt).
- **After the PR is opened:** run `pr_to_change.py`, rebuild the indexes, commit "Change record for #N", then merge.
- **Stay in your slot:** an assistant edits only files its member owns. If someone else's code is broken, say so on their issue.

## Step 4: The day-1 contract

Before anyone builds a stage, agree the formats that pass between stages (columns, IDs, what "unknown" means) and write them into `common/contracts.py`, with a checker and decision record 0003. Every stage builds against the contract and sample data from day 1, so nobody waits for anybody. Changing the contract needs a new decision that supersedes it.

## Step 5: The first decisions

Write these on day 1, each as a short record:
- 0001: how the work is split (by pipeline stage, so each person owns a folder end to end);
- 0002: who owns what, and how owners were chosen;
- 0003: the day-1 contract;
- 0004: the workflow (this setup), and what it drops from earlier projects and why;
- 0005: data sources and licences;
- 0006: compute and API cost (which GPU, the budget, the daily cap, and no training on laptops).

## Step 6: Guides for the assistants

Put step-by-step guides in `.claude/skills/<name>/SKILL.md`. They are plain Markdown, so a member using any assistant (or none) can follow them:
- `start-task`: find the member's issue, check it is unblocked, read the related notes, decisions and findings, make the branch, write the plan into the issue with the member.
- `log-learning`: one finding per file, the losing options included.
- `new-decision`: the next number, at least two options, supersede rather than rewrite.
- `finish-task`: check "Done when" literally by running things, check the write-up is complete, run the checks, open the PR with the member (asking, not guessing, for the AI-use part), generate the change record.
- `summarize-transcript`: lecture, meeting or paper into a `knowledge/sources/` summary plus atomic notes.

`AGENTS.md` tells every assistant to:
- work in small steps and explain each one first;
- list the alternatives and failure cases, and test as many as it can on the stage's fixed test set;
- write each step down before committing;
- write the smallest, plainest code that works, because the member must explain every line in the viva without AI.

## Step 7: Check before handing over

1. Clone fresh, turn on the hook, run the tests, the secrets check and the index check. All pass.
2. Open a test issue, run `start-task` on it, open a PR, generate its change record, merge it, then delete the test records.
3. Push and confirm CI is green.
4. Send the team one message: the repo link, `git config core.hooksPath .githooks`, and "start with `start-task` on your issue".

## Lessons from earlier setups

- Prosit 3 had separate plan files, change files and full frontmatter on every note. Ten days in, every merged PR was the lead's. The NLP capstone kept the records but made each one cheaper to write (decision 0004 there).
- The MLE capstone had one person update every index and the README by hand after each merge, so that parallel PRs did not conflict. Generated indexes with `merge=union` remove that job.
- Even with the lighter workflow, 67 of the NLP capstone's 71 merged PRs were the lead's. Cheap records don't make the work spread evenly, so when someone takes over another person's slot, write the handover as a decision, as the NLP capstone did (decisions 0009 and 0016), and credit work by issue.
- The MLE capstone ended every commit message with an `AI:` line, because the lecturer asked for it. Add it if the course asks. Otherwise the PR's AI-use section is enough.

## Past setups

### ICS554 NLP capstone: What Did My MP Say? (NLP Group 1, Nov to Dec 2026)
- Repo: https://github.com/ASU-MICS-2028/nlp-group-1-capstone (decision 0004, the workflow)
- The full skeleton above. By 18 Dec it held 19 decisions, 66 change records, 50 knowledge notes, 11 findings and 32 result folders.

### ICS553 MLE capstone: weekly flood warning for Ghana (MLE Group 1, Nov to Dec 2026)
- Repo: https://github.com/ASU-MICS-2028/mle-group-1-capstone
- Plan files in `plans/`, numbered change files with an AI-use table, indexes updated by hand after merge, an `AI:` line on every commit.
