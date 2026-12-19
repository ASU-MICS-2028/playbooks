# Repo Setup Master Prompt

Paste everything below the line into a Claude Code session on day 1 of any group project, before anyone writes code. Fill in the INPUTS block. It sets up the repo so that every task, choice, finding, result and use of AI is written down as the work happens, and nobody has to rebuild the story at the end. It also makes the project's GitHub board, copied from one that already has the views, sprints and automations. If your repo is already set up and only needs a board, fill in the INPUTS and ask for Step 4 alone. It is the setup from the NLP capstone (decision 0004 there), which was a lighter version of Prosit 3's and the MLE capstone's. It pairs with [`final-readme.md`](final-readme.md) (the front page at the end) and [`simplification.md`](simplification.md) (the code clean-up at the end). The "Past setups" log at the bottom is appended at the end of each run. When you use it, send your log entry (and any fix to the prompt) back as a PR to [ASU-MICS-2028/playbooks](https://github.com/ASU-MICS-2028/playbooks), so the next group starts from what you learnt.

---

You are setting up a new repo for a university group project. People will work in parallel, each with their own AI assistant. At the end we must be able to show who did what, how AI was used, why each choice was made, and where every reported number came from. Each record must be cheap enough to write that people actually write it. Read this whole prompt first.

## INPUTS (I fill these in)

- Course, code, project title, deadline(s) and what is handed in:
- The brief (file or link) and the AI-use policy:
- Members: full names, GitHub logins, and how slots will be split:
- Public or private repo, and the GitHub organisation:
- Board: first day of sprint 1, sprint length (7 days if blank), and whether it is public (same as the repo if blank):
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

### Keep the proof of every run

Every test, comparison, check or training run saves its result in the repo, in the same commit as the code that made it. A number that goes in the report, the slides or a PR must come from one of these files, so anyone can rerun it and check it later. This includes runs that failed or lost: they are the evidence for the option you picked.

- **One folder per run:** `eval/results/<stage>-<slug>/`. Rerunning the same thing with a change gets a new folder, or new files next to the old ones (`scores_v1.json`, `scores.json`). Never overwrite an old result.
- **What goes in it:** the outputs (predictions), `scores.json`, the full log of the run, the script if it is a one-off, and a `run.md`.
- **Scripts write files, not just print.** Send the full output to a log file as well as the screen: `python run.py 2>&1 | tee eval/results/<run>/run.log`. A result that only lived in the terminal, a temporary folder or a server can't be checked, so it can't be reported.
- **`run.md`** starts with frontmatter (`title`, `stage`, `owner`, `metric`, the headline number), then: the issue, the exact command, the data and its version, the settings (model, seed, anything that moves the number), the files, the cost (GPU hours or API spend), the result in plain words, and what the run does not show. Keep the template at `eval/results/TEMPLATE-run.md`.
- **The index:** `eval/results/README.md` lists every run, generated by `build_indexes.py` from each `run.md`.
- **A result typed by hand** (a person's check, a timing read off a screen) says so in its `run.md`.
- **Keep out of the repo** what Step 2's secrets check blocks (data, model weights, large files). Save the scores and a pointer to where the big file lives in the shared folder instead.

## Step 2: The tools that keep it honest

1. **`scripts/check_secrets.py`:** blocks keys (Anthropic, OpenAI, Google, GitHub, Hugging Face, AWS, private keys), `.env`, `data/`, licensed corpora, PDFs, model weights, audio and video, archives, and any file over 5 MB. It has two modes: `--staged` (pre-commit) and `--all` (CI).
2. **`scripts/build_indexes.py`:** rebuilds each folder's `README.md` below an `<!-- index -->` marker from the files' frontmatter. `--check` fails if an index is stale. Nobody edits below the marker by hand.
3. **`.gitattributes`:** `merge=union` on every generated index, so two PRs that each add a row don't conflict.
4. **`.githooks/pre-commit`:** runs the secrets check and the index check. Each clone turns it on once with `git config core.hooksPath .githooks`, and `AGENTS.md` tells assistants to check that it is on.
5. **`.github/workflows/checks.yml`:** secrets `--all`, index `--check` and the tests, on every push and PR.
6. **`scripts/pr_to_change.py <PR#>`:** writes `docs/changes/<branch>.md` from the PR body. It refuses if "What changed", "Who did it" or "AI use" is empty. Writing the PR and writing the change record become one step.
7. **`.gitignore`:** `data/`, `.env`, model folders, caches.

## Step 3: Issues, branches and PRs

- **Every piece of work is a GitHub issue,** from `.github/ISSUE_TEMPLATE/task.yml` with a `projects:` line that puts it on the board (Step 4) and these fields: Goal, Slot, **Plan** (steps, the alternatives worth comparing on the same test set, the failure cases worth testing, the expected GPU or API cost), Blocked by, and **Done when** (a checklist where each item can be checked by running something). The plan lives in the issue, not in a separate file.
- **One branch per issue:** `<issue#>-<slug>`, merged by PR.
- **The PR template** has these sections: `Closes #N`, What changed, Who did it, AI use (one-line summary first, then what AI did, what I did myself, and how I checked the AI's part), Produced (links to learnings, decisions, results), and a checklist (numbers saved in `eval/results/`, indexes rebuilt).
- **After the PR is opened:** run `pr_to_change.py`, rebuild the indexes, commit "Change record for #N", then merge.
- **Stay in your slot:** an assistant edits only files its member owns. If someone else's code is broken, say so on their issue.

## Step 4: The project board

Every repo gets its own GitHub Project, made now and not in week 3. Don't build it by hand: copy the SE capstone's board, [ASU-MICS-2028 project 1](https://github.com/orgs/ASU-MICS-2028/projects/1). The copy brings:

- **Fields:** Status (Todo, In Progress, In Review, Done), Priority (High, Medium, Low), Due, and Sprint.
- **Views:** Tasks (everything), Sprints (grouped by sprint), Current sprint, Assignees (open work), Board (columns by status) and Roadmap (timeline).
- **Automations:** new items, linked PRs, merged PRs and closed issues change the status without anyone touching the board.

It leaves out the old issues, the people, the repo link and any auto-add rule. It does bring the old sprint dates, so part 3 replaces them. If project 1 is gone, make a new project with the fields and views listed here.

Do the parts in this order. Show me the title, the sprint dates and whether the board will be public before you create anything.

**1. Check access.** The GitHub CLI needs the `project` permission. If `gh auth status` doesn't list it, ask me to run `gh auth refresh -s project` (it opens a browser, so you can't do it for me).

**2. Copy the board and link it to the repo.** First run `gh project list --owner <org>`. If this project already has a board, use it and don't make a second one.

```bash
ORG=ASU-MICS-2028          # the owner of the repo
REPO=<repo-name>
TITLE="<project title>"

BOARD=$(gh project copy 1 --source-owner ASU-MICS-2028 --target-owner $ORG --title "$TITLE" --format json -q .number)
gh project link $BOARD --owner $ORG --repo $REPO
echo "https://github.com/orgs/$ORG/projects/$BOARD"
```

The copy starts private. If the repo is public and the lecturer should see the board, run `gh project edit $BOARD --owner $ORG --visibility PUBLIC`.

**3. Set the sprints, before any issue goes on the board.** This replaces the old dates with sprints that run from the start date to the deadline. The last one is cut short if it has to be. Run it in the same shell as part 2.

```bash
START=2027-01-11           # first day of sprint 1
END=2027-02-12             # the hand-in date
DAYS=7                     # sprint length

FIELD=$(gh project field-list $BOARD --owner $ORG --format json -q '.fields[]|select(.name=="Sprint").id')
python3 - "$FIELD" $START $END $DAYS <<'PY' | gh api graphql --input - -q '.data.updateProjectV2Field.projectV2Field.configuration.iterations[]|"\(.title): \(.startDate), \(.duration) days"'
import json, sys
from datetime import date, timedelta
field, start, end, days = sys.argv[1], date.fromisoformat(sys.argv[2]), date.fromisoformat(sys.argv[3]), int(sys.argv[4])
sprints, day = [], start
while day <= end:
    length = min(days, (end - day).days + 1)
    sprints.append({"title": f"Sprint {len(sprints) + 1}", "startDate": str(day), "duration": length})
    day += timedelta(length)
query = """mutation($f: ID!, $c: ProjectV2IterationFieldConfigurationInput!) {
  updateProjectV2Field(input: {fieldId: $f, iterationConfiguration: $c}) {
    projectV2Field { ... on ProjectV2IterationField { configuration { iterations { title startDate duration } } } } } }"""
print(json.dumps({"query": query, "variables": {"f": field, "c": {"startDate": str(start), "duration": days, "iterations": sprints}}}))
PY
```

Never run this again once issues have sprints: it makes new sprints, and every issue loses the one it had. To change a date later, use the board's settings page (Settings, then Sprint).

**4. Make new issues land on the board by themselves.** Add this line near the top of `.github/ISSUE_TEMPLATE/task.yml`, with the real number:

```yaml
projects: ["ASU-MICS-2028/<board number>"]
```

It only works for people who can edit the board, so check that every member can. It also only covers issues opened from the form. For the rest, ask me to turn on **Auto-add to project** for this repo in the board's Workflows page (it can't be copied or set from the command line). An assistant that opens an issue with `gh issue create` adds `--project "<project title>"`.

**5. Fill it.** Make one milestone per hand-in, with its due date. Open the first issues with an owner and a milestone each, and add any that were opened before the board existed:

```bash
gh issue list -R $ORG/$REPO --state all --limit 500 --json url -q '.[].url' |
  while read -r url; do gh project item-add $BOARD --owner $ORG --url "$url"; done
```

Then go through the issues with me and set Priority, Sprint and Due. Don't guess them.

**6. Write it down.** Put the board's link in the README, `AGENTS.md` and `knowledge/team.md`.

**Keeping it true:**
- The issue's owner moves it to In Progress when they start and In Review when the PR is ready. Merging a PR that says `Closes #N` closes the issue and moves it to Done.
- At the start of each sprint, choose the issues and set their Sprint that day. At the end, move what isn't done to the next sprint and say why in the issue.
- If the course marks Scrum, save the board at the end of each sprint with `gh project item-list $BOARD --owner $ORG --limit 500 --format json`, next to that sprint's review.

## Step 5: The day-1 contract

Before anyone builds a stage, agree the formats that pass between stages (columns, IDs, what "unknown" means) and write them into `common/contracts.py`, with a checker and decision record 0003. Every stage builds against the contract and sample data from day 1, so nobody waits for anybody. Changing the contract needs a new decision that supersedes it.

## Step 6: The first decisions

Write these on day 1, each as a short record:
- 0001: how the work is split (by pipeline stage, so each person owns a folder end to end);
- 0002: who owns what, and how owners were chosen;
- 0003: the day-1 contract;
- 0004: the workflow (this setup), and what it drops from earlier projects and why;
- 0005: data sources and licences;
- 0006: compute and API cost (which GPU, the budget, the daily cap, and no training on laptops).

## Step 7: Guides for the assistants

Put step-by-step guides in `.claude/skills/<name>/SKILL.md`. They are plain Markdown, so a member using any assistant (or none) can follow them:
- `start-task`: find the member's issue, check it is unblocked, read the related notes, decisions and findings, make the branch, write the plan into the issue with the member, move the issue to In Progress on the board.
- `log-learning`: one finding per file, the losing options included.
- `new-decision`: the next number, at least two options, supersede rather than rewrite.
- `finish-task`: check "Done when" literally by running things, check the write-up is complete (every number has a folder in `eval/results/` with a `run.md` and its log), run the checks, open the PR with the member (asking, not guessing, for the AI-use part), generate the change record, move the issue to In Review on the board.
- `summarize-transcript`: lecture, meeting or paper into a `knowledge/sources/` summary plus atomic notes.

`AGENTS.md` tells every assistant to:
- work in small steps and explain each one first;
- list the alternatives and failure cases, and test as many as it can on the stage's fixed test set;
- write each step down before committing;
- save every run's result and full log to `eval/results/<run>/` before reporting a number, as in Step 1's "Keep the proof of every run";
- write the smallest, plainest code that works, because the member must explain every line in the viva without AI.

## Step 8: Check before handing over

1. Clone fresh, turn on the hook, run the tests, the secrets check and the index check. All pass.
2. Open a test issue from the form and check it appears on the board as Todo. Run `start-task` on it, open a PR, generate its change record and merge it, and check the board moved it to Done. Then delete the test records and take the issue off the board.
3. Open the board: the link from the repo's Projects tab works, every open issue is on it, and the last sprint ends on the deadline.
4. Push and confirm CI is green.
5. Send the team one message: the repo link, the board link, `git config core.hooksPath .githooks`, and "start with `start-task` on your issue".

## Lessons from earlier setups

- Prosit 3 had separate plan files, change files and full frontmatter on every note. Ten days in, every merged PR was the lead's. The NLP capstone kept the records but made each one cheaper to write (decision 0004 there).
- The MLE capstone had one person update every index and the README by hand after each merge, so that parallel PRs did not conflict. Generated indexes with `merge=union` remove that job.
- Even with the lighter workflow, 67 of the NLP capstone's 71 merged PRs were the lead's. Cheap records don't make the work spread evenly, so when someone takes over another person's slot, write the handover as a decision, as the NLP capstone did (decisions 0009 and 0016), and credit work by issue.
- In NLP Prosit 2, an audit before the report found results that existed only in terminal output, in a temporary folder or on the server, so they couldn't be checked. Decision 0051 there made every result a file in `eval/results/`, and the NLP capstone's `AGENTS.md` carries the same rule.
- The MLE capstone ended every commit message with an `AI:` line, because the lecturer asked for it. Add it if the course asks. Otherwise the PR's AI-use section is enough.
- The SE capstone's board had no rule that adds new issues, and some never got there: two were missing on 3 Dec and another on 17 Dec. Its Sprint 5 backlog was written on day 5 of the sprint. So now issues add themselves, and the sprint is filled on its first day.

## Past setups

### ICS530 SE capstone: Twɛn, a virtual clinic queue (Nyansapo Systems, Nov to Dec 2026)
- Repo: https://github.com/ASU-MICS-2028/se-company-a-capstone
- Board: https://github.com/orgs/ASU-MICS-2028/projects/1, the one Step 4 copies, so don't delete it. 44 issues over five sprints, all Done by 18 Dec.
- One plan file per issue in `plans/`, one change file per PR with an AI-use table, and a bot that rebuilds the indexes on `main`.

### ICS554 NLP capstone: What Did My MP Say? (NLP Group 1, Nov to Dec 2026)
- Repo: https://github.com/ASU-MICS-2028/nlp-group-1-capstone (decision 0004, the workflow)
- The full skeleton above. By 18 Dec it held 19 decisions, 66 change records, 50 knowledge notes, 11 findings and 32 result folders.

### ICS553 MLE capstone: weekly flood warning for Ghana (MLE Group 1, Nov to Dec 2026)
- Repo: https://github.com/ASU-MICS-2028/mle-group-1-capstone
- Plan files in `plans/`, numbered change files with an AI-use table, indexes updated by hand after merge, an `AI:` line on every commit.
