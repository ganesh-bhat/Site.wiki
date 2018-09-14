* How to design good REST interface
* * Resources, Resource operations and error codes to return
* * Handling params, dynamic paths, large payloads
* Handling large payload upload 
* Async processing
* Caching
* Security - Authentication
* Providing generic exception handling
* Deployment
* Logging, metrics and tracing
* Filters and Serialization handling ( xml vs json )

***

Handling large payload upload

How to handle file upload with metadata -  - by using the two api approach -
( Ex: Youtube video upload ) - [Reference](https://philsturgeon.uk/api/2016/01/04/http-rest-api-file-uploads/)
First api uploads the metadata and returns the URL to upload
2nd api is just an uploader, but checks what are the size etc limits

