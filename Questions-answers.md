# Questions

## 1.	Let us imagine we now have 100.000 Facebook pages to get fans count of, every 10 minutes. Please provide a quick answer to the following questions:

### a.	What would you change in your architecture to cope with the load?
-	For the first version, I chose to use Flask and hook it up to Facebook GraphAPI, which was very simple to deploy and integrate with Python. As we scale the solution, the API will come in handy.
-	The scheduled queries to Facebook would be separated on a specific micro-service that would perform the queries and save the data to the database periodically. The queries will be executed in parallel and will be scheduled, maybe by using Spark + Celery for example.
-	The database architecture must be refactored and the servers used must come with enough storage and power. 167 queries per second (if we average it) will put a heavy load on the database. We could consider better distributed systems and multiple data storage locations, that could feed aggregated data tables with the data post-processed by separate resources. It could also be useful to have an aggregate database to reduce processing time when sending data to users as massive amount of data are put into the database. 
-	Selective storage of data to reduce the load on the database; for example, keeping 10-min data for a week, 1-day data for a year, weekly data for 2 years, etc.
-	The API for users to query the data would have its own application on a deployment to production (for example on an Apache server with Gunicorn). 
-	For the API, I would first consider a queue system linked to a tasks database where we would store jobs to be done. The API could query the database as jobs arrive and assign the associated tasks to different workers. 
-	I would also probably separate the API part (handling of requests from users) from the data backend and integrate the data backend with the Luigi framework, where query tasks and data wrangling tasks can be separated and executed together with the maximum efficiency (if we use the data for far more complex data outputs). Luigi also helps to monitor the status of all tasks, reduce potential errors and quickly identify issues.

### b.	What kind of other possible problems would you think of?
-	Fetching from Facebook API is not always an easy task. Be the changes in the fields or any other update that changes the entire behavior of a function for example or the expiration of the tokens, etc. 
-	Integrating multiple data sources from external partners means cleaning the results received before feeding the data to our databases/pipelines. A data library would have to be developed to make sure the data is clean and sane.
-	Another problem is how many daily/monthly, etc. queries can we send to partners APIs and what are the rates at which we can retrieve the data. This would be a major consideration for scaling-up. 

### c.	How would you propose to control data quality?

-	Unit tests and validators. Parameters used by users need to be checked and we need to write validators to ensure that no unregistered/not-allowed/wrong values of parameters can be used. Same applies for output data who needs to respect conventions from pre-defined templates of allowed values before being accepted into the database. 
-	Data sanity checkers: a data control suit, including multiple scripts that check the current entries in the database data periodically for outlier values (comparing newly acquired data to historical values for example and sending notification if the difference is below or above a threshold). 
-	Error monitoring: we need a log solution for the queries to quickly identify errors returned by partners, missing data, etc.
-	Considering another source of data from the partners to ensure that no discrepancies or data leaks are present.

## 2.	Any other comments you might find useful
-	Develop a data library that will act as a wrapper for input parameters and data cleaner/validator so all tests follow a unified process to ensure data consistency.
-	Separate as much as possible the different services into an inter-connected micro-services architecture to ensure scalability. 
-	If data-science / extensive data-wrangling tasks were to be applied to the data and integrated into the solution, have a clear history of modifications that affects the data (ex: models factory, etc.) so that changes can be reverted quickly if data leaks or discrepancies are identified.
-	Extensive documentation of the API will be important for both users and developers.

