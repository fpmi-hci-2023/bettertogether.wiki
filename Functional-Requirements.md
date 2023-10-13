* Single/joint viewing of content
* Registration
* Account Management
* Content search
* Content rating and reviews
* Using chat
* Adding items to the “I want to see” tab
* Subscription payment

**Use case diagrams**

<img width="1049" alt="image" src="https://github.com/fpmi-hci-2023/bettertogether/assets/79499222/e8c9aa95-adb7-46fa-872f-be958bd8fc39">

***Main***

1. The user informs the system about the desire to create a room
2. The system asks the user what type of room is needed (open/private)
3. The system offers a search field to add the first movie to the queue
4. The system searches the database for the entered movie title
5. The user is shown a list of films with a similar title
6. User selects movie
7. The system offers the user a list of friends to add to the room
8. The room is registered on the server
9. The user gets a room interface
10. The server sends the video sequence to the client
11. The user is shown a video preview and chat
12. The user clicks on the start/pause icon
13. A video sequence starts playing for all members of the room

***Alternative***

1. The user selects to add a user to the room
2. A list of friends and a field for searching users appears
3. The user enters a nickname and clicks on the “add” icon
4. The room is set up for the new guest of the room
5. All room users continue viewing from their current location

<img width="937" alt="image" src="https://github.com/fpmi-hci-2023/bettertogether/assets/79499222/3651b5f2-c017-49b6-823b-6fecdbf24a98">

***Main***

1. The user informs the system about the desire to find a movie
2. The system requests information about the movie from the server
3. The system displays the movie page, which includes the movie poster, description, ratings, reviews of other users
4. The user gets acquainted with information about the film
5. The user informs the system about the desire to create a room to watch this movie
6. The system creates a room
7. The user sees the room interface with a preview of the movie he has chosen

***Alternative***

1. The user informs the system about the desire to leave a review about the film
2. The system requests authorization
3. The user enters his data
4. The system verifies the user
5. The user leaves a review of the movie in the text field

<img width="994" alt="image" src="https://github.com/fpmi-hci-2023/bettertogether/assets/79499222/f66b0768-d2d3-46d1-ba1b-478553839ad7">

***Main***

1. The user informs the system that he wants to connect to an open room
2. The system requests information from the server about existing open rooms
3. The user selects a room
4. The system requests video footage from the server
5. The system redirects the user to the room interface
6. The system requests the user's nickname

***Alternative***

1. The user enters the room using a link
2. The system prompts the user to register
3. The user enters registration information
4. The system registers the user on the server
5. The user starts watching the movie

