The web is based on a very basic client/server architecture. sends a request to a server, using the HTTP protocol. The server answers the request using the same protocol. On the client side, an HTML form is nothing more than a convenient user-friendly way to configure an HTTP request to send data to a server. This enables the user to provide information to be delivered in the HTTP request.

The action attribute/The method attribute
Action attribute defines where the data gets sent. Its value must be a valid URL. If this attribute isn't provided, the data will be sent to the URL of the page containing the form.
For method attribute their are post and get methods. The GET method is the method used by the browser to ask the server to send back a resource. In this case, the browser sends an empty body. Because the body is empty, if a form is sent using this method the data sent to the server is appended to the URL



Viewing HTTP requests

The only thing displayed to the user is the URL called. As we mentioned above, with a GET request the user will see the data in their URL bar, but with a POST request they won't. This can be very important for two reasons:

If you need to send a password, never use the GET method or you risk displaying it in the URL bar.
If you need to send a large amount of data, the POST method is preferred since some browsers limit the sizes of URLs. In addition, many servers limit the length of URLs they accept.

