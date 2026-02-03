Welcome to the Traffic Simulator wiki!
======================================

Traffic Simulator is an open-source project for road traffic simulation optimized by machine learning.
Its goal: a fun environment to explore, compare, and play with ML methods — and watch cars waiting.

## Background
This project started back in 2021 as an educational exercise. The first version was a Manhattan-style grid, with traffic lights switching on a fixed red/green cycle.
Roads were thin white lines, cars were purple squares… the whole thing almost looked like a scintillating grid illusion.
<img width="800" height="500" alt="Traffic-Simulator_initial" src="https://github.com/user-attachments/assets/3cc1f0aa-b4a9-4132-918f-9b97e16d2cdc" />

To make things more organic and interesting, the network was replaced by a random triangular mesh.
Physics improved, vehicle types appeared, the UI got a facelift, and the whole thing finally started to actually look like… real traffic.
<img width="800" height="500" alt="Traffic-Simulator_improved" src="https://github.com/user-attachments/assets/d93b85e6-9dd3-4003-b632-80b011007333" />

Then a control panel arrived, ML methods were integrated, and here we are.

**To do: add image of the last state**

***

What's next? 3D display? Model-based RL? :)

---
# 🚀 Quick start
This project uses CMake for easy cross-platform builds.

## Clone/Download the repo
```cmd
git clone https://github.com/ninja7v/Traffic-Simulator.git
cd Traffic-Simulator
```
### Compile and run
```cmd
cmake -S . -B build
cmake --build build
```

Or even faster in Visual Studio Code: open the project and hit F5.

Once launched, a window pops up with a random traffic network running until you close it.
## Dependencies
This project bundles only the needed parts of:
- [GLFW](https://www.glfw.org/) (3.4)
- [freeglut](https://github.com/freeglut/freeglut) (3.8.0)
- [ImGui](https://github.com/ocornut/imgui) (v1.92.5)
- [stb](https://github.com/nothings/stb) (v2.30)
- [delaunator-cpp](https://github.com/delfrrr/delaunator-cpp) (3.0.1)

All of them are located in the *Dependencies/* folder.

# Model
* Between two intersections, there are 0, 1, or 2 oriented roads.
* Three vehicle types exist: car, truck, motorcycle — each with different speed/acceleration.
* Physics is smooth: acceleration and braking are continuous, not jerky.
* At any intersection, only **one** incoming road is green at a time.
* The network always guarantees at least one path between any two intersections.

# Window
The window is created with [GLFW](https://www.glfw.org/). The icon is loaded with [stb](https://github.com/nothings/stb).

It contains:
* the network
* the simulation control panel

# 🕸️ Network
The network class controls everything.
Elements of the network are displayed with [freeglut](https://github.com/freeglut/freeglut).

## ⚫ Intersection
Intersections are placed randomly on a grid.

🚦 At each intersection, a traffic light is placed for each input road.

Intersections have access to the IntersectionOperator that learns and decides which input road has green light.

👁️ display: big black point with for the intersection, and small red/green points circled with a thin black bezel for the traffic lights.

## 🛣️ Road
Roads are constructed in between to connect the intersection and ensure an existing path. The Delaunay algorithm ([delaunator-cpp](https://github.com/delfrrr/delaunator-cpp)) is used for this to maximize the minimum angle to avoid road overlapping.
Each road contain a list of vehicle.

👁️ display: width grey line with thin light lines on the sides.

## 🚗🚛🏍️ Vehicles
There are 3 types of vehicle:
| Type     | Speed  | Acceleration |
| -------- | ------ | ------------ |
| 🚗 Car   | medium | medium       |
| 🚛 Truck | slow   | slow         |
| 🏍️ Bike  | fast   | fast         |

When created, a vehicle gets a target intersection. An optimum path is then calculated using the Dijkstra algorithm (see [src/Map.cpp](https://github.com/ninja7v/Traffic-Simulator/tree/main/src)) taking into account the live traffic (crowded roads cost more).

👁️ display: rectangle with front and back lights. The back light turn red when braking.

# Control panel
Some constants and parameters can be viewed and tweaked in the control panel for a quick overview. It’s also very useful for debugging.

The non-modifiable displayed values are:
* ML method used
* number of intersection
* number of vehicle
* average time lost (to be see as a loss function) **To do**
* FPS (Frames Per Second)

The modifiable displayed values are:
* boost parameter to speed up or slow down the simulation
* maximum number of vehicle
* flow (probability that a new vehicle arrives on a road)

The panel is implemented with [ImGui](https://github.com/ocornut/imgui).

👁️ display: Transparent windows with title, labels and sliders for the tunable parameters.

<img width="399" height="197" alt="Traffic-Simulator_simulation-control" src="https://github.com/user-attachments/assets/34dcc6f6-e801-4d03-b02c-45140e38e327" />


---
# Traffic light optimization
The class IntersectionOperator learns and decides to maximize the traffic flow.
The Intersection class provides state, reward, action information, and the ML operators try to make the best use of them.

So far 2 ML methods have been implemented, deriving the IntersectionOperator:
* Q-Learning in the QLearningOperator
* Deep Reinforcement learning in the DeepRLOperator

---
# Tests
Some checks and tests are integrated in the GitHub workflow thanks to the *.github/workflows/ci.yml* file:
* Clang-Tidy: analyze and format the code (install from [LLVM](https://github.com/llvm/llvm-project/releases))
```cmd
clang-tidy src/main.cpp
```
* Lizard: check the complexity (functions must not exceed 100 lines)
```cmd
lizard src/ headers/ --CCN 15 --length 100 --arguments 10 --exclude "*/Dependencies/*"
```
* Compile: Windows and Linux
```cmd
cmake -S . -B build
cmake --build build
```
* Google tests: test the core functionalities
```cmd
cmake -S . -B build
cmake --build build --config Debug
cd build
ctest -C Debug --output-on-failure
```
A coverage of at least 60% is required (yes only because the display functions are not tested). The check is integrated in the pipeline and generated using **gcovr**.
See it in Linux:
```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DENABLE_COVERAGE=ON
cmake --build build
cd build
ctest --output-on-failure
gcovr -r .. . \
      --filter '^src/' \
      --exclude '.*/Main\.cpp' \
      --exclude-directories 'Dependencies' \
      --gcov-ignore-parse-errors \
      --print-summary \
      --fail-under-line 60
```

# Doxygen
To learn more about the implementation details, have a look at the Doxygen documentation.
```cmd
Doxygen
```
This will generate a *html\* folder. Open the *html\index.html* to have the main overview.

## Class diagram
**To do**

---
💬 Contributions, feedback, and ideas are always welcome!
