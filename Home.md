**# Harmoniq WebSite**

The primary goal of this website is to encourage diversity in musical selections by making it easier for users to find concerts for not only their selected artist but for other artists in the same or similar genres as well.  The target audience for our website is anyone who has an interest in music.  There is no specific age group.  

To use the application:
The user types in a song or artist or musical category (API: Music Match/SoundCloud).  The app will return 10 results of similar songs from either/or iTunes, Spotify, or SoundCloud.  

When the user clicks on the song (API: Ticketmaster):
1.  The app will return results from Ticketmaster showing the ticket prices for the next performance of the selected artist
2.  If there are no performances in Ticketmaster:
    - the app will display a pop-up stating there are no results
    - the app will display performances for similar artists ("Here’s something you might be interested in...")
3.  The user will have the option to click on any of the 10 songs.
    - steps 1 and 2 above will repeat for the newly selected song
    - the prior results will be removed (i.e., do not append)

Add a side modal where the user will enter his/her zip code.  The app will also check the browser location services.
(Note:  We need to determine at what point this will integrate into the process flow.) 

The user clicks the button or link: "Click It for a Ticket"

The app will then connect to the Ticketmaster API and get the relevant information to purchase a ticket.  A map will also display the closest performance location. (API: Google Maps / Maps Static)

Display related videos from youtube?? (on hold for now)

