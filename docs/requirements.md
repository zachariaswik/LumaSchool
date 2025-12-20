# Requirements


## Functional

Some functional requirements include:

* Luma must allow teachers to create some version of a student profile report. 
* Luma must allow students and teachers to be able to log in. 
* Luma must allow teachers to create a course.


## Non-functional

Some non-functional requirements can be broken into smaller categories, and include:

* **Scalability**

    * The insights service must be able to process data for up to 10.000 concurrent students during finals week (when teachers correct tests). 

    We should create an Event queue which ensures that the insight service is not flooded.


* **performance**

    * A teacher must be able to generate and receive a student report within 5 seconds.

    We should use an analytics tool that can generate a report in less than 2 seconds and an absolute maximum of 5 second. 

* **availability**

    * We must have an uptime of 99% between the hours 8:00 and 19:00. 

    We should use a reliable cloud based web host.


* **security**

    * All personally identifiable data must be encrypted using AES-256. 


* **observability**
    * The insight service must emit an alert when the analytics tool takes longer than 2 second to generate a report. 






