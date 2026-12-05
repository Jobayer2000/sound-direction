# Sound Direction

An open Agent Skill for editing and reviewing sound, music, and on-screen text in narrative, factual, educational, and promotional films. It turns a brief, script, or available cut into a sound treatment, editable cue sheet, or prioritized review.

## Install in Claude

Upload **sound-direction.zip** in **Customize → Skills** and enable it. If starting from repository source, compress the **sound-direction** directory itself so the archive opens to one folder named **sound-direction**, with **SKILL.md** inside. For Claude Code, copy the **sound-direction** directory under **.claude/skills/** in the desired project, or use the appropriate user skill location from the official documentation.

[Claude custom skill instructions](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) · [Agent Skills specification](https://agentskills.io/specification)

## Try it

> Use Sound Direction to spot a three-minute investigation with an interview, a disputed claim, a highlighted memo, and a right of reply. Use beat names until I supply the cut.

> I edit Bengali explainers. Review animated lower thirds, a chart comparison, and a typewriter text reveal with no timestamps. Explain how to test this on a phone.

> Offer two audio treatments for a dialogue-light fiction scene and specify what leads the mix, where music stops, and what the editor should test.

The skill responds in your language. English reference files support public contribution. It works from supplied material and marks unavailable media, illustrative timings and unknown license terms. It ships as text instructions and examples.

## Repository

- **sound-direction/** contains the uploadable skill, its five reference guides, and the license.
- **CONTRIBUTING.md** describes how to add or revise a treatment and test changes.
- **LICENSE** is the MIT license for the project materials. Audio examples are described in text.

For a new GitHub repository, extract the source archive and place its contents at the repository root. Keep the Claude upload ZIP as a release asset if you want a one-click install download.
