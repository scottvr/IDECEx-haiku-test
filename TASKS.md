# Tasks

Unchecked boxes are work this project wants. A box is checked by the pull request that does the work, and counts once that is merged. Workers pick an available box at random. If a task depends on others, start each of those with a name in parentheses, such as `(reader)`, and give the task a line of its own that lists them, such as `Needs: reader, fixtures`. It waits until they are merged. Every other task must be workable on its own, in any order. Boxes nested in another box are the steps of one task, which one worker does from top to bottom.

Write the outcome, and how a reviewer can tell it was achieved. Leave a blank line between tasks. To reword a task somebody has already claimed, talk to them first.

Replace the example below with your own headings and boxes. Workers ignore it, because it is in a code block.

```markdown
## Parser

- [ ] Accept CRLF input. LF and CRLF fixtures should produce identical records.

- [ ] Preserve empty fields at the end of a record. A fixture with two of them reads and writes back unchanged.
```

## Calculator inputs

- [x] (slider) Add a slider beside each variable's number input. Moving a slider updates its number input, typing in the input moves the slider, and both trigger the same recalculation. A reviewer should see all eight variables with a slider, and check that dragging the f_p slider to its end changes the f_p field and the result of N. <!-- workq:wq-978a417a -->

- [x] Name the allowed range when a value is rejected.
  Needs: slider

  When an input is outside its range, the message names the variable and its range, such as "f_p must be between 0 and 1." The message comes from the ranges in `validateInput`, not a copy. A reviewer should type 1.5 into f_p and see that message, and check that N does not change. <!-- workq:wq-1e5ae721 -->

## Calculator cleanup

- [x] (dedupe) Remove the duplicate definitions in `web/js/calc.js`. `calculate`, `randomizeUnlocked` and `startNewTrace` are each defined twice in the same handler. Keep the copy that runs today, which is the later one, and delete the other. A reviewer should check that the file has one definition of each, and that entering R_star = 3 still gives N = 0.3000 and Randomize still changes unlocked values. <!-- workq:wq-dc5cbc92 -->

- [x] Make Reset leave the page consistent.
  Needs: dedupe

  `resetToDefaults` should set the solve-for select back to N through `updateSolveForVariable`, so the N input and the other variables' locks and sliders match `currentSolveFor`. It should also reset `calculationHistory.traces` to the same shape the page starts with, not `[[]]`. A reviewer should solve for f_p, press Reset, and check that N is the solved-for field again, its slider is disabled, and f_p's slider is enabled. <!-- workq:wq-dd24f340 -->
