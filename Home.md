Welcome to the IntelligentWareHouseSystem wiki!

In the following sections you can find descriptions about how to use our classes and methods.

# Model

## WarehouseModel

## State
State is class that implements the singelton pattern. In order to use the methods of State you must first get the Instance of State. You cannot call the constructor of State, since it is private. You can get the Instance via the method getInstance() or getInstance(HashMap<Integer, ArrayList<String>> warehouse).

### public static State getInstance()
Complains if you have not initialized a warehouse before. That must be done via getInstance(warehouse). Returns a state on which you can operate.

Example:
`State state = State.getInstance(warehouse);`

### public static State getInstance(HashMap<Integer, ArrayList<String>> warehouse)
Must be called at least one time before using getInstance(). Initializes the state, calls the private constructor and creates the one and only State Instance, if it does not exist yet. Do not use this method in order to set a new warehouse! You will get the State Instance with the old warehouse! Use updateWarehouse(warehouse) instead. 

### public void updateWarehouse(HashMap<Integer, ArrayList<String>> warehouse)
Can be used in order to update the Warehouse or setting a new one. You do not need to get the Instance of State again. You can just go on without any constrains after calling updateWarehouse(warehouse).

### public static int evaluate(int[] state)
Returns an int that expresses the value of the given state. The higher the returned value, the better is the state. The given state represents all used PSUs in this state in order to fulfill some order. The more often a PSU is used the more often it will occur in the state. When an element cannot be found, then this will be represented by a -1 in the state. The evaluate() returns -1 in this case, since a state which cannot fulfill the order is invalid. Consequently, a state that returns -1 should not be considered. Returns -2 for other problems.

Example: `int evaluationResult = state.evaluate(someState);`

### public ArrayList<int[]> createNeighbours(int[] currentState)
Returns an arraylist which contains all neighbours of the given state. The neighbours are again states on which you can operate. It searches the warehouse in the following way: moving constantly downwards, does not consider previous PSUs. All neighbours differ from the given currentState only in one position. This changed position expresses the next PSU in which the element of the ordered element (at this position) was found. -1 expresses that element could not be found after the current PSU.

Example:

currentState <- {5, 3, 16}

order <- ["itemA", "itemB, "itemC"]

That means that itemA was found in PSU 5, itemB in PSU 3 and itemC in PSU 16. This is the current State.

`ArrayList<int[]> neighbours = state.createNeighbours(currentState);`

In the ArrayList we could find the following neighbours:

n1 <- {6, 3, 16}

n2 <- {5, -1, 16}

n3 <- {5, 3, 27}

 
# View

# Controller

# Algorithms
