# Manual QA for an e-commerce workflow

This portfolio exercise documents how I tested a demo shop, recorded defects and assessed release risk. The cases follow four customer tasks: register, sign in, find a product and manage the cart. I used TestLink to manage cases and record outcomes, and Jira references to connect failures to defects. The original plan lists Ubuntu and Google Chrome.

## Build 0.0.1 results

The TestLink exports from 31 July 2024 record **18 cases: 10 passed, 6 failed and 2 blocked**. Failures affected duplicate registration, product browsing, and adding or removing cart items. The two blocked cases stopped before the multiple-item and quantity-update checks. [Result matrix](reports/TestLink-Matrix.pdf) · [Execution report](reports/TestLink-raport.pdf)

**Release recommendation for the tested build: hold.** The cart failures affect a core shopping task. The exit criteria were not met on the available evidence. Follow the links from each case to its historical outcome, defect or blocker, and retest status. [Test report and release assessment](reports/TestReport.md) · [Defect review and proposed priorities](reports/DefectReview.md)

## Proposed retest cases

The updated cases use concrete test inputs, starting states and expected results. They retain the original TestLink IDs so each proposal can be traced to the historical run. These versions have not been executed.

- [Registration](tests/TestCases_Registration.md) checks required fields and rejects duplicate account creation.
- [Login](tests/TestCases_Login.md) checks valid access and failed sign-in through observable session state.
- [Product browsing](tests/TestCases_ProductBrowsing.md) uses a known catalog to check images, search, categories and quantity boundaries.
- [Shopping cart](tests/TestCases_Cart.md) checks product identity, quantity, totals and whether changes persist after reload.

The same checks are useful when automating a business workflow. Define the starting state, run one action, then verify the resulting record or total. Record blocked steps separately so a failure in setup does not look like a failure in the business rule under test.

## TestLink screenshots

The [case list](screenshots/testlink_test_cases_list.png) shows all four suites. The [EC-3 detail](screenshots/testlink_test_case_details.png) shows the original missing-password registration case.
