Testing the API Endpoints with Postman
---------------------------------
API testing has been done with the [Chrome extension Postman](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm?hl=en). `Basic Auth` should be used, and for many of the POST verb endpoints, you will need to add the header `Content-Type application/json`. Data should be POSTed in `raw` form. Note that this means that the keys in the object will need to be quoted. For example, to test posting to /register/, send the raw data:

    {"username": "1234567", "password": "123412341234123412341234123412341"}

API Documentation
---------------------------------
### GET /pollroute/listpolls

	Returns a list of all polls. Currently used by the index (/) page.
	Does not support CORS.
	No security.
	
### GET /pollroute/exportpolljson/:pollid

	Returns a poll in-full as a JSON object, as specified in datamodel.md.
	Supports CORS.
	No security.
	
### GET /pollroute/exportpolljsonclean/:pollid
	
	Returns a "clean" or "sparse" poll as a JSON object.
		A "clean" poll contains no user answers, only the questions and the possible responses to them.
		Used by /poll/:id.
	Does not support CORS.
	No security.
	
### POST /pollroute/closepoll/:pollid

	Closes a poll.
	Does not support CORS.
	Secured by reqOpenCloseRight permission.

### POST /pollroute/openpoll/:pollid

	Opens a poll.
	Does not support CORS.
	Secured by reqOpenCloseRight permission.
	
### POST /pollroute/answerpoll

	Updates an existing poll object with answers provided by a user.
		Used by /poll/:id when submitting the answers.
	Does not support CORS.
	Secured by reqAnswerRight permission.
	
### GET /pollroute/frequency/:pollid/:questionid

	Returns a CSV file with the frequency of each response to a given question. Not used by any client.
	Does not support CORS.
	No security.
	
### POST /pollroute/bucketfrequency/:pollid/:questionid

	Complex, half-implemented, untested, and not used by any client. On the chopping board.
	Does not support CORS.
	No security.
	
### DELETE /pollroute/deletepoll/:pollid

	Deletes a poll. Used by admin index (/) page.
	Does not support CORS.
	Secured by reqDeleteRight permission.
	
### POST /pollroute/importpoll

	Imports structed JSON (as per datamodel.md) into the database. Used by /importpoll.
	Does not support CORS.
	Secured by reqCreateRight permission.
	NOTE: This route has a nasty habit of stringifying things.
		{a: true} is likely to become {a: "true"}.
		Be careful of this when reading/parsing polls, because they were likely imported this way.
