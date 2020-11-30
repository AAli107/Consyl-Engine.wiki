So far, you’ve been programming all in a single file, the “GameCode.cs” file. But now, you’ll be modifying some values inside the Engine’s code, and learn more on how to make your games better.

Inside the Engine’s code
Open “Engine.cs”, then you’ll see only 63 lines of code, most of them you would ignore and not mess with, unless if you know what you’re doing. There is a section inside the Engine script file which stores a lot of important variables.

Here is a list of all the variables and what they do:
1. gameTitle: Allows the modification of the Game’s title.
2. gameRunning: Can be set to false in “GameCode.cs” to close the game.
3. drawASCIIRender: Enables and Disables the ASCII graphics. (If you don’t want to use it)
4. resolution: Drawing Resolution for the ASCII Graphics.
5. framerate: The maximum framerate the game can run at.
6. BgColor: The Background Color of the game. (can only be set through code)
7. FgColor: The Color of the texts and characters. (can only be set through code)

These variables can be used to make your games better and most can be controlled in “GameCode.cs” by typing for example,    Engine.gameRunning = false;
