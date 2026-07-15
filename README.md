![Awesome Product Skills - 16 classic product books, as coaching skills for your AI agent](./assets/banner.png)

# Product Skills

**Sixteen coaching skills for day-to-day product work, each grounded in one classic product book.**

Strategy, discovery, design, metrics, growth, experiments, and leadership. Each skill turns a book into a practical coach: it applies the book's named principles to your real work, makes you produce a concrete artifact, and stops you from the anti-patterns the book warns about. Every principle a skill teaches is backed by a short passage copied from the book, so the coaching stays true to the source instead of drifting into generic advice.

---

## Who this is for

- **Product managers, designers, founders, and product leaders** who want a specific book's thinking applied to a specific decision, without re-reading the whole book.
- **People using an AI coding/agent tool** (Claude Code, Claude Desktop, or any agent that can load a folder of instructions) who want a specialist coach on tap.
- **Teams** who want a shared, consistent way to pressure-test strategy docs, discovery plans, roadmaps, OKRs, experiments, and feedback.

You can also just open any skill's two files and use them as a human playbook.

---

## What each skill contains

Each skill is a self-contained folder:

```
<skill-name>/
  SKILL.md                     # when to use it, the principles, the required artifact, the workflow
  references/
    book-passages.md           # short teaching passages copied verbatim from the book
```

- **`SKILL.md`** - the operating instructions: the book's core principles, a required work product you must fill in, the anti-patterns to refuse, a session workflow, a fixed output format, a role-play, and a stress-test the skill must not fail.
- **`references/book-passages.md`** - the authority. Teaching passages (definitions, principles, frameworks) copied word-for-word from the book. The skill may only quote from here. No copyright pages, tables of contents, index entries, or author bios - just the teaching.

Every skill produces the same shape of output, so they feel consistent:

```
PRINCIPLES APPLIED   - which named principles apply, and why
FROM THE BOOK        - a short quote from book-passages.md
DIAGNOSIS            - how your current approach aligns / partial / conflicts
IMPROVED ARTIFACT    - the required work product, filled in
IF YOU SKIP          - the realistic failure if you ignore a principle
NEXT 7 DAYS          - three concrete actions
```

---

## The skills

### Foundations - strategy and what to build

| Skill | Book | Author | Use it when |
|-------|------|--------|-------------|
| [good-strategy-bad-strategy](./good-strategy-bad-strategy/) | *Good Strategy / Bad Strategy* | Richard Rumelt | You need a real strategy (diagnosis, guiding policy, coherent actions) instead of a goal list |
| [inspired-product-org](./inspired-product-org/) | *INSPIRED* | Marty Cagan | You are about to build a solution before validating the problem |
| [escaping-build-trap](./escaping-build-trap/) | *Escaping the Build Trap* | Melissa Perri | Your roadmap is a feature list and success means shipping it |

### Customer - discovery and messaging

| Skill | Book | Author | Use it when |
|-------|------|--------|-------------|
| [continuous-discovery](./continuous-discovery/) | *Continuous Discovery Habits* | Teresa Torres | You want weekly customer contact and an opportunity solution tree, not one big quarterly study |
| [finding-right-message](./finding-right-message/) | *Finding the Right Message* | Jennifer Havice | You need converting copy driven by voice-of-customer research, not clever taglines |

### Design - usability and interaction

| Skill | Book | Author | Use it when |
|-------|------|--------|-------------|
| [design-everyday-things](./design-everyday-things/) | *The Design of Everyday Things* | Don Norman | You are critiquing an interface and want to name the real design defect, not blame the user |
| [dont-make-me-think](./dont-make-me-think/) | *Don't Make Me Think* | Steve Krug | You want a page to be self-evident and validated with cheap usability tests |
| [lean-ux](./lean-ux/) | *Lean UX* | Jeff Gothelf and Josh Seiden | You want to run design as hypotheses and small experiments, not big up-front specs |

### Measurement - metrics and goals

| Skill | Book | Author | Use it when |
|-------|------|--------|-------------|
| [lean-analytics](./lean-analytics/) | *Lean Analytics* | Alistair Croll and Benjamin Yoskovitz | You need the one metric that matters for your model and stage, not a vanity dashboard |
| [measure-what-matters](./measure-what-matters/) | *Measure What Matters* | John Doerr | You are writing OKRs and need outcomes, not a task list |

### Growth and experiments

| Skill | Book | Author | Use it when |
|-------|------|--------|-------------|
| [making-websites-win](./making-websites-win/) | *Making Websites Win* | Karl Blanks and Ben Jesson | You want conversion wins from research-led diagnosis, not button-color tests |
| [hacking-growth](./hacking-growth/) | *Hacking Growth* | Sean Ellis and Morgan Brown | You want a high-tempo growth process after confirming the product is a must-have |
| [trustworthy-experiments](./trustworthy-experiments/) | *Trustworthy Online Controlled Experiments* | Ron Kohavi, Diane Tang, and Ya Xu | You are running A/B tests and need results you can actually trust |

### Leading - management and coaching

| Skill | Book | Author | Use it when |
|-------|------|--------|-------------|
| [making-of-a-manager](./making-of-a-manager/) | *The Making of a Manager* | Julie Zhuo | You are a new-ish manager working on 1:1s, feedback, delegation, or hiring |
| [radical-candor](./radical-candor/) | *Radical Candor* | Kim Scott | You have hard feedback to give and want to care personally while challenging directly |
| [empowered-product-leadership](./empowered-product-leadership/) | *Empowered* | Marty Cagan | You lead product people and want to coach and give context, not hand out feature tickets |

---

## How to use

### In Claude Code, Claude Desktop, or another agent

1. Copy the skill folder (or the whole set) into the place your tool loads skills or instructions from.
2. Start the skill by its name, or just describe your situation using the trigger topics in the skill's description. For example, opening `good-strategy-bad-strategy` and saying "help me turn these Q3 goals into a strategy" will trigger the strategy coach.
3. Share your real artifact - the strategy doc, the roadmap, the OKRs, the landing page, the experiment plan.
4. The skill applies the book's principles, quotes the relevant passage, and fills in the required work product for your situation.

Each `SKILL.md` lists both a short alias and its full name under **When to invoke** (for example `/cro` and `/making-websites-win`). Whether a leading-slash command works depends on your tool. If your tool does not register slash commands from a folder, invoke the skill by name or by describing the topic - the trigger words in the description are what matter.

### As a human playbook

Open `SKILL.md` for the principles, the required artifact, and the anti-patterns, and `references/book-passages.md` for the source passages. Work straight down the output format.

---

## How these skills stay trustworthy

These are teaching packs, so the bar is fidelity to the book, not clever-sounding advice. The rules:

- **A skill only teaches what is in its `references/book-passages.md`.** Those passages are copied word-for-word from the book. If a topic is not there, the skill says "not covered in this material" instead of inventing an answer or borrowing from another book.
- **Passages are teaching-only.** No copyright pages, ISBN/LOC blocks, tables of contents, index entries, praise, forewords, or author bios. Just definitions, principles, and frameworks.
- **Practice skeletons are operational.** The fill-in templates in `SKILL.md` are application aids. They are not claimed to be reprints of anything the book printed.
- **Every skill carries a stress test** - a realistic prompt that would tempt a generic assistant into bad advice, plus the behavior the skill must show instead. This is how we keep the coaching from regressing into yes-man mode.
- **Coverage is stated honestly.** Two skills carry an explicit note:
  - *Don't Make Me Think* is built from a short third-party **summary** of the book, not Krug's full text. That skill quotes the summary's wording and does not claim full-book chapter depth.
  - *Finding the Right Message* is built from a **smaller extraction**, so it covers fewer principles and deliberately does not invent extra frameworks.
- **One book per skill.** Skills hand off to each other (listed in each `SKILL.md`) rather than merging multiple books into one invented mega-framework.

### How the pack is kept clean

Every passage file is checked to be free of junk (copyright/ISBN, index-entry stacks, tables of contents, bare URLs, author bios), every principle listed in a `SKILL.md` is checked to have a matching passage, and files are checked for stray packaging tells. New contributions are held to the same checks.

---

## Attribution and fair use

These skills quote short passages from copyrighted books for the purpose of teaching and commentary. All rights to the original text remain with the authors and publishers. The passages are deliberately brief and are not a substitute for the books.

**If a book is useful to you, buy it and read it.** The full source list is below. This pack is a study and application aid, not a replacement.

The skill scaffolding (the `SKILL.md` structure, the workflow, the templates, and the tooling) is free to use and adapt.

---

## Contributing

Pull requests are welcome for clearer workflows, better triggers, sharper stress tests, and new skills that follow the same pattern: one book, one skill, applied to real work. A new skill should include a `SKILL.md` and a teaching-only `references/book-passages.md`, and it should follow the same fidelity rules (teaching-only passages, every principle backed by a real passage).

Please do not add passages that are not copied from the book, invented chapter numbers, or front matter (copyright, TOC, bios).

---

## Source books

Support the authors by buying and reading the originals.

1. Richard Rumelt - *Good Strategy / Bad Strategy*
2. Marty Cagan - *INSPIRED*
3. Melissa Perri - *Escaping the Build Trap*
4. Teresa Torres - *Continuous Discovery Habits*
5. Jennifer Havice - *Finding the Right Message*
6. Don Norman - *The Design of Everyday Things*
7. Steve Krug - *Don't Make Me Think*
8. Jeff Gothelf and Josh Seiden - *Lean UX*
9. Alistair Croll and Benjamin Yoskovitz - *Lean Analytics*
10. John Doerr - *Measure What Matters*
11. Karl Blanks and Ben Jesson - *Making Websites Win*
12. Sean Ellis and Morgan Brown - *Hacking Growth*
13. Ron Kohavi, Diane Tang, and Ya Xu - *Trustworthy Online Controlled Experiments*
14. Julie Zhuo - *The Making of a Manager*
15. Kim Scott - *Radical Candor*
16. Marty Cagan - *Empowered*
