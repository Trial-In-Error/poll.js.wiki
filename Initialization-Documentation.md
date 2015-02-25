Below is the verbatim text provided when the server is run with `npm start` interspersed with comments.

Note that the path to the working directory is written as '...' here but will be shown as the full path when you run npm start locally.

---

````
$ npm start
// this is the npm prestart script hook defined in package.json
// it runs the databse_init_helper.js script, using forever to restart it if it crashes
// this keeps the local database running
> poll.js@0.0.1 prestart ...\poll.js
> forever start --minUptime 1000 --spinSleepTime 1000 -e ./logs/database_errors.
log -o ./logs/database_stdout.log -c node ./bin/database_init_helper.js

// forever echos the script it's asked to keep alive

info:    Forever processing file: ./bin/database_init_helper.js


// this is the npm start script hook; like prestart it's defined in package.json. it always executes after prestart
// it runs the redis_init_helper.js script, again, using forever to restart it
> poll.js@0.0.1 start ...\poll.js
> forever start --minUptime 1 --spinSleepTime 1000 -e ./logs/redis_errors.log -o
 ./logs/redis_stdout.log -c node ./bin/redis_init_helper.js


info:    Forever processing file: ./bin/redis_init_helper.js

// the npm poststart script hook starts the server (server.js), again using forever
> poll.js@0.0.1 poststart ...\poll.js
> forever --minUptime 1000 --spinSleepTime 1000 -e ./logs/server_errors.log -l .
/logs/forever.log -o ./logs/server_stdout.log -c node ./bin/server.js

// this nodetime error may be displayed, depending on the version of the repository used and the build environment when you first run npm install.
// it can be ignored.
25 Feb 21:34:06 - Nodetime: Compilation or installation of native extention fail
ed and precompiled package was not available or had no matching version. Please
try the latest version of "nodetime". Alternatively, you can continue using Node
time without the native extention, but will be missing several core features.

// this is the output produced by ./bin/build_min_list.js, which is run on server start
// it shows a dictionary of javascriptFileName: existsInMinifiedForm
// if the file can be found, minified, in ./public/dist, existsInMinifiedForm will be true
// then, requests to that file name will resolve to ./public/dist/fileName instead of ./public/fileName
// in this case, none of the files have been minified (i.e., ./public/dist is empty)
// see the devtools wiki article on information about the grunt tasks for minification
Looking from: ...\poll.js\bin
{ 'clientCreatePoll.js': false,
  'clientExportPoll.js': false,
  'clientGridPanel.js': false,
  'clientGridListPanel.js': false,
  'clientImportPoll.js': false,
  'clientInspectPoll.js': false,
  'clientLogin.js': false,
  'clientMetaLogin.js': false,
  'clientPoll.js': false,
  'clientPollGrid.js': false,
  'clientPollGridList.js': false,
  'clientPollOverview.js': false,
  'clientPolls.js': false,
  'clientRegister.js': false,
  'jquery_2_1_1.js': false,
  'jquery_mobile_1_4_3.js': false,
  'prettyprint.js': false,
  'spin.js': false,
  'v11n.js': false,
  'combined_style.css': false }

// these notes about REDIS are generated in app.js' opening lines
REDIS: Connected.
REDIS: Express now using Redis session store.

// these notes on authorization are generated in app.js' passport authentication
Authorization Header is:  undefined
{}
RES.LOCALS.EXPOSE.AUTH = false
undefined
User is: false

// this logging is done automatically by the included package morgan
// it's in the form [request verb] [request route] [response code] [request-to-response delay] [size]
GET / 200 6461ms - 1.97kb````