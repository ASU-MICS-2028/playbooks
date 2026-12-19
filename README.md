# Playbooks

Prompts to paste into Claude Code (or any coding assistant) for the jobs every group project has. Each one came out of a real class project, and each ends with a log of the projects that used it.

| When | Playbook | What it does |
| --- | --- | --- |
| Day 1, before anyone writes code | [repo-setup.md](repo-setup.md) | Sets up the repo so tasks, decisions, results and AI use get written down as the work happens: issue and PR templates, generated indexes, a secrets check, CI. Also makes the project's GitHub board with sprints and views, copied from the SE capstone's |
| Before the presentation | [slide-deck.md](slide-deck.md) | Builds a story-led .pptx with its own palette, animations made in Remotion, speaker notes and a Q&A prep sheet, with every number traced to a file |
| Results are final, before hand-in | [simplification.md](simplification.md) | Cuts dead code and makes the rest plain enough to explain in a viva, then proves no reported number changed |
| End of the project | [final-readme.md](final-readme.md) | Turns the repo README into the project's front page: animations from the deck, pipeline and team diagrams, results, how to run it |
| Your app needs to be online | [deploy-on-coolify.md](deploy-on-coolify.md) | How to get into the class Coolify, the house rules for the shared server, deploying an app and a database, and a prompt that makes your repo deployable |
| You've trained a model and want it online | [serve-a-model.md](serve-a-model.md) | Train on Colab or Kaggle, keep the weights on Hugging Face Hub, shrink the model for a CPU and serve it on Coolify, plus a prompt that turns your model into a service |
| Anything written | [WRITING.md](WRITING.md) | The plain-English rules the other playbooks point to |

## How to use one

1. Open the playbook and copy everything below the `---` line.
2. Start a new Claude Code session in your project folder and paste it in.
3. Fill in the INPUTS block at the top (repo path, members, deadline, and so on). Leave a line blank if you don't know, and it will ask.
4. Read what it plans before it builds. The deck playbook shows you a story brief and a design brief first.

## Send back what you learn

Every playbook ends with a log ("Past decks", "Past READMEs" and so on). Add your project's entry, plus any fix to the prompt itself, as a PR here. The deck log matters most: a new deck must not reuse an archetype, palette or motif already listed, so the more decks in the log, the less our talks look alike.

## Not in here

Ashesi's slide and report templates are not in this public repo. Ask Joseph if you need them.
