# Revenue Contract Agent: class demo

An illustrative, single-file demo of how an AI agent could turn a signed client contract into a billing-ready record, flag what does not fit, and route each contract to the right level of human review.

Built for a team presentation in MBAP 486, Applying AI for Business Transformation (Case Western Reserve University, Fall 2026).

**Live demo:** `https://<your-username>.github.io/<repo-name>/`

> Illustrative class demo. Synthetic contracts. Not a vendor product.

## What it shows

At a professional-services firm, nothing can be billed until a specialist reads the signed contract and keys its terms into the system. The demo walks through a target state in which an agent does the first pass.

1. **Inbox.** Twenty signed statements of work arrive. Folders split them into "Needs review" and "Auto-approved", and each flagged row states the reason in plain words.
2. **Review.** The drafted record shows eight contract fields. Clicking a field opens the source contract and highlights the text it came from. A "Firm rule check" line and three canned questions explain what the reviewer should look at.
3. **Before and after.** A side-by-side comparison of the manual steps today and the target state with the agent.

## The three review tiers

| Tier | When it applies | What the reviewer does |
|---|---|---|
| Auto-approved | No flags | Nothing; shown as approved automatically |
| Flag review | Time-and-materials contract with no expense cap | Quick check, then Approve |
| Specialist review | A required field is missing (effective date, payment terms or unit price), or the fee and hours do not fit | Return to engagement lead |

In the sample batch, 16 contracts are auto-approved, 2 need a flag review and 2 go to a specialist. These counts are computed from the sample data when the page loads.

## How to run it

Open `index.html` in a browser. There is nothing to install and no network connection is needed.

- Use the tabs at the top right, or the Left/Right arrow keys or PageUp/PageDown, to move between the three views.
- Click any row in the inbox to open that contract.
- Click any field in the record to see its source in the contract.

## Suggested 75-second walkthrough

1. Inbox: point out the four contracts that need a person, and the reason on each row.
2. Open an auto-approved contract and click one field to show the highlighted source.
3. Open a contract flagged "No expense cap": one low-severity flag, then Approve.
4. Open the contract flagged "Fee and hours do not fit": it goes back to the engagement lead.
5. Finish on "Before and after".

## What this is not

- **Not a real product.** It is the team's own illustration of a concept and does not copy any vendor's interface.
- **Not a live AI model.** The extracted fields are prepared in advance so the demo behaves the same way every time. The flag rules are simple checks written for these sample contracts.
- **Not real data.** Every firm, client and person named is invented. No real contracts were used.
- **Not evidence of results.** The demo makes no claims about accuracy, time saved or money saved.

## Technical notes

- One self-contained HTML file with inline CSS and JavaScript. No build step, external libraries or network calls.
- Tiers and flags are derived at load time by a small rules module; they are not stored with the contracts.
- A built-in self-check runs on load. To see the results, open the browser console and run `ContractAgentTests.run()`.

## Credits

MBAP 486 project team: _add names here_.
