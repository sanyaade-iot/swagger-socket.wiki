# Getting started with Swagger Socket and Jersey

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
  1  xmlHttp = new XMLHttpRequest(); 
  2  xmlHttp.onreadystatechange = // a Function to print the response;
  3  xmlHttp.open( "GET", "127.0.0.1:8080/helloword", true );
  4  xmlHttp.send( null );
```

or using JQuery

```javascript
  1  $.get("127.0.0.1:8080/helloword",
  2    function(data) {
  3       // print the response
  4    }
  5  );
```

With SwaggerSocket.js, you do it in two steps. First, you open a Swagger Socket connection

```javascript
  1  var swaggerSocket = new jQuery.swaggersocket.SwaggerSocket().open("http://127.0.0.1:8080);
  2  var request = new jQuery.swaggersocket.Request()
  3         .path("/helloword")
  4         .listener(function(response) {
  5             // print the response using response.getData()
  6         });
  7  
  8  swaggerSocket.send(request); 
```

The difference between the HTTP protocol and the SwaggerSocket protocol is that under the hood, Swagger Socket use the websocket protocol for communicating with the server. With HTTP, sending two requests would consist of doing something like:

```javascript
  1  $.get("127.0.0.1:8080/helloword",
  2    function(data) {
  3       // print the response
  4    }
  5  );
  6  $.get("127.0.0.1:8080/helloword",
  7    function(data) {
  8       // print the response
  9    }
 10  );
```

With SwaggerSocket, you can do

```javascript
  1  var swaggerSocket = new jQuery.swaggersocket.SwaggerSocket().open("http://127.0.0.1:8080");
  2  var request = new jQuery.swaggersocket.Request()
  3         .path("/helloword")
  4         .listener(function(response) {
  5             // print the response using response.getData()
  6         });
  7  
  8  swaggerSocket.send(request).send(request); 
```
e.g invoke the **send** method twice. But a better way would consist of using an array to batch requests

```javascript
  1  var swaggerSocket = new jQuery.swaggersocket.SwaggerSocket().open("http://127.0.0.1:8080");
  2  var requests = new Array(); 
  3  requests[1] = new jQuery.swaggersocket.Request()
  4                 .path("/helloword")
  5                 .listener(function(response) {
  6                    // print the response using response.getData()
  7                  });
  8  requests[2] = new jQuery.swaggersocket.Request()
  9                 .path("/helloword")
 10                 .listener(function(response) {
 11                    // print the response using response.getData()
 12                  }); 
 13 
 14  swaggerSocket.send(requests); 
```

This time the two requests will be sent simultaneously and on the server side processed asynchronously. 

You can also use our Swagger Socket Scala Client to invoke REST resources. As simple as

```scala
  1  val ss = SwaggerSocket().open("http://127.0.0.1:8080/")
  2  ss.send(new Request.Builder()
  3   .path("/helloworld")
  4   .build(), new SwaggerSocketListener() {
  5  	override def message(r: Request, s: Response) {
  6        // print the response using response.getData()
  7     }
  8   })  
```


