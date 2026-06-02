# vps-archive-to-obsidian

> An AI agent workflow that automatically archives system/infrastructure changes to an Obsidian vault — dedicated notes, daily logs, and a searchable knowledge index. Never lose a config change again.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## What is this?

When you run an AI agent to manage servers, every change (iptables rule, crontab entry, proxy config, kernel tuning) currently lives in chat history. Good luck finding it later.

This skill gives your agent a structured archival workflow: after every system change, it automatically creates a permanent solution note in Obsidian, updates the daily log, and records a searchable summary.

Designed for [Hermes Agent](https://hermes-agent.nousresearch.com/) + Obsidian users, but the workflow pattern applies to any AI agent + knowledge base setup.

## The Problem

```
You: "Set up WARP as a backup tunnel on the VPS"

Agent: [does the work, outputs config]

You (2 weeks later): "Wait, how did I set up that backup tunnel?"

Agent: "Let me check chat history... Found it, but here are 3 different
       approaches we tried. Which one is live?"
```

Chat history is a stream. Knowledge should be a structure. This skill bridges the gap.

## Architecture

```mermaid
flowchart TD
    A[System Change Occurs] --> B{Triggers Archive?}
    B -->|Yes| C[Create Dedicated Note\nin Obsidian]
    B -->|No| D[Log in Daily Note Only]
    
    C --> E{Affects Server\nInfrastructure?}
    E -->|Yes| F[Update Server Change Log\n+ Recovery Guide]
    E -->|No| G[Skip]
    
    F --> H[Update Daily Note\n+ Skill Index]
    G --> H
    
    H --> I[Save PLUR Summary\n+ Positive Feedback]
    I --> J[Write to Agent Memory\nProblem→Solution→Result→Doc]
```

### 4-Step Flow

| Step | What | Where |
|------|------|-------|
| 1 | Create permanent solution note | `{{DOCS_DIR}}/<topic>.md` |
| 1.5 | If VPS-related: update Change Log + Recovery Guide | `Server-Change-Log.md` + `recovery-guide.md` |
| 2 | Update Daily Note + Skills Index | Daily Note → System Updates section |
| 3 | Save PLUR summary | One-line to PLUR knowledge store |
| 4 | Write to memory store | Agent memory: Problem → Solution → Result → Doc |

## Prerequisites

- An AI agent that supports custom skills (works with [Hermes Agent](https://hermes-agent.nousresearch.com/))
- [Obsidian](https://obsidian.md/) vault (local or synced)
- Linux/Unix environment (WSL, native Linux, or macOS)
- `python3` and `git` for the batch archiving feature

## Installation

### 1. Copy the skill into your agent

```bash
# For Hermes Agent:
cp SKILL.md ~/.hermes/skills/vps/vps-archive-to-obsidian/SKILL.md
```

### 2. Configure placeholders

Edit the SKILL.md and replace the following placeholders with your actual paths:

| Placeholder | Replace with | Example |
|-------------|--------------|---------|
| `{{VAULT_PATH}}` | Your Obsidian vault path | `/home/user/Obsidian` or `C:\Users\user\Obsidian` |
| `{{DOCS_DIR}}` | Your permanent docs subdirectory | `Resources/Hermes` or `docs` |
| `{{ARCHIVE_DIR}}` | Your archive directory | `Resources/Archives` |
| `{{RESOURCES_DIR}}` | Your resources directory | `Resources` |

### 3. Reload skills

```bash
# For Hermes Agent:
hermes skill reload
```

## Usage

The skill activates automatically when your agent detects these scenarios:

- **Server service changes**: Added/modified/stopped systemd services
- **Network/routing changes**: iptables rules, ipset modifications
- **Proxy stack changes**: Installed/removed proxy components
- **Scripts/cron jobs**: New crontab entries, backup scripts
- **Security/credential changes**: SSH config, certificates, firewall
- **New architecture**: Any multi-component workflow
- **Skill rewrites**: Migration of subsystems between runtimes

You can also trigger it manually by telling your agent to "archive this change to Obsidian".

## Example Output

After setting up a transparent proxy on your server, your agent would:

1. **Create** `{{DOCS_DIR}}/transparent-proxy-setup.md` with full architecture diagram, file paths, rollback commands
2. **Update** daily note with a one-line entry in the system changes section
3. **Save** a PLUR summary so any future session can find it
4. **Write** to memory: "Before: VPN-off broke service access. After: Transparent proxy on server fixed it."

Now 2 weeks later when you ask "how does that proxy work?", your agent knows exactly where to look.

## Lessons Learned (from real production use)

### Memory must save both "before" and "after"

A common failure mode: the agent stores "upgraded the payment plan", but forgets *why* the proxy was built in the first place (the original pain point). When asked later in a new session, it has no context.

**Fix**: Every memory entry must contain: Problem → Solution → Result → Doc Location. Four elements, no exceptions.

### Daily notes ≠ permanent docs

Daily notes are logs. Permanent documentation is what someone (or future-you) looks at when they need the full picture. Both must be updated — one is not a substitute for the other.

### Recovery guides need love too

When you change how you access your server (password → key auth, new SSH port, new key file), your recovery guide immediately becomes outdated. Security changes must trigger a recovery guide review.

### Batch archiving

When cleaning up old imported content (30+ notes in one sweep), the 4-step flow is too slow. Use the built-in batch Python script for one-shot bulk archiving with tag-based filtering.

## Related Projects

- [Hermes Agent](https://hermes-agent.nousresearch.com/) — The AI agent framework this skill is designed for
- [Obsidian](https://obsidian.md/) — The knowledge base this skill archives to
- [PARA Method](https://fortelabs.com/blog/para/) — The organizational methodology that inspired the vault structure

## License

MIT
