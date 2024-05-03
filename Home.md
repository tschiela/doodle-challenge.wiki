# Doodle Code Challenge - Real Time Chat App
## Solution proposal
This proposal is based around the Server Sent Events technology. In comparison to WebSockets its more easy to integrate into existing REST-API, can use the existing authentication mechanisms and is has built-in support in every modern browser.

Back end will provide this additional endpoints:
* GET /messages - get messages from meeting chat 
* POST /messages - send message to the meeting chat
* GET /sse - activate a connection and keep it open to await events from server

To make this solution scalable over multiple server instances we need a messaging broker like redis to store the information about the active connections.


Back end will provide this additional endpoints:

## architectural design
![](http://www.tierarztpraxis-beeskow.de/images/doodle-chat.png)

## risk assessment
|   |   |   |   |   |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
