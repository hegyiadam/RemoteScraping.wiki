# Requirements
Logging is essential for server applications. Remote scraping has multiple components which run as services. These services provide logging information.
## Two levels should be supported by the logging component: 
* Debug: this level should be reachable only for the developers
* Normal: this level should be reachable for users as well
## Following features should be provided by the logging component:
* Debug: detailed information about execution (Debug level)
* Info: simple information (Debug and Normal level)
* Warning: warning log for abnormal behavior (Debug and Normal level)
* Error: error log for exceptions and error that prevents normal execution (Debug and Normal level)
## Exception logging
In consideration of secure logging exceptions should be handled in two ways to hide system behavior from the users.
* Expected exception: Normal level
* Not expected/General exception: Debug level
## Necessary logging cases
* Essential process is started (e.g. command processing started, service started, service is started)
## Required informations
* Time: day,month,year,hour,minute,second,millisecond (in the following format DD/MM/YYYY HH.MM.SS.MSMSMS)
* Log source: code version, line number, classname, functionname
* Error callstack: only in errors
* Error message: only in errors and warnings
