---
title: Calculator
summary: A scientific calculator for the browser that draws formulas as on paper — real fractions, exponents and roots — and solves equations in x. Can be added to a phone's home screen.
status: live
featured: false
hidden: false
category: utility
order: 60
areas: [software]
theme: aurora
technologies: [TypeScript, Vite, Vitest, Cloudflare]
image:
  src: /images/projects/calculator.jpg
  alt: Screenshot of the calculator, with the formula display, the scientific keypad on the left, the number keypad on the right and an empty history panel.
  credit: Screenshot of the live app, 14 December 2026.
demoUrl: https://calculator.gabriel-olius.workers.dev
demoLabel: Open Calculator
usage:
  - "Use the keypad or type on the keyboard; the result appears as you type."
  - "Type // for a fraction and ^ for an exponent; press ? to see every shortcut."
  - "Type an equation in x, e.g. “x*0,5 + 8*0,5 = 5”, and press Enter to solve it."
repoUrl: https://github.com/6roli/calculator
repoIsPublic: true
needsReview: true
problem: >-
  Ordinary calculator apps show a long formula as one line of text, which is hard to read and check. I wanted a
  quick calculator I can open from the keyboard or the phone's home screen that draws formulas as on paper and
  solves simple equations as well.
data: >-
  None: everything is computed in the browser. Angle mode, the last answer, memory and history are kept only in the
  browser's local storage.
method: >-
  The display is a small formula editor: the formula is a tree of rows, fractions, exponents and roots, so the
  cursor can move into each box. To calculate, the tree is turned into text and evaluated by a hand-written
  tokenizer and recursive-descent parser — no eval. Linear equations in x are solved exactly; other equations
  numerically, by sampling and bisection, listing every real root.
results: >-
  A public calculator with trigonometry, logarithms, combinatorics, memory and a history you can reuse, and
  clear error messages instead of NaN. 63 automated tests cover the engine, the equation solver and the editor.
limitations: >-
  Numbers are JavaScript floating point, shown with at most 12 significant digits. Non-linear equations are
  solved numerically, so roots outside the sampled range can be missed. No graphs or complex numbers.
architecture: >-
  Static files on Cloudflare's free plan, built and deployed from GitHub on every push. No server, no tracking;
  a strict Content-Security-Policy stops the page from contacting any other site. Monthly cost €0.
---
