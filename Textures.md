Textures are essential to make better looking games and it saves the time of drawing every ASCII pixel one-by-one through placing gfx.DrawPixel(). But that’s not what you’re going to do. So, textures are basically the images that gets loaded and placed in your game’s window.

How to draw a texture?
First you need to create a special class variable, this variable will need the image file name with its format for example “guy.png”. To import an image, go to the folder where the exe of your game is stored and paste your image there. 

Since my texture is 64x64 in resolution I will place the texture at coordinates of (0, 0). To Draw the image, you need to code inside OnGameUpdate() this code:
guyImage.DrawImage(0, 0);

Keep in note that textures currently don’t fully support transparency, but it will make the color black the same color as the background. Also, Consyl Engine currently supports the following file formats: BMP, GIF, EXIF, JPG, PNG, and TIFF.