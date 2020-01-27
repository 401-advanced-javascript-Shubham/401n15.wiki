Further reading -
https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4
https://expressjs.com/en/guide/routing.html

Routes can be managed in separate modules from the main server, allowing us to extract that logic and wiring to be more topical.

How does this change the server’s role?

index.js - Entry Point
server.js - Hub, Exported Server
models/categories.js, etc - Data Models
routes/categories.js, etc - Routers and Handlers

Basic Route express.router
// server.js

...

// we'll create our routes here

// get an instance of router
var router = express.Router();

// home page route (http://localhost:8080)
router.get('/', function(req, res) {
    res.send('im the home page!');  
});

// about page route (http://localhost:8080/about)
router.get('/about', function(req, res) {
    res.send('im the about page!'); 
});

// apply the routes to our application
app.use('/', router);

...