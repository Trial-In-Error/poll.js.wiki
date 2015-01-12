Performance Profiling
---------------------------------
On startup, the web app runs a `look` server, which profiles and monitors response time, CPU usage, memory usage, errors, and stack traces. Connect to it via the web app's normal hostname at port 5959 (i.e., 127.0.0.1:5959 or aherokuwebapp.com/moreurl:5959). Note that it has NOT been tested on heroku.

Load / Stress Testing
---------------------------------
Stress testing can be done with `loadtest`, which provides an apache benchmark-esque CLI. To use it, try `loadtest -c numberOfSimultaneousConnections --rps requestsPerSecond protocol://url/`. For instance, a common stress test for a local dev deployment might be `loadtest -c 10 --rps 200 http://localhost:3000/pollroute/listpolls`.

Performance and compliance barometers
---------------------------------
[Pagespeed Insights](https://developers.google.com/speed/pagespeed/insights/). Current score for Index: Current score for Index: 70 mobile, 87 desktop.

[YSlow](http://yslow.org/). Current score for Index: 94.

[Pingdom](http://tools.pingdom.com/fpt/). Current score for Index: 90.

[GTmetrix](http://gtmetrix.com/). Current score for Index: 89%/95%.


[W3C HTML Validator](http://validator.w3.org/#validate_by_uri)

[W3C CSS Validator](http://validator.w3.org/#validate_by_uri)