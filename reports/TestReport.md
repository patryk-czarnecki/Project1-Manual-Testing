# Manual test report

The TestLink exports dated 31 July 2024 record manual functional testing for build `0.0.1` of the demo e-commerce site. The test plan lists Ubuntu and Google Chrome. The recorded cases cover registration, login, product browsing and the cart. Checkout and order confirmation appear in the exported plan, with no corresponding execution records in the 18 cases.

- [TestLink execution report](./TestLink-raport.pdf) contains the cases, step outcomes and Jira references.
- [TestLink result matrix](./TestLink-Matrix.pdf) contains the final case statuses for build `0.0.1`.
- [TestLink case list](../screenshots/testlink_test_cases_list.png) shows all 18 case IDs. The [EC-3 case detail](../screenshots/testlink_test_case_details.png) shows its version 1 steps in the editor.

## Historical results

**18 planned with a recorded outcome: 10 Passed, 6 Failed, 2 Blocked.** Sixteen cases reached a pass or fail verdict. The two blocked cases had incomplete steps. Links in the table lead to proposed versions of the cases for a future run.

| Case and proposed check | Build 0.0.1 | Defect or dependency | Retest status |
| --- | --- | --- | --- |
| [EC-1 · Register with valid data](../tests/TestCases_Registration.md) | Passed | — | No retest recorded |
| [EC-2 · Register with email missing](../tests/TestCases_Registration.md) | Passed | — | No retest recorded |
| [EC-3 · Register with password missing](../tests/TestCases_Registration.md) | Passed | — | No retest recorded |
| [EC-4 · Register with an existing email](../tests/TestCases_Registration.md) | Failed | EAT-1 | No retest recorded |
| [EC-5 · Log in with valid credentials](../tests/TestCases_Login.md) | Passed | — | No retest recorded |
| [EC-6 · Log in with the wrong password](../tests/TestCases_Login.md) | Passed | — | No retest recorded |
| [EC-7 · Log in with an unregistered email](../tests/TestCases_Login.md) | Passed | — | No retest recorded |
| [EC-8 · Log in with password missing](../tests/TestCases_Login.md) | Passed | — | No retest recorded |
| [EC-9 · Log in with email missing](../tests/TestCases_Login.md) | Passed | — | No retest recorded |
| [EC-10 · Browse the product list](../tests/TestCases_ProductBrowsing.md) | Failed | EAT-2 | No retest recorded |
| [EC-11 · View product details](../tests/TestCases_ProductBrowsing.md) | Failed | EAT-3, EAT-4, EAT-5 | No retest recorded |
| [EC-12 · Browse by category](../tests/TestCases_ProductBrowsing.md) | Failed | EAT-6 | No retest recorded |
| [EC-13 · Search for a product](../tests/TestCases_ProductBrowsing.md) | Passed | — | No retest recorded |
| [EC-14 · Add one product](../tests/TestCases_Cart.md) | Failed | EAT-7 | No retest recorded |
| [EC-15 · Add multiple products](../tests/TestCases_Cart.md) | Blocked | Add step failed. Same symptom as EAT-7. | No retest recorded |
| [EC-16 · View cart contents](../tests/TestCases_Cart.md) | Passed | — | No retest recorded |
| [EC-17 · Remove a product](../tests/TestCases_Cart.md) | Failed | EAT-8 | No retest recorded |
| [EC-18 · Update quantity](../tests/TestCases_Cart.md) | Blocked | Add step failed before update. Same symptom as EAT-7. | No retest recorded |

The export references Jira IDs for the failed cases. For the two blocked cases, the step outcomes support the add-to-cart dependency. The export records no defect ID against those cases. Add steps passed in EC-16 and EC-17, so the evidence shows mixed add-to-cart outcomes. The product, session or other conditions causing that difference were not recorded. See the [defect review](./DefectReview.md) for historical ratings and proposed triage by business impact.

## Release readiness

**The available evidence does not support releasing build `0.0.1`.** Six cases failed, two could not finish, and there is no evidence of fixes or retests. Adding and removing products are core shopping tasks. Checkout readiness and the current behavior of the site are unverified.

| Original exit criterion | Assessment from the repository |
| --- | --- |
| Execute all cases | **Unmet.** All 18 have a status and two stopped before they completed. |
| Fix and retest all critical and major defects | **Unmet on available evidence.** The historical report lists the defects as open. The repository records no fixes or retest results. |
| Prepare and review the test summary | **Partially evidenced.** The report exists. Formal review or sign-off is not recorded. |

For a future candidate build, retest EAT-7 and EAT-8 with known products and a fresh session. Then rerun the blocked EC-15 and EC-18 cases and verify the cart contents. Check duplicate registration, confirm the approved quantity limit, and retest the remaining reported issues against a controlled catalog. Record the build, inputs, outcome and evidence for each case. Reassess release readiness with the new results and document any accepted residual risk.
