# (class)DWGraph_DS

------------>**Terminology of class**

- int Mc - Responsible for the number of actions performed on the changes in the graph
- int numOfEdges - Count the edge in the graph

- int numOfNodes - Count the node in the graph

- HashMap<Integer, node_data> Nodes - Contains all vertices in the graph

- HashMap<Integer, HashMap<Integer, edge_data>> Edges- Contains all edge in the graph

- HashMap<Integer, HashMap<Integer, Double>> destToSrc - a map of incoming edges to the node .

#--------------------------->**Realizations**<--------------------------------# 
    
   //constructor of class, Initialize the parameters.
   public DWGraph_DS() 


{-------------------**Realizations of Interfaces**--------------------} 

1.      @Override
        public node_data getNode(int key)  
 
         // returns the api.node_data by the node_id,
           * @param key - the node_id
           * @return the api.node_data by the node_id, null if none.

---------------
2.         @Override
        public edge_data getEdge(int src, int dest)
        
        //   * returns the data of the edge (src,dest), null if none.

---------------
3.      
        @Override
        public void addNode(node_data n)

        //adds a new node to the graph with the given api.node_data.

---------------
4.        @Override
        public void connect(int src, int dest, double w)
        
        // Connects an edge with weight w between node src to node dest.
            @param src  - the source of the edge.
            @param dest - the destination of the edge.
            @param w    - positive weight representing the cost (aka time, price, etc) between src-->dest.

---------------
5.      @Override
        public Collection<node_data> getV()

        //* This method returns a pointer (shallow copy) for the
          * collection representing all the nodes in the graph.
          * @return Collection<api.node_data>

---------------
6.           @Override
            public Collection<edge_data> getE(int node_id)
            
            // This method returns a pointer (shallow copy) for the
            * collection representing all the edges getting out of
            * the given node (all the edges starting (source) at the given node).
            * @param node_id
            * @return Collection<api.edge_data>
    
---------------
7.   	 @Override
        public node_data removeNode(int key)
        
        // Deletes the node (with the given ID) from the graph -
        * and removes all edges which starts or ends at this node.
        * This method should run in O(k), V.degree=k, as all the edges should be removed.
        * @param key
        * @return the data of the removed node (null if none).
        
        
---------------
8.         @Override
            public edge_data removeEdge(int src, int dest)
 
            //     * Deletes the edge from the graph,
            * @param src
            * @param dest
            * @return the data of the removed edge (null if none).
            
            
---------------
9.         @Override
            public int nodeSize()  
            
            //  Returns the number of vertices (nodes) in the graph.
            * @return

---------------
10.        @Override
            public int edgeSize() 
            
            //Returns the number of edges (assume directional graph).
            * @return

---------------
11.      @Override
            public int getMC()
            
            // Returns the Mode Count - for testing changes in the graph.
            * @return

---------------
12.       @Override
            public boolean equals(Object o)
            
            //this method if the given Object is equals to this raph.
            * @param o- checking if it's equals graph
            * @return true or false

---------------
13.        @Override
            public String toString() 
            
            //Printing method

---------------
