Harmoniq WebSite

The user types in a song or artist or musical category (API: Music Match/SoundCloud).  The app will return 10 results of similar songs from either/or iTunes, Spotify, or SoundCloud.  

When the user clicks on the song (API: Ticketmaster):
1.  The app will return results from Ticketmaster showing the ticket prices for the next show for the selected artist
2.  If there are no shows in Ticketmaster:
    - the app will display a pop-up stating there are no results
    - the app will display shows for similar artists ("Here’s something you might be interested in...")
3.  The user will have the option to click on any of the 10 songs.
    - steps 1 and 2 above will repeat for the newly selected song
    - the prior results will be removed (i.e., do not append)

Add a side modal where the user will enter his/her zip code.  The app will also check the browser location services.
(Note:  We need to determine at what point this will integrate into the process flow.) 

The user clicks the button or link: "Click It for a Ticket"

The app will then connect to the Ticketmaster API and get the relevant information to purchase a ticket.  A map will also display that will show the closest location. (API: Google Maps / Maps Static)

Displays video from youtube?? (on hold for now)

