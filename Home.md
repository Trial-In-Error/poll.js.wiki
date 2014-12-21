poll.js development guide
=================================

Overview
---------------------------------
This project has many moving parts.

* At its core is a [node.js](http://nodejs.org/) server running Express.
	* [Express](http://expressjs.com/) matches requests to routes, which then can match to views.
		* A route is a URI/URL pattern and an associated operation.
		* Views are templates written in the [Jade templating language](http://jade-lang.com/) that are parsed down to HTML by the server and sent as a response (`res.render(view)`).
			* If you change a view, a page refresh should show the changes.
		* Some routes don't generate a view. The API routes, for instance, located at /pollroute/APICALLNAME, use `res.send(JSON)` to directly send JSON objects without any HTML tacked on.
			* If you change a route, the server must be restarted to see any change. You can use `npm run godbless` to start the server back up without having to restart the database or redis. More on that below.
	* Because it's a node.js server, it uses the [node package manager, npm](https://www.npmjs.com/), to install dependencies and startup.
		* npm is configured with a file called `package.json`, at the project's top level.
			* `package_dev.json` is a commented version of `package.json`
				* `package_dev.json` can be turned into `package.json` using `Grunt`, which we'll get to later! This is the preferred workflow; changing `package.json` directly causes grunt to overwrite the changes and leads to awkward, emergent bugs.
		* `npm install` installs all needed dependencies.
			* `npm prune` removes all installed but unnecessary modules.
			* Modules are installed in `./node_modules/`.
		* `npm start` will start the server running locally. What all does it do?
			1. Starts `./bin/database_init_helper.js` as a daemon using `forever`.
				* `forever` restarts `database_init_helper.js` if the database ever crashes.
				* `database_init_helper.js` shells out to start the database.
			2. Starts `./bin/redis_init_helper.js` as a daemon using `forever`, as above, but for the redis server.
			3. Starts the server (`./bin/server.js`) as a daemon using `forever`.
		* `npm run godbless` (as in go, db-less!) will start the server but NOT start redis or mongodb.
			* This can be used to test local changes quickly.
	* [Grunt](http://gruntjs.com/), a task-runner, is used to automate frequent tasks.
		* `Grunt` is configured by `Gruntfile.js`, at the project's top-level.
			* The Gruntfile consists of modules and tasks. See below for pre-configured tasks.
		* `grunt` on the command line with no arguments will:
			1. Delete all logs and temporary files.
			2. Uglify and minify all appropriate .js and .css files.
		* `grunt linter`
			1. Run `jshint`, a linter / code quality tool on all appropriate .js files.
			2. Run `lintspaces`, a linter looking exclusively for meaningless white-space.
		* `grunt v11n`
			1. Builds the v11n library.
		* `grunt cleaner`
			1. Deletes all logs and temporary files.
		* `grunt packager`
			1. Creates `package.json` from `package_dev.json`. Make changes to package_dev, then push them to package using this command!
		* `grunt ender`
			1. Lints spaces.
			2. Checks to make sure all files have unix line-endings.
	* [Mongodb](http://www.mongodb.org/) is the database used by this project.
		* It natively stores JSON objects.
		* If the web app is run locally, it runs a local mongodb server.
		* If the web app is run from heroku, it uses a SAAS provider set in the environment variables.
		* The maximum size for a single 'document' is 16MB. Be aware of this upper limit.
			* You can work around this with 'gridFS' documents, which can be of any size, but you will have to write stream-ing code for reading and writing to them, to avoid filling the web app's allocated memory.
		* It's wrapped in a promise-based API called [mongoskin](https://github.com/kissjs/node-mongoskin).
	* [Redis](http://redis.io/) is used for session caching.
		* It stores sessions in memory.
		* It persists sessions through a crash.
		* It does *not* make strong promises on data integrity; when in doubt, do not put critical data in the session cache.

Using Grunt
---------------------------------
This project is built with grunt. Most files have two versions, one called `foo_dev`, and one called `foo`. Make edits to `foo_dev` and then, from the project directory, type `grunt` to have the edits moved into `foo` and formatted for deployment. This will minify javascript, remove comments from JSON, check line endings, etc. In other words, good stuff! Note that on Windows, you may have to type `grunt.cmd`. Additionally, if using `grunt watch`, the work done by `grunt` is done automatically.

* `grunt` or `grunt dist` does it all. Cleans log files, removes comments from package.json, checks line endings, lints source, and uglifies public javascript.
* `grunt cleaner` removes all log files and uglified public javascript. Note that this undoes the uglification of `grunt`.
* `grunt linter` lints all javascript files.
* `grunt ender` fixes all files' line endings to unix standard.
* `grunt watch` automatically lints, uglifies, etc., as files are edited.
	* Note that `grunt watch` is currently not supported, and is likely to break things! Don't use it unless you've fixed it!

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

Performance Profiling
---------------------------------
On startup, the web app runs a `look` server, which profiles and monitors response time, CPU usage, memory usage, errors, and stack traces. Connect to it via the web app's normal hostname at port 5959 (i.e., 127.0.0.1:5959 or aherokuwebapp.com/moreurl:5959). Note that it has NOT been tested on heroku.

Load / Stress Testing
---------------------------------
Stress testing can be done with `loadtest`, which provides an apache benchmark-esque CLI. To use it, try `loadtest -c numberOfSimultaneousConnections --rps requestsPerSecond protocol://url/`. For instance, a common stress test for a local dev deployment might be `loadtest -c 10 --rps 200 http://localhost:3000/pollroute/listpolls`.

API Documentation
---------------------------------
/pollroute/listpolls

	Returns a list of all polls. Currently used by the index (/) page.
	Does not support CORS.
	No security.
	
/pollroute/exportpolljson/:pollid

	Returns a poll in-full as a JSON object, as specified in `datamodel.md`.
	Supports CORS.
	No security.
	
/pollroute/exportpolljsonclean/:pollid
	
	Returns a "clean" or "sparse" poll as a JSON object. A "clean" poll contains no user answers, only the questions and the possible responses to them. Used by /poll/:id.
	Does not support CORS.
	No security.
	
/pollroute/closepoll/:pollid

	Closes a poll.
	Does not support CORS.
	Secured by `reqOpenCloseRight` permission.
	
/pollroute/openpoll/:pollid

	Opens a poll.
	Does not support CORS.
	Secured by `reqOpenCloseRight` permission.
	
/pollroute/answerpoll

	Updates an existing poll object with answers provided by a user. Used by /poll/:id when submitting the answers.
	Does not support CORS.
	Secured by `reqAnswerRight` permission.
	
/pollroute/frequency/:pollid/:questionid

	Returns a CSV file with the frequency of each response to a given question. Not used by any client.
	Does not support CORS.
	No security.
	
/pollroute/bucketfrequency/:pollid/:questionid

	Complex, half-implemented, untested, and not used by any client. On the chopping board.
	Does not support CORS.
	No security.
	
/pollroute/deletepoll/:pollid

	Deletes a poll. Used by admin index (/) page.
	Does not support CORS.
	Secured by `reqDeleteRight` permission.
	
/pollroute/importpoll

	Imports structed JSON (as per `datamodel.md`) into the database. Used by /importpoll.
	Does not support CORS.
	Secured by `reqCreateRight` permission.
	NOTE: This route has a nasty habit of stringifying things; `{a: true}` is likely to become `{a: "true"}`. Be careful of this when reading/parsing polls, because they were likely imported this way.
	

Testing the API Endpoints with Postman
---------------------------------
API testing has been done with the [Chrome extension Postman](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm?hl=en). `Basic Auth` should be used, and for many of the POST verb endpoints, you will need to add the header `Content-Type application/json`. Data should be POSTed in `raw` form. Note that this means that the keys in the object will need to be quoted. For example, to test posting to /register/, send the raw data: `{"username": "1234567", "password": "123412341234123412341234123412341"}`.

Subtree Workflow
---------------------------------
[creating the subtree](http://blogs.atlassian.com/2013/05/alternatives-to-git-submodule-git-subtree/)

	git remote add -f v11n https://github.com/whey86/vistool.git
	
	git subtree add --prefix public/v11n v11n master --squash
	
do work

	git add .
	
	git commit
	
update the subtree

	git subtree pull --prefix=public/v11n v11n master --squash
	
use split to create a new subtree history

	git subtree split --prefix=public/v11n --annotate="(split) " --rejoin
	
push that subtree history

	git subtree push --prefix=public/v11n v11n master --squash
	
deleting subtrees

	git rm -r v11n

Jade syntax highlighting
---------------------------------
If you use sublime, see this conversation: https://raw.githubusercontent.com/miksago/jade-tmbundle/master/Syntaxes/Jade.tmLanguage
and this file: https://raw.githubusercontent.com/miksago/jade-tmbundle/master/Syntaxes/Jade.tmLanguage

Performance and compliance barometers
---------------------------------
[Pagespeed Insights](https://developers.google.com/speed/pagespeed/insights/). Current score for Index: Current score for Index: 70 mobile, 87 desktop.
[YSlow](http://yslow.org/). Current score for Index: 94.
[Pingdom](http://tools.pingdom.com/fpt/). Current score for Index: 90.
[GTmetrix](http://gtmetrix.com/). Current score for Index: 89%/95%.

[W3C HTML Validator](http://validator.w3.org/#validate_by_uri)
[W3C CSS Validator](http://validator.w3.org/#validate_by_uri)

Files Related to Heroku (BECOMES FILES WITH SPECIAL MEANING)
---------------------------------
* `Procfile` defines process types run by `heroku ps:scale `type=number`
* `package.json` is used to build the app on heroku's servers. It must list *every* package used in the app; no packages can be used from global scope.