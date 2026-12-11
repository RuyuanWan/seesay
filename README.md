<img src="img/logo.png" alt="SeeSay logo" width="160">

# SeeSay

**Live picture captions for hard-of-hearing calls.**

When you talk, SeeSay shows your words as large captions and turns the key words into pictures above your face. Say "I cooked dumplings for dinner," and your hard-of-hearing grandmother sees a pot, a plate of dumplings, and a dinner table. Even if she missed a word, she can see what you meant.

**Try it:** https://ruyuanwan.github.io/seesay/ (Chrome or Safari; allow camera and microphone)

**One page summary:** [SeeSay-one-page-summary.pdf](SeeSay-one-page-summary.pdf)

## What the prototype does

- Phone-style video call that runs in the browser, nothing to install.
- Live captions for anything you say.
- Picture captions for three example sentences, shown the moment each key word is spoken:
  1. "Last month I went to Budapest for a trip."
  2. "I cooked dumplings for dinner today."
  3. "What did the doctor say?"
- Adjustable caption size, a movable video window, and camera and microphone on/off buttons.

In this prototype the pictures for the three example sentences are chosen in advance, so we could test the experience of real-time picture captions. In the full system, a language model picks the key words and the pictures for any sentence.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in Chrome or Safari.

## Credits

Pictographic symbols by Sergio Palao, from [ARASAAC](https://arasaac.org), Government of Aragón, licensed CC BY-NC-SA. Demo photos are used for illustration only.

Built for the Nittany AI Challenge 2026.
