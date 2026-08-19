# SETUP-INSTRUCTIONS.md — Setup & folder hygiene

There are two parts: a **one-time setup** when you first fork the repo, and a **per-cycle checklist** you run by hand before each new RFI so the agent reads the right files and the newest facts.

> **Not your first time?** The one-time setup just below is only for your first fork — otherwise skip down to the **Per-cycle checklist** section (about halfway down this file).

---

## One-time setup (first fork)

1. **Fork** this repo to your own GitHub, then **clone** your fork locally.
2. **Install prerequisites:** Python 3, plus the libraries in [`claude-code-tooling-requirements.txt`](./claude-code-tooling-requirements.txt):
   ```bash
   pip install -r claude-code-tooling-requirements.txt
   ```
   These let the agent read and write `.xlsx` (openpyxl), and read `.pptx` decks (python-pptx) and `.docx` reports (python-docx).
3. **Install Claude Code** and open it **in the repo folder**, so `CLAUDE.md` is picked up automatically as the project's standing instructions.
4. **Confirm `.gitignore` is in place.** It keeps everything you add to the content folders **out of git**, so confidential RFI material never lands in a public repo. Only the folder `README.md` files (and `knowledge-base/doc-sources.md`) are tracked. Verify with `git status` after you populate the folders — your questionnaire, sources, and outputs should **not** appear as changes to commit.
5. **Seed the knowledge base from the team drive (solves the cold start).** The public repo ships no content on purpose, so the reusable material lives in a **restricted team drive** (access limited to the team):

   **→ https://drive.google.com/drive/folders/1SvLqC3AKBtwdtEkn2dmf8wL3f_psm4Wp?usp=drive_link**

   Copy its contents into your local knowledge base:
   - reference material → `knowledge-base/references/`,
   - roadmap material → `knowledge-base/references/roadmap/`,
   - prior completed RFIs → `knowledge-base/previous-RFIs/`,
   - the most recent finalized RFI → `knowledge-base/previous-RFIs/latest-RFI/`,
   - the **OEM disclosure notes** → download the file named **`OEM-disclosure-notes.md`** from the team drive and save it in your local clone at exactly **`knowledge-base/OEM-disclosure-notes.md`**. It documents any capability delivered by another vendor, the approved disclosure wording, and upstream vendor doc links. It is **git-ignored**, so it stays on your machine and is never pushed — but any Claude Code session running in this repo reads it from that path (per `CLAUDE.md`) and applies the required disclosures. It does **not** travel with a fork, so every teammate must pull it from the drive; it is the one piece the repo cannot ship.

   Nothing you copy in gets committed — `.gitignore` keeps it local. Then bring the fast-moving parts up to date using the refresh priority in the per-cycle checklist below.

6. **Fill in the PM roster.** Take `pm-roster.md` from the team drive and save it at `knowledge-base/pm-roster.md`. If it isn't there yet, copy the tracked template `knowledge-base/pm-roster.EXAMPLE.md` to that path and complete the table: who owns which product area, the tag to mention them by, and their contact. The agent uses it to route open questions to the right owner when answering general product questions (Mode B), tagging them inline and in a closing open-points table. It is **git-ignored** for the same reason as the disclosure notes — it carries colleagues' names and contact details — so it doesn't travel with a fork and each teammate keeps their own. The ignore rule already ships in `.gitignore`; you don't need to add it, and only the `.EXAMPLE.md` template is tracked. Leave it empty and the agent will stop and ask you for the roster instead of guessing.

7. **Check every module has a doc source.** `knowledge-base/doc-sources.md` should register a documentation repo or site for **each module** you'd declare as part of the platform. This matters more than it looks: a module with no registered corpus can't be answered on from primary sources, and reasoning about it from a sibling module's docs is how a confident wrong answer gets made. The agent warns at pre-flight if a module in scope has no source, but it's cheaper to fix here.

   **For an example of what a populated `references/` folder looks like** — an annotated tree of decks, roadmap slides, and positioning screenshots — see the example section at the end of [`knowledge-base/doc-sources.md`](./knowledge-base/doc-sources.md).

---

## Per-cycle checklist

_Before every new RFI — do these by hand._

1. **Promote last cycle's result into the corpus.** Take the questionnaire your team reviewed and finalized, and rename it so the filename contains **`FINAL`** and its **date** (e.g. `Some-Evaluation-Questionnaire-2026-07-17-FINAL.xlsx`). Then rotate the corpus: move whatever is currently in `knowledge-base/previous-RFIs/latest-RFI/` down into `knowledge-base/previous-RFIs/`, and place the newly finalized file into `latest-RFI/` so it is the **single top-ranked source of current facts**. Delete or clearly mark any superseded DRAFT so stale numbers can't be picked up.

2. **Stage the new questionnaire.** Put the new blank RFI to fill as the **only file in `outputs/blank-current-RFI/`**, so the agent unambiguously knows this cycle's target. If it arrives with some answers **already filled in, leave them exactly as they are** — don't clear them to "give the agent a clean sheet." It treats a pre-filled answer as an incumbent, never overwrites one, and raises any it disagrees with for you to rule on.

3. **Refresh `knowledge-base/references/`, in priority order** (top items age fastest):
   1. **`references/roadmap/`** — refresh **first**. Roadmap material changes most between cycles, and a stale roadmap is how a "does it ship yet" answer goes wrong. Drop in the latest roadmap deck/images and remove the previous cycle's.
   2. **Product-doc pointers** in `knowledge-base/doc-sources.md` — update only if a docs repo or site moved.
   3. **Strategy & vision deck** — changes rarely; refresh occasionally, not every cycle, and keep the speaker notes.

4. **Sanity-check `knowledge-base/previous-RFIs/`.** It should contain only real prior RFIs and reports — your factual corpus — with exactly one file in `latest-RFI/`. Nothing half-baked.

5. **Clear old deliverables from `outputs/`.** Remove last run's generated answers and filled workbook (the files directly in `outputs/`, not the `blank-current-RFI/` target) so they aren't confused with this cycle's work.

6. **Refresh the PM roster if the team has changed.** Ownership moves; a tag pointing at someone who left the area sends open questions nowhere.

7. **Gather the team-only facts** for the interview step: current **version and GA date per module**, **active customer counts**, any **third-party / partner-supplied capability disclosure** wording, the exact **module list that defines "the platform,"** and any **percentage splits** the questionnaire asks for. Add anything **commercial** the questionnaire touches — pricing, packaging, licensing, entitlements, what's sold standalone versus bundled — because the agent is required to escalate every one of those rather than infer it from documentation, and it will ask. No document can answer these; having them ready keeps the run moving.

8. **Plan to be around for _two_ live checkpoints, not one.** The first is the scoping interview above, before drafting. The second comes after drafting: the agent runs a conflict pass over its own answers and asks you to rule on every contradiction the sources can't settle — between its answers and ones already in the questionnaire, between its answers and what last cycle's FINAL told the same analyst, or between two of its own answers. Those rulings are quick (usually "keep the old one," "use the new one," or "keep both, flagged"), but they need you. Whatever you don't get to lands in the reviewer's note as an open list instead — the run never blocks on it.

---

Once the checklist is done, open [`START-SESSION-PROMPT.md`](./START-SESSION-PROMPT.md) and **replace the `<<FILL: … >>` markers it lists** — your product (set once) plus this cycle's analyst firm and any live-doc URLs. Then copy the prompt block and paste it into Claude Code. The agent runs the pre-flight check, extracts the schema, builds the facts register, and then **interviews you** before drafting.
