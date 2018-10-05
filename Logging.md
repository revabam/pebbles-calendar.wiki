# Logging
In order to keep track of the events taking place within our application, we used Spring Aop Logging and leveraged Splunk as a software tool for analyzing, searching and readability of our logs. Spring Aop is a programming paradigm that aims to increase modularity by allowing the separation of cross-cutting concerns within our application. 

# Splunk
What is Splunk?

Splunk is a software platform used to capture data logs and allows you to search, analyze and visualize the machine-generated data gathered from the websites, application, sensors, devices etc. Splunk solves the problem of reading/understanding big data. We chose splunk over other analyzing tools such as ELK, Logstash, etc. because:
* It allows json, .csv as data input.
* It accurately predicts necessary resources for scaling up.
* It provides extensive documentation on how to install and use.
* It supports integration.
* Does data processing for you.
* Extracts relevant data.
* Isolates potential issues within our application.
* Real-time monitoring of our application.

# Implementation
Splunk software can be downloaded and integrated into any project by either:
 * Uploading local log files to Splunk enterprise server.
 * Monitoring files, directories, HTTP events, network ports, or data gathering scripts located on Splunk enterprise server.
 * Receive data from external Splunk forwarders
 * Use several EC2’s from AWS’s to implement the Splunk components needed and leverage PuTTY as an open-source terminal emulator and network file transfer application to connect to the Splunk port.

# Filtering
* You can use the search bar to filter the logs using the different log levels such as DEBUG, INFO, ERROR etc.
* You can also filter by status codes or specific keywords.

# Configuration
* The global level of logging configuration is provided in the log4j.properties file in src/main/resources.
* Its current level is: DEBUG.
* Splunk gives you the ability to configure and set up custom fields to search by.

# Useful Resources
BASIC INTRO TO SPLUNK:
https://www.edureka.co/blog/what-is-splunk/

HOW SPLUNK COMPARES TO OTHER TOOLS:
https://www.edureka.co/blog/splunk-vs-elk-vs-sumologic

DOMINO’S PIZZA USE CASE:
https://www.edureka.co/blog/splunk-use-case

INTERVIEW QUESTIONS:
https://www.edureka.co/blog/interview-questions/top-splunk-interview-questions-and-answers/
 
