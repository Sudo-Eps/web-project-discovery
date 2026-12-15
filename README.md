# Web Project Discovery

A skill for AI assistants that stops them from writing website or app code too early. When a request is vague, the assistant asks one question at a time about the design, content, features, and security needs, writes a plain-text spec for you to confirm, builds only after confirmation, and then reviews its own code for security problems.

This repository contains the same skill packaged for three apps:

- **Claude** (root folder)
- **ChatGPT** (`chatgpt/` folder)
- **Gemini** (`gemini/` folder)

## Why this exists

Vague requests such as "make a nice website" or "make it prettier" usually produce generic designs, unwanted animations, and insecure code. Common problems include API keys placed in frontend files, form inputs with no validation, and admin pages with no login check. This skill changes the process: discovery first, then confirmation, then build, then security review.

## What the skill does

1. **Discovery:** Asks one question at a time about purpose, audience, pages, content, colors (hex codes), fonts, style, layout, animation, functionality, data, and security.
2. **Explains options:** If you do not know a term, the assistant explains it with examples. For example, a marquee is text that scrolls continuously in one direction, while a looping animation is any movement that repeats.
3. **Confirms the spec:** The assistant writes the full spec in plain text, marks every assumption, and waits for your confirmation.
4. **Builds:** Follows the confirmed spec only. New features need your approval first.
5. **Security review:** Checks for exposed API keys, unvalidated inputs, unprotected admin pages, script injection risks, and unnecessary dependencies, then reports each finding and how it was fixed.

## Repository structure

```
web-project-discovery/
├── SKILL.md                          # Claude version
├── README.md                         # This guide
├── chatgpt/
│   ├── plugin.json                   # ChatGPT plugin manifest
│   └── skills/
│       └── web-project-discovery/
│           └── SKILL.md              # ChatGPT skill
└── gemini/
    └── SKILL.md                      # Gemini skill
```

The `SKILL.md` files have the same content. Each folder is separate so each app gets the format it expects.

## Installation

### Claude (app or website)

1. Download `SKILL.md` from this repository, or download the whole repository as a ZIP.
2. In Claude, go to **Settings**, then **Capabilities**, then **Skills**.
3. Tap **Add**, then select the `SKILL.md` file or the ZIP file.
4. Confirm that the skill shows as **Added**.

### ChatGPT

1. Download `chatgpt/` as a ZIP. The ZIP must contain `plugin.json` and the `skills/` folder at its top level.
2. In ChatGPT, go to **Plugins**, then tap **Add**, then **New Plugin**.
3. Select the ZIP file and tap **Add plugin**.

If ChatGPT shows an error about the plugin format, check that the ZIP contains `plugin.json` and `skills/web-project-discovery/SKILL.md` at the top level, not inside another folder.

### Gemini

1. Open **Gemini**, then go to the skills or customize section.
2. Select **Upload skill**.
3. Upload the `gemini/` folder, or the `SKILL.md` file from that folder.
4. Follow the prompts and confirm the upload.

The skill name must be in kebab-case, and `SKILL.md` must be in the main folder. This version meets both requirements.

### Install on a phone with Termux or Kali NetHunter

Clone the repository:

```bash
git clone https://github.com/Sudo-Eps/web-project-discovery.git
```

Then copy the file for the app you use to your Downloads folder, so you can select it in the app's upload screen:

```bash
cp web-project-discovery/SKILL.md /sdcard/Download/SKILL.md
```

### Install on a laptop or PC

Clone the repository with Git, or download it as a ZIP from GitHub and extract it. Then upload the file for your app as described above.

### Claude Code (optional)

```bash
mkdir -p ~/.claude/skills
cp -r web-project-discovery ~/.claude/skills/
```

## How to use

After the skill is added, start with a vague request, for example:

> Build me a website for my store.

The assistant should reply with a question, not code. Answer one question at a time. When the assistant shows the spec, reply **yes** to start the build, or tell it what to change.

To test the security review, ask after the build:

> Review the code you made for security issues.

## Example of a complete request

> Build a one-page website for a milk tea shop called "Sago Lab" in Cebu. Audience: students and millennials. Sections: hero, menu (classic, fruit, seasonal), location, and contact form. Colors: #2B1B17 background and #F4C542 accent. Fonts: Playfair Display for headings, Inter for body text. Style: modern and bold with plenty of whitespace. Responsive on mobile. No API keys in frontend code. Validate the contact form before submitting. Before writing code, list your plan and assumptions.

## Contributing

Suggestions are welcome. Open an issue to describe what should change, and explain the real project problem behind it.

## License

MIT License. See the [LICENSE](LICENSE) file for details.
