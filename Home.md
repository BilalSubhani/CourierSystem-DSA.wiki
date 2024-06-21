# Welcome to the CourierSystem-DSA wiki!

## Overview

The Courier System project utilizes C++ and various DSA concepts to manage courier operations efficiently. It includes a graph-based approach for city connections and implements customer management functionalities.

## File Structure

- **Source.cpp**: Main file containing the menu-driven interface and interaction with user inputs.
- **Customer.h**: Header file defining classes `address` and `CustomerDetails` for managing customer information.
- **Graph.h**: Header file defining the `graph` class with methods for managing city connections and implementing Dijkstra's algorithm.

## Implementation Details

### Source.cpp

- **Main Function**: Implements the main menu loop and integrates functionalities from `CustomerDetails` and `graph` classes.
- **Menu Options**:
  - Option 1: Prints the graph of cities and their connections.
  - Option 2: Collects sender and receiver details using `CustomerDetails` class.
  - Option 3: Displays stored sender and receiver details.
  - Option 4: Checks if a path exists between two cities using `dijkstras` method.
  - Option 5: Finds and prints the shortest path between two cities using `dijkstras` method.

### Customer.h

- **address Class**: Defines address-related attributes and methods.
- **CustomerDetails Class**: Manages customer information including name and address.

### Graph.h

- **graph Class**: Manages city connections using an adjacency list.
- **Methods**:
  - `addEdge`: Adds an edge between two cities with a specified distance.
  - `print`: Prints the adjacency list.
  - `dijkstras`: Implements Dijkstra's algorithm to find shortest paths.

## Output
- **Main Menu Options**:
  - Option 1: Print the graph of cities and their connections.
  - Option 2: Enter sender and receiver details.
  - Option 3: Print sender and receiver details.
  - Option 4: Check if a path exists between two cities.
  - Option 5: Find the shortest path between two cities.
  - Option 0: Exit the program.

### Option 1

![image](https://github.com/BilalSubhani/CourierSystem-DSA/assets/139504369/516f1085-424b-477e-abe7-e6766a673625)

### Option 2

![image](https://github.com/BilalSubhani/CourierSystem-DSA/assets/139504369/4d7815ea-e9aa-414f-9899-9e5f63ec17d7)

### Option 3

![image](https://github.com/BilalSubhani/CourierSystem-DSA/assets/139504369/60d7ae2d-4d9a-44f8-bc70-61cb8585cb34)

### Option 4

![image](https://github.com/BilalSubhani/CourierSystem-DSA/assets/139504369/3bcecbf9-b2c5-4955-97d4-bdef2644719d)

### Option 5

![image](https://github.com/BilalSubhani/CourierSystem-DSA/assets/139504369/83633d36-50d8-47f1-9335-57a9d57f9621)


## Future Enhancements

- Real-time tracking integration.
- Improved UI with graphical interface.
- Database integration for persistent data storage.

## References

- Set of Libraries used:
1. Unordered maps
2. Sets
3. Pairs
4. Strings
5. Queues 

---

This structure provides a clear overview of your Courier System project, its functionalities, implementation details, and potential future enhancements. Customize it further based on additional features or specifics of your project!
