# Web Project Discovery

A Claude skill that stops Claude from writing website or app code too early. When a request is vague, Claude asks one question at a time about the design, content, features, and security needs, writes a plain-text spec for you to confirm, builds only after confirmation, and then reviews its own code for security problems.

## Why this exists

Vague requests like "make a nice website" or "pagandahin mo" usually produce generic designs, unwanted animations, and insecure code such as API keys in frontend files or admin pages with no login check. This skill fixes the process: discovery first, then confirmation, then build, then security review.

## What the skill does

1. **Discovery:** Asks one question at a time about purpose, audience, pages, content, colors (hex codes), fonts, style, layout, animation, functionality, data, and security.
2. **Explains options:** If you do not know a term, Claude explains it with examples. For example, a marquee is continuous one-direction scrolling, while a looping animation is any repeating movement.
3. **Confirms the spec:** Claude writes the full spec in plain text, with every assumption marked, and waits for your yes.
4. **Builds:** Follows the confirmed spec only. New features need your approval first.
5. **Security review:** Checks for exposed API keys, unvalidated inputs, unprotected admin pages, unsafe script injection, and unnecessary dependencies, then reports each finding and how it was fixed.

## What is a Claude skill?

A skill is a folder that contains a `SKILL.md` file. The file has two parts:

- **Frontmatter** (the part between the `---` lines): the `name` and `description`. Claude reads the description to decide when to use the skill.
- **Body**: the instructions Claude follows once the skill is triggered.

This repository contains one skill:

```
web-project-discovery/
└── SKILL.md
```

## Installation

### Option 1: Claude app or website (recommended)

1. On this GitHub page, tap **Code**, then **Download ZIP**.
2. Extract the ZIP file if your app requires it, or keep it as a ZIP.
3. In Claude, go to **Settings**, then **Capabilities**, then **Skills**.
4. Tap **Add** and select the ZIP file or `SKILL.md`.
5. Confirm that the skill shows as **Added**.

### Option 2: Phone with Termux or Kali NetHunter

```bash
mkdir -p ~/Agent-47/Claude/skills
cd ~/Agent-47/Claude/skills
git clone https://github.com/Sudo-Eps/web-project-discovery.git
```

To upload it back to Claude, create a ZIP without the `.git` folder:

```bash
cd ~/Agent-47/Claude/skills
zip -r web-project-discovery.zip web-project-discovery -x "*/.git/*"
cp web-project-discovery.zip /sdcard/Download/
```

Then follow the Claude steps in Option 1.

### Option 3: Laptop or PC

Using Git:

```bash
git clone https://github.com/Sudo-Eps/web-project-discovery.git
```

Without Git: on this GitHub page, tap **Code**, then **Download ZIP**, and extract it.

Then upload the ZIP or `SKILL.md` to Claude, as in Option 1.

### Option 4: Claude Code

Copy the skill folder to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
cp -r web-project-discovery ~/.claude/skills/
```

## How to use

After the skill is added, start with a vague request, for example:

> Gumawa ka ng website para sa tindahan ko.

Claude should reply with a question, not code. Answer one question at a time. When Claude shows the spec, reply **yes** to start the build, or tell it what to change.

To test the security review, ask after the build:

> Review the code you made for security issues.

## Example prompt for a complete request

> Build a one-page website for a milk tea shop called "Sago Lab" in Cebu. Audience: students and millennials. Sections: hero, menu (classic, fruit, seasonal), location, and contact form. Colors: #2B1B17 background and #F4C542 accent. Fonts: Playfair Display for headings, Inter for body text. Style: modern and bold with plenty of whitespace. Responsive on mobile. No API keys in frontend code. Validate the contact form before submitting. Before writing code, list your plan and assumptions.

## Repository contents

| File | Purpose |
|---|---|
| `SKILL.md` | The skill instructions that Claude follows |
| `README.md` | This guide |

## Contributing

Suggestions are welcome. Open an issue to describe what should change, and explain the real project problem behind it.

## License

Not yet specified.
