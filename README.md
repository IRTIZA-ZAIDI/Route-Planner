# Route Planner Application

This Java-based Route Planner application allows users to plan and visualize the shortest path between locations using graph-based algorithms. The application leverages Swing components for the graphical user interface (GUI) and implements route planning algorithms to find optimal paths.

## Features

- **Graph-based Navigation**: Use algorithms to find the shortest path between points on a map.
- **Interactive UI**: Graphical interface built with Java Swing for adding vertices, edges, and visualizing the route.
- **Edge and Vertex Management**: Add and remove edges and vertices to modify the map structure.
- **Shortest Path Calculation**: Compute and display the shortest path between specified locations.

## Project Structure

### **src/**
Contains the main source code files:
- **swingcomponents/**: Custom Java Swing components used in the GUI (e.g., `Board.java`, `PortionListener.java`).
- **window/**: Java files representing different application windows, such as:
  - **AddEdgeWindow.java**: Allows users to add edges between vertices.
  - **ShortestPathWindow.java**: Displays the shortest path result.

### **Route Planner 2/**
Contains the core logic and application structure, including resources like images for UI elements.

## Requirements

- Java 8+ (recommended: Java 11+)
- IDE: IntelliJ IDEA or any Java IDE to run the project.
