# CI2025_lab3
I implemented a Bellman-Ford algorithm to compute the shortest path between two points given the problem, a nxn diagonal asymmetrical distance matrix where if there is an edge between two nodes we have a value and otherwis we have inf. 
Firstly we initialize a vector of size n with the distances between our starting point and other points where all the values are set to inf except for the start itself where we set 0.
We also initialize a vector of size n called prev where we take trace of the previous node.
Then we try to explore the possibilities.
We start a cycle having at most n-1 iterations and we set a boolean variable called updated to false, if a full iteration doesn't update the distance vector we early stop.
Then we iterate over all the couples of nodes (u,v):if we already know a finite distance to u and there is an edge from u to v we check whether going from the start to u and then to v gives a smaller distance than the one currently stored for v. If it does, we update the distance of v and we set prev[v] = u to remember that the best way to reach v is now through u.
After this we perform another pass over all edges to see if negative cycles are present: if we can improve the solution it means that they are present and we return None for the path and -inf for the cost since an optimum shortest path is not definied. 
If there are no negative cycles we can reconstruct the path from the prev vector going backwards from the target to the start. 
The function returns the path and the cost.
Then i implemented a function called all_path where we build an exact distance matrix between all points calling the function shortest path on every combination of nodes (s,d).
All test performed are perfomed over only one couple of nodes to reduce the compilation time since the function performed has O(n^3) cost and use it over all the combinations will bring the cost to O(n^5).
In this way the total time of execution to perform all tests is 2 hours or more.