Event-Driven Programming is a logical pattern that we can choose to confine our programming within to avoid issues of complexity and collision.

An Event Handler is a callback function that will be called when an event is triggered.
A Main Loop listens for event triggers and calls the associated event handler for that event.

Object Oriented Programming + Event-Driven Programming
The Object Oriented approach promotes the idea that all behavior of an individual unit (or object) be handled from code within that unit. Using this approach, applications are built with many different units that all speak to and interact with each other.

Everything in JS is an object
Most actions in JS are event driven
UI Events
Express Routes

Express-server.js

`let SQL = "DELETE FROM sometable WHERE id = "`
`let values = [request.query.id];`
`client.query(SQL, values)`
  `.then( results => {`
    `emit('delete', request.query.id);`
    `res.send('Record Deleted')`
  `});`

some-other-module.js
// Whenever the "delete" event has been emitted anywhere in my code base
// Run this function
events.on('delete', (data) => {
    sendEmail({
        to: 'admin@here.com',
        subject: 'Someone deleted part of the database',
        body: `Record id: ${data} was removed`
    });
});