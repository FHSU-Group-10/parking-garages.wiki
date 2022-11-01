# What to expect when you're `expect()`ing

Unit tests for this project can be written with [JestJS](https://jestjs.io/).
* [Getting started](https://jestjs.io/docs/getting-started)
* [Matchers](https://jestjs.io/docs/expect)

## Test Scripts
 There are two test scripts defined in the `package.json` file: `test` and `test-silent`. Both will run the tests in the same way. `test` will show anything that is logged to the console, either by your code or by Sequelize or another tool. `test-silent` will hide everything and show you only which tests pass or fail. If Sequelize logging is turned on, things can get very noisy, so `test-silent` is nice when you don't expect anything to go wrong. `test-silent` can be substituted in all examples below for `test`.

## Running Tests
Tests are run from the command line, the same place you'd run `npm run dev`. You can run all the tests in the `__tests__` directory, specify a sub-directory only, or run a single test file by itself.  All tests must be located in the `__test__` directory.
* All tests: `npm run test`
* All tests in a single subdirectory:
  * Format:  `npm run test subdirectoryName/` 
  * Example: `npm run test models/`
* A single test file:
  * Format: `npm run test subdirectoryName/fileName.test.js`
  * Example: `npm run test models/pricing.test.js` 
  * Without the extension: `npm run test models/pricing` 
