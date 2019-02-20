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



# View

# Controller

# Algorithms
