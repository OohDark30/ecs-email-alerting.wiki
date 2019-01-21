# Welcome to the ecs-email-alerting Wiki!

## What is ecs-email-alerting?
ecs-email-alerting is a PYTHON based tool designed to allow users to monitor alerts generated on one or more DELL EMC Elastic Cloud Storage (ECS) devices and based on filtering criteria email those alerts.

It utilizes ECS's REST based API's to gather alert information from one or more ECS clusters and stores the extracted alerts in a local SQLLite database to ensure that alerts are properly tracked and not processed more than is needed.   ecs-email-alerting will process newly extracted alerts and sends them to a configured email address for alerting purposes.  The tool supports both SMTP and SendGrid as email delivery options.

ecs-email-alerting will is intended to get users up and running quickly to monitor alerts and email them to support personnel.

***
# Introduction
ecs-email-alerting is a project to help user's of DELL EMC's Elastic Cloud Storage (ECS) product implement true email based alert notification until the product provides this feature in a future release.  It's also a great tool to get started with utilizing the ECS REST Management API available in the ECS product. 


This guide shows you how to:

1. Utilize the ECS Management Monitoring API to periodically extract alert monitoring data and load that data to SQLLite
1. Utilize SMTP or SendGrid to deliver new alerts to users via email.

## Project Assumptions   
1. This project is based on version 3.2.x of the ECS Management API documented here: 
[http://doc.isilon.com/ECS/3.2/API/index.html](http://doc.isilon.com/ECS/3.2/API/index.html)
1. This project uses PYTHON version 3.7
1. This project has been tested with the these versions of:

* Python 3.7
* SendGrid- 5.6.0
 

# ecs-pulse Setup and Configuration
Now that you have your InfluxDB and Grafana servers up and running lets install and configure ecs-pulse.  

Pre-requisites
1. Python 3.7
1. Python modules:
- sendgrid
- smtp
- sqllite
- logging


## Steps
1. Ensure Python and required modules are installed via pip ono the deployment machine
1. Clone this project to the machine that it will run on.  

- configuration
- ecsdatacollection
- ecslogger
- ecssendgrid
- ecssmtp
- ecssqllite

1. Enter the "configuration" directory and rename the following files and then edit them to configure the settings for the tool such as the ECS Connections, SMTP, SQLLite, etc: 
`ecs_email_alert_configuration.sample` rename to `ecs_email_alert_configuration.json`
`ecs_vdc_lookup.sample` rename to `ecs_vdc_lookup.json`
1. Run the ecs-email-alert.py Python script in the root directory and check the log file created.  For example, `python ecs-email-alert.py`

Note: There a few command line arguments that you can pass.  For a list of them run:

`python ecs-email-alert.py --help`

## Examples
`python ecs-email-alert.py -e`   // Get a list of all alerts in the extracted alerts database
`python ecs-email-alert.py -s`   // Get a list of all alerts in the extracted alerts database that have been emailed
`python ecs-email-alert.py -u`   // Get a list of all alerts in the extracted alerts database that have NOT been emailed
`python ecs-email-alert.py -c`   // Clear the extracted alerts database table (This will delete all rows)

`nohup python ecs-email-alert.py &`   // Submit the ecs-email-alert.py to run in the background

### Configuration Details
See the following for configuration details: 

[https://github.com/OohDark30/ecs-email-alerting/blob/master/configuration/README.md](https://github.com/OohDark30/ecs-email-alerting/blob/master/configuration/README.md)



