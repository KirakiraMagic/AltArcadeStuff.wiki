[Play Here](https://kirakiramagic.me/alt_pong/voting_pong.html)

## Features:
* Paddle That Resizes based on number of players
* Players Vote to move a paddle left or right
* Websocket Server that sends and receives voting data from multiple devices
* Enemy CPU Paddle

## Before game:
* First device to join becomes the playfield that has the game on it.
* Any subsequent devices that join become voting controllers.
* Game starts when all connected voting controllers indicate being ready.

<img width="200" alt="image" src="https://github.com/user-attachments/assets/6c27a433-89b1-4321-9526-3b488ec29f39">
<img width="200" alt="image" src="https://github.com/user-attachments/assets/63d82848-5df3-4531-9f75-dffcbaac11c8">


## During the game:

[Video](https://photos.app.goo.gl/NFgRJK2WdAVzn3WM7)(sorry it's upside down I'm trying to fix it)

<img width="455" alt="image" src="https://github.com/user-attachments/assets/7c6532a0-bbfa-42b4-8eae-5783e1015d96">

On game start, the paddle width is determined by the field width divided by the number of players. The max width is 1/2 the screen width and the minimum width is about 7x the field width.

If it is the first point of the game, the ball is served towards the enemy. The ball will bounce off paddles and the wall until a point is scored. Whenever the ball bounces off a wall or paddle and plays a sound.

If the ball passes behind a paddle into the goal zone, a point is awarded to the side that scored (the side opposing the side where the goal was). After this the ball will respawn and a new point will start. At the beginning of a point, the ball will be served to the player who lost the point before. 

## Voting:
<img width="200" alt="image" src="https://github.com/user-attachments/assets/e41342e3-8f5a-423a-bdac-0d34ec76ae8c">

Each player is presented with a screen on their device that gives them the options left and right. They can vote to move the paddle left or right by a distance equal to the width of the paddle. After voting they will be unable to vote again until voting reopens. Voting reopens whenever the ball bounces off of the player team's paddle or at the start of a point (after the ball respawns).

$$ Winning:
To win, one side must have over 11 points and have a lead of at least 2 points over the other side. If this condition is reached the game ends.


## Web Socket:

[Server Code](https://github.com/KirakiraMagic/AltArcadeStuff/blob/main/pongaltarcade/ws.py)

[Godot Code to Interface with Websocket](https://github.com/KirakiraMagic/AltArcadeStuff/blob/main/pongaltarcade/global.gd)

To get a security token for the server (which is required as Godot projects exported to html5 require secure connections) I used letencrypt.org and Certify Certificate Manager.
