Tentative and not yet implemented

## /addgame/(int) (post)
* Look up the game in the database
* Add as a Game object
* Create a GameStatus object
* Return GameStatus object

## /library/(int) (get)
* Returns list of GameStatus objects for user (int)
## /library/details/(int) (get)
* Returns details of game with id (int)

## /library/borrow/(int) (post)
* Send user info
* Makes and saves LoanRequest object
* Returns LoanRequest object

## /profile/requests (get)
* returns lists of games requested

## /profile/borrowing (get)
* returns list of games user is borrowing

## /profile/loaning (get)
* returns list of games user is loaning