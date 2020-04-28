## Shapes

```
var myRectangle = Game.addRectangle();
var myCircle = Game.addCircle();

myRectangle.width = 100;
myRectangle.height = 200;
myRectangle.backgroundColor = "brown";
```

## Text
```
var label = Game.addLabel();
label.text = "Hello World!";
label.fontSize = 15;
label.textColor = "red";
```

## Image
```
var marioImage = Game.addImage();
marioImage.source = "mario.png"
```

## Button
```
var rectangle = Game.addRectangle();
var moveRightButton = Game.addButton();

moveRightButton.click = function() {
    rectangle.left = rectangle.left + 5;
}
```

## Keyboard
https://keycode.info/
```
var circle = Game.addCircle();

function downArrowPress() {
    circle.top = circle.top + 10;
}

Game.keyDown(40, downArrowPress);
```

## Timer
```
var gameOverText = Game.addText();
gameOverText.text = "Game Over";
gameOverText.visible = false;

var timer = Game.addTimer();
timer.delay = 10000;
timer.repeat = false;
timer.tick = function() {
    gameOverText.visible = true;
}

timer.start();
```


# Element Properties 

The following properties are available to all game elements.

|Property|Description|Sample Values|
|--|--|--|
|left|Distance from the left side of the element to the left side of the screen in pixels.|100|
|right|Distance from right side of the element to the left side of the screen in pixels.|100|
|top| Distance from the top of the element to the top of the screen in pixels.|100|
|bottom|Distance from the bottom of the element to the top of the screen in pixels.|100|
|width|Width of the element in pixels|50|
|height|Height of the element in pixels|
|backgroundColor|Color of the background of the element.|"red"\|"#000000" |
|borderColor|Color of the element border|"red"\|"#000000"|
|rotation|Angle or rotation for the element in degrees.|90|
|visible|Determines if the element is visible on the screen.|true\|false|
|fontSize|The font size for text elements in pixels.|15|
|fontColor|The color of the text for text elements|"red"\|"#000000"|