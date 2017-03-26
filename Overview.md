# Welcome to the game-library wiki!

game-library is a canvas library that saves you time starting up a new game project. Just add the file to your project and instantiate the game object with `new Game()`.

## Game
The `Game` has many properties and functions.

### Game.canvas
This exposes access to the canvas element where you can change the size using `Game.canvas.width` or `Game.canvas.height`. Also the color of the canvas can be changed with `Game.canvas.style.backgroundColor`. You can set it equal to an rgb or hex color. 

### Game.context
This exposes the 2d context object of the canvas. 

### Game.fps
This exposes the frames per second being rendered to the canvas. This updates every second. 

