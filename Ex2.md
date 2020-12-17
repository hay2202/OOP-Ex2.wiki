# Ex2
Responsible for the lecture of the game

### --------->Terminology of class

    * MyFrame _win = A variable that contains the graphical interface.
    * Arena _ar = arena of the game .
    * long playerID = the id of player.
    * int  num_level = level of the game .
    * dw_graph_algorithms gAlgo = Graph for performing algorithms.
    * LinkedList<Integer>[] passed = Contains the Pokemon that the agents are targeting

### #------------>Realizations<------------------#

         //constructor of class: no



1)      public static void main(String[] a)

        //Running our game

{-------------------Methods--------------------}


------------------------------

2)           @Override
              public void run() 

         //Realization of the run from Runnable, responsible for the entire course of the game.
------------------------------
3)      private static void moveAgents(game_service game, directed_weighted_graph gg)

        // Moves each of the agents along the edge,
           in case the agent is on a node the next destination (next edge) is chosen by algorithm.
------------------------------
4)      private static int nextNode(directed_weighted_graph g, CL_Agent ag)
     
        // algorithm to choose the next node of each agent
           @return node_id of the next destination.
------------------------------
5)      private void init(game_service game, directed_weighted_graph gg)

       // initializes Arena and Frame.
------------------------------
6)      private static void login()

       // login to the game. get ID and LEVEL from the user.
------------------------------
7)     private static void writeGraph(String s)

       //writing the JSON String into a file
------------------------------
8)     private static CL_Pokemon nearestPokemon( CL_Agent ag)

       //this algorithm find the nearest pokemon with the given agent by using DWGraph_Algo function.
------------------------------

9)     public boolean isStuck( int key)

       ////this function check if there is agent stuck on edge if so changing dt
------------------------------