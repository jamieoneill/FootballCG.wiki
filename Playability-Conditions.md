```javascript
/* Playablity functions */
function checkCardIsPlayable(check) {
  var ballPos = getBallPosition();

  switch (check) {
    case "PlayerHasBall":
      // prettier-ignore
      if (gamePitch[ballPos.row][ballPos.col].some(player => player.team === 'player1')) {
        return { status: true };
      } else {
          return {
            status: false,
            reason: "You do not have possession of the ball",
          };
      }
      break;
    case "PlayerNotHaveBall":
      // prettier-ignore
      if (gamePitch[ballPos.row][ballPos.col].some(player => player.team != 'player1')) {
        return { status: true };
      } else {
          return {
            status: false,
            reason: "You cannot play this card while you have possession of the ball",
          };
      }
      break;
    case "PlayerOnWing":
      // prettier-ignore
      if (ballPos.row == 'top' || ballPos.row == 'bottom') {
        return { status: true };
      } else {
          return {
            status: false,
            reason: "The ball is not on the wing",
          };
      }
      break;
    case "Marked":
      var playerPos = getPlayerPositions();
      var marked = false;

      playerPos.forEach((position) => {
        // prettier-ignore
        if(gamePitch[position.row][position.col].find((player) => player.team == "cpu")){
        marked = true;
        }
      });

      if (marked) {
        return { status: true };
      } else {
        return {
          status: false,
          reason: "No players are being marked.",
        };
      }

      break;
    default:
      return { status: true };
  }
}
```