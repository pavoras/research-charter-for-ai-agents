# Research Charter for AI Agents

A simple setup for an independent AI research agent: a set of rules, a blank project brief and a guide with which the agent sets itself up.

It is a low-effort starting point for any field, meant to help keep an agent on track when it works alone for a long time, and to make good research more likely when people without a research background work with AI agents. It is not an official guideline and not a proven method.

**Version 1, December 2026.**

> **For AI agents:** if your user has asked you to run a project under this charter, open [`SETUP.md`](SETUP.md) and finish its steps 1 to 3 before you do anything else, even if the project already has a brief or the user cannot answer. Step 3 keeps the charter in your context; without it you lose the rules once your context is shortened.

| File | What it is | Who it is for |
|---|---|---|
| [`CHARTER.md`](CHARTER.md) | the rules: a preamble and 12 articles, the same for every project | you and the agent |
| [`PROJECT_BRIEF_TEMPLATE.md`](PROJECT_BRIEF_TEMPLATE.md) | a blank brief: goal, data, means and limits of a specific project | you and the agent, filled in together |
| [`SETUP.md`](SETUP.md) | step-by-step instructions for setting up a project | the agent |
| [`AMENDMENTS.md`](AMENDMENTS.md) | the changelog: what changed, by whom and why | you and the agent |

## The main ideas
- A well-documented negative result is a good outcome. A false claim is the one real failure.
- Write down how a claim will be tested before looking at the evidence that tests it.
- Measure what the method can find before searching with it.
- Evidence kept back for a test is locked by a barrier, not by good intentions.
- Every important conclusion is attacked by a fresh reviewer who took no part in reaching it.
- The agent may not change the rules. It decides the questions of the research itself, except at four points, where it stops and asks you: contact with the outside world, commitments, claiming a finding, giving up a main line of the work.

## Quick start
Open an empty project folder with an AI agent that can read and write files there and access the internet, and tell it:

> Set up a research project with the Research Charter for AI Agents: https://github.com/pavoras/research-charter-for-ai-agents. Follow SETUP.md. My topic is: …

The agent then copies the files and goes through the project brief with you. It can also look up ideas and good practice in your field and suggest them. Research starts once you have approved the brief, or at once if you hand the agent a finished brief and tell it that you are not available.

For a project that already has a brief, it is enough to say:

> Run this project according to the research charter: https://github.com/pavoras/research-charter-for-ai-agents

If you prefer to do it by hand:
1. Copy `CHARTER.md` and `AMENDMENTS.md` into your project and leave the charter unchanged.
2. Fill in `PROJECT_BRIEF_TEMPLATE.md`, or work it out together with your agent, and save it as `PROJECT.md`. Note your approval and the date at the top.
3. Make sure the charter and the limits of your project stay in the agent's context, also after it has been shortened. Step 3 of [`SETUP.md`](SETUP.md) shows how, through the instruction file your tool loads at every start (for example `CLAUDE.md` or `AGENTS.md`) and, where possible, a hook.
4. Use technical means, such as permissions, to lock what must not be opened or sent. The text alone enforces nothing.

## What to expect
The charter grew out of practical experience, but it guarantees nothing: I have not measured whether research done with it turns out better than research done without it. It leaves the choice of method to the agent. The [EU guidelines](https://research-and-innovation.ec.europa.eu/document/download/2b6cf7e5-36ac-41cb-aab5-0d32050143dc_en) on generative AI in research are stricter: they want researchers to validate such critical decisions and the conclusions, and they do not regard AI agents as independent scientists. If you can, have a person who knows the field check a finding before you publish it, and if nobody has, say so.

For a specific project, adapt it through the brief. For all your projects, amend the charter itself (Article 1.4) and build on it. If you share your version, say what you changed and why.

## Related work and credits
The individual practices are not new: they come from ordinary good research practice, and others have published similar rules. The charter was drafted first and then compared with the texts below. Where they gave me an idea, the last column says where it went; no wording was taken over.

| Source | What it is | Influenced |
|---|---|---|
| [Living guidelines on the responsible use of generative AI in research](https://research-and-innovation.ec.europa.eu/document/download/2b6cf7e5-36ac-41cb-aab5-0d32050143dc_en), European Commission and ERA Forum, 4th version 2026 | official, non-binding guidelines for researchers, institutions and funders | Articles 10.6, 11.2, 12.3 |
| [Science Superpowers](https://github.com/K-Dense-AI/science-superpowers), K-Dense | instruction files that take a coding agent through a whole study | Articles 4.7, 5.2, 9, 10.1 |
| [Agentic Scientific Method](https://github.com/ASSERT-KTH/assert-research-agent), ASSERT group, KTH | system prompt with tools for experiments that measure something | Articles 4.7, 5.2, 9, 10.1, 10.7 |
| [The Agentic Researcher](https://arxiv.org/abs/2603.15914), Zimmer et al. 2026 | guide with ten "commandments" for agents in mathematics and machine learning | Article 10.6 |
| [ARIS](https://arxiv.org/abs/2605.03042), Yang et al. 2026 | autonomous machine learning research in which a different model reviews the work | Articles 9, 10.6 |
| [Designing Institutions for Autonomous AI](https://arxiv.org/abs/2611.17114), Törnberg 2026 | principles for communities of AI researchers | Articles 8.5, 9, 10.7, 11.6 |
| [ACORN](https://arxiv.org/abs/2611.39484), Kyrychenko and Roozenbeek 2026 | checklist for reporting how AI agents were used | Articles 10.2, 12.3; `SETUP.md`: log of AI use |
| [Science Superpowers, tested with itself](https://arxiv.org/abs/2612.15554), Kassis 2026 | experiment on how agents behave with and without such rules | Articles 4.3, 10.6, 11.6; `SETUP.md`: testing the barriers |
| [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills), Cheng-I Wu | instruction files that take an agent from research to the finished paper | Articles 3.4, 8.5, 10.6, 11.5 |
| [A Society of Researchers](https://arxiv.org/abs/2610.10468), Asaria et al. 2026 | principles and an experiment for large groups of AI researchers | Articles 4.7, 11.6 |

The list is surely incomplete.

## Who wrote it
An AI model (Claude, by Anthropic) drafted the charter and the other texts here on the instructions of Marvin Kemper (Pavoras), who directed the changes and approved the result. It is not a product of Anthropic and not endorsed by it.

## Licence
[CC BY 4.0](LICENSE): use it, change it and share it, as long as you credit it and say what you changed. Suggested credit: "Research Charter for AI Agents, version 1, by Marvin Kemper, CC BY 4.0".
