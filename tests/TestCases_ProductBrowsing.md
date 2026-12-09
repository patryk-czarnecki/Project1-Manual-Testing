# Product browsing

These proposed cases use the original TestLink IDs. They have not been run. See the [build 0.0.1 results](../reports/TestReport.md#historical-results) for the recorded outcomes.

Use a controlled catalog with `QA-SHOE-01` (Trail Shoe, Shoes, 120.00 PLN) and `QA-TOP-01` (Black Top, Clothing, 60.00 PLN). Give each product an approved image and description. For example, the expected Trail Shoe description is “Lightweight trail shoe with a rubber sole.” These values are proposed fixtures. Confirm image and quantity rules before executing the cases.

| Case | Action | Expected result |
| --- | --- | --- |
| EC-10 | Open the catalog and scroll through the two seeded product cards. | Each card shows the correct name, price and loaded image for its product. Images match the fixture and render without a broken-image indicator. |
| EC-11 | Open Trail Shoe from its catalog card. Check the image, price, description and quantity field. In a separate attempt for each value, try submitting `-1` and `0` to an empty cart. | The page shows Trail Shoe, 120.00 PLN, its image and the approved description. Invalid quantities are rejected and the cart remains empty. |
| EC-12 | Open Shoes and inspect all results. | Trail Shoe appears and Black Top is absent. Each returned result belongs to Shoes according to the fixture. |
| EC-13 | Search for `Black Top` and submit. | The results include Black Top and exclude Trail Shoe in the two-product catalog. |

For the reported two-digit limit, confirm the maximum order quantity and stock before evaluating the boundary. With stock of at least 100, test `98`, `99` and `100` against the approved rule. If 100 is allowed, it must be accepted without truncation. If the limit is 99, submitting 100 must give a clear validation message without changing the cart.
