**Table of Contents**
1. [Attack Cards](#attack-cards)
    1. [Push Up](#push-up)
    2. [Short Pass](#short-pass)
    3. [Shoot](#shoot)
    4. [Cross](#cross)
2. [Movement Cards](#movement-cards)
    1. [Lose Your Man](#Lose-your-man)
    2. [Tactician](#tactician)
3. [Manager Cards](#manager-cards)
    1. [Morale Boost](#morale-boost)

# Attack Cards
## Push Up
```javascript
PushUp = new Card(
  "Push Up",
  "Movement",
  "Common",
  "Move 1 player 1 position, Draw 1 card",
  { Move: 1, Draw: 1 },
  []
)
```
## Short Pass
```javascript
ShortPass = new Card(
  "Short pass",
  "Attack",
  "Common",
  "Pass the ball 1 space",
  { Pass: 1 },
  ["PlayerHasBall"]
)
```
## Shoot
```javascript
Shoot = new Card(
  "Shoot",
  "Attack",
  "Common",
  "Shoot, GoalChance for success",
  { Shoot: 1 },
  ["PlayerHasBall"]
)
```
## Cross
```javascript
Cross = new Card(
  "Cross",
  "Attack",
  "Common",
  "Cross 1 space, Will always pass accurately",
  { Cross: 1 },
  ["PlayerHasBall", "PlayerOnWing"]
)
```

# Movement Cards
## Lose Your Man
```javascript
LoseYourMan = new Card(
  "Lose your man",
  "Movement",
  "Common",
  "If marked move 1 space",
  { Move: 1 },
  ["Marked"]
)
```

# Manager Cards
## Tactician
```javascript
Tactician = new Card(
  "Tactician",
  "Manager",
  "Common",
  "Discard your hand, Draw 2 cards",
  { Discard: 100, Draw: 2 },
  []
)
```
## Morale Boost
```javascript
MoraleBoost = new Card(
  "Morale Boost",
  "Manager",
  "Common",
  "+10 passing this turn to all players",
  { StatChange: [{ passing: 10, type: "positive", duration: 1 }] },
  []
)
```