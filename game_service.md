### (interface)game_service

This interface represents the main functionality of the game-server, allowing a User

---------------------------->Terminology of class

no


#--------------------------->Realizations<--------------------------------#

no

{-------------------Interfaces--------------------}

------------------------------

1)        public String getGraph()

            //Returns a JSON representation of graph as a JSON String.

------------------------------

2)      default directed_weighted_graph getJava_Graph_Not_to_be_used()

        //Returns an interface to the graph (should NOT be used) for final version - for testing only.

------------------------------
3)      public String getPokemons()

        //Returns a JSON string, representing all Pokemons (fixed bonus coin).
        
------------------------------
4)       public String getAgents()

        //Returns a JSON string, representing all the Agents.
------------------------------
5)      public boolean addAgent(int start_node)

        // * This method allows the user to add & locate the agents,
        * all should be located in order to start a game.   
        * 
        * @param start_node - the vertex in the graph from which the agent will start.
        * @return
        
------------------------------
6)      public long startGame()

        // Start a new game
        * @return the time (new Date().getTime()) if a new game was started, else -1.
        
------------------------------
7)      public boolean isRunning()

        //  Returns the current status of the game (true: is running, false: NOT running).
        * @return

------------------------------
8)      public long stopGame()

        //Stops the game, after this method the isRunning() will return false
        * @return
------------------------------
9)      public long chooseNextEdge(int id, int next_node)

        //This method is the main logical functionality, allows the client algorithm
        * to direct each agent to the "next" edge.
        * @param id - the agent id, as received from the the JSON String
        * @param next_node - the next edge defined as (src,next_node)
        * @return the time the action was performed (-1 if not performed).


------------------------------
10)     public long timeToEnd()

        //  return the number of mili-seconds till the game is over
------------------------------
11)     public String move()

        //moves all the agents along each edge,
        * if the agent is on the node
        * (nothing is done - requires to chooseNextEdge(int id, int next_node)
        * @return a JSON like String - representing status of all the agents.
------------------------------
12)     public boolean login(long id)

        // Performs a login - so the results of the game will be stored in the data-base after the game,
        * requires Internet connection. The following data is stored: id, level, number of moves, grade & time.
        * @param id
        * @return: true iff the user was successfully logged-in to the server.

------------------------------