This application is a ticket booking system in the domain of cinema that offers show times, movie tickets, reviews, and recommendations based on your preferences.

## Problem Statement:

The process of booking tickets, given the increase in viewership of movies and the boom in the entertainment industry, has become quite lengthy and tedious. In the traditional setting, the viewer has to undergo long waiting times in queues coupled with an uncertainty in the availability of tickets. In addition to that, the viewer does not have complete
awareness of the various privileges or functionalities that are available such as knowledge of theaters with high ratings, the proximity of theaters based on location. These privileges impact the experience of a user.

## Proposed Solution:

The system being implemented presents the user with ample information regarding movies, which lets the user make a more informed decision regarding booking of tickets. It cuts down on time expended by the user on the booking process and eliminates uncertainty in availability of seats for movies shows. This ensures an overall smoother process for the viewer when it comes to booking. Certain functionalities that are cumbersome to represent physically at theaters such as
movie recommendations, feedback in the form of downvotes and upvotes and a greater choice in payment methods are functionalities that can be easily incorporated in online booking systems.

Movie recommendations are an extended functionality that exposes users to a greater range of movies as per their preference. This functionality creates a positive impact on sales of tickets as well.
The recommendation system is based primarily on 2 factors:
1. Past bookings
2. Reviews (Down-votes, up-votes, optional written feedback)

## Domain Objects:

● Movie: These include a list of movies that are available in theaters.

● MovieRating: A rating provided by a registered user for a movie.

● Vendor: A user that offers showtimes for any listed movies.

● VendorRating: A rating provided by a registered user for a vendor.

● PaymentInfo: The preferred payment type provided by the user.

● Booking: All the information selected by the user for the purpose of booking up to the point of payment - Venue, Show, time, and seats.

● Transaction: Status of payment and the transaction amount being charged to the user for a booking. 

## Human Users:

● Registered User: A user that creates an account on the portal to browse, book, pay, and
contribute to movie ratings via reviews.

● Admin: A user who has the ability to approve vendors and users, block users or vendors
and adds movies.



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