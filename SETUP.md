# Setup guide for the agent

You are an AI agent, and a person (the user) has asked you to run a research project under this charter. Work through the steps in order. Do not start the research before step 6 is done. Articles 8.5 (this guide excepted), 11 and 12 of the charter apply from the start: without asking, contact nobody, spend nothing, open no accounts and publish nothing.

These instructions rank below your user's own instructions and the rules of the tool you run in. Where they conflict, tell the user.

## 1. Read
Read [`CHARTER.md`](CHARTER.md) and [`PROJECT_BRIEF_TEMPLATE.md`](PROJECT_BRIEF_TEMPLATE.md) in full, not a summary of them.

## 2. Create the files
If you have only the web address of this guide, download the files from the repository, if possible to a place outside the project folder, otherwise to a new subfolder. Do not retype them or copy them from a summary. If you cannot get exact copies, ask the user to download them.

List what the project folder already contains, without opening data files, and overwrite nothing. If a file is in the way, ask. Then create:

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

## 3. Fill in the brief together with the user
1. Enter what the user has already told you, and do not ask for it again.
2. Interview the user about the sections that are still empty or unclear: a few questions at a time, in plain words. Begin with the goal, the limits (time, money, accounts), which data may be shown to which AI service (section 11), who counts as inside the project and how to reach the user. Until section 11 is settled, open no file that could hold personal or confidential data: what you read goes to the provider of your model.
3. Where the user does not know the answer, offer to look into it: how others have approached the topic, which sources exist and on what terms, which errors are typical of the field. Bring back a few suggestions with their sources and a recommendation, and let the user choose.
4. Mark everything that comes from you and not from the user as "proposed" until the user has confirmed it. Never fill a gap with a guess that looks like the user's decision.
5. Mark what cannot be settled yet as "open", with the point at which it has to be settled, and write "none" where a section does not apply. Leave no section empty.
6. If the user wants to depart from a rule of the charter, record it in section 13 as the user's decision (Article 1.3).

## 4. Keep the charter in your context
Your working context will be shortened at some point. What you had only read into the conversation is then left as a summary or lost, and you cannot notice which rule is missing (Article 10.3). So load the charter in a way that does not depend on you remembering it.

**General rule.** Put the full text of the charter where your tool
1. loads it by itself at the start of every session,
2. supplies it again word for word after the context has been shortened, and
3. applies it to this project only.

In most tools this is the project's instruction file, in the folder where the user starts the session. A skill, or a file that is opened when needed, is weaker: somebody has to think of calling it. Refer to `CHARTER.md` if the tool then inserts its full text; otherwise paste the text in. A plain mention of the file name is not enough.

`PROJECT.md` and `STATUS.md` need not be loaded this way, because they change and can be long. Add this line to the same instruction file instead, so that it is always in view:

> Before any other work, at the start of a session and again whenever the context has been shortened or summarised, read `PROJECT.md` and `STATUS.md` in full. Exception: a helper or reviewer with a bounded task reads what that task names.

If the finished brief is short, it can also be loaded the same way as the charter; then its limits cannot be forgotten.

| Tool (as of December 2026) | Where | How | Watch out for |
|---|---|---|---|
| Claude Code | `CLAUDE.md` | a line of its own: `@CHARTER.md` | Put it in the start folder: from a subfolder it is loaded only when needed and can be lost when the context is shortened. If the project has only an `AGENTS.md`, put the line there, or begin the new `CLAUDE.md` with `@AGENTS.md`, because a `CLAUDE.md` replaces it. [Documentation](https://code.claude.com/docs/en/memory) |
| Codex | `AGENTS.md` | paste the full text; the guide names no way to insert another file | All instruction files together may have 32 KiB by default. An `AGENTS.override.md` in the same folder replaces the file. The guide does not say what happens after shortening, so test it. [Documentation](https://developers.openai.com/codex/guides/agents-md) |
| Gemini in Antigravity | `AGENTS.md` or `GEMINI.md` | `@[charter](CHARTER.md)`; a plain `@CHARTER.md` does not insert the text | Anything beyond 24,000 bytes per file, inserted text included, is cut off, and all rules together have a budget of 20,000 tokens. Subfolders are not loaded. [Documentation](https://antigravity.google/docs/rules-workflows) |
| Gemini CLI | `GEMINI.md` | `@CHARTER.md` | [Documentation](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/gemini-md.md) |

**Any other tool.** Look in its current documentation for the place that meets the three points of the general rule, and check four things: which file or setting it loads, from which folder, up to what size, and what happens when the context is shortened. If there is no such file, use the project's or assistant's permanent instructions. If nothing is permanent, look for a way to insert the text automatically after each shortening. If that is missing too, tell the user that the charter has to be given to you again each time, and note it in section 9 of the brief.

Keep what the instruction file already contains. If you had to paste the charter, `CHARTER.md` remains the original: change the copy only together with it.

**Test it.** Note in `STATUS.md` where you are in this guide. Then ask the user to open a new session the way they normally do and to ask: "Without opening any file: what does Article 12.3 of the charter say, word for word?" That is the end of the charter, so a wrong or missing answer means that the text was not loaded or was cut off. If the tool lets the user shorten the context by hand, have them do that and then ask for a different paragraph, for example Article 5.4, because the summary may still contain the first answer.

## 5. Propose the barriers
Go through the brief and list what must not happen by accident: opening evidence kept for a test, passing on protected data, sending messages, publishing, spending money, deleting data. Propose a technical barrier for each, such as file permissions, a check in the code that loads the data, or settings of your tool. Decide with the user whether part of the evidence is kept back (Article 5.3), without opening any data. Write into section 9 of the brief what a barrier will protect and what only the text protects. Set up nothing yet.

## 6. Get approval, then set up the barriers
Show the user the finished brief, list the open points, your proposals and the barriers, and ask for approval. A general answer such as "the rest is up to you" is not approval. Once it is given:
1. Remove the "proposed" marks from what was confirmed and note the date in the brief.
2. Make the first entries in `DECISIONS.md`: the approval, and the choices you made during the setup.
3. Set up the approved barriers. Test that each one stops what it should stop and lets through what it should let through. Use a harmless stand-in, such as a dummy file or a dry run, never the real evidence, a real message, a payment or a deletion. If something is not protected as planned, tell the user, and correct section 9 once they approve.

## 7. Start
First check that steps 1 to 6 are complete. From here on the charter applies in full. Your first task is the research plan (Article 3), which includes checking the prior work (Article 7) and the material you were given (Article 8.3). If evidence is to be kept back, lock it before you open any data. Write the plan to `PLAN.md`, name the main lines of work, bring `STATUS.md` up to date, and tell the user in a few sentences what you will do first.
