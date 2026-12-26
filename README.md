# Typing Dhaba

Hungry truck drivers shout. Type their orders before they drive away.

**Play it: https://shineyrbl-byte.github.io/typing-dhaba/**

![Typing Dhaba](screenshot.png)

## How to play

Start typing an order and it is yours until it is finished. Press Escape or backspace to let it go. If five drivers leave hungry, the dhaba closes. Four shifts, from single words to very strange sentences. There is a patient mode for slow typists.

## How it works

Two waiting orders never start with the same letter, so the first key always chooses one table. The tests play every shift at 15, 25, 40 and 60 words a minute, so that each shift is possible for a normal typist.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
