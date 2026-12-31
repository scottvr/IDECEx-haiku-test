# Agent instructions

This is a static web page: plain HTML, CSS and JavaScript under `web/`. There is no build step, no package manager and no test suite yet.

## Checking a change

- Open `web/index.html` in a browser, or serve `web/` with any static server.
- Exercise the behavior your task names, and say in the pull request what you tried and what you saw.
- Check the browser console for errors before you submit.

## Conventions

- Keep changes inside `web/` unless your task says otherwise.
- Do not add dependencies, build tools or frameworks without the owner's approval.
- Keep the existing style of `web/js/calc.js` and `web/styles/main.css`.
- In `TASKS.md`, change only your own task's box, its steps and its ID, as `docs/CLAIMS.md` says.

## Background

`README.md` has the project's goals and the Drake Equation variables. The variable ranges are in `VARIABLE_RANGES` in `web/js/calc.js`, which `validateInput` and the rejection message both read.
