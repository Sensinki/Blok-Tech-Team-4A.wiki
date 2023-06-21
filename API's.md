# Gebruikte API's
## Socket.io
Socket.io is a JavaScript library that enables real-time, bidirectional communication between web browsers and web servers using WebSockets, with fallback options for environments without WebSockets. It utilizes events and provides features such as rooms, namespaces, and automatic reconnection.<br>

### How I used socket.io in my project

The server-side code imports necessary modules such as Express for creating the server, Socket.IO for handling socket connections, and MongoDB for database operations. It establishes a connection with the MongoDB database, sets up session middleware, and defines event handlers for socket connections and disconnections.

When a client connects, it joins a chat room, checks if the user is logged in, and receives the chat history. The server handles new messages, inserts them into the database, and emits them to all users in the chat room using Socket.IO.

On the client-side, the code selects DOM elements, initializes the Socket.IO connection, and sets up event listeners for sending messages. Messages are emitted to the server, which broadcasts them to other clients. The client also receives and displays messages and chat history from the server.




_Donna_


## Giphy API
The Giphy API gives you access to a huge collection of GIF images from Giphy. Using the API, you can easily search for, retrieve, and display GIFs in your application.<br>

### How I used the Giphy API in my project
The getGifs() function is responsible for fetching the API key from the server and constructing the API URL using the search term entered by the user. It then makes an HTTP request to the Giphy API using the fetch() method.

Once the response is received, the code iterates through the returned GIF data and dynamically creates <img> elements for each GIF. These elements are appended to the DOM, allowing them to be displayed on the page.

Additionally, event listeners are set up for each GIF element, enabling users to select a GIF by clicking on it. When a GIF is clicked, the sendGifMessage() function is called, which emits the GIF URL to the server through the socket connection.


_Donna_
