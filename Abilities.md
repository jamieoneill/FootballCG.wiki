**Table of Contents**
1. [Move](#move)
2. [Draw](#draw)
3. [Discard](#discard)
4. [Pass](#pass)
5. [Shoot](#shoot)
6. [Cross](#cross)
7. [Stat Change](#stat-change)

## Move
Move a player X number of spaces in 4 directions.
#### Conditions
None

## Draw
Draw X number of cards from the draw pile to the user's hand. A maximum of 6 cards can in in hand at once.
#### Conditions
None

## Discard
Discard X number of cards from the user's hand to the discard pile.
#### Conditions
None

## Pass
Pass the ball X number of spaces.
A pass can go to any space on the pitch if it is in range regardless if a friendly or opposing player is there.

Passing is determined by generating a random number from 0-100. If the player's passing skill level is above that the pass will be successful. Otherwise the ball will move to a space ahead of or behind it's target destination. 

If the pass cannot go to one of these spaces (e.g. the space ahead is off the pitch) the ball will stay in it's current position but the card will still be discarded and the user retains possession.

If the target space has an opposing player in it there is a 1/3 chance the opposition will intercept the ball and the user's turn will end.

#### Conditions
1. The player must have possession of the ball to play this card.

## Shoot
Shooting is determined by generating a random number from 0-100. The player's initial chance of success is 100%. The chance of success is determined based on the following:

* If the player is marked take the defenders defend stat and remove success chance by that much.
* Take the goalkeepers defend stat and remove success chance by that much.
* Take attackers attack stat and add success chance by that much.
* If the player in not centered remove success chance by 20%.
* Remove success chance based on distance from goal (col0 -99%, col1 -90%, col2 -80%, col3 -70%, col4 -60%, col5 -50%)

*These numbers will definitely be changed to adjust game balance

This would give a player with attack stat of 40 a 60% chance to score from inside the box while not marked.


If the player's success chance is above the randomly generated number they will score.

Otherwise If the player's success chance was above 50% there will be a 50/50 chance the ball will be "punched" to within 2 spaces from goal and the user's turn continues or the goalkeeper will catch the ball and the oppositions turn will immediately start.

If the player's success chance was below 50% the ball will go for a goalkick meaning all players return to their original formation and the opposition will start their turn with the ball in their box.

#### Conditions
1. The player must have possession of the ball to play this card.

## Cross
Passes the ball to the center of the pitch from the current row of the ball. 

This will always pass accurately to the center.

#### Conditions
1. The player must have possession of the ball to play this card.
2. The ball must be on the wing to play this card.

## Stat Change
This will trigger a positive/negative affect on user's/opposition's players for X number of turns.

Example: ```{ passing: 10, type: "positive", duration: 1 }```

#### Conditions
None *as of yet