Navigating to the Main Scripting File:
To code your first game, you need to open “Consyl Engine.sln” and from the Solution Explorer, choose “GameCode.cs” which is the part where you put all of your code in for your game.

A Look Around Inside the File:
“GameCode.cs” contains the basics of what you need in making your games. It has two important sections, one where you put your variables and data, and the other is where your code gets executed.
The Section where your code is executed has three main parts, “OnGameStart”, “OnGameUpdate”, and “OnGameEnd”.
OnGameStart: Is a place where the code you inserted gets executed when the game starts.
OnGameUpdate: Is a place where the code you inserted gets executed repeatedly only when the game is running.
OnGameEnd: Is a place where the code you inserted there gets executed when the game closes through code.

An ASCII Pixel
When you press “F5” key you’ll start to load the game, and it’ll open a window on-screen with nothing but a black screen in it. We’ll start from the very basic level of drawing an image on screen by drawing a single “ASCII” pixel. “ASCII” is a format of displaying letters/symbols on a computer, but in Consyl Engine we don’t have true pixels, but we do have something named an “ASCII Pixel” which is a pixel made of an ASCII Symbol, which is not a real pixel but will resemble one. 

Drawing an ASCII Pixel on screen
To Draw an ASCII Pixel, you’ll need to write down in between the curly brackets below “OnGameUpdate” function “gfx.DrawPixel();”. Right now, it will not draw anything, and it will display an error, because you need to tell it where on the screen you want the pixel to appear and how it looks like. For example, you want your pixel to be placed at a coordinate of x = 1 and y = 5 and the ASCII pixel you want to draw looks like this “O”. So, you want instead to type “gfx.DrawPixel(1, 5, ‘O’);”, and when you run your code. You can add more pixels by creating a new line with the same code with different coordinates and ASCII symbol. (Make sure when running your game, you maximize your window to show your result properly)

How to Add Player Input?
You need to type in, inside the OnGameUpdate function an if statement, which is used to check for bools and functions. To make an if statement, you need to type “if()” and open and close curly brackets like this:
_If ()_
_{_
	_// Code here_
_}_

Right now, there is no logic. So, you need to add between the parenthesis next to “if” your logic, if the logic is true, then execute the code between the curly brackets. So, we do this:
`if (Keyboard.IsKeyPressed(Key.A))`
`{`
	`// Code here`
`}`
This will check if you have pressed the A key. if you did the code will execute. If you add the DrawPixel() code from before inside the curly brackets, this will result when you run it to make the pixel only appear when you press A. Note that you can change Key.A to any key on the keyboard, like Key.B, Key.Shift, etc.
