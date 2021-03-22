# Football Game Design Doc 
*Note: Work in progress. Everything in this document is subject to  ~~and most likely will~~ change.

**Table of Contents**
1. [Card System](#card-system)
    1. [Deck](#deck)
    2. [Cards](#cards)
    3. [Key Words](#key-words)
2. [Players](#players)
    1. [Player Abilities](#player-abilities)
3. [Data](#data)
    1. [User Data](#user-data)
    2. [Formation](#formation)
    3. [Match Data](#match-data)
4. [The Match](#the-match)
    1. [The Pitch](#the-pitch)
    2. [Cell Properties](#cell-properties)
    3. [Turns](#turns)
5. [Prototype](#prototype)
6. [To Be Decided / Ideas](#to-be-decided--ideas)
7. [TO DO's](#to-dos)

## Card System 
### Deck
The Deck will consist of 15 cards at a given time. Players can swap available cards in their deck between matches. The deck can consist of any number of a specific available card the player wants. 

### Cards
A card consists of the below properties: 
```javascript
class Card {
  constructor(name, type, rarity, text, ability, playable) {
    this.name = name;
    this.type = type;
    this.rarity = rarity;
    this.text = text;
    this.ability = ability;
    this.playable = playable;
  }
}
```
* Name - Name of card.
* Type - (Attack / Movement / Manager). Attack are passing or shooting. Movement is moving a player around the pitch. Manager is a temporary boost to a player/team. 
* Rarity - (Common / Uncommon / Rare). How likely the card is to appear in the game.
* Ability - In match effect of the card.  
* Playable - Conditions needed to be meet for the card to be playable.

#### Example Cards
```javascript
ShortPass = new Card(
  "Short pass",
  "Attack",
  "Common",
  "Pass the ball 1 space",
  { Pass: 1 },
  ["PlayerHasBall"]
)

PushUp = new Card(
  "Push Up",
  "Movement",
  "Common",
  "Move 1 player 1 position, Draw 1 card",
  { Move: 1, Draw: 1 },
  []
)
```
[View all Cards here](https://github.com/jamieoneill/FootballCG/wiki/Cards)

[View all Abilities here](https://github.com/jamieoneill/FootballCG/wiki/Abilities)

[View all Playability Conditions here](https://github.com/jamieoneill/FootballCG/wiki/Playability-Conditions)

### Key Words
Key words are special text that appear on a card that are updated after a ability has been activated. Currently there is only one keyword but more are expected to be added during development.
```javascript 
const keyWords = ["GoalChance"];
```
The UpdateCardsKeyWords() function scans the card's text for keywords and updates the appropriate values.
#### Example
The "Shoot" card's text reads "Shoot, GoalChance for success" in the game code.
Which will then change based on the affecting player, position, etc..
The card's text will update to something like "Shoot, 30% for success" to the user.

## Players
A player consists of the below properties:
```javascript
class Player {
  constructor(name, position, rarity, attack, defence, passing, ability) {
    this.name = name;
    this.position = position;
    this.rarity = rarity;
    this.attack = attack;
    this.defence = defence;
    this.passing = passing;
    this.ability = ability;
  }
}
```
* Name - Name of the player.
* Position - (Goalkeeper / Defender / Midfield / Striker). The players natural position, no gameplay affect but helps player understand what their stats will most likely be. 
* Rarity - (Common / Uncommon / Rare). How likely the Player is to appear in the game.
* Attack - Stat checked when preforming shooting actions
* Defence - Stat checked when defensive actions.
* Passing - Stat checked when passing actions.
* Ability - A once per match ability the user can activate during their turn.

#### Example Player
```javascript
PeleDeBall = new Player(
  "Pele De'Ball",
  "Defender",
  "Common",
  20,
  40,
  20,
  engineAbility
)
```
[View all Players here](https://github.com/jamieoneill/FootballCG/wiki/Players)

### Player Abilities
A Player Ability is a once per match ability the user can activate during their turn. A player may or may not have an ability assigned to them.
Player Abilities consists of the below properties:
```javascript
class PlayerAbility {
  constructor(name, description, ability, appliesTo) {
    this.name = name;
    this.description = description;
    this.ability = ability;
    this.appliesTo = appliesTo;
  }
}
```
* Name - Name of the ability.
* Description - Description of what the ability does. 
* Ability - In match effect of the ability.  
* Applies To - Who this ability affects.

#### Example Player Ability
```javascript
engineAbility = new PlayerAbility(
  "Engine",
  "Move this player up to 3 spaces in any direction",
  { Move: 3 },
  "self"
)
```

[View all Player Abilities here](https://github.com/jamieoneill/FootballCG/wiki/Player-Abilities)

## Data
### User Data
User Data will be used to hold the user's players & cards permanently. While the draw, hand and discard arrays will be used during a match play to hold what pile each card is in and is reset at the start of every match.
```javascript
userData = {
  players: [],
  cards: [],
  draw: [],
  hand: [],
  discard: [],
};
```
*More data likely to be added to this section such as the overall number of points the team has, goals scored, passing rates, etc....

### Formation
Players will be set by the user to a set position on the pitch before the match. This formation will be set at the start of the match and after every goal & goalkick. 
Goalkeepers are added to the team but not considered to be in any position and only have affect on players shooting success rate.
```javascript
players: [
  { team: "player1", player: myPlayer5, position: "" },
  { team: "player1", player: myPlayer, position: "mid:0" },
  { team: "player1", player: myPlayer2, position: "top:1" },
  { team: "player1", player: myPlayer3, position: "bottom:1" },
  { team: "player1", player: myPlayer4, position: "mid:2" },
]
```
### Match Data
Data used during a match that is reset at the start of each match.

* gamePitch - The pitch data for the match. holds the location of players and the ball.
* playingAbility - Stores if a ability currently being played.
* abilityCount - Counter used when playing abilities to keep track of how many abilities are to be activated.
* playerScore - Number of goals scored by the player.
* cpuScore - Number of goals scored by the CPU.
* turnCounter - Counts the number of turns per match.
* matchTime - Stores the match time.
* statChanges - Stores if a stat changing card is active.


## The Match 
### The Pitch
The pitch is a 3 x 6 grid. Each cell is considered a position. A position can contain 1 user player, 1 enemy player & the ball. 
```javascript
const pitch = {
  top: { 0: [], 1: [], 2: [], 3: [], 4: [], 5: [] },
  mid: { 0: [], 1: [], 2: [], 3: [], 4: [], 5: [] },
  bottom: { 0: [], 1: [], 2: [], 3: [], 4: [], 5: [] },
};
```

![pitch image](https://github.com/jamieoneill/FootballCG/blob/main/documentation/images/pitch.png)

### Cell Properties
The cell the player is in will affect the ability of the card played. 
#### Examples
* If a user player attempts to shoot and an enemy player is in the same cell their chance for success is reduced.  
* If a player attempts to pass to a cell that has an enemy player there is a change that the ball could be intercepted.

### Turns
At the start of a turn the user will draw 3 cards. The user can choose to play any number of cards if they meet their playability condition is met or even no cards at all. They can also play their Player Ability if it has not been played yet.

Cards are discarded once played but if a card is not played it is retained in the players hand. The player can have a maximum number of 6 cards in their hand at a given time after that no new cards will be drawn.

## Prototype  
~~I am slowly trying to learn unity but until I get comfortable enough with it I can quickly write JavaScript code for demonstration purposes hence this is what I will mostly work on for now and port to unity at later stage.~~

This will be a HTML5 game.

 [View the prototype here](https://jamieoneill.github.io/FootballCG/)
*Only tested in Chrome Version 86.0.4240.183 (Official Build) (64-bit)

## To Be Decided / Ideas
* Match progress system - Cup knockout format (i.e. brackets) or traditional league.
* Obtaining cards/players - Transfer windows for players? cards rewarded after each match?
* Initial deck - Set deck to start or have players craft from available.
* Training - Allow a player to be upgraded once between matches.
* Random events - Between match's a player might become better/worse or a match. or a new card, etc... think Slay The Spire events meet Football Manager.
* Fitness - Players have a set fitness level. fitness decreases over a match lowering stats (carries between matches maybe).
* Subs - Allow a bench of 3 & only 2 subs per game. Brings more management aspects to game but makes little sense without fitness to worry about. 
* Injury's - Also tied to Fitness & subs.

## TO DO's
* More cards / players / abilities.
* CPU AI - Has to be done but this will probably take me forever to figure out.
* ~~Begin Unity development.~~
