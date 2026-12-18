# WhaleDoc for AI tools

Skills that help AI tools work with [WhaleDoc](https://whaledoc.io), which fills document templates with your data.

## Skills

| Skill | What it does |
|---|---|
| [`whaledoc-templates`](skills/whaledoc-templates/SKILL.md) | Teaches an AI tool to write WhaleDoc templates that open in the WhaleDoc editor exactly as written: the page, fonts, tables, placeholders and pictures the editor supports. |

A skill is a folder of instructions. An AI tool that supports skills reads it when you ask for something it covers,
for example "make me an invoice template for this data".

## Install a skill

1. Download this repository (**Code**, then **Download ZIP**) and unpack it. Each skill is a folder under `skills/`.
2. Add the skill's folder to your AI tool as a skill:
   - **Claude:** compress the skill's folder into its own ZIP file and upload that one. The ZIP file of the whole
     repository won't work. See
     [Using Skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude).
   - **Claude Code:** copy the folder to `~/.claude/skills/`.
   - **Other AI tools:** follow your tool's own guide for adding a skill.

The skill doesn't connect your AI tool to WhaleDoc. WhaleDoc is not open to customers yet. The skill works once it
is, and the documentation then shows how to connect your AI tool.
