# API recon
* To begin, first identify API endpoints, which will help to generate valid HTTP requests to test the API.
* should find the following:
	* The input data the API processes, including compulsory and optional parameters.
	* Types of requests API accepts, including supported **HTTP methods and media formats**.
	* Rate limits and authentication mechanisms.

* Best recon is to ***read the API documentations*** (mostly available if intended to be used by outside developers)

### Discovering API Documentation
* It may not be available openly, but can be found by browsing application that use the API.
* use Burp Scanner to crawl API
* Burp Browser can also be used to browsing, look for endpoints that may refer to API documentation.
>LAB 1 (use API documentation to delete user)
### Using machine-readable documentation
* use Burp Scanner to crawl and audit OpenAPI documentation, or any other documentation in JSON or YAML format. 
* You can also parse OpenAPI documentation using the ***OpenAPI Parser BApp***.
* Postman and SoapUI also be used to test documented endpoints.

### Identifying API endpoints
* Look for patterns that suggest API endpoints in URL structure, such as `/api/`.
* Also look out for JavaScript files, they can contain references to API endpoints that you haven't triggered directly.
* Burp Scanner extracts endpoints during crawls, but for more heavyweight extraction, use ***JS Link Finder BApp***. 
* Also can review Javascript files in Burp.

## Interacting with API endpoints
* Burp Repeater and Burp Intruder can be used to interact.
* For example, you could investigate how the API responds to changing the HTTP method and media type.
* review error messages and other responses closely. Sometimes these include information that can be used to construct a valid HTTP request.


* `GET` - Retrieves data from a resource.
- `PATCH` - Applies partial changes to a resource.
- `OPTIONS` - Retrieves information on the types of request methods that can be used on a resource.

> When testing different HTTP methods, target low-priority objects. This helps make sure that you avoid unintended consequences, for example altering critical items or creating excessive records.

### <u>Identify supported content</u>: 
* Changing the content type from expected to other may enable to:
	* Trigger errors that disclose useful information.
	- Bypass flawed defenses.
	- Take advantage of differences in processing logic. For example, an API may be secure when handling JSON data but susceptible to injection attacks when dealing with XML.
- To change the content type, modify the `Content-Type` header, then reformat the request body accordingly. You can use the Content type converter BApp to automatically convert data submitted within requests between XML and JSON.