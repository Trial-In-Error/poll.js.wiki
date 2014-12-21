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