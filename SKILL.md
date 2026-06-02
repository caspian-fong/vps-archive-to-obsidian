---
name: vps-archive-to-obsidian
description: "AI agent 在完成系统/基础设施变更后，自动归档至 Obsidian 的工作流。每次完成配置变更（VPS、服务、架构、部署等）后，自动创建永久性方案笔记、更新每日日志、写入知识索引。"
version: 1.1.0
tags: [vps, obsidian, archive, documentation, infrastructure, hermes]
---

# Archive to Obsidian — AI Agent Auto-Archival

> System changes should not live only in chat history. After every change, immediately archive to Obsidian.

## Core Principle (Hard Rule)

After every major system change, **both of these must be updated**:

1. **Daily Note** — same-day log (don't wait to be reminded)
2. **Permanent system documentation** — a dedicated note under `{{DOCS_DIR}}/`

> ⚠️ **Lesson learned**: A system went through three architecture iterations (agent cron → local crontab → server crontab). Daily notes captured everything, but the permanent documentation was never updated — and when someone needed to understand the full architecture later, they had to dig through chat logs. Daily notes are logs. Permanent docs are what someone (or future you) looks at when they need the full picture.

---

## Trigger Conditions

The following scenarios auto-trigger the archive flow (Daily Note + system docs):

| Category | Specific Operations |
|----------|--------------------|
| Server service changes | Adding/stopping/modifying systemd services |
| Network/routing changes | iptables rules, ipset modifications, routing table changes |
| Proxy stack changes | Installing/removing/configuring proxy components |
| Scripts/cron jobs | Deploying crontab entries, backup scripts, monitoring scripts |
| Security/credential changes | SSH config, certificates, firewall rules |
| New architecture | Any workflow involving multi-component collaboration |
| **Skill or tool rewrite** | Migration of a subsystem from one runtime to another |
| **System-level feature changes** | Creating new system functionality, architecture-level refactoring |
| **Parameter/behavior patches** | Non-architectural changes that affect tool behavior (e.g., JSON parsing fix) |
| **Outdated permanent docs** | Existing solution notes have stale architecture or config info |

### When only Daily Note update is needed (skip permanent docs)

| Data type | Write to | Example |
|-----------|----------|---------|
| Network performance data | Daily Note 「Notes」section | Speed test results, latency, packet loss |
| Temp debug logs | Daily Note 「Notes」section | One-off curl/wget output, route checks |
| One-shot monitoring snapshots | Daily Note 「Notes」section | CPU/memory/bandwidth at a specific moment |
| Data points to re-test | Daily Note 「Notes」section + ⏰ marker | "Re-test at 10pm tonight" |

> **Rule of thumb**: Will this data still be useful in 7 days? Yes → consider a dedicated note. No (or only useful for comparison) → Daily Note only.

---

## Key Lesson: Memory you can't recall is the same as not having it

> Before the fix: A complex proxy solution was fully documented (Obsidian + PLUR + Change Log), but the memory store only captured the later "upgrade payment problem" — the **original pain point** (turning off VPN broke access to a service → built a transparent proxy to fix it) was never stored. In a new session, the agent had no idea why the solution existed.

**Core principle: Memory entries must always save both the "before" and "after".**

| Common mistake | ✅ Correct approach |
|----------------|--------------------|
| Only store "Service upgrade was blocked" | Store "VPN-off blocked service access → server transparent proxy fixed it → later added override IPs" |
| Only store "Used sshpass to log into server" | Store "User provided SSH password → automated with sshpass (install once)" |
| Only store "Created daily-work-logger" | Store "Auto-generates daily summary at 23:30 → info source priority → output location" |

**How to write a good memory entry:**

1. **Problem → Solution → Result → Doc Location** — four elements, no exceptions
2. Include technical parameters (IPs, ports, file paths)
3. Tell the story in one sentence, not fragments
4. Also capture to PLUR and positive-feedback for confidence

---

## Execution Flow (4-Step Method)

### Step 1: Create a Dedicated Note

1. Choose a topic name (short, hyphenated English)
2. Write to `{{DOCS_DIR}}/<topic>.md` using the template
3. Must include: frontmatter / architecture diagram (Mermaid) / implementation details / key file paths / health check commands / rollback method / risk notes / wikilinks

**Template reference:** `{{DOCS_DIR}}/_Templates/solution-template.md`

### Step 1.5: Create/Update Change Log (if server infrastructure is affected)

If the change affects server infrastructure (SSH, firewall, kernel, proxy protocols, system services), before Step 2:

1. **Check if a Change Log exists** (two files may exist for different purposes):
   - **Detailed log** `{{VAULT_PATH}}/Server-Change-Log.md` — rich text, each entry has a block with project table + execution details + post-state
   - **Summary table** `{{VAULT_PATH}}/{{DOCS_DIR}}/Server-Change-Log.md` — table format, each entry is a single row

2. **If not exists** — create it with frontmatter + this change as the latest entry + backfill known history

3. **If exists**:
   - **Detailed log** — insert new entry at top (reverse chronological)
   - **Summary table** — append a new row

4. **Also check** architecture MOC and optimization master notes for needed updates

> ⚠️ **Lesson learned**: The user was looking at the summary table, but only the detailed log was updated. They serve different purposes — detailed log for reading, summary table for browsing. **Both must be updated on every server change.**

### Step 1.6: Check/Update Recovery Guide (if server access method changed)

> Lesson learned: After disabling password-based SSH login, the recovery guide didn't document the key-based recovery method. **Security/credential changes must prompt a recovery guide review.**

If the change affects "how to SSH into the server" or "how to recover the server from disaster":

1. **Check recovery guide exists** — `{{VAULT_PATH}}/{{DOCS_DIR}}/recovery-guide.md`
2. **If not exists** — create with SSH connection info + emergency steps
3. **If exists** — update relevant sections (auth methods, key paths, rescue steps)
4. **Sync recovery script** if applicable (e.g., `restore.sh` key names must match)
5. **Record in Daily Note**

> **Test**: If the user's SSH method changed (password→key, new key file, new port), the recovery guide must be updated.

### Step 2: Update Indexes

1. **Daily Note** — append to the system updates section:
   ```
   - **YYYY-MM-DD** | 📄 New note [[<note-name>]] | <one-line summary>
   ```
2. **Skills Index** — append row + add wikilink

### Step 3: Save PLUR Summary

One sentence + Obsidian path, not a second copy of the full solution:

```
Server <IP> deployed <solution>: <one sentence>. Docs: Obsidian {{DOCS_DIR}}/<note-name>.md
```

Also `plur_feedback(positive)` to boost confidence.

### Step 4: Write to Memory Store

After Steps 1-3, use the memory tool to write a structured entry:

**Format — must contain four elements:**
```
<Problem> → <Solution> → <Result> → <Doc Location>
```

**Example:**
```
Problem: Turning off VPN broke access to Cloudflare-proxied service. Solution: Built transparent proxy on server (iptables + ipset redirect :443 → custom proxy → WARP SOCKS5), so service works with VPN fully off. Result: Service accessible regardless of local VPN state. Docs: Obsidian {{DOCS_DIR}}/transparent-proxy-solution.md + Server-Change-Log.md
```

**Key rules:**
- **Always save both "before" and "after"** — don't just say "fixed it", explain what was wrong and how
- Include technical parameters (IPs, ports, file paths) so the entry is self-sufficient
- PLUR positive feedback already done in Step 3
- If memory store is full, compress/merge old entries first

---

## Note Structure Template

```markdown
---
created: YYYY-MM-DD
tags: [hermes, vps, <relevant tags>]
modified: YYYY-MM-DD
---

# <Solution Name>

> <One-line overview>

## Architecture Diagram

[Mermaid or text box]

## Implementation

### Component 1
- Install/configure method
- File path
- Status

### Component 2
...

## Key Files

| File | Purpose |
|------|---------|

## Health Check Commands

| Component | Expected Status | Actual |
|-----------|:--------------:|:-----:|

## Rollback Method

```bash
# command sequence
```

## Risks & Notes

| Risk | Probability | Mitigation |
|------|:-----------:|------------|

## 🔗 Related Notes

- [[YYYY-MM-DD]] — Daily Note from creation date
```
---

## Priority Principle

1. **Obsidian = primary storage** — full solution, all details, architecture diagrams
2. **PLUR = search index** — one sentence + Obsidian path, for quick lookup
3. **session_search = unreliable fallback** — may be truncated, can't depend on it

---

## ⚠️ Notes & Gotchas

1. **Stabilize before archiving** — if config is still being iterated, mark as "pending validation"
2. **NTFS writes need fsync** — WSL → NTFS Obsidian vault writes need `fsync()` + `sleep(1)`, otherwise 0-byte files may occur
3. **This skill is documentation only** — do not use it to run server commands; use your VPS management tool for that
4. **Rollback methods must be verified** — every note's rollback section should be tested, not theoretical
5. **PLUR summaries contain no secrets** — architecture descriptions and doc paths only, no credentials

---

## 🧹 Batch Archiving (Multiple Notes + Tag Filtering)

When you need to archive many notes at once (e.g., cleaning up old imported content), use this batch workflow instead of the 4-step flow:

### Example Scenario

Cleaning up all "pre-Hermes" era imported notes (30+ articles in one batch).

### Batch Process

```python
import shutil, os, subprocess, re

VAULT = "{{VAULT_PATH}}"
TARGET_DIR = f"{VAULT}/{{ARCHIVE_DIR}}/<topic>"

# 1. Find target notes (by tag or path)
result = subprocess.run(
    ["grep", "-rl", "pre-hermes", VAULT, "--include=*.md"],
    capture_output=True, text=True
)
files = [f for f in result.stdout.strip().split("\\n") if f]

# 2. Filter to only notes with YAML tag (not just body mention)
to_move = []
for f in files:
    with open(f, "r") as fh:
        head = fh.read(2000)
    lines = head.split("\\n")[:20]
    in_fm = False
    is_tag = False
    for i, line in enumerate(lines):
        if line.strip() == "---":
            in_fm = (i <= 1) if not in_fm else False
            continue
        if in_fm and "<target-tag>" in line:
            is_tag = True
    if is_tag:
        to_move.append(f)

# 3. Move to archive dir
os.makedirs(TARGET_DIR, exist_ok=True)
for src in sorted(to_move):
    fname = os.path.basename(src)
    dst = os.path.join(TARGET_DIR, fname)
    shutil.move(src, dst)

# 4. Clean up empty dirs
import glob
for d in sorted(glob.glob(f"{VAULT}/{{RESOURCES_DIR}}/*/"), reverse=True):
    remaining = [f for f in os.listdir(d) if f.endswith(".md")]
    if not remaining:
        os.rmdir(d)

# 5. Update MOC: append clean-up record in relevant MOC note
```

### Post-batch Manual Steps

| Step | Description |
|------|-------------|
| Update MOC | In relevant MOC notes, add clean-up record |
| Fix broken links | Search active notes for `[[wikilink]]` to archived files, replace with plain text + "(archived)" |
| Clean empty dirs | Remove empty source directories after moving files |
| Update Vault README | If directory structure changed significantly |
| Log to PLUR | One-sentence summary of what was archived |
```
