## What changed

- Fixed `order_status` to compare `total_sar` with `MIN_ORDER_SAR` (100 SAR), instead of `MIN_PEOPLE`.
- Added the four required boundary test cases to `test_rules.py`.
- Completed the README with the supplied team names and project usage instructions.

## Why

Before the fix, an order with a total of 99 SAR incorrectly returned `ready`. The Group Order rule requires an order below 100 SAR to be placed `on_hold` after someone leaves.

## How I checked it

Ran `python -m pytest -q`.

Result: **6 passed**.

The boundary checks confirm that 99 SAR returns `on_hold` and 100 SAR returns `ready`.

## Risks or missing pieces

- Add the actual issue number below after creating the Bug Issue.
- Assign the team roles in `README.md` before final submission.
- A teammate must review and approve this pull request before it is merged.

Closes #
