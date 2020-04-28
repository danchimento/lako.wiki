### Moving with the arrow keys
```
let player = Game.addRectangle();
player.top = 100;
player.left = 100;
player.source = "player.png";
let playerSpeed = 10;
var playerVelocityX = 0;
var playerVelocityY = 0;

let movementTimer = Game.addTimer();
movementTimer.delay = 32;
movementTimer.repeat = true;
movementTimer.tick = function() {
   player.left += playerVelocityX;
   player.top += playerVelocityY;
}
movementTimer.start();

function leftArrowPress() {
    playerVelocityX = -playerSpeed;
}

function rightArrowPress() {
    playerVelocityX = playerSpeed;
}

function upArrowPress() {
    playerVelocityY = -playerSpeed;
}

function downArrowPress() {
    playerVelocityY = playerSpeed;
}

function leftArrowRelease() {
    playerVelocityX = 0;
}

function rightArrowRelease() {
    playerVelocityX = 0;
}

function upArrowRelease() {
    playerVelocityY= 0;
}

function downArrowRelease() {
    playerVelocityY = 0;
}

Game.keyDown(37, leftArrowPress);
Game.keyDown(38, upArrowPress);
Game.keyDown(39, rightArrowPress);
Game.keyDown(40, downArrowPress);

Game.keyUp(37, leftArrowRelease);
Game.keyUp(38, upArrowRelease);
Game.keyUp(39, rightArrowRelease);
Game.keyUp(40, downArrowRelease);
```

### Gravity
```
let player = Game.addRectangle();
player.left = 200;
player.top = 100;
player.backgroundColor = "red";

var ground = Game.addRectangle();
ground.left = 0;
ground.top = 600;
ground.width = 600;

var gravityAccelleration = 1;
var playerVelocityY = 0;
var terminalVeolicty = 30;

var gravityTimer = Game.addTimer();
gravityTimer.repeat = true;
gravityTimer.delay = 32;
gravityTimer.tick = function() {

    // Don't let the player fall faster than terminal velicoty
    if (playerVelocityY < terminalVeolicty) {
        playerVelocityY += gravityAccelleration;
    };
    
    // Move the player based on velocity
    player.top += playerVelocityY;

    // If the player has hit the ground, stop them from moving and reset their position
    if (player.top + player.height >= ground.top) {
        playerVelocityY = 0;
        player.top = ground.top - player.height;
    }
}
gravityTimer.start();

// Jump on space key
Game.keyDown(32, function() {
    playerVelocityY += -20;
});
```