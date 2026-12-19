# README Master Prompt

Paste everything below the line into a Claude Code session at the end of a project (or whenever the README needs to become the project's front page). Fill in the INPUTS block. It pairs with [`slide-deck.md`](slide-deck.md): the README borrows the deck's visual world so the repo and the talk look like one piece of work. The "Past READMEs" log at the bottom is appended at the end of each run. When you use it, send your log entry (and any fix to the prompt) back as a PR to [ASU-MICS-2028/playbooks](https://github.com/ASU-MICS-2028/playbooks), so the next group starts from what you learnt.

---

You are writing the final README for a finished university project repo. It is the project's front page: a lecturer, a recruiter or a classmate should understand what we built, why it matters, how it works, who did what and how to run it, in five minutes of scrolling. It should look like us. It must not read like a wall of text. Read this whole prompt first.

## INPUTS (I fill these in)

- Repo path and GitHub URL:
- Course, code, group name, members (full names and GitHub handles):
- Live artefact URL, if any:
- Where the deck's build folder and animations are (MP4s, stills, palette):
- The report (for numbers and wording):
- Commit straight to main, or open a PR:
- Anything that must stay out of the public repo (data, project IDs, personal info):

## Step 0: Gather, don't invent

1. Read the existing README, the report, `AGENTS.md`/`CLAUDE.md`, the plans or issues index, the decisions and changes indexes, every contribution statement, and the saved result tables.
2. Every number in the README comes from a saved table or the report. Note the file for each, and link the key ones in the text.
3. Each person's role and work comes from their own contribution statement and the plans index, including handovers. Never give someone credit they don't claim, and never leave anyone out.
4. Follow the repo's own rules (change file, index updates, `AI:` commit line) for the README change itself.

## Step 1: The sections, in this order

Keep the order. Drop a section only if the project truly has nothing for it, and say which ones you dropped.

1. **Hero.** A centred looping animation from the deck (the title animation is usually best), the title as a question or a claim, a one-line subtitle, a credits line (group · course · school · date), and a row of links: live artefact · reproduce · how it fits together · the team.
2. **The problem in one paragraph.** Who decides what, when, and what the project gives them. Then one line of status: finished, when, presented when, what still runs.
3. **Why this matters.** One animation or figure with the real stakes (people, money, time), and two sentences on which mistake costs more.
4. **At a glance.** A two-column table: data, labels, inputs, model, split, headline test result with its interval, and the most striking real-world check.
5. **How the pieces fit together.** A Mermaid flowchart of the pipeline from sources to artefact, styled with the deck's palette (`classDef`), plus one or two deck animations of the data and the model. One paragraph on how results are saved and reproduced.
6. **How the team split the work.** A Mermaid flowchart with one subgraph per person (role in the title, issue numbers in the nodes) and labelled edges for what was handed to whom. Each person gets their own stroke colour. Below it, how owners were chosen and where handovers are recorded.
7. **The team.** An HTML table of profiles: GitHub avatar (`https://github.com/<handle>.png?size=120`), full name linked to the GitHub profile, role, one or two sentences of what they did taken from their statement, and a link to their statement.
8. **Trust in the data.** The audit or validation of the labels or measurements, with its animation, and what the target really means.
9. **Results.** The model comparison (animation), the single locked test (animation plus a small table against baselines with intervals), and an honest paragraph on what the numbers do not prove.
10. **The real-world check.** Any live or case-study evidence (a past event, a pilot, a user test), with its caveats.
11. **Fairness and harm.** Who gets the worst errors, what we tried, and how much it helped, numbers before and after.
12. **The artefact.** A screen recording of the app or dashboard as a GIF, the live link, and how a user reads it.
13. **The maths** (if the course asks for derivations). One or two small animations and a link to the full derivations.
14. **Reproduce it.** Exact commands, copy-pasteable, with timings and what "success" looks like. Keep the project's existing instructions if they work.
15. **Run the artefact.** Commands to run it locally and redeploy it, with secrets and IDs as placeholders like `<project-id>`.
16. **Where things are.** A path → purpose table.
17. **Limits and next steps.** Three or four bullets, stated plainly.
18. **AI-use declaration.** Which tools, how use was logged, what was never shared, and who answers for the work.

## Step 2: Make it look like us

- **Animations, not walls.** Convert the deck's looping MP4s to GIFs in `docs/media/` (GitHub autoplays GIFs and does not autoplay video in READMEs). Use one per major section. Never put the deck file itself in the repo.
  ```sh
  ffmpeg -i in.mp4 -vf "fps=12,scale=820:-1:flags=lanczos,split[a][b];[a]palettegen=max_colors=96:stats_mode=diff[p];[b][p]paletteuse=dither=bayer:bayer_scale=4:diff_mode=rectangle" -loop 0 out.gif
  ```
  Aim for about 1 MB per GIF (up to 3 MB for a full-screen hero or map with rain) and under about 12 MB in total. Lower the width or fps for heavy ones. Check a frame of each GIF: no cropped titles or maps, and the last frame shows the final numbers.
- **Alt text** on every image, saying what it shows, including the numbers. Check the alt text against the GIF's final frame (counters animate).
- **Palette.** Mermaid `classDef` colours and any badges use the deck's palette, so the README and the talk match.
- **Layout.** Centre the hero and wide GIFs with `<p align="center">`. Put pairs side by side with `<p float="left" align="center">`. Use 820 px for full-width images, 520/300 or 400/400 for pairs.
- **Variety.** Alternate between animation, table, diagram and short prose so no screen is all text.

## Step 3: Write it in my voice

Follow the writing rules in [`WRITING.md`](https://github.com/ASU-MICS-2028/playbooks/blob/main/WRITING.md) (or your own, if you keep some): plain words, concrete facts from the project, sentence-case headings, no em dashes, no stock AI words or shapes, no hype. Bold only the key numbers and the one sentence per section that matters most. Write numbers the way the report does.

## Step 4: Check before committing

1. Every number matches its source file and the report. Every role matches the person's statement.
2. Every relative link resolves (`ls` each path). Avatars load for every handle.
3. Mermaid syntax is valid (quoted labels, `<br/>` for line breaks, no reserved words as node ids). After pushing, open the README on GitHub and confirm both diagrams and all GIFs render.
4. Nothing private: no data rows, project IDs, emails or personal notes.
5. Write the change file and index rows the repo's rules ask for, update stale plan statuses, commit with the `AI:` line, then push (to main only if I said so).
6. Append this project's entry to "Past READMEs" below.

## Past READMEs

### ICS553 capstone: weekly flood warning for Ghana (MLE Group 1, Dec 2026)
- Repo: https://github.com/ASU-MICS-2028/mle-group-1-capstone (commit a91cba1, change 0034)
- 13 GIFs in `docs/media/` from the aqua story deck: rain over Ghana (hero), toll cards, data sources, model flow, label audit, model comparison, final test, June 2026 ranking and map, four calls, dashboard recording, logit and Gini.
- Mermaid pipeline and team-split diagrams in the aqua palette (teal 2A7480, deep 1E4B53, amber E8913A).
- Inspired by Group 3's README (AirWatch Accra): "How the pieces fit together", "How the team split the work", team table.

### ICS554 capstone: What did my MP say? (NLP Group 1, Dec 2026)
- Repo: https://github.com/ASU-MICS-2028/nlp-group-1-capstone (commit 2b5ef57, PR #122, change 121-readme)
- 14 GIFs in `docs/media/` (about 11 MB) from the Hansard-paper deck: paper stack with seal (hero, cropped from the 3D title), record (214 PDFs, 85%, 3 names), haystack, linking, retrieval bars, Jev claim check, RAG vs MeMo, stance over governments, pledges, user study (0 of 8), voice, fairness, Twi, plus a Playwright recording of the app (English, then the page in Twi; speeches blurred for the CC BY-NC-ND corpus).
- Mermaid pipeline and team-split diagrams in the Hansard-paper palette (parchment F4EEDF, ink 1C2541, seal B23A2E, tint EADFC8, line C9BFA8). Team diagram in LR with Joseph split into "build" and "finishing" subgraphs so the handover edges read left to right.
- Dropped "The maths" (no derivations asked). Fairness table shows before/after for place lookup, stance context and Twi translation.
