`**Details of the department**`

Responsible for the vertices of a graph

`----------------------->**Terminology of class**`

- int id =  Identify the vertex we want to get.
- int tag = Saves the length of the route from the starting point to the same vertex.
- string info =

-double weight = save the weight of the vertex.

-geo_location pos =save the position of the vertex

`#--------------------------->**Realizations**<--------------------------------#`
 
 //Initializes the values of the class
 
--->constructor---> public Node(int key) 

--->constructor---> public Node(node_data n )

--->constructor---> public Node(int key, int tag, double weight)


`-------------------** Realizations of Interfaces **--------------------`

1.     @Override
        public int getKey()   
       
        // Returns the key (id) associated with this node.
---------------
2.      @Override
        public geo_location getLocation()
        
        //* Returns the location of this node, if
        * none return null.
---------------
3.            @Override
            public void setLocation(geo_location p)

           // * Allows changing this node's location.
            * @param p - new new location  (position) of this node.

---------------
4.       @Override
        public double getWeight() 
        / / Returns the weight associated with this node.

---------------

5.       @Override
            public void setWeight(double w) 
            // Allows changing this node's weight.
            // @param w - the new weight
 --------------- 
6. 
        @Override
        public String getInfo()
            // Returns the remark (meta data) associated with this node.
        @return
 ---------------
7.      @Override
        public void setInfo(String s) 
        // Allows changing the remark (meta data) associated with this node.
 
 ---------------
8.      @Override
        public int getTag()
        //Temporal data (aka color: e, g, white, gray, black)
         which can be used be algorithms
 
 ---------------
9.       @Override
        public void setTag(int t)
        // * Allows setting the "tag" value for temporal marking an node - common
        * practice for marking by algorithms.
        * @param t - the new value of the tag
 --------------- 
10.      @Override
            public String toString() 
            // Responsible for printing the ID of the node
 ------------------------------