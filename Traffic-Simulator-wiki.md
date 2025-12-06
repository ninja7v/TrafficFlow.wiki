Welcome to the Traffic Simulator wiki!
======================================

Traffic Simulator is an open-source project for road traffic simulation optimized by machine learning.
It is designed to explore and compare ML methods.

## Background
This project started in 2021. At first, it was a Manhattan network, with traffic lights having a constant periodic red/green sequence. Road where thin white lines, cars where purples square. It almost looked like a scintillating grid illusion.
<img width="1617" height="1042" alt="Traffic-Simulator_initial" src="https://github.com/user-attachments/assets/3cc1f0aa-b4a9-4132-918f-9b97e16d2cdc" />
To make it funnier and more random, the network has then been changed by a random triangular-mesh network. The physics has been improved, vehicle type have been introduced, a nice windows icon was added, and the design has also been improved making road looking like roads, and cars looking like cars.
<img width="826" height="581" alt="Traffic-Simulator_improved" src="https://github.com/user-attachments/assets/d93b85e6-9dd3-4003-b632-80b011007333" />
Finally, a control panel was added, and the ML methods implemented.

And what should be next? 3D display? :)

---
# 🚀 Quick start

## Dependencies
The following dependencies are used:
- [GLFW](https://www.glfw.org/) (3.4)
- [freeglut](https://github.com/freeglut/freeglut) (3.8.0)
- [ImGui](https://github.com/ocornut/imgui) (v1.92.5)
- [stb](https://github.com/nothings/stb) (v2.30)
- [delaunator-cpp](https://github.com/delfrrr/delaunator-cpp) (3.0.1)
Only the useful part for each of them has been copied in the Dependencies folder.

# Model
* Between 2 intersections, there are 0, 1, or 2 roads, each road being oriented.
* There a 3 types of vehicles: car, truck, and motorcycle. Each of them have different characteristics.
* The simulation is fluid, and smooth: vehicles accelerate and break without any jumps.
* At each intersection, it green for only one input road at a time.
* There exists at least one path between 2 intersection.

# Network
Intersection are placed randomly on a grid, and roads are constructed in between to connect the intersection and ensure an existing path.
The Network is constructed using the Delaunay algorithm to maximize the minimum angle to avoid road overlapping.
At each intersection, a traffic light is placed for each input road.
The network class it the one controlling everything.

# Vehicles
There is 3 types of vehicle:
| Type  | Speed  | Acceleration |
| ----  | ------ | ------------ |
| Car   | medium | medium       |
| Truck | slow   | slow         |
| Bike  | fast   | fast         |

# Control panel


# Traffic light optimization

# Tests
Some checks and tests are integrated in the GitHub workflow thanks to the *.github/workflows/ci.yml* file:
* Clang-Tidy: analyze and format the the code
```cmd
ruff check .
```
* black: format the code
```cmd
black --check .
```
* pytest: test the core functionalities
```cmd
pytest
```

# Doxygen
To learn more about the implementation details, have a look at the Doxygen documentation.
```cmd
Doxygen
```

# Class diagram
To do
