# Build Your Own Lookout

**A personal AI agent that turns information overload into relevant signals.**

Lookout helps you build an intelligence workflow around your work, interests, and decisions. It follows the topics you already know matter, explores adjacent developments, filters repetition, and explains what is worth your attention.

It is for anyone who wants to stay informed with purpose: researchers, builders, designers, educators, operators, product professionals, and people in other roles and industries. No particular employer, AI provider, subscription, or integration is assumed.

## Start here

**You do not need to study the skill instructions. Let your AI assistant guide you.**

Choose the setup that fits your assistant:

### Use in a regular AI chat

1. Open [SKILL.md](SKILL.md), then select **Raw** to see the complete file as plain text.
2. Select all and copy: **Cmd+A, Cmd+C** on Mac or **Ctrl+A, Ctrl+C** on Windows.
3. Paste the entire file into a new chat in your preferred AI assistant and send it. If your assistant accepts file attachments, you can instead attach `SKILL.md` and say: **"Use this skill to help me build my own Lookout. Start onboarding."**
4. Answer one short question at a time. The assistant will help you configure your Lookout, create reusable instructions, and try a first briefing.

Pasting the file runs its instructions as a prompt; it does not install a skill.

### Install in an assistant that supports Agent Skills

1. On the repository page, choose **Code → Download ZIP**, then extract the archive.
2. Rename the extracted `build-your-own-lookout-main` directory to **`build-your-own-lookout`**. It contains `SKILL.md` and `README.md`.
3. Follow your assistant's documented skill installation or import process. Some tools expect a skill directory, others a ZIP or a platform-specific location. If a ZIP is required, repackage the renamed directory according to those instructions.
4. Keep the directory name `build-your-own-lookout`: it matches the skill's metadata.
5. Ask: **"Use build-your-own-lookout to help me build my personal intelligence agent."**

Installation and invocation differ by platform. This repository does not install anything automatically or grant tool permissions.

## What happens next

The first session aims to take about 5–10 minutes, depending on your answers and research access:

1. **Build:** define your need and configure freshness, relevance, noise, output, and guardrails.
2. **Execute:** research known topics and separately explore adjacent areas.
3. **Validate:** check dates, evidence, relevance, duplication, coverage, and privacy before presenting the briefing.
4. **Refine:** use your feedback to improve the instructions.
5. **Reuse:** save your personalized configuration and history, and optionally configure recurring runs where supported.

Each selected finding explains **what happened, why it matters to you, what to do next, and where the evidence comes from**. You can receive fewer findings, or no meaningful updates, rather than filler.

## What is included

| File | Purpose |
| --- | --- |
| `README.md` | Quick-start instructions for people. |
| `SKILL.md` | Portable skill metadata and complete instructions for the AI assistant. |

This is a **builder skill**: it helps you create and test your own personalized Lookout. It is not a preconfigured monitoring service.

## Capabilities and boundaries

- **Research:** current findings require live search or retrieval tools. Without them, the assistant can analyze sources you provide or give a clearly labeled illustrative example.
- **Memory:** cross-run deduplication requires approved persistent history or a configuration/history block you carry between chats.
- **Delivery:** a generated email, message, dashboard, or podcast script is not a sent message, hosted site, or audio recording.
- **Automation:** recurring runs and proactive alerts require a successfully configured scheduler and, where relevant, a delivery integration. A prompt alone does not provide background monitoring.
- **Privacy:** public-only research is the recommended starting point. Private sources, retention, sharing, and integrations require appropriate authorization and organizational compliance. Never put personal configurations or private research history in this public repository.
- **Reliability:** coverage is not guaranteed. The assistant must disclose missing sources, incomplete research, conflicting evidence, and uncertainty.

## Run it again

In the same conversation, say:

> Run my Lookout using our approved configuration and available history. Perform both focused and exploratory research, validate the findings, and return the agreed briefing.

In a new conversation, load the skill and provide your saved configuration and permitted history. You should not need to repeat onboarding unless important context is missing.

## Customize it

You decide what matters, how often to read updates, what evidence is sufficient, which sources are allowed, and how the briefing should look. Examples and suggested defaults are starting points, not assumptions about your needs.

The skill uses the [Agent Skills format](https://agentskills.io/specification): YAML metadata followed by Markdown instructions. Compatible assistants can load it as a skill; other assistants can use the same instructions as a prompt.
