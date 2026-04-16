
How would you stop SQL Injection? 

* Input Sanitation

* Web Application Firewall - WAF


SQL Injection Prevention: Prepared Statements

* Without a prepared statement - the coplete SQL query is sent to the server
 - $cname=$_POST['cname']
 - SELECT * from cats where name='$cname'
 - So, if user inputs x' or '1'='1 , then server queries and sends data
 - SELECT * rom cats where name='x' or '1'='1';

* Prepared statements define the query first and then sends parameters (defined by a "?" later) So,
 - Select * from cats where name=? is sent to server
 - Server than waits for the value of ? = which can be defined a string, integer etc.


Prepared Stateents

The prepared statement xecution consists of two stages: 

* Prepare

* execute

At te prepare stage, a statement template is sent to the database server

* The server performs a syntax check and initializes server internal resources for later use

* Uses the mysqli-> prepare function

Prepared Statements-Bind Parameter

* During execute, the client binds parameter values and sends them to the server

* The server creates a statement from the statement template, and then binds values to execute it using the previously created internal resources

