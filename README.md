# Hermes Skill — Daily Devotion

Daily scripture devotionals for developers, engineers, and builders. Pairs each verse with a devotion note written for the tech-builder mindset. Integrates with Obsidian daily notes.

## Installation

```bash
# From the skill hub (if published)
hermes skills install daily-devotion

# Or clone and copy
git clone https://github.com/GumbyEnder/hermes-skill-devotion.git
cp -r hermes-skill-devotion ~/.hermes/skills/spiritual/daily-devotion/
```

## Usage

Load the skill in any Hermes session:

```
/skill daily-devotion
```

Then trigger with: `"devotion"`, `"good morning"`, `"verse for today"`, `"encouragement"`, `"daily bread"`, `"family journal"`.

## Content

- **86 devotionals** across 12 themes — creation, craftsmanship, wisdom, perseverance, blessing on work, renewal, foundation, legacy, courage, clarity, humility, hope
- Each entry: Bible reference, full text, theme tags, and developers tie-in note
- Obsidian daily note integration with family journal prompt

## Structure

```
hermes-skill-devotion/
├── SKILL.md                # Skill instructions and activation rules
├── references/
│   └── verses.json         # 86 devotionals database
└── README.md
```

## License

MIT
