# Creating your first game

1. Create a new folder for your project with 2 files:
   - index.html
   - game.js
2. Download the Lako github repository from https://github.com/danchimento/lako
[[https://i.imgur.com/B4P9VBD.png | width=500px]]
3. Copy the lako.bundle.js file from the build folder of the repository into your project folder. 
[[https://i.imgur.com/IDLMLU8.png|width=500px]]
4. Edit the index.html file and add the following HTML code
```
<!DOCTYPE html>
<html>
    <head>
        <title>Your Game Title</title>
    </head>
    <body>
        <script src="lako.bundle.js"></script>
        <script src="game.js"></script>
    </body>
</html>
```
5. You're ready to start making your game! Open the game.js file and add the following line:
```
var box1 = Game.addRectangle();
```
6. Double click the index.html file to open it in a browser and watch your game run!
[[https://i.imgur.com/xYNtcaa.png|width=500px]]
7. Add the following lines and then refresh the browser window to see the changes:
```
box1.backgroundColor = "red";
box1.width = 300;
box1.top = 100;
```
[[https://i.imgur.com/UyYGFct.png|width=500px]]