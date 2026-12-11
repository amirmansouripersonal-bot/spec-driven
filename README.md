# spec-driven

Skill for writing a product spec with an AI agent, one small slice at a time.

The agent writes a constitution (`specs/mission.md`, `specs/tech-stack.md`, `specs/roadmap.md`), then for each roadmap phase a slice (`requirements.md`, `plan.md`, `validation.md`). It asks before writing, and it builds only when you ask.

## Install

Clone this repo into the personal skills folder.

Windows, PowerShell:

```powershell
git clone https://github.com/amirmansouripersonal-bot/spec-driven.git "$env:USERPROFILE\.cursor\skills\spec-driven"
```

macOS or Linux:

```bash
git clone https://github.com/amirmansouripersonal-bot/spec-driven.git ~/.cursor/skills/spec-driven
```

Open a new chat on the project you want to build and send:

```text
/spec-driven
```

If the slash name is not recognized, send: use the skill named spec-driven.
