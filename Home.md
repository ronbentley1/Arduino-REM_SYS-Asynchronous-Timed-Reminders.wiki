# Example Application Outline of REM_SYS Capabilities

REM_SYS can provide very flexible and powerful features in cases where an application design requires multiple timing prompts that can be of an elapsed and/or real-time nature.  Both types of reminder alerting are supported and these can be programmatically defined and controlled.  To illustrate its capabilities consider the following design requirements:

_**Example:**_
_It is necessary to monitor and respond, as necessary, to eight sensor inputs, with each requiring different sensor input frequencies._
_That is, to designed a multi-plexed solution for the eight sensors._
_In addition, on the hour and every hour of the day and output is to be generated to an external system to provide the status of of each of the eight sensors._

Designing a solution to meet this requirement would be non-trivial if a standard approach was to be applied.  However, the REM_SYS framework makes much of the solution very straight forward - each of the sensors would be associated wit an elapsed time reminder (ETR) and the requirement for the transmission of sensor data on the hour, every hour, with a real-time reminder (RTR).  Code to deal with each sensor and the transmission of sensor data remains the same as it would with a standard approach.  What REM_SYS would provide is the timing of alerts to process the respective sensor code and transmission code.

# **Principal functions:**

## create_ET_reminder

purpose: to create an elapsed time reminder that will generate an alert:

* at the given **elapsed time(s)** and
* with the given frequency (if given)
* for the given duration (if given)


## create_RT_reminder

purpose: to create a real time reminder that will generate an alert:

* at the given **real time(s)** and
* with the given frequency (if given)
* for the given duration (if given)

At the point of definition (calling), the above functions can also provide additional functionality by allowing the inclusion of a subtype parameter that can be used to switch to specific processing when a reminder alert is raised, and up to four user provided integer parameters that can be interrogated once the reminder alert is triggered. 

The framework also provides many other capabilities.  A fuller appreciation can be found by reference to the [User Guide](https://github.com/ronbentley1/Arduino-REM_SYS-Asynchronous-Timed-Reminders/blob/master/REM_SYS%20User%20Guide%2C%20v2-00.pdf).