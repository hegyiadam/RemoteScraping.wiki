# Requirements
Logging is essential for server applications. Remote scraping has multiple components which run as services. These services provide logging information.
## Two levels should be supported by the logging component: 
* Debug
* Normal
## Following features should be provided by the logging component:
* Debug: detailed information about execution (Debug level)
* Info: simple information (Debug and Normal level)
* Warning: warning log for abnormal behavior (Debug and Normal level)
* Error: error log for exceptions and error that prevents normal execution (Debug and Normal level)
# Necessary log cases
## When
* Specific exception is occurred
* Not blocking error is occurred
* Essential process is started (e.g. command processing started, service started, service is started)
## Except
General exceptions: They should supported only by debug level logging because of security reasons
## Required informations
* Time: day,month,year,hour,minute,second,millisecond (in the following format DD/MM/YYYY HH.MM.SS.MSMSMS)
* Log source: code version, line number, classname, functionname
* Error callstack: only in errors
* Error message: only in errors and warnings
