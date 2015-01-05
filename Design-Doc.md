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

**Ammunition**
There are 5 types of ammunition that corresponds to the colours of the rooms in the game. Ammunition is gained by eating the food colour that pertains to that ammunition type. 

**Upgrading**
Between each play session the player can enter the shop to upgrade the qualities and stats of the base snake. This help the player get further and further in the game as it goes on. 


#The Rooms
**Shape**
A room is an area encompassed by a polygon of wall blocks. The shape will most likely be rectangular or square, but it is not limited to that. 

**Colour**
Each room will have a colour theme to it. This theme determines the type of ammunition the player must use to destroy the wall block. 

**Size**
Each room from the start onwards will become bigger and bigger encompassing the previous room. 

**Behaviour**
Besides the starting, innermost room, all rooms will gradually fill up with blocks that randomly fill up its area. Each room gets a higher and higher fill rate. All of these inside blocks are destroyable similar to the wall blocks. 

#The Food
In room breaker food is bigger part of the game than just growing the snake in size. It provides the snake with ammunition and experience. The ammunition food for each room will appear in the room that it belongs to so that you can break its walls. The experience food falls more often than ammunition and is used as currency to upgrade the snakes abilities in between play sessions. 
