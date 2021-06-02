# Among US in C with ZMQ

## General explanation

Everyone knows the game "Among us". This is a version written in C code but very basic.
The server expects 10 clients/players to sent their name in order to connect to the server before the game starts. When the game has started, the server takes 2 random players and chooses them as imposter, the rest of the players are crewmembers. The purpose of these imposters is to kill the crewmates. Every round it becomes "night" and the imposters can kill 1 person by voting them out. When it becomes daytime again, the killed player is identified and kicked. The crewmembers have to guess who the imposter is by guessing which one it is and vote them out. The person with the most votes is kicked from the server. Ultimately, the goals is for the crewmates to win the game by voting out the imposters.

The win conditions are the following:
1. The crewmembers can only win if the 2 imposters are voted out.
2. if 1 imposter and 1 crewmember is left, the imposters win.
3. if there are 2 imposters and 2 crewmembers, the imposters win as well.

## Message Pattern

![](https://github.com/osmanseker/Network-Programming/blob/main/MP%20schema.png)

The message pattern works with a subscribe and publish pattern. The commands go from the service through a broker to the clients. 
you connect with the broker ,aka benternet, using following commands:

void *context = zmq_ctx_new();
void *publisher = zmq_socket(context, ZMQ_PUSH);
void *subscriber = zmq_socket (context, ZMQ_SUB);

int rp = zmq_connect(publisher, "tcp://benternet.pxl-ea-ict.be:24041"); 
int rs = zmq_connect( subscriber, "tcp://benternet.pxl-ea-ict.be:24042" );

#### Filters/commands for communication
The commands are the following:
1. AmongUs>join?>

In this command all the players will send their name to the service and join the game.

#### Example
The client sends his name with AmongUs>player!>Osman and the service receives it.

2. AmongUs>vote?>

In this command all the players will send their vote to the service and kick someone out.

#### Example

The client sends his vote with AmongUs>player!>2 and the service receives it.

3. AmongUs>again?>

In this command the service askes the player if he wants to play again and the client is subscribed to it.
