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

# Handling large payload upload

How to handle file upload with metadata - 

Two approaches
1. Using multi-part as the payload type - [Reference](https://stackoverflow.com/questions/25797650/fileupload-with-jax-rs)

    ```java
    @POST
    @Path("/uploadfile")
    @Consumes(MediaType.MULTIPART_FORM_DATA)
    public Response upload(
        @FormDataParam("file") InputStream fileInputStream, 
        @FormDataParam("file") FormDataContentDisposition disposition) {
            //...
    }
    ```

2. Using two API approach
( Ex: Youtube video upload ) - [Reference](https://philsturgeon.uk/api/2016/01/04/http-rest-api-file-uploads/)
* First api uploads the metadata and returns the URL to upload
* 2nd api is just an uploader, but checks what are the size etc limits

# Resource Operations
* GET - read
* POST - create/read
* PUT - update/replace
* DELETE - delete
* PATCH  - update/modify

# Error codes to return
[Reference](https://www.restapitutorial.com/httpstatuscodes.html)

* 1xx: Informational - Communicates transfer protocol-level information
* 2xx: Success -Indicates that the client’s request was accepted successfully.
* 3xx: Redirection - Indicates that the client must take some additional action in order to complete their request.
* 4xx: Client Error - This category of error status codes points the finger at clients.
* 5xx: Server Error - The server takes responsibility for these error status codes.

Examples of most frequently used codes
* 200 OK
* 201 Created
* 202 Accepted
* 204 No Content
* 304 Not Modified
* 400 Bad request
* 401 Unauthorized
* 403 Forbidden
* 404 Not Found
* 409 Conflict
* 413 Request entity too large
* 500 Internal Server Error
* 405 Method not allowed
* 501 Not implemented

# Handle custom exception with ExceptionMapper

```java
@Provider
public class MissingFileException extends Exception implements
                ExceptionMapper<MissingFileException>
{
    private static final long serialVersionUID = 1L;
 
    public MissingFileException() {
        super("No File found with given name !!");
    }
 
    public MissingFileException(String string) {
        super(string);
    }
 
    @Override
    public Response toResponse(MissingFileException exception)
    {
        return Response.status(404).entity(exception.getMessage())
                                    .type("text/plain").build();
    }
}

```
Uncaught Exception Handling

```java
@Provider
public class UncaughtException extends Throwable implements ExceptionMapper<Throwable>
{
    private static final long serialVersionUID = 1L;
  
    @Override
    public Response toResponse(Throwable exception)
    {
        return Response.status(500).entity("Something bad happened. Please try again !!").type("text/plain").build();
    }
}
```

# Securing REST api

[Reference](https://howtodoinjava.com/jersey/jersey-rest-security/)

1. Create AuthenticationFilter
```java
@Provider
public class AuthenticationFilter implements javax.ws.rs.container.ContainerRequestFilter
{
	@Override
    public void filter(ContainerRequestContext requestContext)
    {
        Method method = resourceInfo.getResourceMethod();
        //Access allowed for all
        if( ! method.isAnnotationPresent(PermitAll.class))
        {
...
//Decode username and password
            String usernameAndPassword = newString(Base64.decode(encodedUserPassword.getBytes()));;

//Verify user access
            if(method.isAnnotationPresent(RolesAllowed.class))
            {

//Is user valid?
                if( ! isUserAllowed(username, password, rolesSet))
                {
```

2. Register AuthenticationFilter with ResourceConfig

```java
public class CustomApplication extends ResourceConfig
{
    public CustomApplication()
    {
        packages("com.howtodoinjava.jersey");
        register(LoggingFilter.class);
        register(GsonMessageBodyHandler.class);
 
        //Register Auth Filter here
        register(AuthenticationFilter.class);
    }
}
```

3. And add this resource config in web.xml file.

```xml
  <servlet>
        <servlet-name>jersey-serlvet</servlet-name>
        <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
        <init-param>
            <param-name>javax.ws.rs.Application</param-name>
            <param-value>com.howtodoinjava.jersey.CustomApplication</param-value>
        </init-param>
        <load-on-startup>1</load-on-startup>
    </servlet>
```

4. Secure the API

```java
@Path("/employees")
public class JerseyService
{
    @RolesAllowed("ADMIN")
    @GET
    @Produces(MediaType.APPLICATION_JSON)
    @Consumes(MediaType.APPLICATION_JSON)
    public Employees getAllEmployees()
    {
```