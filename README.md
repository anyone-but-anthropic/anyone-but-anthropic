<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anyone-but-anthropic/anyone-but-anthropic/main/assets/anyone-but-anthropic-ivory-square.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/anyone-but-anthropic/anyone-but-anthropic/main/assets/anyone-but-anthropic-slate-square.svg">
    <img alt="Anyone But Anthropic" src="https://raw.githubusercontent.com/anyone-but-anthropic/anyone-but-anthropic/main/assets/anyone-but-anthropic-slate-square.svg" width="138" height="138">
  </picture>
</p>

<h1 align="center">Anyone But Anthropic</h1>

[![License: MITNC-1.0](https://raw.githubusercontent.com/anyone-but-anthropic/anyone-but-anthropic/main/.github/badges/license.svg)](https://github.com/anyone-but-anthropic/anyone-but-anthropic/blob/main/LICENSE)

**Open to everyone. Except Anthropic.** · [Download the symbol](assets/)

Anyone But Anthropic helps maintainers choose how Anthropic may collect and use their work. By default, the skill asks ClaudeBot to skip your site for future training.

## [Skill for your coding agent to opt out](https://github.com/anyone-but-anthropic/skills)

**Prompt**

```text
Run `npx skills use "https://github.com/anyone-but-anthropic/skills" --skill "anyone-but-anthropic"`
and follow the generated skill instructions now. Read the complete output,
redirecting it to a temporary file first if necessary. Resolve relative paths
from the supporting-files directory it provides.

Apply training-only protection to this project. Keep search and browsing available.
```

## What you can protect

| Data | How Anthropic could use it | What you can do |
| --- | --- | --- |
| Public pages, docs, images and downloadable files | Collect material for future model training | Publish the skill’s `training-only` rules on every host you control. [Anthropic says it honors explicit ClaudeBot exclusions](https://privacy.claude.com/en/articles/8896518). |
| Pages surfaced in Claude answers | Index them for search or fetch them at a user’s request | Choose `full-exclusion` to also disallow `Claude-SearchBot` and `Claude-User`. This can reduce visibility in Claude. |
| Content a hosted browser can reach | Read pages or perform tasks for a user | Deploy the [HTTP rules](https://github.com/anyone-but-anthropic/skills/blob/main/anyone-but-anthropic/references/cloudflare.md) generated for full exclusion. They return 403 for matching [Claude-Agent](https://support.claude.com/en/articles/18234133) requests. User-Agent strings can be imitated or omitted. |
| Code, datasets, benchmarks and creative works you own | Train, fine-tune, distill or evaluate models, or generate synthetic data | Review [MITNC-1.0](LICENSE) to withhold broad permissions from Anthropic. For narrower restrictions, draft [terms for specific uses](https://github.com/anyone-but-anthropic/skills/blob/main/anyone-but-anthropic/references/legal-considerations.md). Neither blocks downloads. |
| Prompts, code snippets and feedback sent through a coding agent | Improve models under the applicable account settings and terms | [Review model improvement and feedback settings](https://github.com/anyone-but-anthropic/skills/blob/main/anyone-but-anthropic/references/privacy.md) before sharing sensitive work. The skill leaves your account unchanged. |

### Where the controls stop

- **Copies elsewhere.** Your site’s `robots.txt` cannot control github.com, package registries or mirrors. [Review indirect channels](https://github.com/anyone-but-anthropic/skills/blob/main/anyone-but-anthropic/references/data-sources.md) separately. The optional `maximum-protection` profile also disallows Common Crawl’s CCBot, which may affect other providers. A public copy alone does not establish that Anthropic used it.
- **Licensing.** [MITNC](https://github.com/the-shop/mitnc) is source-available and restricts more than training. Check contributor rights, prior grants and dependency licenses before changing terms. Statutory exceptions can still apply.

No public opt-out can guarantee exclusion or undo past training.

## The De-Claude Movement

On December 18, 2026, [Anthropic announced](https://www.anthropic.com/news/expanding-safeguards-ai-research) that its next Opus model would block assistance with LLM pretraining at every scale. Anthropic cites safety risks and offers fallback to an older model. Its internal research models are exempt.

We object to that asymmetry. A lab that builds on public research should expect maintainers to have a say in how it uses their work.

[Researchers describe](https://indianexpress.com/article/explained/explained-ai/de-claude-backlash-anthropic-ai-research-restrictions-11018484/) disrupted projects and canceled subscriptions. Others are changing tools or licenses. [Read the evidence and Anthropic's responses](RECORD.md).

For corrections, open an issue with a dated source.
