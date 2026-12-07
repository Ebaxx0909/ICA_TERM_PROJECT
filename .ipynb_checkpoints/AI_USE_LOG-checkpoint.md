# GenAI Use and Verification Log

## Team disclosure
We used a generative AI assistant (Claude, by Anthropic) to review our project, check our data against the PBS reports, tell us where our code should go, help with Git, and write the first draft of the README and this log. [Add any other AI tool or use here.]

Every number in the poster and the README comes from the notebook output. The team checked this. [Confirm before submitting.]

Rows marked [confirm] must be checked by a team member before we submit.

## Activity record
| Date | Task | AI assistance | Human verification | Outcome |
|---|---|---|---|---|
| 2026-11-28 to 2026-12-03 | Review the project | Claude acted as a senior data analyst. It rated the project and listed what was weak. | We compared its points with the student project guide.
| 2026-12-04 to 2026-12-06 | Check our quintile file against PBS | We gave Claude the PBS weekly SPI reports. It compared them with `category_inflation_index_by_quintile.csv` and found they do not match. | We uploaded the reports ourselves. | It's Added to the limits in the README file. |
| 2026-12-07 | Go back to the earlier notebook on GitHub | Claude gave us Git commands to restore the notebook from commit `42fee33`. | We ran each command ourselves and checked the push on GitHub. | Notebook restored (commit `73d7efa`). |
| 2026-12-07 | Write the README and this log | Claude wrote the first draft of both from the notebook, the poster and our markdown files. | We checked every number against the notebook output. | Used after our edits. |

## What did Claude get wrong?
- It said the weekly PBS report has weights for Q1 and Q5. It only has weights for Q1 and all households. This was corrected.
- It said the old PBS report links probably still worked. They gave a 404 error for us.

## What stayed our own?
- The research question and the choice of Q1 and Q5.
- The data cleaning steps and the data quality log.
- The city, basket and fuel analysis and the poster. 
- Deciding what to keep, what to remove and what to submit.

## Verification checklist
We cross a box only when we have really done it.
- [x] No personal or confidential information was entered
- [x] Unsupported explanations were removed.
- [x] AI assistance is disclosed.
- [x] Team members can explain the submitted work.
