###HTTP Message Privacy

### A bit about Forms

*A webform. web form or HML form on a web page allows a user to enter data that is:
- Processed by a script in the browser(client-side)
- Or sent to a server for processing (server side)

* Forms are enclosed in the HTML <form> tag.
- This tag specifies the communication endpoint the data entered into the form should be submitted to, and the method of submitting the data, GET or POST.


**GET**: Sends form data to the server in the URL
- Passes them as key/value pairs following in the "Query string" (after the ?)
GET /test/demo_form.asp**?first_name=Johhny&lastname**

**POST**: Sends the data in the body of the request


Impacts of using different methods
GET
- Get requests can be cached
- Get requests remain in the browser history 
- Get requests can be bookmarked
- Get requests should NEVER be used when dealing with sensitive data
- Fer reqyests 


