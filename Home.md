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

## Future Enhancements

- Real-time tracking integration.
- Improved UI with graphical interface.
- Database integration for persistent data storage.

## References

- Set of Libraries used:
1. Unordered maps
2. Sets
3. Pairs
4. Stacks
5. Queues 

---

This structure provides a clear overview of your Courier System project, its functionalities, implementation details, and potential future enhancements. Customize it further based on additional features or specifics of your project!
