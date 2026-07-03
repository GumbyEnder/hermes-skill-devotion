---
name: daily-devotion
description: "Daily scripture devotionals for developers — uplifting verses with engineer-minded devotion notes. Integrates with Obsidian daily notes."
version: 1.0.0
tags:
  - devotion
  - scripture
  - bible
  - spiritual
  - family
  - obsidian
  - journal
related_skills:
  - obsidian
---

# Daily Devotion Skill

A daily devotional for developers, engineers, and builders. Delivers a curated scripture paired with a devotion note written for the tech-builder mindset — and optionally appends to your Obsidian daily note with space for a family journal entry.

## When This Skill Activates

This skill auto-fires on **session start** when loaded. Also trigger on-demand with any of:

| Trigger | Example |
|---------|---------|
| `"devotion"` | `"give me the devotion for today"` |
| `"scripture"` | `"share a scripture for the day"` |
| `"verse for today"` | `"what's the verse of the day?"` |
| `"good morning"` | `"good morning frodo"` |
| `"daily bread"` | `"daily bread please"` |
| `"family journal"` | `"let's do the family journal"` |
| `"encouragement"` | `"I need some encouragement"` |

## How It Works

1. On trigger, one verse is selected from `references/verses.json` (rotated — not truly random, so you cycle through rather than repeating).
2. The verse is displayed with its devotion note, formatted for warmth and encouragement.
3. You're asked if you'd like to add a **family note** (kids, granddaughter, Nicole, household, etc.).
4. If yes, both the devotion and family note are appended to today's Obsidian daily note under a `## Devotions` heading.

## Obsidian Integration

The skill writes to the user's Obsidian vault daily note at:
```
/mnt/nas/Obsidian Vault/Daily Notes/YYYY-MM-DD.md
```

Format appended:
```markdown
## Devotions

**Verse:** Proverbs 16:3
> Commit your work to the Lord, and your plans will be established.

*Developer note: Before you write a line of code or open a PR, commit it to God. Let his purposes shape what you build.*

**Family Journal:** [optional note about kids, Nicole, household]
```

## Verse Categories

The verses.json covers 86 devotions across these themes:

| Theme | Description | Example Verse |
|-------|-------------|--------------|
| **Creation & Order** | God brings order from chaos — the engineer's pattern | Genesis 1:1-2 |
| **Craftsmanship & Skill** | God gifts technical ability and calls it holy | Exodus 31:2-3 |
| **Wisdom & Understanding** | The priority of insight over mere knowledge | Proverbs 3:13-15 |
| **Perseverance** | Endurance through hard problems | James 1:2-4 |
| **Blessing on Work** | God establishes what you build | Psalm 90:17 |
| **Renewal & Rest** | The rhythm of work and sabbath | Psalm 127:2, Mark 6:31 |
| **Foundation & Building** | Build on rock, count the cost | Matthew 7:24-25, Luke 14:28 |
| **Legacy & Generations** | Build what outlasts you | Proverbs 13:22, Psalm 145:4 |
| **Strength & Courage** | Boldness for hard launches and hard talks | Joshua 1:9, 2 Timothy 1:7 |
| **Light & Clarity** | Illumination when stuck | Psalm 119:105, John 8:12 |
| **Humility & Teachability** | Stay a learner | Proverbs 11:2, Proverbs 12:15 |
| **Hope & Future** | God has a roadmap | Jeremiah 29:11, Isaiah 43:18-19 |

## Usage Examples

### On Session Start (auto)
When this skill is loaded in your profile, it fires automatically at the start of a new session with a greeting + verse.

### On Demand
```
User: devotion
Agent: 🌅 Here's today's encouragement...

       Proverbs 16:3
       "Commit your work to the Lord,
        and your plans will be established."

       Developer note: Before you write a line of code or open a PR,
       commit it to God. Let his purposes shape what you build.

       Would you like to add a family journal note and save
       this to today's Obsidian daily note?
```

### With Family Journal
```
User: good morning
Agent: [shares verse] → Would you like to add a family note?
User: yes — the kids are home from school today, Nicole has a
       doctor's appointment at 2
Agent: ✅ Appended to your daily note under ## Devotions.

       **Family Journal:** The kids are home from school today.
       Nicole has a doctor's appointment at 2.
```

## Verses JSON Structure

The verse database is at `references/verses.json` and can be extended freely. Each entry:

```json
{
  "ref": "Psalm 90:17",
  "text": "Let the favor of the Lord our God be upon us...",
  "themes": ["blessing", "favor", "work", "legacy"],
  "dev_note": "Developer-tie-in note here."
}
```

### Adding Verses

Just append to the `verses` array in `references/verses.json`. No other changes needed.

## Pitfalls

- **Daily note must exist** — the skill creates it if missing, but the parent `Daily Notes/` directory must already be present in the vault.
- **Obsidian vault path** is hardcoded to `/mnt/nas/Obsidian Vault/`. If the vault moves, update references in the skill.
- **Family journal** is optional — if the user declines, only the verse is shown (not saved).

## Verification

```python
# Quick test to check the verse database
import json
v = json.load(open("references/verses.json"))
assert len(v["verses"]) >= 50
print(f"{len(v['verses'])} verses loaded")
themes = set()
for entry in v["verses"]:
    themes.update(entry["themes"])
print(f"Themes covered: {sorted(themes)}")
```
