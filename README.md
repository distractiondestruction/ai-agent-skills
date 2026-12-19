# AI agent toolkit from DistractionDestruction

Free AI agent skills to help you build with AI. Useful for small business owners and individual builders who want additional engineering resources, regardless of their background.

## Skills

AI coding is changing quickly, and AI agent skills help you direct development and move from vibe coding to shaping the AI's output into useful software. The skills available in this repository are designed to be small and point AI in a better direction, keeping you in the driver's seat. They work with all the main AI tools and can be used in your chat, code editor or AI desktop coding app. More skills are coming soon and will cover documentation, security pointers and ways to improve the development process.

### Security

**supply-chain-audit**: analyse your JavaScript/TypeScript project setup and minimise your chance of a supply-chain attack. JavaScript package managers have improved a lot recently and offer better security when used properly. The skill reports findings and suggestions on how to improve your setup.

## Quick start

To get the skills, install the whole pack with the [`skills` CLI](https://skills.sh). It works with Claude Code, Codex, Cursor, OpenCode and 70+ more AI coding agents.

```
npx skills add distractiondestruction/ai-agent-skills
```

If you want individual skills:

```
npx skills add distractiondestruction/ai-agent-skills --skill supply-chain-audit
```

### Alternatively, install as a plugin

You can also install the skill pack as a plugin for Claude Code or Codex if you prefer it over the universal `skills` CLI. Expand the steps for your tool.

<details>
<summary><strong>Claude Code</strong></summary>

```
/plugin marketplace add distractiondestruction/ai-agent-skills
/plugin install dd-agent-toolkit@dd-agent-toolkit
```

</details>

<details>
<summary><strong>Codex</strong></summary>

```
codex plugin marketplace add distractiondestruction/ai-agent-skills
codex plugin add dd-agent-toolkit@dd-agent-toolkit
```

You can also install it from `/plugins` inside a Codex session once the marketplace is added. The skills are available from the next Codex session.

</details>

## Usage

After you install the skills, your AI agent uses them when your prompt matches the skill's purpose or when you trigger them manually. For example, if you want to audit your project's package manager setup, ask something like `Check this project for npm supply-chain hardening`.

In Claude Code you can also run a skill as a slash command:

- `skills` CLI: `/<skill-name>`
- Plugin: `/dd-agent-toolkit:<skill-name>`

The skills are markdown files that you can also use with your Claude Desktop chat.

## Disclaimer

These skills guide an AI agent but don't guarantee what it produces. The agent can miss problems, report problems that aren't there, or suggest changes that break your project. Results also depend on the model and the agent you use.

Check what the agent reports and any changes before relying on them. You decide what to apply, and you're responsible for the result.

The security skills lower security risks but don't make a project secure, and they don't replace a professional security review. Tools and settings change over time, make sure your agent is not using stale resources.

The skills are provided as is, without warranty. See [LICENSE](LICENSE).

## Licence

Apache-2.0. See [LICENSE](LICENSE).

Copyright 2026 DistractionDestruction
