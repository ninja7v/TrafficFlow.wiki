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
This project uses CMake for easy cross-platform builds (Windows, Linux, macOS).

## Clone/Download the repo
```cmd
git clone https://github.com/ninja7v/Traffic-Simulator.git
cd Traffic-Simulator
```
## Prerequisites
* CMake 3.16+ and a C++20 compiler (MSVC, MinGW-w64, GCC, Clang)
* OpenGL and GLFW:
  * **Windows (MSVC)**: nothing to install, GLFW is bundled.
  * **Windows (MinGW / Clang)**: nothing to install, GLFW is downloaded and built automatically (an installed GLFW is used if found).
  * **Linux**: `sudo apt install libglfw3-dev libgl1-mesa-dev`
  * **macOS**: `brew install glfw` (configure with `-DCMAKE_PREFIX_PATH=$(brew --prefix)` if CMake does not find it)

## Compile and run
```cmd
cmake -S . -B build
cmake --build build
```

Or even faster in Visual Studio Code: open the project and hit F5.

Once launched, a window pops up with a random traffic network running until you close it.

Options:
```cmd
./build/TrafficFlow --terminal_output   # print the whole control panel in the terminal every 5 s
./build/TrafficFlow --help
```
With Visual Studio (multi-configuration generator), the executables are in *build/Debug/* or *build/Release/*.

## Dependencies
This project bundles only the needed parts of:
- [GLFW](https://www.glfw.org/) (3.4): headers + prebuilt static library for MSVC
- [ImGui](https://github.com/ocornut/imgui) (v1.92.5): core + GLFW and OpenGL2 backends
- [stb](https://github.com/nothings/stb) (v2.30): image loading
- [delaunator-cpp](https://github.com/delfrrr/delaunator-cpp) (3.0.1): Delaunay triangulation

All of them are located in the *Dependencies/* folder.

[GoogleTest](https://github.com/google/googletest) (1.17.0) is downloaded by CMake to build the tests.

# Model
* Between two intersections, there are 0, 1, or 2 oriented roads: a mix of one-way and two-way roads.
* The network always guarantees at least one path between any two intersections.
* Three vehicle types exist: car, truck, motorcycle — each with different speed/acceleration.
* Physics is smooth: acceleration and braking are continuous, not jerky.
* Vehicles keep a safety gap with the vehicle in front, stop at red lights, and only enter a road if there is room for them.
* At any intersection, only **one** incoming road is green at a time.
* Time: the simulation advances by fixed steps of 1/60 s of simulated time, whatever the frame rate. The display runs separately, so the results do not depend on how fast the computer is.
* The **boost** parameter speeds the simulation up: vehicle speeds and accelerations are multiplied by it, and the traffic light period (2 s) is divided by it.

Positions are in grid units (the network is a 110 × 70 grid), vehicle and road sizes are in pixels (1 grid unit = 8 pixels).

# Window
The window is created with [GLFW](https://www.glfw.org/). The icon is loaded with [stb](https://github.com/nothings/stb).

It contains:
* the network
* the simulation control panel

# 🕸️ Network
The network class controls everything: it builds the network, runs the simulation steps and draws them.
Elements of the network are drawn with OpenGL (fixed-function pipeline, through GLFW), so it runs on any OpenGL version.

The simulation logic (`Network::step()`) does not need any window, which is used by the tests and the benchmark.

## ⚫ Intersection
Intersections are placed randomly on the grid, with a minimum gap between them.

🚦 At each intersection, a traffic light is placed for each input road.

Intersections have access to the IntersectionOperator that learns and decides which input road has green light (see [Traffic light optimization](#traffic-light-optimization)).

👁️ display: big black point for the intersection, and small red/green points circled with a thin black bezel for the traffic lights.

## 🛣️ Road
Roads are constructed in between to connect the intersections. The Delaunay algorithm ([delaunator-cpp](https://github.com/delfrrr/delaunator-cpp)) is used for this to maximize the minimum angle to avoid road overlapping.

Construction (see [src/Graph.cpp](https://github.com/ninja7v/Traffic-Simulator/tree/main/src)):
1. Each side of the Delaunay triangles is a connection between 2 intersections.
2. Each connection becomes a one-way road (random direction) with a probability `oneWayRoadRatio` (30% by default, see *src/Constants.cpp*), a two-way road otherwise.
3. As long as some intersections cannot reach some others, a one-way road between two groups of intersections that cannot reach each other is made two-way. This always merges the two groups, so very few roads are changed, and in the end every intersection can reach every other one.

Each road contains a list of vehicles.

👁️ display: wide grey line with thin light lines on the sides.

## 🚗🚛🏍️ Vehicles
There are 3 types of vehicle:
| Type     | Speed  | Acceleration |
| -------- | ------ | ------------ |
| 🚗 Car   | medium | medium       |
| 🚛 Truck | slow   | slow         |
| 🏍️ Bike  | fast   | fast         |

When created, a vehicle gets a target intersection. An optimum path is then calculated using the Dijkstra algorithm (see [src/Map.cpp](https://github.com/ninja7v/Traffic-Simulator/tree/main/src)) taking into account the live traffic (crowded roads cost more).
If the next road of its path is full when it reaches an intersection, the vehicle looks for another path from there.

When a vehicle reaches its target, it leaves the network and counts as a completed trip.

👁️ display: rectangle with front and back lights. The back light turns red when braking.

# Control panel
Some constants and parameters can be viewed and tweaked in the control panel for a quick overview. It’s also very useful for debugging.

The non-modifiable displayed values are:
* number of intersections
* number of vehicles
* flow (completed trips per minute)
* average speed (pixels per second)
* average time lost (to be seen as a loss function) **To do**
* FPS (Frames Per Second)

The modifiable displayed values are:
* boost parameter to speed up or slow down the simulation
* maximum number of vehicles
* operating method: Q-Learning, DQN (neural network) or Heuristic
* pause / play button

The panel is implemented with [ImGui](https://github.com/ocornut/imgui).

With the `--terminal_output` option, the whole panel is also printed in the terminal every 5 seconds (otherwise a one-line summary is printed).

👁️ display: Transparent windows with title, labels and sliders for the tunable parameters.

<img width="399" height="197" alt="Traffic-Simulator_simulation-control" src="https://github.com/user-attachments/assets/34dcc6f6-e801-4d03-b02c-45140e38e327" />


---
# Traffic light optimization
The class IntersectionOperator learns and decides to maximize the traffic flow.
The Intersection class provides state, reward, action information, and the ML operators try to make the best use of them.
A single operator is shared by all intersections, so what is learned at one intersection benefits the others.

At each traffic light period (2 s / boost), each intersection:
1. observes the **state**: the index of the green road, and for each input road its occupancy, the speed of its first vehicle and its usage (share of the vehicles arriving on that road), each in 3 levels
2. gives the **reward** of the previous decision to the operator: number of vehicles that crossed the intersection during the period, minus a penalty for the vehicles waiting on the input roads
3. asks the operator for the **action**: which input road gets the green light

So far 2 ML methods have been implemented, deriving the IntersectionOperator:
* Q-Learning in the QLearningOperator: a table of the expected future reward of each action in each state, with ε-greedy exploration (ε decreasing from 1 to 0.05)
* Deep Reinforcement learning in the DeepRLOperator: a Deep Q-Network (neural network 2 × 64 hidden neurons) trained on a replay memory of the last 10 000 decisions, with a target network for stable learning

They are compared with a hand-written **heuristic**: keep the green while the first vehicle is approaching and can go through, otherwise give it to the busiest road (full roads first) whose vehicles can actually leave, i.e. are not blocked by a full road downstream.

## Results
Flow in completed trips per simulated minute, over the first 10 minutes → after 50-60 minutes. Each seed is a different random network, the same for every method, with up to 70 vehicles:

| Method | Seed 1 | Seed 2 | Seed 3 |
|---|---|---|---|
| DQN | 206 → **230** | 169 → **211** | 190 → **221** |
| Q-learning | 167 → **198** | 154 → **177** | 166 → **187** |
| Heuristic | 220 → 234 | 201 → 207 | 218 → 212 |
| Fixed cycle *(baseline)* | 160 → 168 | 160 → 169 | 212 → 211 |
| Random *(baseline)* | 116 → 129 | 106 → 136 | 143 → 147 |

* Both learning methods improve the flow over time.
* DQN learns fast and ends level with the hand-written heuristic: the neural network generalizes between similar traffic situations.
* Q-learning beats the fixed cycle on 2 networks out of 3 but stays below the heuristic (it levels off around 185-205 after 3 hours): a table cannot generalize, and in a state never seen it chooses randomly.

Lessons learned along the way:
* **The reward matters most.** The first reward was the average speed loss of the approaching vehicles. It cannot tell 1 stopped car from 15, and it does not measure the flow. With it, Q-learning hardly learned.
* **Gridlocks.** A traffic light kept green for a vehicle blocked downstream starves the other roads, and vehicles end up waiting for each other in a circle: the flow drops to 0 for good. Measuring the space on a road with consistent units, and never giving priority to a road whose vehicles cannot leave, fixed it.

## Benchmark
The results above are obtained with the headless benchmark (no window, much faster than real time):
```cmd
./build/benchmark <fixed|random|heuristic|qlearning|dqn> [seed=1] [minutes=60] [window=5]
./build/benchmark dqn 1 60 10
```
For each time window, it prints the flow in trips per minute and, in brackets, the average number of vehicles in the network.
The same seed gives the same network and traffic, so methods can be compared fairly.

---
# Tests
Some checks and tests are integrated in the GitHub workflow thanks to the *.github/workflows/ci.yml* file:
* Clang-Tidy: analyze and format the code (install from [LLVM](https://github.com/llvm/llvm-project/releases))
```cmd
clang-tidy -p build src/Main.cpp
```
* Lizard: check the complexity (functions must not exceed 100 lines)
```cmd
lizard src/ headers/ --CCN 15 --length 100 --arguments 10 --exclude "*/Dependencies/*"
```
* Compile and test on every platform:

| Platform | Compiler | Configuration |
| -------- | -------- | ------------- |
| Linux | GCC | Debug + coverage |
| Linux | Clang | Release |
| Windows | MSVC | Debug and Release |
| Windows | MinGW-w64 GCC | Release |
| macOS | AppleClang | Release |

* Google tests: test the core functionalities (vehicles, roads, intersections, map, road network connectivity, operators, whole simulation without window, no gridlock)
```cmd
cmake -S . -B build
cmake --build build --config Debug
ctest --test-dir build -C Debug --output-on-failure
```
On Linux, the pipeline runs the tests in a virtual screen (Xvfb), so the display is tested too.

A coverage of at least 50% is required. The check is integrated in the pipeline and generated using **gcovr**.
See it in Linux:
```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DENABLE_COVERAGE=ON
cmake --build build
ctest --test-dir build --output-on-failure
gcovr -r .. . \
      --filter '^src/' \
      --exclude '.*/Main\.cpp' \
      --exclude-directories 'Dependencies' \
      --gcov-ignore-parse-errors \
      --print-summary \
      --fail-under-line 50
```

# Doxygen
To learn more about the implementation details, have a look at the Doxygen documentation.
```cmd
doxygen
```
This will generate a *html/* folder. Open *html/index.html* to have the main overview.

## Class diagram
Main classes with their key attributes and methods (`+` public, `-` private, underlined: static, italic: abstract).

Relations: ◆ owns (destroyed with it), ◇ shares or holds, → points to, ▷ inherits / implements, dashed arrow: uses.

```mermaid
classDiagram
    direction TB

    class Network {
        -Map map
        -vector~Intersection~ Intersections
        -vector~Road~ Roads
        -list~Vehicle~ Vehicles
        -IntersectionOperator globalOperator
        -double simulationTime
        -int completedVehicles
        +Network(seed)
        +displayNetwork(maxFrames)
        +step()
        +setOperator(op)
        +setTerminalOutput(enabled)
        +getCompletedVehicles() int
        +getSimulationTime() double
        -addVehicle()
        -render()
        -renderControlPanel()
    }

    class Map {
        -Road connections[][]$
        -double cost[][]$
        -double live_cost[][]$
        +track(begin, end)$ list~Road~
        +getConnection(a, b) Road
        +setConnection(a, b, road)
        +updateConnection(road)
    }

    class Intersection {
        -int idIntersection
        -vector~Road~ inputRoads
        -int currentGreenRoadIndex
        -IntersectionOperator op
        +isRed(idRoad) bool
        +addInputRoad(road)
        +update(simulationTime)
        +setOperator(op)
        +computeHeuristicAction() int
        -constructState() vector~int~
        -calculateReward() double
        +displayIntersection()
    }

    class Road {
        -int idRoad
        -Intersection i1
        -Intersection i2
        -double length
        -list~Vehicle~ Vehicles
        +addVehicle(vehicle)
        +removeVehicle()
        +moveVehicles()
        +canEnter(vehicle) bool
        +isFull() bool
        +getQueueLength() int
        +getNumberOfDepartedVehicles() int
        +getVehicleStats(average) tuple
        +displayRoad()
        +displayLight()
    }

    class Vehicle {
        <<abstract>>
        -double speed
        -vector~double~ position
        -Intersection destination
        -list~Road~ itinerary
        +moveToVehicle(vehicle)
        +moveToIntersection(intersection, idRoad)
        +nextRoad() Road
        +updateItinerary()
        +distance(obstacle) double
        +displayVehicle()
        +getSpeedMax()* double
        +getAcceleration()* double
        +getWidth()* double
        +getHeight()* double
        +getColor()* array
        +is2Wheeler()* bool
    }
    class Car
    class Truck
    class Bike

    class IntersectionOperator {
        <<interface>>
        +decide(state, availableActions)* int
        +learn(state, action, reward, nextState, availableActions)*
    }

    class QLearningOperator {
        -map qTable
        -double epsilon
        +decide(state, availableActions) int
        +learn(state, action, reward, nextState, availableActions)
    }

    class DeepRLOperator {
        -NeuralNetwork policyNetwork
        -NeuralNetwork targetNetwork
        -vector~Experience~ replayBuffer
        -double epsilon
        +decide(state, availableActions) int
        +learn(state, action, reward, nextState, availableActions)
    }

    class NeuralNetwork {
        -vector~Layer~ layers
        -double learningRate
        +predict(input) vector~double~
        +train(input, target)
    }

    class Layer {
        <<struct>>
        +weights
        +biases
    }

    class graph {
        <<namespace>>
        +stronglyConnectedComponents(nbNodes, edges)$ vector~int~
        +isStronglyConnected(nbNodes, edges)$ bool
        +orientEdges(nbNodes, edges, oneWayRatio, rng)$ vector~Edge~
    }

    class constants {
        <<namespace>>
        +boost
        +nbVehicleMax
        +learningType
        +oneWayRoadRatio
        +trafficLightPeriod
        +updateBoostDependentConstants()$
    }

    Network "1" *-- "1" Map
    Network "1" *-- "*" Intersection
    Network "1" *-- "*" Road
    Network "1" o-- "*" Vehicle
    Network o-- IntersectionOperator : Q-learning / DQN
    Network ..> graph : builds roads with
    Network ..> constants : reads / tweaks

    Map --> "*" Road : connections

    Intersection --> "*" Road : input roads
    Intersection o-- "0..1" IntersectionOperator : decides green light

    Road --> "2" Intersection : start / end
    Road o-- "*" Vehicle : vehicles on it

    Vehicle --> "*" Road : itinerary
    Vehicle --> "1" Intersection : destination
    Vehicle <|-- Car
    Vehicle <|-- Truck
    Vehicle <|-- Bike

    IntersectionOperator <|.. QLearningOperator
    IntersectionOperator <|.. DeepRLOperator
    DeepRLOperator *-- "2" NeuralNetwork : policy / target
    NeuralNetwork *-- "*" Layer
```

---
💬 Contributions, feedback, and ideas are always welcome!
