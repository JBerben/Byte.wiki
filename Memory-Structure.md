# Memory Structure

**A basic overview**

In Casio calculators, memory is pretty unorganized to say the least. You can't give variables names, and you're limited to using 28 symbols as variables. This creates a problem for larger games such as Byte which need hundreds of variables to store information on weapons, armour, skills, enemies, roomdata etc. To get around this. Byte uses "Lists" and "Matrices" to store its data. A list is the equivalent to an array in a normal programming language, whilst a matrix acts like a 2D array.

# Lists

![Data in a list](http://i1160.photobucket.com/albums/q489/JTez/0e034a1af2a85d2cd0ab6fc3407c374e_zpsyewsstr6.png)

This is an example of a list filled with numbers. Let's say List1 is used to store data for an inventory. At the moment, we currently have the id's of the items within the inventory (these are the numbers within the list), but no amount. This can be solved by adding a second list and reading the two side by side.

![Data in a list #2](http://i1160.photobucket.com/albums/q489/JTez/566c68ea36f6db873cc31963f2ad68f7_zpsf9tdnbss.png)

So essentially, we are treating List1 as a storage area for item id's and List2 as a storage area for the amount of the item. So if we were to write the code:

`Locate 1,1,"Item:"`

`Locate 1,7,List 1[1]`

`Locate 1,2,"Amount:"`

`Locate 1,10,List2[1]`

We would see:

`Item:1`

`Amount:4`

There are far more efficient ways to store memory, such as using matrices or even compressing the amount and item Id into one slot of one list, but Byte only uses matrices and lists in order for me to maintain my own sanity.

To add a value to a list, the code required is:

`numerical value->List 1[slot number]`

# Matrices

![Matrix](http://www.stepbystep.com/wp-content/uploads/2013/05/Difference-between-Matrix-and-Determinant.gif)

This is a matrix. It's more than likely that if you're attending high school or college, you've come across one of these. For now, let's just forget about the mathematical properties of matrices and realize that they look identical to a 2D array. In Byte, that's exactly how they are used.

Byte has it's own random terrain/dungeon generator and noise function. Whilst generating the map for the specific floor, all objects can either be a solid wall, a chest or a set of stairs to the next room. Consider these three different objects "Tiles". Each one of these tiles has it's own value assigned to it. A solid wall has a value of 1, chests have 2 and stairs have the value 3. Whilst generating the placement of these tiles, the noise function writes in each of these values into a 21*7 matrix (the size of the calculator screen if using the locate function). This creates a sort of height map which can be quickly read and drawn. The code for generating and drawing this height map is found from line 199 to 263.




