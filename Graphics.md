As you saw previously, you can draw images using the DrawPixel() code. But there are shortcuts to draw many shapes like circles, rectangles, lines and more.
Drawing Lines can be done by using gfx.DrawLine() function. You add the first point’s x and y coordinates and the second point’s x and y coordinates, then choose the character you want the line’s pixels to look like. For example, we type in this code inside the OnGameUpdate() Function:		`gfx.DrawLine(10, 24, 80, 30, 'X');`
This will draw a line from point (10, 24) and point (80, 30).

Every other shape requires coordinates and only this one which requires more than one coordinates. So, just give the proper values that the drawing function and it will draw what it’s supposed to draw on the screen based on the values given.

Drawing a Circle
There are two functions to draw a circle, one which draw a circle outline and the other draw a filled circle. Two of those require the same values and numbers, which are the x and y coordinates, the radius and how the ASCII pixels should look like. It should be easy to understand this once you messed around with the functions.
