### Book IT

Book It is a ticket booking application in the domain of movies that connects users with the movies showing in theatres. 



## Problem Statement:

The process of booking tickets, given the increase in viewership of movies and the boom in the entertainment industry, has become quite lengthy and tedious. In the traditional setting, the viewer has to undergo long waiting times in queues coupled with an uncertainty in the availability of tickets. In addition to that, the viewer does not have complete awareness of the various privileges or functionalities that are available such as knowledge of theaters with high ratings, the proximity of theaters based on location. These privileges impact the experience of a user. Also, once the tickets were booked there is no current system to check whether the booked tickets are authentic or not. In the current scenario, the vendors have to request different theatres to distribute the movies which is a slow and cumbersome process. Adding, existing systems do not offer a concise view of the movie details like the plot, cast and genre to the user in one tap.

## Proposed Solution:

The system being implemented presents the user with ample information regarding movies, which lets the user make a more informed decision regarding booking of tickets. It cuts down on time expended by the user on the booking process and eliminates uncertainty in availability of seats for movies shows. This ensures an overall smoother process for the viewer when it comes to booking. Also, an usher validates the tickets booked by the users with the booking ID generated and thereby authenticates the booking. The system provides vendor an option to add shows of various movies in theatres in a single click with the necessary details like the venue, date, time and price added. All users can browse through various movies and view the movie details like the plot, cast, and genre in one tap, thus helping them make an informed choice.

## Domain Objects:

● Movie: These include a list of movies that are already available in theaters or expected in theatres.

● Booking: All the information selected by the user for the purpose of booking up to the point of payment - Venue, Show, time, and seats.

● Show: Include the shows of a movie in a particular theatre of a vendor. 

## Human Users:

The application has 5 types of users-
- Admin 
  - Manages all users in the application.
  - Manages all movies in the application. 

- Vendor 
  - Manages shows for movies.

- Registered User 
  - Creates a booking for a specific show.
  - View their booking history.
 
- Usher
   - Verifies a booking made by a user.
  
- Guest (no login required)
  - Browses movies in the application.

## API - OMDB

Home Page- http://www.omdbapi.com/
Category - Entertainment
Architectural Style: REST 
End Point: [http://www.omdbapi.com/?](http://www.omdbapi.com/?)
Description: API enables users to search for and view information from IMDB. The API returns the number of pieces of movie metadata including the movie release date, MPAA rating, movie runtime, genre, director, writers, and cast.
Usage: This API will provide detailed movie information, all content, and images for various movies being offered in the system.