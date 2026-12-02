# Concise Technical Tutor

A Claude skill that explains technical topics briefly and to the point, then hands you a compact note ready for Notion. No filler, no motivation, no long introductions.

## Purpose

Helps you understand programming languages, frameworks, libraries, commands, protocols, databases, and developer tools. After each explanation it gives a short **Memory note** you can copy into Notion and review later.

## Who it's for

- People who study by keeping notes in Notion.
- People who want short explanations instead of long lectures.
- People who want to see what is already covered and what is left.

## Installation

Folder structure:

```text
concise-tech-tutor/
└── SKILL.md
```

**Claude.ai (web and apps).** Zip the `concise-tech-tutor` folder and upload it in the Skills section of settings (Settings → Capabilities). Menu names may differ depending on your version and plan.

**Claude Code.** Put the folder in `~/.claude/skills/` (all projects) or in `.claude/skills/` inside a project.

You don't need to enable the skill in each chat: Claude picks it up automatically when your request matches its description.

## Usage

Just write your request. The skill triggers on phrases like:

- "explain how Promise works"
- "break down Docker volumes"
- "make a note on HTTP caching"
- "cheat sheet for git"
- "compare PostgreSQL and MySQL"

(Russian triggers also work: «объясни», «разбери тему», «как работает», «сделай конспект», «шпаргалка».)

You can set the depth:

| Request | Result |
|---|---|
| "one lesson", "45 minutes" | Essentials only, 1-2 short examples |
| "two lessons", "90 minutes" | Deeper, with subtopics and pitfalls |
| Nothing specified | Moderate depth |

Duration only affects the amount of explanation, not real elapsed time.

## What you get

1. A short definition and what it is used for.
2. The core idea in plain language.
3. A small code example, if it helps.
4. A **Memory note** for Notion.
5. A **Next:** line with the logical next topic.

If the topic has genuinely common mistakes, a **Typical mistakes** block is added (three points at most).

## Commands

| Command | What it does |
|---|---|
| `cheatsheet` | Only a table of commands or syntax |
| `compare A B` | A comparison table |
| `deeper` | Goes deeper into the current subtopic without moving on |
| `recap` | Collects all notes from the chat into one copyable block |
| `show progress` | Shows topic progress (also "where are we", "what's left") |
| `save progress` | Outputs a block you can save in Notion |

`cheatsheet` and `compare` reply with a table only: no Memory note, no Next line.

## Progress

For a large topic the skill builds a list of subtopics and scores each from 0 to 5:

| Score | Meaning |
|---|---|
| 0 | not covered |
| 1 | mentioned |
| 2 | basic idea explained |
| 3 | explained with an example |
| 4 | practical usage covered |
| 5 | nuances and common pitfalls covered |

Progress means "covered in the lesson", not "mastered". The skill does not test your knowledge.

**Resuming in a new chat.** The skill doesn't remember previous chats. Run `save progress`, store the block in Notion, and in a new chat write "continue, here's my progress" and paste it.

## Notion

If Notion is connected to Claude, saying "save to Notion" creates a page or updates an existing one. If it isn't connected, the skill gives you formatted text to copy. It won't claim it saved anything unless the operation succeeded.

## Rules and limits

- No quizzes or exercises unless you explicitly ask to be tested or drilled.
- Replies in your language; identifiers and technical terms stay in English, code comments are in your language.
- For fast-changing technologies it states the version and, where possible, checks current documentation. If it can't verify, it says so.
- If no language or framework is given, it picks the most common one for the topic; if there is no clear default, it asks one short question.
