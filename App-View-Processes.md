## Search

User searches for game  
V  
Game Lender calls Igdb API with search query  
V  
Igdb API fuzzy search returns 5 ids  
V  
Game Lender checks Game table in db to see if games are already saved and gets their info  
V  
Game Lender calls Igdb API for remaining games  
V  
Igdb returns remaining game info  
V  
Game Lender saves info from remaining games into the db  
V  
Game Lender sends info from 5 games to templating system  
V  
Game Lender Template renders search result page as response to user  




## User adds a game from search page

User clicks 'add game to my library' from search results page  
V  
Game Lender receives post request with game's unique ID  
V  
Game Lender checks if game is in Game table of db (just in case user managed to post something that wasn't on the page)  
V  
If not, Game Lender View calls Igdb API  
V  
Igdb returns game info  
V  
Game Lender adds to database as Game object  
V  
Game Lender creates UserGameCopy model with user's info + game reference  
V  
Game Lender redirects user to their own library  



## User Makes Borrow Request

Borrower clicks 'yes' on borrow confirmation page  
V  
Game Lender receives post request with user info and UserGameCopy object ID  
V  
Game Lender creates BorrowEvent with borrower, lender, and UserGameCopy references, date request, approve/deny/pending status  
V  
Game Lender returns user to their own game library and flashes message that borrow request has been created.  
V  
STRETCH: Game Lender creates automated message to game owner  




## User Goes to their profile

Lender goes to their profile page  
V  
Game Lender receives get request with user's info  
V  
Game Lender gets all UserGameCopy objects where user is the "checked_out_by" and status is out  
Game Lender gets all pending events where user is the target  
Game Lender gets last 5 approve/deny where user is the target  
Game Lender gets all pending events where user is the requester  
V  
Game Lender sends data as context to template  
V  
Game Lender Template renders list of checkout out games  
Game Lender Template renders lists of events on profile page, with an ID for each event in a form  




## User Accepts Borrow Request

User clicks "approve" on a borrow request on their profile page  
V  
Game Lender receives post request with event ID  
V  
Game Lender checks that request is valid and coming from correct user  
V  
Game Lender changes BorrowEvent status to approved  
Game Lender changes corresponding UserGameCopy status to "out"  
Game Lender changes UserGameCopy checked_out_by to user  
Game Lender changes UserGameCopy checked_out_date to now  
V  
Game Lender redirects user back to their profile  
V  
STRETCH: Game Lender creates automated message to borrower telling them to reach out about location  




## User Denies borrow request

User clicks "deny" on a borrow request on their profile page  
V  
Game Lender receives post request with event ID  
V  
Game Lender checks that request is valid and coming from correct user  
V  
Game Lender changes BorrowEvent status to denied  
V  
Game Lender redirects user to their profile  
V  
STRETCH: Game Lender creates automated message to borrower  




## User cancels a borrow request they've made

User clicks "cancel" for a pending borrow on their profile page  
V  
Game Lender receives post request with event ID  
V  
Game Lender checks that request is valid and coming from correct user  
V  
GameLender changes BorrowEvent status to cancelled  
V  
Game Lender redirects user to their profile  
V  
STRETCH: Game Lender sends message to game owner  




## User Marks Game as Returned

User clicks "game returned" on their profile page  
V  
Game Lender receives post request with UserGameCopy id  
V  
Game Lender checks that request is valid and coming from correct user  
V  
Game Lender changes BorrowEvent status to completed  
Game Lender changes UserGameCopy status to "in"  
V  
Game Lender redirects user to their profile  
V  
STRETCH: Game Lender sends message to borrower telling them the game has been marked as returned  



## User visits their messages page

User clicks "messages"  
V  
Game Lender receives get request with user info  
V  
Game Lender gets the last n messages where that user is the recipient  
V  
Game Lender sends that info to the template  
V  
Game Lender template renders list of messages to the page with message bodies initially hidden  
V  
User can click on "view message" to expand message content  



## User clicks "send message" or "reply"

User clicks "send message" or "reply"  
V  
Game Lender receives get request (with message id replying to if they are replying)  
V  
Game Lender renders send new message template, using previous message info to fill in "to" and "title" fields  



## User clicks "send" on message page

User clicks "send" on message page  
V  
Game Lender receives post request with message to/body and user info  
V  
Game Lender checks that username "to" is valid  
V  
If so, Game Lender creates new message item with to/from/body/date/etc.  
V  
Game lender redirects user to a "your message was sent" kind of page  