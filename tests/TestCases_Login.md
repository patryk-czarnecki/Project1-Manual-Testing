# Login

These proposed cases use the original TestLink IDs. They have not been run. See the [build 0.0.1 results](../reports/TestReport.md#historical-results) for the recorded outcomes.

Start each case with a signed-out browser session. Preload `qa-existing@example.test` as an active account with a known test password, and confirm `qa-unknown@example.test` is absent. Use the approved validation behavior for the controlled environment.

| Case | Action on the login form | Expected result |
| --- | --- | --- |
| EC-5 | Submit the seeded address and its correct password. | My Account shows the seeded user and the sign-out control. The account page remains accessible after reload. |
| EC-6 | Submit the seeded address with a different password from the fixture. | A login error appears. My Account remains inaccessible as an authenticated user. |
| EC-7 | Submit `qa-unknown@example.test` and the seeded account's password. | Login is rejected. No session is created. This case uses a well-formed address absent from the account list. |
| EC-8 | Submit the seeded address with the password field empty. | A password-required validation message appears. No session is created. |
| EC-9 | Submit an empty email field and the seeded account's password. | An email-required validation message appears. No session is created. |
