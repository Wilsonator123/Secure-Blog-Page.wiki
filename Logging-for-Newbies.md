## Logging For Newbies

https://github.com/Wilsonator123/DSS/assets/106590637/f68a97f8-5669-442f-abb8-35345a2b9a9c


------

## Contents

1. What is logging?
2. Why do we do it?
3. What do we log
4. How do we log affectively

[skip to implementation](#Implementation)

-----

### What is Logging ?

I don't know 🤷

Logging is the storing of information to do with the operating of a systems.  It can be used in multiple different ways and can contain different information. We use it to monitor and record actions taken on our system, whether by users or internal objects.

> [!info] Example
> We can use logging to store all requests made to a database.  
> Within that log we could have a timestamp, the table / columns accessed, method (query) used, status (outcome) of the query, information on the user and more.  

### Why Do We Do It?

There a reasons why we use logging:
1. Identifying Security Incidents 
2. Monitoring Policy Violations
3. Establishing Baselines
4. Assisting non-repudiation controls
5. Providing information about problems 
6. Contributing to incident investigation 
7. Helping to defend against vulnerability identification and exploitation 

These methods revolve around the fact that logging can inform developers of how the systems is being used which can help increase security as it helps identify vulnerabilities, strange activities, and possible breaches

### What Are We Logging?

Look inside yourself and find the answer 🙏
There are 4 questions that we ask when logging:
1. When 
2. Where
3. Who
4. What

#### <ins>When</ins>
> Information about when the event occurred
- Log timestamp (UTC) 
- *Interaction identifier <sup>1</sup>
#### <ins>Where</ins>
> Where did the event come from 
- Application Name
- Location 
- Where did the event originate (HTTP/ URL)
- Code location, script name 
#### <ins>Who</ins>
> Who is making the request (user or machine)
- Source address (IP, Application, Device)
- User identity (if available), user table primary key
#### <ins>What</ins>
> What was the event
- Type of even <sup>2</sup>
- Severity <sup> 2 </sup>
- Description 
- Reason 
- Result Status (or HTTP Status)
- User Type
------
1 - Interaction Identifier is a way to identify that links the user interaction with the event. E.g. of form submit, on button click, page request 

2 - We need to create a list of types and severities which will link to the event
e.g. 
0=emergency, 1=fatal, 2=error 
0=db read, 1=db write, 2=db modify, 3=db deletion etc. 

To be discussed!

-----
### How Do We Log Effectively?

- [ ] Follow a predefined structure for logging
- [ ] Test logging to check functionality 
- [ ] Use a different db for storing log info (separate from user db)
- [ ] Access to the logs is to be recorded
- [ ] Heavily restrict modification and deletions to the database 
- [ ] Check logging consistency 
- [ ] Implement strong access controls to logs
- [ ] Validate and sanitize all data being written to logs (especially since its a db)



-------

# Implementation 

We are going to be using [winston js](https://github.com/winstonjs/winston) (hence the winston gif) which should cover the basic implementation of the gifs 
However there is lots more manual work that has to be considered including the creation and storage of the logs themselves.
We need to consider the format of each log line. 
[W3C](https://www.w3.org/TR/WD-logfile) provides us we a format for log files which we should follow  

![image](https://github.com/Wilsonator123/DSS/assets/106590637/92a31794-5f9b-4406-8912-9a9dfe3fdf8e)  

The image gives a very simplistic example of what a log file may looks at (naturally this is just a demostration and lacks lots of information)
The log file should follow a standardised format which should be show at the top of the file inside the `#Fields:` tag.  The documentation provides more information on fields and identifiers which are used in the format

![image](https://github.com/Wilsonator123/DSS/assets/106590637/55f9e012-452c-4e42-a50f-0d9f60204cfa)

This table answers some of the questions about the operating of the logs.  
#### Things left to consider are:
- How are the logs going to be stored? Seperate Files grouped by log type or Databases
- Where do we store these files/db? Are we storing them in the same place as server or is it standalone 
- Which sources are we getting logs from?
- Which events from the source need to be logged?
- What data from the event are worth storing?
At this point is important to consider the possible affects of answer these questions. Log too many events with too much data and the logs will become less useful but also could cause perfomance issues and lead to DOS.  
#### Lets try to answer some of these questions!  
I think the best way is to hold current log files, which are rotated around every 10mb or every week (if sized not reached), within the current server. When rotations occur, the file is sent to another system where they can be stored for 1 month before being removed 
The log files can be held within a different system for a better system structure.  
Sources we are interested in are:  
- HTTP Requests (These can be filtered further to login requests vs basic page requests)
- Database Changes (Depending on the action Deletions and Modification high priority vs just getting information)
- Errors (Depending on the level of error should be kept)
- General Info (Probably not important)
- Server Status (Start-up / Shut down maybe be important)  


The information varies on each event type.  
For `HTTP Requests` we want:  
1. Timestamp
2. Method used
3. IP address 
4. Request Location (User agent)
5. Intended Action (Route)
7. User ID  
8. Response Status and Info

For `Errors`:
1. timestamp
2. location
3. severity 
4. inputs 
5. error message

