![Need](https://github.com/kannach/mean-logging/blob/master/docs/need.png)

As described in the above picture, I have more than one MEAN applications running in dedicated physical servers / virtual servers / docker containers. Currently, each of these applications log messages to stdout. As the application features grow, the number of logs are increasing, thereby affecting application performance. In many cases, we were not able to reduce the number of log lines as every bit of information is useful in debugging the applications. So, we need a logging setup that fulfills the following needs

## Log collection
record log messages with minimal overhead
control amount of logs using log levels
configurable log levels
custom log levels
differentiate the application source
identify the physical source
record time, application specific information

## Log visualization
locate the correct log as quickly as possible
query application specific data
find out errors

## Log storage
define the amount of data to be stored in time
define max size of log storage
log backups
secured 


