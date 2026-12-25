# Rules

Coding rules (Java, Kotlin mobile, Go, TypeScript, React and React Native) for use with [Claude Code](https://claude.com/claude-code). A CLI installs the package you choose into your project as [skills](https://code.claude.com/docs/en/skills), which Claude Code loads by description, only when needed.

## Requirements

- Node.js >= 18

## Installing the rules

At the root of the project where you want to use the rules, run:

```bash
npx @thallyssonklein/rules install <package>
```

Example:

```bash
npx @thallyssonklein/rules install typescript-hexagonal
```

To see the available packages:

```bash
npx @thallyssonklein/rules list
```

If you prefer, install the CLI globally and use the `rules` command:

```bash
npm install -g @thallyssonklein/rules

rules list
rules install typescript-hexagonal
```

The `rules-` prefix in the package name is optional (`typescript-hexagonal` and `rules-typescript-hexagonal` work the same).

## What happens during installation

| Content | Default destination |
| --- | --- |
| Each rule in the package | `.claude/skills/rule-<name>/SKILL.md` |
| `design-patterns/overview.md` | `.claude/skills/rule-design-patterns/SKILL.md` |
| Other design patterns | `.claude/patterns/` |

At the start of a session, only the name and description of each skill enter the context. The text of a rule is loaded when Claude judges that its description matches the task. The pattern files are read only when the design patterns skill says so.

Since the choice is Claude's, a rule may not be loaded when it should be. If one must always apply (the verify-after-edit one, for example), mention it in the project's `CLAUDE.md`.

The descriptions of all skills share a limited space in the context. If you have many skills installed, Claude Code may omit some descriptions; in that case, increase `skillListingBudgetFraction` in `settings.json` (for example, `0.02`).

Files that already exist at the destination **are not overwritten**, unless you use `--force`.

### Coming from version 0.8.0 or earlier

Those versions copied the rules to `.claude/rules/`, which is loaded in full in every session. After installing again, delete from there the files the installer lists.

## Options

| Option | Description | Default |
| --- | --- | --- |
| `--dest <dir>` | Destination directory for the skills | `.claude/skills` |
| `--patterns-dest <dir>` | Destination directory for the design patterns | `.claude/patterns` |
| `--force` | Overwrite existing files | off |

Example with options:

```bash
npx @thallyssonklein/rules install react-native-full --force
```

The design patterns skill points to `.claude/patterns/`. If you change `--patterns-dest`, adjust the path in it.

## Available packages

| Package | Description |
| --- | --- |
| `golang` | Go |
| `java-no-hexagonal` | Java without hexagonal architecture |
| `java-legacy-no-hexagonal` | Legacy Java without hexagonal architecture |
| `java-legacy-no-hexagonal-design-patterns` | Legacy Java without hexagonal, with design patterns |
| `kotlin-mobile` | Kotlin mobile |
| `kotlin-mobile-design-patterns` | Kotlin mobile with design patterns |
| `typescript-hexagonal` | TypeScript with hexagonal architecture |
| `typescript-no-hexagonal` | TypeScript without hexagonal architecture |
| `typescript-design-patterns` | TypeScript with design patterns |
| `reactjs-base` | React (base) |
| `reactjs-base-design-patterns` | React (base) with design patterns |
| `reactjs-full` | React (full) |
| `reactjs-full-design-patterns` | React (full) with design patterns |
| `react-native-base` | React Native (base) |
| `react-native-base-design-patterns` | React Native (base) with design patterns |
| `react-native-full` | React Native (full) |
| `react-native-full-design-patterns` | React Native (full) with design patterns |

The always up-to-date list is in `rules list`.

## Installing from a clone

To install without npm, run the installer from inside your project:

```bash
git clone https://github.com/thallyssonklein/Rules.git
cd my-project
node ../Rules/bin/install.js install golang
```

Copying a package folder straight into `.claude/` does not generate the skills.

## License

[MIT](LICENSE)
