# Matthew's Revision Trainer

A self-contained multiple-choice revision app for OCR A Maths & Physics.
Works offline in any browser. No accounts, no server, no internet needed once loaded.

## Files

| File | What it is | Do you edit it? |
|------|-----------|-----------------|
| `index.html` | The app itself | Rarely — only if changing how it works |
| `questions.js` | The question bank | **Yes — this is the only file you edit to add questions** |
| `README.md` | This file | As you like |

Keep all three in the **same folder** (or the same GitHub repo). The app loads
`questions.js` by name, so they must sit together.

---

## Putting it on GitHub Pages (free web link)

1. github.com → **+** → **New repository**. Name it e.g. `revision-trainer`,
   set **Public**, tick **Add a README**, **Create**.
2. **Add file → Upload files**. Drag in `index.html` and `questions.js`
   (and replace this README if you like). **Commit changes**.
3. **Settings → Pages**. Source = *Deploy from a branch*, Branch = *main*,
   folder = */ (root)*. **Save**.
4. Wait ~1 minute, refresh. Your live link appears:
   `https://<your-username>.github.io/revision-trainer/`
5. Bookmark it on every device. Progress is saved **per device** in the browser.

**To update later:** open `questions.js` in the repo → pencil (edit) icon →
make changes → **Commit changes**. The live site updates within a minute.

---

## Adding questions (the safe way)

Open `questions.js`. Each question is one block:

```js
{
  q: "What does the symbol \u2229 mean?",
  opts: ["Union", "Intersection", "Subset", "Empty set"],
  a: 1,                       // the CORRECT option: 0=first, 1=second, 2=third, 3=fourth
  e: "\u2229 is intersection \u2014 the elements common to both sets.",
  src: "SME notes 1.2"        // optional: where you checked it
},
```

To add one: copy an existing block, change the text, and **double-check `a`
points to the right option** (counting from 0).

### Three built-in safety checks

**1. The app checks itself on load.**
If any question has the wrong number of options, a bad answer index, a blank
field, or is a duplicate, the app *refuses to start* and shows a red list of
exactly which questions are broken (by topic and number). A malformed question
can never be quizzed. If you see that red screen, fix the listed items in
`questions.js` and reload.

**2. A "flag" button on every question.**
After answering, there's a *"This answer looks wrong — flag for review"*
link. If Matthew thinks an answer is wrong, he taps it. Flagged questions
collect on the home screen under *"Review N flagged questions"*, showing the
question and the answer the app marked correct. Check each against a textbook
or mark scheme, fix it in `questions.js`, then clear the flag.

**3. A draft area for unchecked questions.**
At the bottom of `questions.js` there is a `BANK_DRAFT` section. Put brand-new
questions there first. They are **not shown in the app**. Once a teacher or
textbook has confirmed them, cut and paste them up into `BANK`.

### Checklist before a new question goes live

- [ ] The question has exactly one unambiguous correct answer
- [ ] `a` points to that option (count from 0)
- [ ] The three wrong options are plausible but clearly wrong
- [ ] The explanation says *why*, briefly
- [ ] Checked against a real source (note it in `src`)
- [ ] Ideally: eyeballed by Matthew's teacher or against a mark scheme

> The app's automatic checks catch *mechanical* errors (typos, bad indices).
> Only a person with the syllabus/mark scheme can catch a *conceptual* error.
> The flag button and draft area exist so that human check is easy to do.

---

## Resetting

The **Reset all progress** link on the home screen clears that device's saved
answers. Flags are stored separately and are cleared from the review screen.
