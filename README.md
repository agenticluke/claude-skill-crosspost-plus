# claude-skill-crosspost-plus

![hero](assets/hero.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![GitHub stars](https://img.shields.io/badge/stars-welcome-orange)
![Works with Claude Code](https://img.shields.io/badge/works_with-Claude_Code-blue)
![Skill version 1.0](https://img.shields.io/badge/skill-v1.0-orange)

> **Built on [affaan-m/ECC](https://github.com/affaan-m/ECC)** by @affaan-m (236,832 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**Turn one source into faithful, platform-native posts for X, LinkedIn, Threads, and Bluesky without publishing duplicated copy.**

Built for writers, founders, developers, marketers, and teams using Claude Code to distribute one idea across several social platforms.

## 🎯 Why

Copying the same post everywhere ignores how each platform is read.

Manual rewrites take time and can quietly distort claims, qualifiers, credits, or disclosures.

Generic social prompts often invent hooks, urgency, lessons, and calls to action.

`crosspost-plus` plugs into your existing Claude Code workflow and produces distinct drafts while staying faithful to the source.

## ⚡ Install

```bash
mkdir -p ~/.claude/skills/crosspost-plus && curl -fsSL https://raw.githubusercontent.com/claude-skill-crosspost-plus/claude-skill-crosspost-plus/main/skill/SKILL.md -o ~/.claude/skills/crosspost-plus/SKILL.md
```

Single file. No runtime dependencies.

## ✍️ Usage

Ask Claude Code to adapt a complete source for multiple platforms:

```text
Crosspost this for X, LinkedIn, Threads, and Bluesky. Drafts only.
Keep the release link and security warning.

Source:
We released LocalVault 1.4 today. It adds encrypted exports and faster
workspace search. Existing exports are not encrypted automatically.
Upgrade guide: https://example.com/upgrade
```

Expected output:

```text
X:
LocalVault 1.4 is out with encrypted exports and faster workspace search.

Existing exports are not encrypted automatically. Follow the upgrade guide:
https://example.com/upgrade

LinkedIn:
LocalVault 1.4 is available today.

This release adds:
• Encrypted exports
• Faster workspace search

Important: existing exports are not encrypted automatically.

Upgrade guide: https://example.com/upgrade

Threads:
LocalVault 1.4 is out today. It adds encrypted exports and faster workspace
search. Existing exports are not encrypted automatically, so check the
upgrade guide: https://example.com/upgrade

Bluesky:
LocalVault 1.4 adds encrypted exports and faster workspace search. Existing
exports are not encrypted automatically. Upgrade guide:
https://example.com/upgrade
```

The skill generates drafts by default. It does not publish, schedule, or call external services without explicit authorization and an available publishing workflow.

## 🔧 What we changed vs upstream

- The description is clearer and more keyword-specific about creating platform-native variants without duplicated copy.
- Activation criteria now explicitly exclude single-platform rewrites unless cross-platform planning is also requested.
- Core rules add stronger fidelity and safety requirements, including preserving certainty, qualifiers, credits, disclosures, and requiring explicit authorization before publishing.
- The workflow now gathers source, target platforms, required assets, and delivery intent upfront, while asking for missing source material instead of inventing content.
- Adaptation guidance is more operational, adding safeguards for claim integrity, standalone X thread openers, link-length constraints, and LinkedIn scanability.

## 📄 License

Released under the [MIT License](LICENSE). The original upstream license and attribution are preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).