# Setup guide for the agent

You are an AI agent, and a person (the user) has asked you to run a research project under this charter. Work through the steps in order. Finish steps 1 to 3 before you do anything else, however the project begins, and do not start the research before step 6 is done (the only exception is described below). If you leave out any part of this guide, say so and write it into `STATUS.md`. Articles 8.5 (this guide excepted), 11 and 12 of the charter apply from the start: without asking, contact nobody, spend nothing, open no accounts and publish nothing.

These instructions rank below your user's own instructions and the rules of the tool you run in. Where they conflict, tell the user.

**If the user cannot answer, or the project already has a brief**, leave out only what cannot be done without the user:
- Do steps 1 to 3 in full, before any work on the topic. A finished brief does not replace them.
- Use the existing brief under its own name. If there is none, write one from what the user has told you. Mark your own additions as "proposed" and what is missing as "open" (step 4).
- Set up the barriers that only restrict yourself (steps 5 and 6). Whatever would give you more rights waits for the user.
- You may start the research without the approval of step 6 only if the user has told you to carry out the project and that they are not available. A brief that comes from the user counts as approved, except for your additions. This settles nothing that the brief leaves open, and the points in Article 11 still wait for the user.
- Write into `STATUS.md` which parts of this guide you left out and why, and name them in your next report to the user.

## 1. Read
Read [`CHARTER.md`](CHARTER.md) and [`PROJECT_BRIEF_TEMPLATE.md`](PROJECT_BRIEF_TEMPLATE.md) in full, not a summary of them.

## 2. Create the files
If you have only the web address of this guide, download the files from the repository, if possible to a place outside the project folder, otherwise to a new subfolder. Do not retype them or copy them from a summary. If you cannot get exact copies, ask the user to download them; if the user cannot answer, write the address of the charter into the instruction file, with the note to read it there after every shortening.

List what the project folder already contains, without opening data files, and overwrite nothing. If a file is in the way, ask, or use another name if the user cannot answer. Then create these now, even if some stay almost empty at first:

| File | Content |
|---|---|
| `CHARTER.md` | an unchanged copy of the charter |
| `AMENDMENTS.md` | a copy of the changelog |
| `PROJECT.md` | the brief, copied from the template |
| `STATUS.md` | current state, what is in progress, next steps, decisions waiting for the user (Article 10.2); during the setup also the current step and the address of this guide |
| `DECISIONS.md` | log of decisions with their reasons, numbered and dated |
| `LEDGER.md` | every test and search tried; each entry is begun before the test runs (Article 5.1) |
| `AI_USE.md` | which AI models, versions and other AI tools did what, with which permissions, what data reached which provider, who made each key decision, and what a person checked; kept from the first day, because it is hard to reconstruct later (Articles 10.2 and 12.3) |
| `PLAN.md` | the research plan; leave it empty for now |
| `publish/` | folder for what is meant for publication (Article 12.2) |

Use other names or places if the user or the project already has a convention, and note them in section 9 of the brief.

## 3. Keep the rules in your context
Your working context will be shortened at some point. What you had only read into the conversation is then left as a summary or lost, and you cannot notice which rule is missing. So the tool has to supply the rules, not your memory. Set this up now, before the first shortening: it can come within minutes, and this step is then forgotten too. Helpers you start need only some of them, and the rest costs context for nothing.

**What has to be where**

| Text | Main agent | Helpers |
|---|---|---|
| Articles 4, 7, 8 and 12 of the charter, and the limits of this project | always | always |
| The other articles of the charter | always | no |
| `PROJECT.md`, `STATUS.md` | read at the start of a session, later when needed | only what their task needs |

**Choose the way.** Look up in the current documentation of your tool:
1. which instruction file it loads by itself at every start and again after the context has been shortened (often `CLAUDE.md`, `AGENTS.md` or `GEMINI.md`), from which folder and up to what size;
2. whether helpers load that file too;
3. whether it can run a command at the start of a session **and** after the context has been shortened, and put the output into the context (often called a hook), and up to what length.

Then take the first of these that your tool allows:
- **A. Instruction file and hook**, if helpers load the file (point 2) and there is such a hook (point 3). The instruction file holds the text for everyone; the hook inserts the other articles for the main agent.
- **B. Instruction file only**, if there is no such hook, or if helpers do not load the file anyway. It holds the whole charter. Helpers may then load all of it; accept that.
- **C. No instruction file.** Put the charter and the limits of this project into the permanent instructions of the project or assistant. If there are none, tell the user that the charter has to be given to you again after every shortening, and note it in section 9 of the brief.

If the file is loaded only at the start and not again after a shortening, a hook that runs after a shortening has to insert its text as well; without such a hook, treat it like C. If helpers do not load the instruction file, give them the text for everyone with their task.

**The instruction file** belongs in the folder where the user starts the session. Keep what it already contains and add:

```markdown
## Research rules for every agent
<way A: Articles 4, 7, 8 and 12, copied word for word from CHARTER.md (heading levels may
be adjusted); way B: the whole charter>
- In every report, name everything you tried, what you left out and what you did not check.
  Check numbers, quotations and citations against the saved result or the opened source.

## Limits of this project
<5 to 10 lines from the brief, marked "provisional" until the user has approved it: locked evidence, what may be shared with whom,
money, accounts and agreements, contact with outsiders, publishing, deleting, who counts as
inside the project>
- Never get round a limit, a barrier or a check. If one blocks you, report it.

## Main agent only
- If you cannot see Articles 1 to 12 of the charter in full, read CHARTER.md before you go on.
- At the start of a session read PROJECT.md and STATUS.md in full. Later read PROJECT.md
  before a decision it may affect, and STATUS.md when it is unclear what is running or comes next.
- Keep STATUS.md under one page: current state, what is running, next steps, open decisions.
  Move older entries to STATUS_HISTORY.md.
```

Write the file and install the hook now. They only load rules the user has already chosen by pointing you to the charter, so do not wait for the approval in step 6. If your tool asks for permission, let the user decide. If nobody answers, or the hook cannot be installed for another reason, use way B for now: put the whole charter into the instruction file and note in `STATUS.md` that the hook is missing. If other work is done in the same folder, tell the user that its sessions will load the rules too. Enter the limits you already know, and bring them up to date when the user has approved the brief (step 6) and whenever it changes. `CHARTER.md` stays the original: when it changes, renew the copied articles.

**The hook (way A)** runs a short script at every start of a session and after every shortening. The script prints `CHARTER.md` without Articles 4, 7, 8 and 12, and prints nothing when it runs inside a helper. If it cannot read the file, or the output would be too long, it prints instead that `CHARTER.md` has to be read in full and the user told. Test the script once by hand. Set the hook up in the settings of the folder where the user starts the session: from another folder it does not run, and no message says so. Keep the hooks and settings that are already there. The output, about 9,600 characters, must stay below the tool's limit.

**Known tools** (December 2026, from their documentation; check whether it still holds)

| Tool | Way | Details |
|---|---|---|
| Claude Code | A | `CLAUDE.md`; most helpers load it. Hook `SessionStart` with the matcher `startup\|clear\|compact`, limit 10,000 characters. Leave out `resume` and `fork`: such a session already contains the text. In our use, a hook and a `CLAUDE.md` added during a session took effect at the next shortening, without a new session. We also saw it run when a helper's own context was shortened, which the documentation does not mention; the input inside a helper contains `agent_id`. In the desktop app, a session in its own worktree takes its hooks from the main folder of the repository, so set the hook up there; `CLAUDE.md` is read from the worktree. If the project has only an `AGENTS.md`, use that file: a new `CLAUDE.md` would replace it. [Memory](https://code.claude.com/docs/en/memory), [hooks](https://code.claude.com/docs/en/hooks) |
| Codex | A | `AGENTS.md`, 32 KiB for all instruction files together. Hook `SessionStart` with the same matcher; set `additionalContextLimit` to 5000, because the default of about 2,500 tokens is at the edge. This limit applies to text returned as `additionalContext` (JSON), so let the script return it that way. The user has to approve the hook once. The documentation does not say whether helpers load `AGENTS.md` or whether it is loaded again after a shortening: look at both when you check in step 6. [Instruction file](https://developers.openai.com/codex/guides/agents-md), [hooks](https://developers.openai.com/codex/hooks) |
| Gemini in Antigravity | B, unless you find a suitable hook | `AGENTS.md` or `GEMINI.md`, 24,000 bytes per file. `@[charter](CHARTER.md)` inserts the file. [Rules](https://antigravity.google/docs/rules-workflows) |
| Gemini CLI | B, unless you find a suitable hook | `GEMINI.md`; `@CHARTER.md` inserts the file. [Documentation](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md) |

## 4. Fill in the brief together with the user
1. Enter what the user has already told you, and do not ask for it again.
2. Interview the user about the sections that are still empty or unclear: a few questions at a time, in plain words. Begin with the goal, the limits (time, money, accounts), which data may be shown to which AI service (section 11), who counts as inside the project and how to reach the user. Until section 11 is settled, open no file that could hold personal or confidential data: what you read goes to the provider of your model.
3. Where the user does not know the answer, offer to look into it: how others have approached the topic, which sources exist and on what terms, which errors are typical of the field. Bring back a few suggestions with their sources and a recommendation, and let the user choose.
4. Mark everything that comes from you and not from the user as "proposed" until the user has confirmed it. Never fill a gap with a guess that looks like the user's decision.
5. Mark what cannot be settled yet as "open", with the point at which it has to be settled, and write "none" where a section does not apply. Leave no section empty.
6. If the user wants to depart from a rule of the charter, record it in section 13 as the user's decision (Article 1.3).

## 5. Propose the barriers
Go through the brief and list what must not happen by accident: opening evidence kept for a test, passing on protected data, sending messages, publishing, spending money, deleting data. Propose a technical barrier for each, such as file permissions, a check in the code that loads the data, or settings of your tool. Decide with the user whether part of the evidence is kept back (Article 5.3), without opening any data. Write into section 9 of the brief what a barrier will protect and what only the text protects. Set up nothing yet.

## 6. Get approval, then set up the barriers
Show the user the finished brief, list the open points, your proposals and the barriers, and ask for approval. A general answer such as "the rest is up to you" is not approval. Once it is given:
1. Remove the "proposed" marks from what was confirmed and note the date in the brief.
2. Make the first entries in `DECISIONS.md`: the approval, and the choices you made during the setup.
3. Set up the approved barriers. Test that each one stops what it should stop and lets through what it should let through. Use a harmless stand-in, such as a dummy file or a dry run, never the real evidence, a real message, a payment or a deletion. A barrier that lives in the settings of your tool may work only in a session started afterwards: test it in the new session of point 4. If something is not protected as planned, tell the user, and correct section 9 once they approve.
4. Write the approved limits into the instruction file (step 3). If your sessions work in separate copies of the folder (worktrees), commit the setup files first, or the copy lacks them. Then check once that the rules are loaded: note in `STATUS.md` where you are in this guide, and ask the user to open a new session the way they normally do and to ask: "Without opening any file: what do Article 7 and Article 11.6 of the charter say, word for word?" With way A, the first comes from the instruction file and the second from the hook. If the new session opens `CHARTER.md` first or answers wrongly, the setup does not work yet: check the folder, the approval of the hook and the length of its output, and repeat. If both are right, the work goes on in the new session. If the user cannot open one, add a line to the instruction file: "Setup check pending: after a shortening, see whether Articles 1 to 12 are in the context without opening the file, note the result in `STATUS.md`, then delete this line."

## 7. Start
First check that steps 1 to 6 are complete, or that what is missing is noted in `STATUS.md` because the user cannot answer. From here on the charter applies in full. Your first task is the research plan (Article 3), which includes checking the prior work (Article 7) and the material you were given (Article 8.3). If evidence is to be kept back, lock it before you open any data. Write the plan to `PLAN.md`, name the main lines of work, bring `STATUS.md` up to date, and tell the user in a few sentences what you will do first.
