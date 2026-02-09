TCP 3-Way Handshake
The process that establishes a TCP connection between client and server:

SYN - Client sends a synchronization packet to server (with initial sequence number)

SYN-ACK - Server acknowledges and sends its own SYN (with its sequence number)

ACK - Client acknowledges the server's SYN

This ensures both sides are ready to communicate reliably.

Web Resources (Static and Dynamic)

Static Resources:

Fixed content that doesn't change per request

Examples: HTML files, images, CSS, JavaScript files, PDFs

Served directly from the file system

Dynamic Resources:

Generated on-the-fly based on request parameters, user data, or database queries

Examples: search results, personalized dashboards, shopping carts

Created by server-side programs (PHP, Python, Node.js, etc.)

URL and Locating Resources

URL Structure:

scheme://host:port/path?query#fragment

Example: https://www.example.com:443/products/shoes?size=10&color=blue#reviews

Scheme: Protocol (http, https, ftp)

Host: Domain name or IP address

Port: Optional (default: 80 for HTTP, 443 for HTTPS)

Path: Location of resource on server

Query: Parameters passed to resource

Fragment: Specific section within resource

Absolute and Relative Paths

Absolute Paths:

Complete URL or path from root

Examples:

https://example.com/images/logo.png
/images/logo.png (from server root)



Relative Paths:

Path relative to current document location
Examples:

logo.png (same directory)

../images/logo.png (up one directory, then into images)

./assets/style.css (current directory, then assets)



Parts of an HTTP Message
Both requests and responses have:

Start Line (request line or status line)

Headers (metadata about the message)

Blank Line (separates headers from body)

Body (optional - actual content/data)

HTTP Message Syntax

Request Format:

METHOD /path HTTP/version

Header-Name: value

Header-Name: value

[optional body]

Response Format:

HTTP/version STATUS_CODE Reason-Phrase

Header-Name: value

Header-Name: value

[optional body]

Request Start Lines and Methods

Start Line Format: METHOD /path/to/resource HTTP/1.1

Common HTTP Methods:


GET - Retrieve a resource (no body)

POST - Submit data to create/update resource (has body)

PUT - Replace/update entire resource

DELETE - Remove a resource

HEAD - Like GET but only returns headers (no body)

PATCH - Partially update a resource

OPTIONS - Query supported methods

Response Start Lines and Status Codes

Start Line Format: HTTP/1.1 200 OK

Status Code Categories:

1xx - Informational

100 Continue

2xx - Success

200 OK

201 Created

204 No Content

3xx - Redirection

301 Moved Permanently

302 Found (temporary redirect)

304 Not Modified

4xx - Client Error


400 Bad Request

401 Unauthorized

403 Forbidden

404 Not Found

5xx - Server Error

500 Internal Server Error

502 Bad Gateway

503 Service Unavailable

Request Headers

Common request headers:

Host: Domain name of server (required in HTTP/1.1)

User-Agent: Client software information


Accept: Media types client can handle

Accept-Language: Preferred languages

Accept-Encoding: Supported compression methods

Cookie: Stored cookies sent to server

Content-Type: Type of data in request body

Content-Length: Size of request body

Authorization: Credentials for authentication

Referer: URL of previous page

Response Headers

Common response headers:

Content-Type: MIME type of response body

Content-Length: Size of response body

Server: Web server software information

Date: When response was generated

Set-Cookie: Cookie to store on client

Location: URL for redirects

Cache-Control: Caching directives

ETag: Resource version identifier

Last-Modified: When resource was last changed

Content-Encoding: Compression method used

