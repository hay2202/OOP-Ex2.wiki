

This project is divided into two parts api and Game Client.

## The api

It contains all the departments that build our graph

* [Edge](https://github.com/hay2202/OOP-Ex2/wiki/Edge) - Responsible for the edge of a graph.
* [Node](https://github.com/hay2202/OOP-Ex2/wiki/Node) - Responsible for the vertices of a graph.
* [GeoLocation](https://github.com/hay2202/OOP-Ex2/wiki/GeoLocation) - This represents a geo location  of pokemon and agent.
* [DWGraph_DS](https://github.com/hay2202/OOP-Ex2/wiki/DWGraph_DS) - Responsible for all vertices and the edge of the graph it contains a number of operations like deleting and adding a vertex and edge, in addition it represents the structure of the graph.
* [DWGraph_Algo](https://github.com/hay2202/OOP-Ex2/wiki/DWGraph_Algo) - Responsible for executing algorithms on the graph like finding the shortest route loading and reading a graph from json and more.
* [Graph Json Deserializer](https://github.com/hay2202/OOP-Ex2/wiki/Graph-Json-Deserializer) - class is responsible for transferring the information from the json file to our graph. 
* [game_service](https://github.com/hay2202/OOP-Ex2/wiki/game_service) - This interface represents the main functionality of the game-server, allowing a User


## Game Client

Contains the game run file, game arena, Pokemon, and agents. In addition it contains the GUI of the game.

* [Ex2](https://github.com/hay2202/OOP-Ex2/wiki/Ex2) - Responsible for running the game and running the gui interface.
* [Arena](https://github.com/hay2202/OOP-Ex2/wiki/Arena) - This class represents a multi Agents Arena which move on a graph - grabs Pokemons and avoid the Zombies.
* [CL_Agent](https://github.com/hay2202/OOP-Ex2/wiki/CL_Agent) - This class is responsible for the agents in the game.
* [CL_Pokemon](https://github.com/hay2202/OOP-Ex2/wiki/CL_Pokemon) - This class is responsible for the pokemon in the game
* [MyFrame](https://github.com/hay2202/OOP-Ex2/wiki/MyFrame) - This class represents a GUI class to present a game on a graph .
* [MyPanel](https://github.com/hay2202/OOP-Ex2/wiki/MyPanel) - Responsible for drawing the graph and its participants.


