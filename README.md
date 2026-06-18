# Searchable Combobox Interview Question

This directory contains two self-contained Create React App projects for a **Searchable Combobox** interview question.

## Structure

```
searchable-combobox/
├── question/     # Incomplete implementation — share with candidates (fork on CodeSandbox)
└── answer/       # Complete solution — interviewers only
```

## Question (`./question/`)

Candidates implement a searchable combobox in a single file:

- `src/components/SearchableCombobox/SearchableCombobox.js`

**Expected test results:** 0/4 milestones passing initially.

## Answer (`./answer/`)

Reference solution with all four milestones complete.

**Expected test results:** 4/4 milestones passing.

## Running

```bash
cd question   # or answer
npm install
npm start     # open http://localhost:3000
npm test      # run milestone tests
```

## Milestones

| #   | Milestone               | What to implement                                                   |
| --- | ----------------------- | ------------------------------------------------------------------- |
| M1  | Fetch and show results  | Call `searchOptions(query)` on input change and render the list     |
| M2  | Debounce search (300ms) | Debounce API calls; clear timers on cleanup                         |
| M3  | Keyboard navigation     | Arrow Down/Up move focus (wrap); Enter selects                      |
| M4  | Select and empty state  | Click or Enter fills input and closes list; show "No results found" |

## CodeSandbox

- **Question fork link:** TBD
- **Solution link (interviewers only):** TBD

## Interviewer Notes

| Milestone | Common stuck points                            | Hint                                                      |
| --------- | ---------------------------------------------- | --------------------------------------------------------- |
| M1        | Forgetting async/await or not opening list     | "Call the provided searchOptions; store results in state" |
| M2        | Not clearing timeout on cleanup                | "Return a cleanup function from useEffect"                |
| M3        | Index -1 or off-by-one                         | "Use the provided getFocusedIndex helper"                 |
| M4        | Dropdown stays open; empty shown while loading | "Check loading flag before showing empty message"         |

**Follow-up questions (if time remains):**

- Difference between debounce and throttle?
- How would you add click-outside to close?
- How would you prevent stale API responses (AbortController)?
