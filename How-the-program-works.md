# A detailed explanation on how the program works.

When you start the game , a class myFrame will start which will show you the gui.
All the option will be seen in the menu bar as well as the main game map which is a 
satellite photo of ariel university.

When you load a file a new Game object will be created which will receive a String list of all the objects in the game.
The game will create a list for each object and add it to that list.
It will create a special list of corners that are not within a box. this list will be used later in the algorithm(AutoPlay).
after the game is loaded there are two options .

The first it to play it manually, myFrame will start a thread which will run as long as the game time is not over.
each 100ms it will update the players orientation and will call repaint which will paint the updated location
of all the moving objects. Each time the player clicks on the map , the point he clicked on will be used to find
the orientation from the player to that point.
the orientation  will update each time the player clicks on the map.

The second option it to run a simulation , where the game will play automatically.
myFrame will create a thread which will run as long as the game time is not over.
It will create a AutoPlay object which will receive the Game object and the Player object.
explanation on how AutoPlay works can be found here : https://github.com/AlexVaisman/EX4_OOP/wiki/The-algorithm.
Each time AutoPlay is called it will update the players orientation. Then the thread will call repaint and sleep for 100ms.

In both cases when the game is over we will create a new object EndGameStatistics.
which will receive the players statistics as well as the map id we played on.
This object will connect to the mysql server which hold all the information of all the people who played this game.
And it will find the best 3 scores on a given map as well as our position relative to the other players.
This object will print in the console a game over message , our score , our position, the top 3 best scores and the map id.
