# CL_Pokemon

This class is responsible for the pokemon in the game

**----------->Terminology of class**

- edge_data _edge= The edge on which the Pokemon is located

- double _value= the value of pokemon 

- int _type = the type of pokemon

- Point3D _pos = the location of pokemon

- int tagged = Responsible for mark Pokemon

**#---------------->Realizations<------------------------#**

//constructor of class

public CL_Pokemon(Point3D p, int t, double v, edge_data e) 

**------------>Methods<--------------------**

------------------------------

1)     public String toString()
------------------------------

2)      public edge_data get_edge()

        // get the edge of pokemon
------------------------------
3)      public void set_edge(edge_data _edge)
    
        // set the edge of pokemon
------------------------------
4)      public Point3D getLocation()

        // get location of pokemon 
------------------------------
5)     public int getType()
 
        // get type of pokemon 
------------------------------
6)      public double getValue()

        // get value of pokemon 
------------------------------
7)     public int getTagged()

        // get tag of pokemon 
------------------------------
8)      public void setTagged(int tagged)

        // set tag of pokemon 
------------------------------
