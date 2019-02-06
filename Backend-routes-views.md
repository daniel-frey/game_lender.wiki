Tentative and not yet implemented

## POST /library/`<id>`
* Look up the game in the database of game `<id>`, where id is the igdb game id (NOT gamelender)
* Add as a Game object
* Create a GameStatus object
* Return GameStatus object

## GET /library/`<id>`
* Returns list of GameStatus objects for user `<id>` where id is the user's id

## GET /library/details/`<id>`
* Returns details of game with id `<id>`, where id is the gamelender GameStatus object id (NOT igdb)

## POST /library/borrow/`<id>`
* makes LoanRequest object for game of `<id>` where id is the gamelender GameStatus object id
* Send user info
* Makes and saves LoanRequest object
* Returns LoanRequest object

## GET /profile/requests
* returns lists of games requested

## GET /profile/borrowing
* returns list of games user is borrowing

## GET /profile/loaning
* returns list of games user is loaning