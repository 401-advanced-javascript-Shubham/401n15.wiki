Further Reading-
https://developer.okta.com/blog/2018/08/21/build-secure-rest-api-with-node

How does OAuth work?
Through a series of “handshakes”, an application such as an Express Web Server asks the user if it’s ok to login as them at some remote service, and then begins the process of authentication and access.

Application spawns the “Login Using xxx” window, asking for specific permissions
User Agrees to allow this to happen
Remote service (i.e. Google) contacts the application with a one-time-use Code
The application calls back to a special address on the remote service to exchange that Code for a Token
Once the token has been granted, the application will then be able to contact the remote service, using that Token to access information on behalf of the user
The token is the user

Access Code
response_type=code indicates that your server wants to receive an authorization code
client_id=<your client id> tells the authorization server which app the user is granting access to
redirect_uri=<your redirect uri> tells the auth server which server endpoint to redirect to
scope=<list of scopes> tells the auth server what you want the user to give access to
state=<anything you want> a place where you can store info to pass to your server if you want
Access Token
If the users grants access to the application, the authorization server will redirect to a provided redirect URI callback with a “code”. Once you have this code, you can exchange it for an access token by making a POST request to the authorization server and providing the following information: