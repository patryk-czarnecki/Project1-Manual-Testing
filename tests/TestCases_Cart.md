# Shopping cart

These proposed cases use the original TestLink IDs. They have not been run. See the [build 0.0.1 results](../reports/TestReport.md#historical-results) for the recorded outcomes.

Use a controlled environment with Trail Shoe at 120.00 PLN and Black Top at 60.00 PLN, enough stock for the scenario, and no discounts. Assert merchandise subtotals before shipping or other checkout charges. Start each case with a fresh session and prepare the stated cart contents independently. Record the case as blocked if setup cannot create the required state.

| Case | Starting state and action | Expected result |
| --- | --- | --- |
| EC-14 | With an empty cart, add one Trail Shoe from its details page. Open the cart. | A Trail Shoe line is present with quantity 1 and a subtotal of 120.00 PLN. |
| EC-15 | With an empty cart, add one Trail Shoe and one Black Top. Open the cart. | Two distinct lines show the correct products and quantity 1 each. The merchandise subtotal is 180.00 PLN. |
| EC-16 | Prepare a cart with one Trail Shoe and two Black Tops. Open it from the catalog. | Trail Shoe shows quantity 1 and 120.00 PLN. Black Top shows quantity 2 and 120.00 PLN. The merchandise subtotal is 240.00 PLN. |
| EC-17 | Prepare a cart with one Trail Shoe and one Black Top. Remove the Trail Shoe line and reload. | Trail Shoe stays absent after reload. Black Top remains at quantity 1. The merchandise subtotal is 60.00 PLN. |
| EC-18 | Prepare a cart with one Trail Shoe. Set its quantity to 3, save and reload. | Quantity 3 persists. The unit price remains 120.00 PLN, and both the line and merchandise subtotals are 360.00 PLN. |
