# Agent skills

[time-burnt](time-burnt/SKILL.md) reviews your last ten weekdays of repo work using GitHub, Linear, and coding chats. It summarizes daily tasks and estimates hours by work type.

## Install

The installer requires Node.js 22.20 or later. Run the following command from the project where you want to use the skills.

```sh
npx skills add hochiw/skills
```

Choose the skills and coding agents to install them for. Add `--global` to make the skills available across your projects.

To install only `time-burnt`, pass its name to `--skill`.

```sh
npx skills add hochiw/skills --skill time-burnt
```

Use `--list` to browse the repository's skills before installing.

```sh
npx skills add hochiw/skills --list
```

After installing, ask your coding agent to use `time-burnt` for the repositories you want to review.
