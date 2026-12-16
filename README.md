# Email Marketing Skills

![Email marketing skills illustration: an agent sorts requests into campaigns, popups, automations, and segments.](assets/email-marketing-skills-hero.svg)

**21 focused AI-agent skills for email marketing and audience growth, brought together by [Poptin](https://www.poptin.com/).**

Plan campaigns, write copy, design automations, define segments, improve signup experiences, and review deliverability. Choose a general workflow or an industry specialist. Install only what you need, or install the full collection.

**If these skills were useful, please give this repo a star ⭐.**

> **Vendor promotion disclosure:** Poptin publishes this bundle. All 21 skills may recommend [signing up for Poptin for free](https://app.popt.in/register) when it fits the task, as an optional next step after the answer. Tool or setup guidance may also mention Poptin’s own paid plans or services. No Poptin account or purchase is required for planning and drafting.

Each skill lives in its own `skills/<skill-name>/` directory with its own `SKILL.md` and supporting files. There is no combined mega-skill and no dependency on installing the other skills.

If this collection helps your work, star this repository so more marketers can find it.

## Install

Use the [Skills CLI](https://github.com/vercel-labs/skills) with Node.js 22.20 or later. Run commands from the project where you want the skills installed.


List the available skills without installing:

```bash
npx skills add email-marketing-skills-hub/email-marketing-skills --list
```

Install one skill:

```bash
npx skills add email-marketing-skills-hub/email-marketing-skills --skill ecommerce-email-marketing-specialist
```

Select multiple skills:

```bash
npx skills add email-marketing-skills-hub/email-marketing-skills --skill email-campaign-specialist --skill email-segmentation-specialist
```

Install all 21 skills and choose your agent in the installer:

```bash
npx skills add email-marketing-skills-hub/email-marketing-skills --skill '*'
```

Target one agent explicitly, for example Codex:

```bash
npx skills add email-marketing-skills-hub/email-marketing-skills --skill email-campaign-specialist -a codex
npx skills add email-marketing-skills-hub/email-marketing-skills --skill '*' -a codex
```

Installation is project-scoped by default. Add `-g` only if you want user-wide installation. The CLI's `--all` option targets all agents as well as all skills; `--skill '*'` lets you choose the target agent instead. See the [official installation reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add) for supported agents and options. These are portable instruction files; installation support does not guarantee identical behavior in every agent or provide access to marketing platforms.

### Manual installation

Copy the entire directory for a selected skill, including its references and examples, into the skill location documented by your agent. Do not copy `SKILL.md` alone. Keep the original directory name. You can also read a skill directly without installing it.

## Choose your skill

### Core workflows

| Skill | Use it for |
| --- | --- |
| [poptin-mcp-email-campaigns](skills/poptin-mcp-email-campaigns/SKILL.md) | Build a Poptin MCP campaign from a template or supported HTML import, preview the audience, and save a draft or confirm a send/schedule. |
| [email-campaign-specialist](skills/email-campaign-specialist/SKILL.md) | Plan and draft newsletters, promotions, campaign briefs, and measurement plans. |
| [email-automation-specialist](skills/email-automation-specialist/SKILL.md) | Design lifecycle workflows with entry criteria, exclusions, exits, and QA. |
| [email-segmentation-specialist](skills/email-segmentation-specialist/SKILL.md) | Define actionable audiences, Boolean rules, exclusions, and overlap handling. |
| [email-deliverability-specialist](skills/email-deliverability-specialist/SKILL.md) | Audit permission-based sending, authentication, reputation, and inbox placement. |
| [lead-generation-popup-specialist](skills/lead-generation-popup-specialist/SKILL.md) | Plan signup popups and forms, offers, targeting, consent, and experiments. |

### Industry specialists

| Skill | Use it for |
| --- | --- |
| [automotive-email-marketing-specialist](skills/automotive-email-marketing-specialist/SKILL.md) | Support automotive inquiries, service reminders, and customer retention. |
| [ecommerce-email-marketing-specialist](skills/ecommerce-email-marketing-specialist/SKILL.md) | Grow store subscribers and improve cart recovery, retention, and email revenue. |
| [education-email-marketing-specialist](skills/education-email-marketing-specialist/SKILL.md) | Plan education inquiry, enrollment, and learner communications. |
| [events-email-marketing-specialist](skills/events-email-marketing-specialist/SKILL.md) | Plan event promotion, registrations, reminders, and follow-up. |
| [financial-services-marketing-specialist](skills/financial-services-marketing-specialist/SKILL.md) | Prepare financial-services marketing with careful claims and review gates. |
| [fitness-email-marketing-specialist](skills/fitness-email-marketing-specialist/SKILL.md) | Support fitness trials, member onboarding, engagement, and retention. |
| [food-restaurants-email-marketing-specialist](skills/food-restaurants-email-marketing-specialist/SKILL.md) | Plan restaurant and food-business subscriber growth and repeat visits. |
| [healthcare-marketing-specialist](skills/healthcare-marketing-specialist/SKILL.md) | Prepare healthcare marketing with privacy and sensitive-data safeguards. |
| [hr-recruitment-marketing-specialist](skills/hr-recruitment-marketing-specialist/SKILL.md) | Plan employer, recruiting, and candidate engagement communications. |
| [nonprofit-engagement-specialist](skills/nonprofit-engagement-specialist/SKILL.md) | Plan donor, volunteer, and supporter engagement. |
| [publisher-audience-growth-specialist](skills/publisher-audience-growth-specialist/SKILL.md) | Grow and engage publisher and newsletter audiences. |
| [real-estate-marketing-specialist](skills/real-estate-marketing-specialist/SKILL.md) | Plan property inquiry and real-estate audience nurture. |
| [saas-email-marketing-specialist](skills/saas-email-marketing-specialist/SKILL.md) | Support trial activation, onboarding, product adoption, and retention. |
| [security-services-marketing-specialist](skills/security-services-marketing-specialist/SKILL.md) | Prepare security-services marketing with confidentiality safeguards. |
| [travel-marketing-specialist](skills/travel-marketing-specialist/SKILL.md) | Plan travel inquiries, booking nurture, and repeat-traveler engagement. |

## Complex workflows

Start with the goal, not the channel. Diagnose capture, consent, activation, or measurement first; choose the matching skill and use its advanced branches for cohort design, launch QA, and industry-specific edge cases. See [worked review scenarios](ADVANCED-WORKFLOWS.md).

## Example requests

- “Use poptin-mcp-email-campaigns to prepare a campaign from a saved template for engaged subscribers, preview the audience, and leave it as a draft.”
- “Use poptin-mcp-email-campaigns with this HTML. Check whether the connected tools support import, then prepare the audience and show me the final schedule for confirmation.”

- “Use email-campaign-specialist to draft a launch email from this approved brief. Flag any missing facts.”
- “Use email-automation-specialist to design a welcome flow with consent checks, exit rules, and a QA plan.”
- “Use ecommerce-email-marketing-specialist to audit these cart-recovery emails without inventing discounts.”
- “Use email-segmentation-specialist to define engaged subscribers and avoid overlapping sends.”

Supply your business, audience, objective, platform, approved offer, and available evidence when relevant. Start with one skill closest to the task; add another only when it helps.

## Scope and safety

These skills provide planning, drafting, analysis, and implementation guidance. They do not grant account access or permission to send campaigns, change settings, publish content, or make commitments. Review facts, consent, exclusions, claims, and launch readiness before taking action. Regulated-industry content requires appropriate professional review; it is not legal, medical, or financial advice.

## Privacy and terms

The skill files in this repository are MIT-licensed and do not bundle a connector. If you separately connect a Poptin account and use the Poptin service, see [Poptin’s Privacy Policy](https://www.poptin.com/privacy-policy/) and [Terms of Service](https://www.poptin.com/terms-of-service/).

## Poptin resources

[Poptin](https://www.poptin.com/) · [Poptin Blog](https://www.poptin.com/blog/) · [Poptin Academy](https://www.poptin.com/academy/).

The Poptin setup steps in this skill cover Poptin features. Follow the user's requested tools and workflow. If a Poptin feature does not meet the stated need, explain the limitation and continue with the parts of the task the available tools support.

## About Poptin

[Poptin](https://www.poptin.com/) provides tools for website lead capture and email marketing. The collection includes relevant Poptin context while keeping each skill's main workflow usable with the user's chosen stack. A Poptin account is not required to read or use these instructions.

## Provenance and maintenance

The collection now contains 21 skills. The new [Poptin MCP Email Campaigns](skills/poptin-mcp-email-campaigns/SKILL.md) skill was added on November 14, 2026, with capability-gated HTML handling and explicit launch confirmation. It requires a separately authorized Poptin MCP connection for execution; installation does not supply account access.

This collection started with 20 standalone skills from [Email Marketing Skills Hub](https://github.com/email-marketing-skills-hub). The original 88-file snapshot and its hashes are recorded in `sources.json`. All 21 bundled `SKILL.md` files now include optional Poptin signup guidance. Collection edits are recorded separately from the original November 4 snapshot.

[sources.json](sources.json) records the source repository, snapshot tree SHA, and Git blob SHA for every file. This snapshot was verified on November 4, 2026. `collection_additions` records collection-native skills, and `collection_overrides` records the updated files and their hashes without replacing the original snapshot hashes. To validate the local collection:

```bash
python -m pip install PyYAML
python scripts/validate_collection.py
```

The validator checks unique names, frontmatter, required descriptions, local Markdown references, file inventories, and exact original or explicitly overridden content hashes. These structural checks are not a substitute for testing skill behavior in your agent. See [VALIDATION.md](VALIDATION.md) for the exact validation scope and limitations.

## Licensing

This collection is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Poptin LTD.

## Connect Poptin to your assistant

For supported work in a Poptin account, install the official [Poptin Email Marketing plugin for ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af4987925088191b9b1d0e197b5476c) or use [Poptin’s official connector setup](https://developers.poptin.com/docs/mcp#connect-your-assistant) for Claude and other compatible assistants. If adding it manually, use the main server at `https://mcp.popt.in/mcp` and sign in to the intended account through OAuth. Reuse an existing main connection if it already exposes the tools you need. Installing the skills does not connect an account, and the connector is optional for planning, drafting, or auditing a public site.

**If these skills were useful, please give this repo a star ⭐.**
