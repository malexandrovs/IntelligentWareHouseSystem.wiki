Welcome to the IntelligentWareHouseSystem wiki!

In the following sections you can find descriptions about how to use our classes and methods.

# Model

## WarehouseModel

## StateHandler
StateHandler is class that implements the singelton pattern. In order to use the methods of State you must first get the Instance of State. You cannot call the constructor of State, since it is private. You can get the Instance via the method getInstance() or getInstance(HashMap<String, ArrayList<Integer>> warehouse).

### public static StateHandler getInstance()
Complains if you have not initialized a warehouse before. That must be done via getInstance(warehouse). Returns a state on which you can operate.

**Example:**

`StateHandler stateMethods = StateHandler.getInstance(warehouse);`

### public static StateHandler getInstance(HashMap<String, ArrayList<SInteger>> warehouse)
Must be called at least one time before using getInstance(). Initializes the StateHandler. Use updateWarehouse when you want to change the warehouse.

The warehouse must consist of a HashMap with String as keys (Item) and an ArrayList<Integer> as values (PSUs containing the item). Do not use empty Strings. Strings must be unique identifiers for the items. Do not skip indices of the ArrayList. Start with index 0.

### public void updateWarehouse(HashMap<Integer, ArrayList<String>> warehouse)
Can be used in order to update the Warehouse or setting a new one. See getInstance(warehouse) for understanding how the warehouse must look like.

### public static int evaluate(int[] state)
Returns an int that expresses the value of the given state. The higher the returned value, the better is the state. The given state represents all used PSUs in this state in order to fulfill some order. The more often a PSU is used the more often it will occur in the state. When an element cannot be found, then this will be represented by a -1 in the state. The evaluate() returns -1 in this case, since a state which cannot fulfill the order is invalid. Consequently, a state that returns -1 should not be considered. Returns -2 for other problems.

**Example:** 

`int[] someState = {1, 2, 3, 4};`

`int evaluationResult = stateMethods.evaluate(someState);`

### public ArrayList<int[]> createNeighbours(int[] currentState, boolean stopAtEndOfWarehouse)
Returns an arraylist which contains all neighbour states of the given state.
All neighbours differ from the given currentState only in one position. This changed position expresses the next PSU in which the element of the ordered element was found. -1 expresses that element could not be found after the current PSU. 
If `stopAtEndOfWarehouse == true` there will be no neighbours found when reaching the end of the PSU ArrayList.
If `stopAtEndOfWarehouse == false` the neighbour search restarts at the beginning of the PSU ArrayList. (Might be important if states were generated via generateRandomState()). 


**Example:**

`int[] currentState = {5, 3, 16};`

`String[] order = {"itemA", "itemB, "itemC"};`

That means that itemA was found in PSU 5, itemB in PSU 3 and itemC in PSU 16. This is the current State.

`ArrayList<int[]> neighbours = stateMethods.createNeighbours(currentState, true);`

In the ArrayList we could find the following neighbours:

n1 <- {6, 3, 16}

n2 <- {5, -1, 16}

n3 <- {5, 3, 27}

### public int[] createInitialState()
Returns a combination of PSUs wherer the ordered items were **first** found. We start the search at the first PSU and go always downwards. If the item cannot be found in any PSU, this will be declared with a -1. Before using createInitialState() an order must be set.

**Example:**

`String[] order = new String[]{"itemA", "itemB", "itemC"};`

`stateMethods.setOrder(order);`

`int[] initialState = state.createInitialState();`

The variable initialState could be {5, -1, 16}. That means that itemA was firstly found in PSU 5 (or line 5), itemB was not found at all and itemC was firstly found in PSU 16. Attention, this would not be a valid state, since it hold at least one -1.

### public int[] createRandomState()
Same procedure as in createInitialState(). The only difference is that the found PSUs are random and not the PSUs which where first found. An order must be set before using the method.

### public void setOrder(String[] newOrder)
A method for changing the order. Consider that changed orders mean different states and results.

### public String[] getOrder()
A method in order to check which order is currently set and worked on.

### public int optimum()
Returns the maximum value a state can reach via the evaluate() function. A search algorithm might want to terminate its search if it has reached the optimum. When calling this function an order must have been set before (via setOrder or generateInitialState).

### public boolean stateValid(int[] state)
Returns false if given state is not valid (contains at least one -1). Returns true if given state is valid.

###public int numOfUsedPSUs(int[] state)
Returns the number of used PSUs of a given state. Does not work if state is not valid.


# View

# Controller

# Algorithms
