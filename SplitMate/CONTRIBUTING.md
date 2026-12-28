# Contributing to SplitMate

## Welcome and introduction

Thanks for helping with SplitMate in the JIT ACM 15 Days Dev Challenge 2026. New features, small fixes, design changes, testing and documentation are welcome. You can contribute multiple improvements and suggest ideas beyond the table.

## Understanding the project

Three roommates can pay very different amounts for a shared weekend. Reading the transaction list alone does not show who covered more than their share. SplitMate combines the record of payments with an equal share for every person present at each purchase. The same ledger works for a short trip, lunch with classmates or a shared project supply run.

Preserve integer arithmetic and the original participant IDs. Start with the [current behavior](README.md#user-instructions) and the [core functions](README.md#core-functions). Try the interactions in a browser before making changes.

## Contribution opportunities

Difficulty is a guide to the expected work. Suggested paths are relative to `SplitMate/`. Each outcome describes something a reviewer should be able to observe.

| Contribution | Description | Expected outcome | Suggested files | Difficulty |
| --- | --- | --- | --- | --- |
| Unequal expense splitting | Allow weighted shares | Weights of two and one divide ₹90 into ₹60 and ₹30 | index.html, script.js | Intermediate |
| Percentage-based splitting | Accept participant percentages | Invalid totals cannot be submitted | index.html, script.js | Intermediate |
| Custom amount splitting | Enter individual rupee shares | The paise sum must equal the receipt | index.html, script.js | Intermediate |
| Selective member participation | Include a subset of the group | Excluded people have no new share | index.html, script.js | Intermediate |
| Multiple group management | Keep independent group ledgers | Switching groups preserves separate totals | index.html, script.js | Advanced |
| Member removal | Retire inactive members | Historical expenses still display their payer | index.html, script.js | Intermediate |
| Member editing | Rename members without changing IDs | History reflects the corrected name | index.html, script.js | Beginner |
| Expense editing | Revise a recorded amount | Updated balances still sum to zero | index.html, script.js | Intermediate |
| Expense deletion | Confirm removal of a receipt | Every affected share is reversed | index.html, script.js | Intermediate |
| Expense categories | Tag expenses by purpose | The transaction displays the chosen category | index.html, script.js | Beginner |
| Expense filtering | Filter history by date and payer | Group totals remain unambiguous | index.html, script.js | Intermediate |
| Transaction search | Search expense titles | Clearing the query restores all transactions | index.html, script.js | Beginner |
| Settlement calculations | Suggest who should pay whom | Following the suggestions clears outstanding amounts | index.html, script.js | Intermediate |
| Simplified debt settlement algorithm | Reduce redundant transfers | Net obligations stay unchanged | index.html, script.js | Advanced |
| Settlement history | Record completed repayments | Transfers do not inflate spending | index.html, script.js | Intermediate |
| LocalStorage persistence | Persist a validated local ledger | Reload preserves frozen membership lists | index.html, script.js | Intermediate |
| Recurring expenses | Schedule repeated costs | Reopening the page avoids duplicate entries | index.html, script.js | Advanced |
| Multiple currency support | Separate totals by currency | Amounts in different units never mix silently | index.html, script.js | Advanced |
| Currency conversion using configurable sample rates | Use clearly labeled demonstration rates | The applied rate appears alongside the conversion | index.html, script.js | Intermediate |
| Weekly expense summaries | Group costs by local calendar week | Boundary dates belong to exactly one week | index.html, script.js | Intermediate |
| Monthly expense summaries | Summarize spending by month and year | January totals stay separate across years | index.html, script.js | Beginner |
| Expense category charts | Visualize spending by category | The chart totals match recorded expenses | index.html, script.js | Intermediate |
| Interactive balance graphs | Explore balances using a chart | Keyboard users can read precise values | index.html, style.css, script.js | Intermediate |
| Individual transaction reports | Show a member ledger | Paid and shared amounts reconcile to the balance | index.html, script.js | Intermediate |
| Printable expense summaries | Format printable group statements | Long names wrap without clipped values | index.html, style.css, script.js | Beginner |
| CSV export | Export spreadsheet-safe transaction rows | Commas and formula-like titles stay literal | index.html, script.js | Intermediate |
| JSON import and export | Validate ledger imports | Broken payer references cannot overwrite a group | index.html, script.js | Advanced |
| Receipt attachment support | Attach local receipt images | Oversized attachments show clear errors | index.html, script.js | Intermediate |
| Expense notes | Add optional context to expenses | Plain text appears safely in history | index.html, script.js | Beginner |
| Group avatars | Identify members with initials | Matching initials retain distinct full names | index.html, script.js | Beginner |
| Dark mode | Offer a low-light palette | Debt signs remain distinguishable | index.html, style.css, script.js | Intermediate |
| Mobile interface improvements | Reorganize mobile balance rows | Large amounts fit narrow displays | index.html, style.css, script.js | Beginner |
| Calculation unit tests | Test remainder distribution across group sizes | No expense loses a paisa | script.js, tests.html (new) | Beginner |
| Advanced form validation | Explain invalid decimal input inline | Corrections preserve the other fields | index.html, script.js | Intermediate |
| Accessibility improvements | Announce balance changes after saving | Assistive technology reports the updated total | index.html, style.css, script.js | Beginner |
| Reproduction guide | Document how remainders and late joiners affect shares | A reader can verify the behavior with sample data | README.md | Beginner |
| Code organization | Separate rendering from updates in addMember | Existing user actions still pass the regression checks | script.js | Intermediate |

## Local development setup

Fork the [JavaScript repository](https://github.com/jitacm/15-days-dev-javascript) on GitHub. Replace YOUR-USERNAME with your GitHub username in the commands below.

```bash
git clone https://github.com/YOUR-USERNAME/15-days-dev-javascript.git
cd 15-days-dev-javascript/SplitMate
git switch -c feature/splitmate-settlement
```

Open `index.html` directly or use Live Server from VS Code. Verify that the starting version behaves as described in the README. No build step is needed.

## Understanding the folder structure

- [`index.html`](index.html) — Defines the page structure, visible instructions, controls and labels. Loads local scripts in order.
- [`style.css`](style.css) — Align currency values and retain explicit signs. Responsive rules adjust spacing and typography.
- [`script.js`](script.js) — Connects browser events to the application state and renders changes. Start with addMember to trace the main interaction.
- [`assets/favicon.svg`](assets/favicon.svg) — Local vector mark used by the browser tab and heading.
- [`README.md`](README.md) — Explains usage, current behavior and test expectations.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — Lists development ideas, review checks and the Git workflow.

## HTML development guidelines

Use native buttons, labels and form controls. Keep IDs unique and update the matching listener whenever an ID changes. Explain the purpose of controls in visible language. Make validation messages available next to the action that caused them.

## CSS styling guidelines

Align currency values and retain explicit signs. Test at 320, 768 and 1280 CSS pixels as well as increased text size. Inspect wrapping, focus rings and spacing around the most crowded part of the interface. Keep styles local to this directory.

## JavaScript coding guidelines

Preserve integer arithmetic and the original participant IDs. Use descriptive function names and predictable return values. Attach listeners during initialization and insert user text through textContent. If the public behavior of a function changes, update the [function table](README.md#core-functions).

## Feature development guidelines

Describe the proposed interaction, what changes in memory and what the user sees after cancellation or repeated input. Preserve these existing boundaries unless your change explicitly addresses them.

All current members participate equally. The extra paise consistently go to earlier participants. Refresh clears the session. The dashboard records expenses without transferring money.

## Bug reporting guidelines

Provide a short title, browser version, device, reproducible steps, expected result and actual result. Include member order, exact paise amounts and expected balances. Report console errors with private paths and personal details removed.

## UI and interaction improvements

Align currency values and retain explicit signs. Check the empty or initial state, ordinary use and recovery after an interrupted action. Include before and after views in your pull request when they help reviewers understand the change.

## Accessibility guidelines

Check payer labels and signed balance descriptions. Tab through controls in reading order. Test Enter and Space on buttons, preserve visible focus and pair color changes with meaningful text. Explain any interaction that depends on precise pointer movement.

## Performance optimization

Measure repeated balance calculations for long ledgers. Compare the same input before and after changing the code. Record the browser, device, input size and timings. Verify that previously correct results stay identical after the optimization.

## Documentation guidelines

Explain how remainders and late joiners affect shares. Include a short reproducible example and distinguish implemented behavior from proposals. Keep Markdown links relative and verify them from this directory. Move completed ideas into the feature documentation when applicable.

## Testing requirements

- Add Aman and then AMAN → the second entry is rejected.
- Enter 12.345 → no transaction appears.
- Split ₹1.01 three ways → shares total exactly 101 paise.
- Add a fourth member → earlier shares stay unchanged.
- Cancel group reset → all transactions remain.

Repeat relevant tests with keyboard input and touch-sized controls. Check the browser console and describe any browser or device you could not test. For a bug fix, include the original failing case and how to verify the corrected result.

## GitHub contribution workflow

1. Follow the [local setup](#local-development-setup) to fork, clone and create a branch.
2. Implement your changes inside `SplitMate/`. Run the application and repeat the checks above.
3. Inspect the changed paths and staged diff from inside the project folder. Adjust the example message and branch name to match your work.

```bash
git status --short
git diff
git add -- .
git diff --cached
git commit -m "feat: add expense settlement calculations"
git push -u origin feature/splitmate-settlement
```

4. Open a pull request from your fork to the default branch of [jitacm/15-days-dev-javascript](https://github.com/jitacm/15-days-dev-javascript). Check the base repository and review the Files changed tab.
5. Respond to maintainer feedback and push follow-up commits to the same branch. Your GitHub pull request is your submission.

## Branch naming guidelines

Use a short descriptive path such as `feature/splitmate-settlement`. Other examples include `fix/splitmate-validation` and `docs/splitmate-usage`.

## Commit message guidelines

Use a verb that tells reviewers what changed. Examples include `feat: add expense settlement calculations`, `docs: explain SplitMate test cases` and `style: improve SplitMate layout on narrow screens`.

## Pull request guidelines

Name the project and summarize the changes. Describe the original behavior, your implementation, how to reproduce the result and any remaining limitations. Link related discussions where useful. For visible changes include screenshots when they clarify the result.

## Pull request checklist

- [ ] The app opens directly and the new behavior works.
- [ ] Existing interactions and input validation still work.
- [ ] The console has no new errors and the HTML remains valid.
- [ ] Phone, tablet and desktop layouts remain usable.
- [ ] Keyboard focus and labels are clear.
- [ ] Code is readable and consistently formatted.
- [ ] Relevant documentation and examples are current.
- [ ] Visual changes have supporting screenshots where useful.
- [ ] The diff excludes unnecessary dependencies and temporary files.
- [ ] No credentials, confidential information or private test data appear.

## Suggested future improvements

- **Percentage-based splitting** — Accept participant percentages. Invalid totals cannot be submitted.
- **Custom amount splitting** — Enter individual rupee shares. The paise sum must equal the receipt.
- **Selective member participation** — Include a subset of the group. Excluded people have no new share.
- **Multiple group management** — Keep independent group ledgers. Switching groups preserves separate totals.

## Community conduct

Treat other participants with respect. Explain technical concerns through reproducible examples, acknowledge earlier work and give people room to ask questions. Keep discussion relevant to the project. Use sample names and expenses in shared demonstrations. Financial details stay in memory until the page closes or resets. Never include banking credentials or real receipts in public reports.
