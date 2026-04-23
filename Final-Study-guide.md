## Web Application Tiers

* Data tier (Database)

Data tier consists of a database that stores, manages and retrieves data. We use MySQL in this for class, but not limited to, PostgreSQL and MongoDB.

* Application Tier (Logic Layer) 

The middle layer that process user requests, implementing business rules and acts as an intermediary. Technologies include Node.js, Python, Django, and Java.

* Presentation Tier (Front-End/Client)

The top layer where a user is able to interact. Displays information to users and collects input, using HTML, CSS and JS .

## OWASP Top 10

* OWASP = Open Web Application Security Project
 - Open community which is dedicating to helping organizations develop, purchase and maintain secure web applciations.

* OWASP Top 10
 - Identifies the 10 most critical web app security risks.
 - Widely used in many compliance and regulatory security standards.


## OWASP Top 10


A1 – Injection

EX: SQL Injection: Attackers are able to insert sql commands into input fields to mnupylate database queries (IE: ' OR '1'='1 )

A2 – Broken Authentication and Session Management

EX: Brute forcing: Automated attacks using lists of username/password pairs or guessing weak credentials

A3 – Cross-Site Scripting (XSS)

Stored XSS (Persistent): Most dangerous, where the malicious script is permanently stored onto the target server (such as a database) and served to users

Reflected XSS (Non-Persistent): The script is "reflected" off of the web server, usually via a link (in a search result or an error msg) that includes the payload

A4 – Insecure Direct Object Reference

-  Occurs when an application exposes a reference to an internal implementation object (such as a file name) and allows unauthorized access to the object

A5 – Security Misconfiguration

-  Occurs when security settings for apps, server or cloud services are not defined, implemented, or maintained properly. Usual causes for this is default setting, unnecessary features, etc.

A6 – Sensitive Data Exposure

- occurs when applications fail to adequality protect confidential information- including credentials, financial records, ETC. Common causes are storing passwords in plain text/using weak hashes, miconfiguration SSL certs.

A7 – Missing Function Level Access Control

- occurs when an application fails to check if a user has permission to perform specific actions, usually admin functions, and allowing unauthorized users to execute them.

A8 – Cross-Site Request Forgery

A9 – Using Known Vulnerable Components

- risks from using third party libraries, frameworks, or software modules that contains publicly documented security flaws. attackers exploit the unpatched components to steal data ETC.


A10 – Unvalidated Redirects and Forwards

- Occurs when an application uses untrusted input to determine the destination of a redirect or forward, allowing attackers to trick users into vising malicious, phising, ETC ridden websites.


## Javascript Overview

* Javascript allows for interactivity

* Initially developed as a client-side scripting language

 - Create dynamic web content in the browser

* Netscape Mozilla working with Sun (Creators of java) in the 90s
 - They were developing a web scripting language to be embedded in HTML and executed by the browser called LiveScript initially. Change due to the Sun partnership.


### JS Allows Interactivity

* Improve appearence

 - Esp graphics

 - Visual feedback


* Site navigation

* Perform calculations

* Validation of input

How does it work?

* Embdedded within HTML page
 - View Source

 * Executes on client
  - Fast, no connection needed once loaded

* Simple progamming statement combined with HTML tags

* Interpreted (not compiled) 
 - No special tools required

### JS Statements

<img width="825" height="568" alt="image" src="https://github.com/user-attachments/assets/261318e5-65a1-4cc6-9217-dae0c7ada99a" />


<img width="890" height="596" alt="image" src="https://github.com/user-attachments/assets/1324b6e6-bdd3-410c-9ec7-a6e5165a12d0" />


<img width="774" height="562" alt="image" src="https://github.com/user-attachments/assets/48e9e0e2-5aa1-4004-9511-e04154155c0f" />


<img width="842" height="590" alt="image" src="https://github.com/user-attachments/assets/72094417-46be-441a-8e6e-ec0be3b79ba5" />


<img width="777" height="547" alt="image" src="https://github.com/user-attachments/assets/9ec523ba-4b8f-4462-bb3b-949c4a8b90e7" />


### JavaScript window.alert Method

## Alert Box

• An alert box is often used if you want to make sure information
comes through to the user.

• When an alert box pops up, the user will have to click "OK" to
proceed.
Syntax
window.alert(‘sometext’);

• The window.alert() method can be written without the window
prefix.

alert(‘I am an alert box!’)


### onerror Event

Execute a JavaScript if an error occurs when loading an image:

<img src="image.gif" onerror="myFunction()">

So – useful in XSS….
If you reference an image file that does not exist, it will run the error
function/method


<img src=“NoFile.gif” onerror=alert(‘VulnerableToXSS’)>



## PHP

* PHP is a server side scripting language
 - Originally personal Homepage
 - Now - PHP Hypertext Preprocessor


* PHP code may be embedded into HTML code, or it can be used in combination with various web template systems, web content management systems and web frameworks

* PHP code is usually processed by a PHP interpreter implemented as a module in the web server.

* The web server combines the results of executed PHp code, which may be any type of data (including images) to generate a web page

<img width="715" height="367" alt="image" src="https://github.com/user-attachments/assets/34ae5f32-a12f-4e76-a8f8-d6abc28e2a9c" />

### PHP tag delimiters 

`<?php echp 'foo'; ?>

Anything inside these delimiters will be processed as PHP code before resulting page is returned.



https://www.php.net/manual/en/funcref.php


## Web Shell 

### Why use Web-Shells

* Persistent Remote Access

 - File allows repeated access without having to build listeners/connections
 - Attackers may password-protect and patch vulnerabilities so others can't access

* Privilege Escalation

 - Can run commands as web server user - can attempt local privledge escalation

* Pivot and Launch 

* Botnet "zombie"




