# Logic lab

Build a digital circuit in your browser, watch the signals move and read the truth table.

**[Try it](https://mohamedelagamawy.github.io/demos/logic-lab/)**

[![Logic lab](https://mohamedelagamawy.github.io/img/logic-lab.webp)](https://mohamedelagamawy.github.io/demos/logic-lab/)

## What it does

- **Drag parts** onto the board and wire them together
- **Circuits that remember**: latches and clocked memory work, because signals settle over time
- **Truth table and formula** that update while you build
- **Signal view** that draws every input and output against the clock
- **Share a circuit** as a link, with undo and redo

Built with React, TypeScript, Vite, SVG.

## Run it on your computer

You need Node.js 24 or newer.

```
npm install
npm run dev
```

`npm test` checks the rules, and `npm run build` makes the files for a web server.

## How it works

`src/logic.ts` works out the signals. It keeps the last values and lets them run until nothing changes, which is what lets a latch hold its state. A circuit that never settles is marked. Links are checked piece by piece before they’re opened. `src/App.tsx` draws the board with SVG.

## Where it comes from

The idea comes from a Java logic lab I built with a team of six at Ain Shams University in 2020. This is a new version for the web and shares no code with it.

I made this version in 2026 with AI assistance. It uses sample data and isn’t client work.
