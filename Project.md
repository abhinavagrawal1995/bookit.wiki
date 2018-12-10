### Book IT

Book It is a ticket booking application in the domain of movies that connects users with the movies showing in theatres. Admin has the privilege to add, edit or remove users. Vendor adds shows to movies added by admin. Users can browse the movies being anonymous and then if desired, can register as a user to book tickets for their favorite shows. Once the booking gets completed, a booking id is generated. An usher verifies the booking id in making decisions whether to accept or not the user. Book It uses OMDB API to get the movie details.

## Problem Statement:

The process of booking tickets, given the increase in viewership of movies and the boom in the entertainment industry, has become quite lengthy and tedious. In the traditional setting, the viewer has to undergo long waiting times in queues coupled with an uncertainty in the availability of tickets. In addition to that, the viewer does not have complete
awareness of the various privileges or functionalities that are available such as knowledge of theaters with high ratings, the proximity of theaters based on location. These privileges impact the experience of a user. Also, once the tickets were booked there is no current system to check whether the booked tickets are authentic or not. In the current scenario, the vendors have to request different theatres to distribute the movies which is a slow and cumbersome process. Adding, existing systems do not offer a concise view of the movie details like the plot, cast and genre to the user in one tap.

## Proposed Solution:

The system being implemented presents the user with ample information regarding movies, which lets the user make a more informed decision regarding booking of tickets. It cuts down on time expended by the user on the booking process and eliminates uncertainty in availability of seats for movies shows. This ensures an overall smoother process for the viewer when it comes to booking. Also, an usher validates the tickets booked by the users with the booking ID generated and thereby authenticates the booking. The system provides vendor an option to add shows of various movies in theatres in a single click with the necessary details like the venue, date, time and price added. Also, a guest user can browse through various movies and view the movie details like the plot, cast, and genre in one tap without registering to the application.

## Domain Objects:

● Movie: These include a list of movies that are already available in theaters or expected in theatres.

● Booking: All the information selected by the user for the purpose of booking up to the point of payment - Venue, Show, time, and seats.

● Show: Include the shows of a movie in a particular theatre of a vendor. 

## Human Users:

● Registered User: A user that creates an account on the portal to browse and book for various movie shows.

● Admin: A user who has the ability to add, edit or remove users and add movies.

● Vendor: A user that offers showtimes for any listed movies.

● Usher: A user who validates or verifies the tickets booked by the user.

● Guest: A user who does not require a login and can browse through the movies in the application.

## API

### OMDb
Home Page- http://www.omdbapi.com/

### Category - Entertainment

### Architectural Style: REST 
End Point: [http://www.omdbapi.com/?](http://www.omdbapi.com/?)

### Description:
API enables users to search for and view information from IMDB. The API returns the number of pieces of movie metadata including the movie release date, MPAA rating, movie runtime, genre, director, writers, and cast.

### Usage: 
This API will provide detailed movie information, all content, and images for various movies being offered in the system.