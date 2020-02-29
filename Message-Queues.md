[Rooms and Namespaces](https://socket.io/docs/rooms-and-namespaces/)

[Socket.io emit cheatsheet](https://socket.io/docs/emit-cheatsheet/)


What is a message?
A message is a package of information, categorized by queue and event
queue - Which general bucket does this message belong
i.e. “Database Events”, “Filesystem Events”, “Network Events”, etc
event - What event has happened
i.e. “delete, add, update, connection lost, error”, etc.
payload - data associated with the event
i.e. “record id, record information, error text”, etc.
Real Time vs Queued Messaging
In some cases, messages are simply brokered by the server. They come in, are processed and are immediately broadcast out to subscribers. Should a subscriber at any point lose connection with the server, any messages broadcast by the server will clearly be missed by the client. These are known as “Real Time” messaging systems.

A true “Queue” will keep track of the delivery status of every event/message. Any broadcast that is not received by a subscriber will remain “in the queue” until it can be delivered. In this type of systems, rather than a broadcasting of messages, clients will likely “poll” the server to retrieve any messages “in the queue” for them, on their own timeline/schedule.