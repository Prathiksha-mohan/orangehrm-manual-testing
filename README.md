# OrangeHRM Manual Testing

Manual functional testing of the [OrangeHRM open-source demo](https://opensource-demo.orangehrmlive.com).

## Scope
Login, Forgot Password, Dashboard/Navigation, PIM, Admin User Management, Leave, My Info, general checks.

## Results
| Total | Pass | Fail | Blocked | Pass rate |
|---|---|---|---|---|
| 43 | 42 | 1 | 0 | 97.7% |

## Deliverables
- [Test cases + bug report + test plan](OrangeHRM_Manual_Test_Cases.xlsx)
- [Summary PDF](test-summary.pdf)
- Bug evidence: `evidence/bugs/`

## Approach
Positive, negative, boundary and UI test cases per module. Each case has preconditions, steps, test data, expected and actual results.

## Key findings
- BUG-001: Reset password link was not sent message displayed

## Tools
Excel, GitHub, browser DevTools
