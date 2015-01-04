# Design Doc
##Overview
Room Breaker is based on the brick phone classic, snake. You still play as a growing chain of blocks that move around the screen, losing the game if the head touches its body or a wall. The twist in Room Breaker is that the player now has the ability to "break" through the walls and get sound of the original room. 
##Gameplay
#The Snake
**Anatomy**
Head
* Controlled by the player. Moves forward one block position at a noticeably low rate. 
Body
* Follows the _head_. Grows in length by one block each time the _head_ goes over a _food_ item.

#The Rooms
A room is an area encompassed by a polygon of wall blocks. The shape will most likely be rectangular or square, but it is not limited to that. 

Each room will have a colour theme to it. This theme determines the type of ammunition the player must use to destroy the wall block. 





#The 