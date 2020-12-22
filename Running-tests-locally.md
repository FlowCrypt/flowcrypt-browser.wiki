You need a `test-secrets.json` file that you may get after signing an NDA which goes in the flowcrypt-browser/test directory.

Excluding linters and other small tests, there are two categories of tests:
 - tests using mocked Google apis
 - tests using live Google apis, login, and mail.google.com

All tests unless absolutely necessary to do otherwise should go into the mock tests category.

To run test, you press F2 in vscode and choose "npm: test_local_chrome_consumer_mock".
But that would time out, because locally tests are run serially, one by one.
So instead, for development, you find the test that you're interested in, and switch `ava.default(` to `ava.default.only(` on that test. Then only that test will run. Just don't commit the "only" into git.

https://github.com/avajs/ava
https://github.com/puppeteer/puppeteer

In the html code you'll see `data-test="action-something"` type of tags. These are identifiers for testing, so that tests keep working even if we change markup or ids/classes. Basically all test ids should start with "action", "container" or "input" (convention).

Tags identified this way are then used from test code with a @. Like:
```js
await composePage.click('@input-body');
```

Don't forget your awaits in the tests (everything involving the browser is async). If you find yourself using puppeteer API directly, you are almost certainly doing something that we already have a convenience method for somewhere, probably in `ControllableBase`, `ControllablePage`, or `BrowserHandle`.