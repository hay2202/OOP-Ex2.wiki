# (class)Arena

This class represents a multi Agents Arena which move on a graph - grabs Pokemons and avoid the Zombies.

**-------->Terminology of class**

-double EPS1 = 0.001, EPS2=EPS1*EPS1, EPS=EPS2 ==============>$$$

-directed_weighted_graph _gg = The graph we work with.

- List<CL_Agent> _agents = List all the agents in the game.

- ArrayList<CL_Pokemon> _pokemons = List all the pokemon in the game

- List<String> _info =

- Point3D MIN = new Point3D(0, 100,0) = 

-Point3D MAX = new Point3D(0, 100,0) =

-game_service game =Our game server.

**#---------->Realizations<---------------------#**

//constructor of class

public Arena(directed_weighted_graph gg , game_service game )  

**--------------->Methods<--------------------**

------------------------------

1)      public void setPokemons(ArrayList<CL_Pokemon> f)  

        // set pokemon in arena 

------------------------------

2)      public void setAgents(List<CL_Agent> f)

        // set pokemon in arena 
------------------------------
3)      public List<CL_Agent> getAgents()

        //Receiving all the agents
------------------------------
4)      public ArrayList<CL_Pokemon> getPokemons()

        //Receiving all the pokemon
------------------------------
5)      public directed_weighted_graph getGraph()

        //Receiving the graph
        
------------------------------
6)     public List<String> get_info()
        
------------------------------
7)     public game_service getGame()

        //Receiving the  game

------------------------------
8)      public static List<CL_Agent> getAgents(String aa, directed_weighted_graph gg)

        // Receiving agents from the server in the form of json and revenue for the game
------------------------------
9)      public static synchronized ArrayList<CL_Pokemon> json2Pokemons(String fs)

        // Receiving pokemon from the server in the form of json and revenue for the game
------------------------------
10)     public static void updateEdge(CL_Pokemon fr, directed_weighted_graph g)

        //Pokemon's edge update
------------------------------
11)     public  void refresh() 

        //Updating agents and Pokemon
------------------------------
12)     private void setAgentPos()

        //Enter the location of the agent

------------------------------
13)     private static class valueComp implements Comparator<CL_Pokemon>  {
        @Override
            public int compare(CL_Pokemon o1, CL_Pokemon o2) 
            }

        // inner class for using Comparator. this is for manage priority queue
        * compare the value of each pokemon.
------------------------------
==============>$$$
------------------------------
------------------------------
------------------------------
------------------------------
------------------------------
------------------------------