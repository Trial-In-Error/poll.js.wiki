Unit Testing
---------------------------------
To run unit tests, `mocha` from the project directory. This will run the unit tests, then the integration tests.

Note that the unit tests WILL DELETE THE DATABASE!!! You have been warned. Also note that the integration tests require the Selenium web driver. The unit tests are conducted using mocha and should.js.

Coverage Reports
---------------------------------
Try `istanbul cover ./node_modules/mocha/bin/_mocha test/test.js -- -u exports -R spec` from project directory. This will produce a coverage report in ./coverage, which may or may not be of any use. Currently wonky.

Selenium Integration Testing
---------------------------------
Requires the google chrome driver to be present and on the system path. See instructions [here](http://simpleprogrammer.com/2014/02/03/selenium-with-node-js/). Selenium tests are automatically run as part of the full mocha test suite. If the integration tests cause mocha to time out, pass it a custom timeout variable as `mocha --timeout verylargenumberinmilliseconds` or `mocha specifictest -timeout verylargenumberinmilliseconds`.