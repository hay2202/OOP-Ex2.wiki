` #---------->**(class)Edge**<-----------------------#`

 Responsible for the vertices of a graph
 
---------------->**Terminology of class**
 
*  -int src = Contains the starting point of the edge
 
* -int dest = Contains the end point of the edge
 
* -int tag =temporal marking an edge

* -double w = Contains the weight  of the edge
 
* -string info  = 
 
 
` #--------------->`**Realizations**`<--------------------------#`
 
 --->constructor--->  public Edge (int src, int dest, double weight)
 
`------------------ **Realizations of  Interfaces** -------------------`
 
 
1.         @Override
            public int getSrc() 

        //The id of the source node of this edge.
        
 --------------- 

2.      @Override
        public int getDest()
        
        //The id of the destination node of this edge
        
--------------- 
3)      @Override
        public double getWeight() 
        
        //@return the weight of this edge (positive value).

--------------- 
4.      @Override
       public String getInfo()
        
        //Returns the remark (meta data) associated with this edge.

--------------- 
5.      @Override
        public void setInfo(String s) 
        
        //Allows changing the remark (meta data) associated with this edge.

--------------- 
6.      @Override
        public int getTag() 

        //Temporal data (aka color: e,g, white, gray, black)
        * which can be used be algorithms

--------------- 
7.      @Override
        public void setTag(int t)
        
        //This method allows setting the "tag" value for temporal marking an edge - common
        * practice for marking by algorithms.
        * @param t - the new value of the tag

--------------- 
8.      @Override
        public String toString()
        
        //Printing method

------------------------------