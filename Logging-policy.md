# Requirements
Logging is essential for server applications. Remote scraping has multiple parts which runs as services. That is why they should provide logging information.
Following features should be provided by the logging part:
* Debug: simple information but only if the logging level is debug level
* Info: simple information
* Warning: warning log for abnormal behavior
* Error: error log for exceptions and error that prevents normal execution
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
