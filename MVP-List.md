## Minimum Viable Product List

### Challenge is to design and implement a basic chat service that allows users to broadcast messages to each other in a shared chat room. It should include a server backed by a persistent data store and a web client.

+ Server
    - `Login User` takes a username and, if the user doesn't already exist, saves it to the data store
    - `Send Message` takes a message and saves that to the data store
    - `Fetch Messages` loads all messages. The server should also have the capability of loading only "new" messages, i.e. messages that a user hasn't seen yet.

+ Client
    - `Login` let's a user login
    - Basic chat after logging in, a user can send messages to the shared chat room. When a message is sent, it should show up in the windows of all the users who are logged in. Upon logging in, a user should also be able to see the older messages that were previously sent.