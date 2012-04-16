# Getting started with Swagger Socket

The first step required to use the Swagger Socket Protocol is to add, in your web.xml, the following 

```xml
    <servlet>
        <description>SwaggerSocketServlet</description>
        <servlet-name>SwaggerSocketServlet</servlet-name>
        <servlet-class>com.wordnik.swaggersocket.server.SwaggerSocketServlet</servlet-class>
        <load-on-startup>0</load-on-startup>
    </servlet>
```

This configuration is required and will enable the Swagger Socket Protocol for any existing REST application that were written using the [Jersey Framework](http://jersey.java.net/). It is important to note that any existing application will works as it is, without any modifications. A REST resource usually looks like:

```java
  1     // The Java class will be hosted at the URI path "/helloworld"
  2     @Path("/helloworld")
  3     public class HelloWorldResource {
  4     
  5         // The Java method will process HTTP GET requests
  6         @GET 
  7         // The Java method will produce content identified by the MIME Media
  8         // type "text/plain"
  9         @Produces("text/plain")
 10         public String getClichedMessage() {
 11             // Return some cliched textual content
 12             return "Hello World";
 13         }
 14     }
```

Invoking that resource using the HTTP protocol would normally consist of doing

```
> curl http://127.0.0.1:8080/helloworld
```

or if you are using Javascript

```javascript
    xmlHttp = new XMLHttpRequest(); 
    xmlHttp.onreadystatechange = // a Function to print the response;
    xmlHttp.open( "GET", "http://127.0.0.1:8080/helloword", true );
    xmlHttp.send( null );
```

or using JQuery

```javascript
$.get(
    ""http://127.0.0.1:8080/helloword"",
    function(data) {
       // print the response
    }
);
```


