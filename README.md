# Group Order Split

## About
Group Order Split checks whether an online group order meets the 2-to-6-person and 100 SAR minimum rules, calculates a participant's share of delivery, and reports whether an order remains ready after someone leaves.

## How to use it
1. Give `can_create(people, total_sar)` the number of people and the order total to check whether the group order can be created.
2. Give `person_share(items_sar, delivery_sar, people)` a participant's item total, delivery cost, and group size to calculate that participant's share.
3. After someone leaves, give the updated total to `order_status(total_sar)`; it returns `ready` at 100 SAR or above and `on_hold` below 100 SAR.

## How to add a change
1. Create your own branch from the issue branch and make the change there, not directly on `main`.
2. Commit the change with a clear message and open a pull request using the repository template.
3. Ask a teammate to review and approve the pull request before it is merged; do not merge your own pull request.

## Team
Rayan Alghamdi — Role: [Assign role].

Aws Alzahrani — Role: [Assign role].

Rayyan Alhassar — Role: [Assign role].
