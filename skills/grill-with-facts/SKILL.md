---
name: grill-with-facts
description: Grilling with the facts looked up first. Use instead of `grilling` when the user says "grill" or wants an idea, plan or decision questioned.
---

This skill needs three of Matt Pocock's skills: `grilling`, `domain-modeling` and `research`, from https://github.com/mattpocock/skills. The way of asking is his; this skill adds the facts. One of them is missing: tell the user once, with that link, and go on with the rules below.

Where the project's own rules say how research is handed in or where decisions are written, those rules win.

## 1. Facts first

Look in the user's own words and the project: its notes, its files, the ticket with its newest comments. What is settled there is not asked again. Then look up the facts the first questions depend on, at the source that owns them (the maker's page, the code, the ticket), not in a write-up about it. A few lookups you do yourself. For a large subject call the Skill tool for "research" and wait for its agents' reports.

Open every source before you use it. A search result's short text is not a source. Each fact carries one mark:

- **Checked**: you opened the source in this session. Give the link, one line on why it matters for the decision, and the day if the fact can change.
- **From our notes**: it stands in a note, a file or a ticket, and you didn't check it again. Say where and from when.
- **Not found**: say what you searched.
- **My guess**: nothing behind it but your own reasoning.

A recommendation never rests on a guess without saying so. When the user states something as a fact and a source says otherwise, show it before you go on.

## 2. The questions

Call the Skill tool twice, for "grilling" and "domain-modeling", and follow them, with these differences:

- **One question at a time**, not a round. Ask the one that most other decisions hang on, then wait for the answer.
- Plain words, short, background first. No question cards unless the user asks for them.
- Every question and its recommended answer show the fact they rest on, with its mark and its link, or say what was searched and that nothing was found. What the facts already answer is not asked.
- An answer that needs a new fact: look it up before the next question.
- Thinking aloud ("maybe we even ...") is not a decision. Read it back and ask.

One question looks like this:

> **What we know:** <one or two sentences> (Checked: <link>)
> **Question:** <one question>
> **My suggestion:** <answer, and why in one sentence>

## 3. Write it down as we go

After each answer, before the next question, write down the decision, the reason, and the facts it rests on with their links. Write down too what you assumed: everything you took as given that the user didn't say and no source shows. Keep it in one place:

- There is a ticket for this subject: one comment there, which you keep up to date. Nothing personal, no passwords, no addresses, no customer data.
- There is no ticket, or the subject is personal: one file where the user keeps such notes, outside any repository. Nothing says where: ask once.

The words and decision records that "domain-modeling" wants to write, and the file that "research" writes, go into the same place. They go into a repository only when the user asks for that, by that repository's own rules.

Start the first message of the session with the link to that place.

## 4. The end

When no question is open, let one fresh agent check the facts before you sum up. Give it only the list of facts with their links, not the decisions or what you prefer. It opens each link and says: right, wrong, or not in the source. If a decision rests on a fact that turned out wrong, go back to that question. If no agent can be started, open the links again yourself and say so.

Then give the user two complete lists, one thing per line, in plain words:

- **Decisions:** everything that was decided, each with its reason.
- **Assumptions:** everything you assumed, each with what would change if it is wrong. None: say so.

Below them, in a few sentences: what is still open and what could not be checked. Ask whether an assumption is wrong. One that is wrong goes back to its question. Write both lists into the same place as the decisions. Nothing gets built, installed or changed before the user says that this is right.

## Together with wayfinder

Matt Pocock's `wayfinder` holds the map, this skill asks the questions. The map names this skill under Notes, and each ticket's questions follow the rules above. The decision is written into the wayfinder ticket, not into a second place. Each ticket ends with its own two lists, and the finished map with the lists of all its tickets together.

## If a skill cannot be called

Look for its `SKILL.md` and read that instead: `find ~/.claude/plugins ~/.claude/skills ~/.agents/skills -path "*/<name>/SKILL.md"`. Not found there either: say so, and go on with the rules above.
