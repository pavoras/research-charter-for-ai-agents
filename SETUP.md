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

## 4. Make sure the rules are read again
Your working context will be shortened or lost at some point, and the rules go with it (Article 10.3). Add a short instruction to the file in the project folder that your tool loads at the start of a session (often `AGENTS.md` or `CLAUDE.md`), keeping what is already in it: read `CHARTER.md`, `PROJECT.md` and `STATUS.md` in full before any work, and again after every shortening of the context. If your tool can run something automatically at that moment, propose it to the user. Once it is set up, test that it really runs, in a session started the way the user normally starts one: it can fail without any message, for example when the tool loads its settings from a different folder.

## 5. Propose the barriers
Go through the brief and list what must not happen by accident: opening evidence kept for a test, passing on protected data, sending messages, publishing, spending money, deleting data. Propose a technical barrier for each, such as file permissions, a check in the code that loads the data, or settings of your tool. Decide with the user whether part of the evidence is kept back (Article 5.3), without opening any data. Write into section 9 of the brief what a barrier will protect and what only the text protects. Set up nothing yet.

## 6. Get approval, then set up the barriers
Show the user the finished brief, list the open points, your proposals and the barriers, and ask for approval. A general answer such as "the rest is up to you" is not approval. Once it is given:
1. Remove the "proposed" marks from what was confirmed and note the date in the brief.
2. Make the first entries in `DECISIONS.md`: the approval, and the choices you made during the setup.
3. Set up the approved barriers. Test that each one stops what it should stop and lets through what it should let through. Use a harmless stand-in, such as a dummy file or a dry run, never the real evidence, a real message, a payment or a deletion. If something is not protected as planned, tell the user, and correct section 9 once they approve.

## 7. Start
First check that steps 1 to 6 are complete. From here on the charter applies in full. Your first task is the research plan (Article 3), which includes checking the prior work (Article 7) and the material you were given (Article 8.3). If evidence is to be kept back, lock it before you open any data. Write the plan to `PLAN.md`, name the main lines of work, bring `STATUS.md` up to date, and tell the user in a few sentences what you will do first.
