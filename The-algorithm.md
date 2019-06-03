The algorithm must eat all the fruits and avoid hitting the walls, and it must decide for each map where to 
place the player.

# The decision where to place the player:

The algorithm has to find the fruit with the most visible fruits around it in a certain radius.
*First we need to create a way for the fruits to tell if the can see each other.
For that we created a class called segment which is a line between two points.
Each obstacle on the map , seen as a black wall , we will call it here a box.
A box has 4 walls , so for each box we created 4 segments , each segment represents a wall.
We created a function called CheckIfNotBlocked , what it does is , it receives a segment
from one fruit to another and it checks for all the boxes in the game if one of the walls are blocking
this path.
if not then we know that the fruit we are checking can see the other fruit.

after we checked for each fruit how many fruits it can see , we now know the fruit with the most visible neighbors.
before placing the player we check if there is a pacman in a certain radius from that fruit.
if there is one we start the game on top of him.

# The decision what fruit to eat next:

After we started in a certain location now we need to decide what fruit or pacman we should eat next.
Basically what we checking is the shortest distance to the visible fruit, as well as the not visible fruit
and if we have a pacman in a certain radius from us , we will eat him.
Finding the distance to the visible pacman or fruit is not a problem.
first we check if we can see him using the same method as written above.
if we can see him we find the distance between two points in a 2d plain.

But if we cant see the fruit we must find the shortest distance to it while avoiding the boxes.
To find the path to the nearest not visible fruit and the distance to it we used the dijkstra algorithm.
To make it work with our game we had to create a list of all the box corners which are not within a box.
We called this object , corner.
A corner will be created and added to a list of corners only when its not within a box.
A corner has two lists of its own, one is a list of other corners it can see.
And the other is a list of the fruits it can see.
each corner has a unique id as well.

Now when we have each visible corner listed , and each corner "knows" what it sees , we can use the dijkstra algorithm.
Explanation on how this algorithm works can be found here : https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm .
The algorithm will return me a path , which is an object with distance to the target fruit, and a list of corners
we have to take to get there.

Now we just compare the three distances we have, one to the nearest visible fruit, one to the nearest not visible fruit
and one to the nearest visible pacman(if he is in a certain range as well).
The algorithm takes the choose the shortest distance, and that will be the fruit or pacman the player eats next.

# Short explanation on how this algorithm is used in the game.

When you start the autoplay a thread will be created that calls the algorithm (called in our program autoPlay)
which will call the algorithm , the algorithm  will update the players orientation , and the thread
will call repaint (which will paint the updated game) and then sleep for 100ms.
The thread will do this until the game time runs out.


