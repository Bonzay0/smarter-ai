# smarter-ai

Teach your AI to go further than its harness and default training, and make it smarter.

There is one skill so far, more will follow.

## grill-with-facts

It questions your plan, but looks up the facts first.

- It looks up what the questions depend on, and marks each fact: checked, from your notes, not found, or a guess.
- It asks one question at a time and shows the fact behind each.
- It writes each decision down right after your answer.
- At the end a fresh agent opens the links and checks the facts.
- You get two full lists: all decisions and all assumptions.

Start it with:

```
/smarter-ai:grill-with-facts <your plan or question>
```

**It needs Matt Pocock's skills:** `grilling`, `domain-modeling` and `research` from [mattpocock/skills](https://github.com/mattpocock/skills). The way of asking is his. None of his text is copied here. Install both.

## Install

**In your Claude account**, for cloud sessions and every PC signed in to that account: open [Customize > Plugins](https://claude.ai/customize/plugins), choose **Add > Add marketplace**, enter `mattpocock/skills` and add its plugin. Do the same with `Bonzay0/smarter-ai`. Switch on **Sync automatically** for both, and updates arrive by themselves.

**Only in Claude Code on one PC:**

```
claude plugin marketplace add mattpocock/skills
claude plugin install mattpocock-skills@mattpocock
claude plugin marketplace add Bonzay0/smarter-ai
claude plugin install smarter-ai@smarter-ai
```

## Licence

MIT
