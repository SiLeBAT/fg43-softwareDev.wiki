## Diagnostic logging
(Please note: This article does not cover Audit logging i.e. logging as a Business requirement to capture business relevant events)

Diagnostic logging can be broadly divided into 2 types:
  - Software trace: to be consumed by a developer mostly during the development
  stage of a software life-cycle
  - Event logging: to be consumed by a System administrator during the
  maintenance stage of a software life-cycle.

Note that some logs may fall into a grey area somewhere between the two.
The relevant wikipedia entry gives a good introduction to the two types of
Diagnostic logging: https://en.wikipedia.org/wiki/Tracing_(software).

Software tracing should ideally be solved using Aspect-oriented programming or decorators, or any way which does not pollute the domain specific code too much.  Event logging, which has a higher dependency on context, should not be handled in this generic fashion.

For the most part, logging should adhere to the principles outlined in this article:
https://www.javacodegeeks.com/2011/01/10-tips-proper-application-logging.html

### Log Levels
The usage description of the log levels were taken from the above article and if necessary, information was added.

|Level|Priority|Colour|Usage|
|-----|--------|------|--------|
|0|error|red|'something terribly wrong had happened, that must be investigated immediately. No system can tolerate items logged on this level. Example: NPE, database unavailable, mission critical use case cannot be continued.'|
|1|warn|yellow|'the process might be continued, but take extra caution ... The application can tolerate warning messages, but they should always be justified and examined.' An example would be failure of a non-mission critical use case.|
|2|info|green|'Important business process has finished. In ideal world, administrator or advanced user should be able to understand INFO messages and quickly find out what the application is doing ... Other definition of INFO message: each action that changes the state of the application significantly (database update, external system request).'|
|3|verbose|cyan|Same as above, just more. Examples here include the logging of communication between component boundaries.|
|4|debug|blue|'Developer stuff.'|
|5|trace|magenta|'Very detailed information, intended only for development.' Sometimes it's good to know where you are in the code.|
