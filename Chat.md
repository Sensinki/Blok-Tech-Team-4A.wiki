In our application, you can engage in chat conversations with other gaming enthusiasts. You have the option to like or dislike games beforehand, and based on your preferences, relevant chat discussions will appear. Once you enter a chat, you can interact with anyone who has also liked the same game.
***
The server.js file sets up the server using the Express and creates an HTTP server using the http module. It also establishes a connection to a MongoDB database.


The server listens for incoming requests on a specified port and serves static files from the "static" and "public" directories. It also sets up session middleware for handling user sessions.

When a client establishes a Socket.IO connection with the server, the server listens for the "connection" event. Within this event handler, it performs the following tasks:

* Retrieves the chat name from the request header and logs information about the connected user.__
* Joins the socket to the specified chat room using the chat name.__
* Checks if the user is logged in and emits the "loggedInUser" event to the client if they are.__
* Sends the chat history to the client using the "chatHistory" event.__
* Listens for the "message" event from the client and inserts the received message into the MongoDB database. It then emits the "message" event to all users in the chat room, including the sender.
* On the client-side, the JavaScript code interacts with the DOM elements and establishes a connection with the server using Socket.IO.

The client (side) listens for the "connect" event to confirm a successful connection with the server.

The client listens for the "message" event from the server and displays the received message in the chat box. It also appends the username and timestamp to the message.

The client listens for the "chatHistory" event from the server and displays the chat history by iterating through the messages and calling the displayMessage function.

When the user clicks the send button or presses Enter, the sendMessage function is called to send a message to the server. The function checks the message type ("text" or "gif") and emits the "message" event with the appropriate content to the server.

The displayMessage function creates a new chat bubble element and appends it to the chat box. It also appends the username and formatted timestamp to the chat bubble.

The getFormattedTimestamp function formats the timestamp to display the hours and minutes.

The scrollToBottom function scrolls the chat box to the bottom, ensuring that new messages are visible.

The getGifs function fetches GIFs from the Giphy API based on the search term entered by the user. It then appends the retrieved GIFs to the page.

The sendGifMessage function is called when a GIF is clicked. It emits the "message" event with the GIF URL to the server.

The closeGifMenu function clears the GIF container, hiding the GIF menu.

The gifBar function toggles the visibility of the GIF bar when the GIF button is clicked.

The searchGif click event listeners toggle the "active" class on the search input and search GIF elements.

***

In my chat function, when JavaScript is enabled, you can send and receive messages that are displayed on the screen. If JavaScript is disabled, you can still send messages to the server and they will be stored in the database, but you won't see those messages on the screen at that time because there is a warning instructing you to enable JavaScript. Once you enable it, all previously sent messages will be displayed as well. 