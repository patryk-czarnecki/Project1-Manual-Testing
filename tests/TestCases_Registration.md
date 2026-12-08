# Registration

These proposed cases use the original TestLink IDs. They have not been run. See the [build 0.0.1 results](../reports/TestReport.md#historical-results) for the recorded outcomes.

Start each case signed out in a controlled environment. Confirm the registration rules first. Preload `qa-existing@example.test` as an active account. Use a fresh address such as `qa-new-01@example.test` and an environment-specific test password that meets the password policy. The addresses are example fixtures.

| Case | Action on the registration form | Expected result |
| --- | --- | --- |
| EC-1 | Submit a fresh address and a valid password. | The account is created for the exact submitted address. My Account opens with a registration confirmation. |
| EC-2 | Leave email blank, enter a valid password and submit. | An email-required message appears. The visitor stays signed out and no account is created. |
| EC-3 | Enter a fresh address, leave the password blank and submit. | A password-required message appears. The visitor stays signed out and no account is created for that address. |
| EC-4 | Submit `qa-existing@example.test` with a password that meets the policy. | Registration is rejected with a duplicate-email validation message. No account is created for the submitted address or a variation of it. The preloaded account remains usable. |

For the account checks, compare the account list before and after the submission using an authorized test admin view or fixture query. Record a blocked outcome if the required test data or evidence is unavailable.
