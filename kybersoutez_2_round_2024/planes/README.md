<div align="center">

# ✈️ Planes Mk. I & Mk. II

🇬🇧 **English** · [🇨🇿 Čeština](README.cs.md)

</div>

## Kybersoutěž – Round 2, 2024

> **Kybersoutěž** (lit. *Cyber Competition*) is the Czech national cybersecurity competition, open to students aged 9–24 from primary, secondary, and higher education institutions. Organised as a CTF-style event, it aims to develop digital skills, identify talent, and raise awareness of cybersecurity threats among the younger generation in the Czech Republic.

### Overview

**Planes Mk. I and Planes Mk. II** were programming challenges focused on pathfinding in a hexagonal grid.

The objective was to navigate a number of aircraft to their designated airports. Each aircraft had a starting position, an initial direction, a destination airport and a limited amount of fuel. The map also contained restricted areas (*no-fly zones*) that aircraft had to avoid.

![web gui](hexplanes.jpeg)

The solution involved automating the pathfinding process using **Dijkstra's algorithm** and a Python library called `geks`, which provides functionality for working with hexagonal maps.

The challenge consisted of two parts:
- **Planes Mk. I:** solving the challenge on a reduced map.
- **Planes Mk. II:** solving the challenge on the full map.

Each successfully completed part awarded a separate flag.

### Technologies and tools

- **Python 3** – implementation of the solution.
- **geks** – hexagonal grid representation and pathfinding.
- **JSON** – server communication and data processing.
- **TCP sockets** – communication with the remote challenge server.
- **Dijkstra's algorithm** – shortest-path calculation.

---

## Planes Mk. I

### 1. Understanding the challenge

After connecting to the server, the first step was to receive the challenge data in JSON format.

The response contained several important elements:

- `planes` – a list of aircraft, including their coordinates, initial direction, destination airport and fuel.
- `airports` – a list of airports represented by their coordinates.
- `no_fly_zones` – coordinates of restricted areas.
- `id` – a unique identifier of the current game.

The map was represented as a hexagonal grid. Aircraft could move in six possible directions:

`NW`, `NE`, `E`, `SE`, `SW`, `W`.

The main challenge was therefore not simply finding a route between two points, but correctly representing the hexagonal grid and accounting for restricted areas.

### 2. Representing the map

The biggest challenge for me was working with the hexagonal grid. At that time, Python was the programming language I was most familiar with, so I decided to implement the solution in Python.

Rather than implementing the hexagonal grid from scratch, I searched for an existing library that could simplify the task. Eventually, I found **`geks`**.

The library provides tools for creating and manipulating hexagonal maps using coordinates. More importantly, it also includes a built-in implementation of Dijkstra's algorithm.

I initialized the map as follows:

```python
import geks

default_values = {
    "price": 1,
    "blocked": False
}

hm = geks.RoundHexmap(default_values, 40)
```

Each hexagonal cell had two basic properties:

- `price` – the cost of moving through the cell.
- `blocked` – indicates whether the cell is inaccessible.

I then loaded the restricted areas from the JSON response and marked them as blocked:

```python
for zone in no_fly_zones:
    pos = (zone["x"], zone["y"])
    hm[pos]["blocked"] = True
```

Airports were also marked as blocked during pathfinding, except for the destination airport of the aircraft currently being processed.

### 3. Finding the shortest path

For each aircraft, I retrieved its starting coordinates and destination airport.

Since `geks` already provides an implementation of Dijkstra's algorithm, there was no need to implement the pathfinding algorithm myself.

I used the following function:

```python
path, nstep = geks.dijkstra_path(
    hm,
    start,
    target,
    distance=100,
    block_func=lambda y, x: hm[x]["blocked"],
    cost_func=lambda y, x: hm[x]["price"]
)
```

Two parameters were particularly important:

- `block_func` defines which cells cannot be traversed.
- `cost_func` defines the movement cost of individual cells.

Since every traversable cell had the same cost (`price = 1`), the algorithm searched for a path with the minimum number of steps.

The algorithm calculated an individual route from each aircraft's starting position to its assigned destination.

### 4. Converting paths into movement commands

The pathfinding algorithm returned a list of visited hexagonal cells. However, the server expected a sequence of movement directions.

To handle this, I implemented a helper function called `steps_to_directions()`. It compared the coordinates of two consecutive cells to determine the direction of movement.

For example:
- An increase in the `x` coordinate while keeping `y` unchanged represented movement east (`E`).
- A decrease in the `x` coordinate while keeping `y` unchanged represented movement west (`W`).
- Combinations of coordinate changes determined the remaining four directions.

This converted the calculated paths into sequences of movement commands that could be sent to the server.

### 5. Sending the solution

Once routes for all aircraft had been calculated, I prepared the commands for the server.

The commands were serialized into JSON and transmitted using a TCP socket:

```python
message = json.dumps({
    "type": "Command",
    "command": command
})

sock.send(bytes(message + "\n", encoding="utf-8"))
```

The server processed the commands and returned a response.

After successfully completing the challenge, the server provided the corresponding flag.

---

## Planes Mk. II

The second part of the challenge involved the same fundamental problem, but this time on the full map.

Instead of manually calculating routes, I could reuse the same automated approach: receive the challenge data, construct the map, mark restricted areas, calculate paths using Dijkstra's algorithm and send the resulting commands back to the server.

The main advantage of this approach was that no completely new solution was required for the larger map. The algorithm operated on coordinates and properties of individual cells, making it suitable for a larger grid as well.

Successfully submitting the solution awarded the second flag.

---

### Conclusion

Planes Mk. I and Mk. II were interesting examples of how programming can automate a problem that would otherwise require considerable manual planning.

The biggest challenge for me was representing the hexagonal grid and understanding how to perform efficient pathfinding on it. Instead of implementing my own algorithm, I managed to find an existing library that already provided the functionality I needed.

The challenges gave me practical experience with graph algorithms, JSON data processing and communication with a remote server using TCP sockets.

---

### Solution

```python
import geks
# from geks.front import FrontMPL
import json
import socket

default_values = {"price": 1, "blocked": False}
hm = geks.RoundHexmap(default_values, 40)

# Prepare graphical front end
layout = geks.Layout(flat=False)
# mpl = FrontMPL(layout)

HOST = '185.XXX.XXX.XX'
PORT = 9001

sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect((HOST, PORT))

# data = '{"type": "Start", "id": "825140ec-6c46-439a-a9d4-1e4f5544fc35", "planes": [{"direction": "W", "x": 5, "y": -5, "target": 9, "fuel": 24}, {"direction": "SW", "x": -15, "y": 26, "target": 9, "fuel": 34}, {"direction": "E", "x": -2, "y": 17, "target": 5, "fuel": 42}, {"direction": "NW", "x": 8, "y": -9, "target": 7, "fuel": 49}, {"direction": "E", "x": 19, "y": -3, "target": 5, "fuel": 57}, {"direction": "W", "x": -29, "y": 12, "target": 8, "fuel": 54}, {"direction": "NW", "x": -4, "y": 26, "target": 7, "fuel": 9}, {"direction": "NE", "x": -1, "y": 26, "target": 5, "fuel": 57}, {"direction": "E", "x": -27, "y": 18, "target": 1, "fuel": 36}, {"direction": "SW", "x": 23, "y": -18, "target": 6, "fuel": 75}, {"direction": "E", "x": 5, "y": -18, "target": 4, "fuel": 55}, {"direction": "SW", "x": -6, "y": -3, "target": 4, "fuel": 34}, {"direction": "SW", "x": -14, "y": -13, "target": 6, "fuel": 34}, {"direction": "NW", "x": 14, "y": 12, "target": 2, "fuel": 70}, {"direction": "W", "x": -11, "y": 25, "target": 0, "fuel": 58}, {"direction": "SW", "x": 2, "y": -8, "target": 3, "fuel": 24}, {"direction": "SE", "x": -6, "y": 27, "target": 0, "fuel": 54}, {"direction": "SW", "x": 3, "y": -25, "target": 1, "fuel": 64}, {"direction": "NW", "x": -20, "y": 22, "target": 3, "fuel": 57}, {"direction": "SW", "x": -18, "y": 19, "target": 7, "fuel": 24}, {"direction": "SW", "x": -3, "y": -17, "target": 2, "fuel": 10}, {"direction": "SE", "x": -17, "y": 24, "target": 4, "fuel": 15}, {"direction": "NE", "x": -7, "y": 22, "target": 3, "fuel": 55}, {"direction": "NE", "x": 24, "y": -21, "target": 1, "fuel": 61}, {"direction": "W", "x": 15, "y": -15, "target": 5, "fuel": 52}, {"direction": "SW", "x": 8, "y": 19, "target": 7, "fuel": 21}, {"direction": "NE", "x": -5, "y": -24, "target": 7, "fuel": 76}, {"direction": "NE", "x": 1, "y": 25, "target": 5, "fuel": 58}, {"direction": "SW", "x": 0, "y": 27, "target": 8, "fuel": 84}, {"direction": "SE", "x": 3, "y": -11, "target": 0, "fuel": 7}], "airports": [{"x": 0, "y": -9}, {"x": -4, "y": 11}, {"x": 4, "y": -23}, {"x": 14, "y": -9}, {"x": -7, "y": 16}, {"x": -17, "y": 5}, {"x": -23, "y": 9}, {"x": -6, "y": 22}, {"x": -11, "y": -17}, {"x": 7, "y": 8}], "no_fly_zones": [{"x": -30, "y": 5}, {"x": -30, "y": 8}, {"x": -30, "y": 26}, {"x": -30, "y": 27}, {"x": -29, "y": -1}, {"x": -29, "y": 1}, {"x": -29, "y": 4}, {"x": -29, "y": 5}, {"x": -29, "y": 8}, {"x": -29, "y": 9}, {"x": -29, "y": 16}, {"x": -29, "y": 17}, {"x": -29, "y": 18}, {"x": -29, "y": 22}, {"x": -28, "y": -2}, {"x": -28, "y": -1}, {"x": -28, "y": 0}, {"x": -28, "y": 1}, {"x": -28, "y": 2}, {"x": -28, "y": 9}, {"x": -28, "y": 10}, {"x": -28, "y": 22}, {"x": -28, "y": 27}, {"x": -27, "y": 27}, {"x": -25, "y": 5}, {"x": -25, "y": 14}, {"x": -25, "y": 15}, {"x": -25, "y": 20}, {"x": -24, "y": -4}, {"x": -24, "y": 5}, {"x": -24, "y": 6}, {"x": -24, "y": 14}, {"x": -24, "y": 15}, {"x": -24, "y": 20}, {"x": -23, "y": -5}, {"x": -23, "y": -4}, {"x": -23, "y": -3}, {"x": -23, "y": -2}, {"x": -23, "y": 1}, {"x": -23, "y": 2}, {"x": -23, "y": 4}, {"x": -23, "y": 5}, {"x": -23, "y": 20}, {"x": -23, "y": 21}, {"x": -22, "y": -4}, {"x": -22, "y": -3}, {"x": -22, "y": -2}, {"x": -22, "y": -1}, {"x": -22, "y": 0}, {"x": -22, "y": 2}, {"x": -22, "y": 3}, {"x": -22, "y": 4}, {"x": -22, "y": 19}, {"x": -22, "y": 20}, {"x": -21, "y": -4}, {"x": -20, "y": -9}, {"x": -20, "y": -5}, {"x": -20, "y": -4}, {"x": -20, "y": 7}, {"x": -20, "y": 16}, {"x": -20, "y": 17}, {"x": -20, "y": 21}, {"x": -20, "y": 23}, {"x": -20, "y": 24}, {"x": -20, "y": 25}, {"x": -20, "y": 26}, {"x": -19, "y": -9}, {"x": -19, "y": -8}, {"x": -19, "y": -7}, {"x": -19, "y": -6}, {"x": -19, "y": -5}, {"x": -19, "y": 6}, {"x": -19, "y": 7}, {"x": -19, "y": 15}, {"x": -19, "y": 16}, {"x": -19, "y": 17}, {"x": -19, "y": 23}, {"x": -19, "y": 24}, {"x": -19, "y": 25}, {"x": -19, "y": 26}, {"x": -19, "y": 29}, {"x": -19, "y": 30}, {"x": -18, "y": -1}, {"x": -18, "y": 23}, {"x": -18, "y": 29}, {"x": -18, "y": 30}, {"x": -17, "y": 2}, {"x": -17, "y": 3}, {"x": -17, "y": 30}, {"x": -16, "y": 1}, {"x": -16, "y": 2}, {"x": -16, "y": 3}, {"x": -16, "y": 30}, {"x": -15, "y": 2}, {"x": -15, "y": 21}, {"x": -15, "y": 29}, {"x": -15, "y": 30}, {"x": -14, "y": -12}, {"x": -14, "y": -8}, {"x": -14, "y": 6}, {"x": -14, "y": 28}, {"x": -14, "y": 29}, {"x": -14, "y": 30}, {"x": -13, "y": -12}, {"x": -13, "y": -11}, {"x": -13, "y": -10}, {"x": -13, "y": -9}, {"x": -13, "y": -8}, {"x": -13, "y": 5}, {"x": -13, "y": 6}, {"x": -13, "y": 7}, {"x": -13, "y": 17}, {"x": -13, "y": 18}, {"x": -13, "y": 28}, {"x": -13, "y": 29}, {"x": -13, "y": 30}, {"x": -12, "y": 17}, {"x": -12, "y": 18}, {"x": -12, "y": 23}, {"x": -12, "y": 29}, {"x": -12, "y": 30}, {"x": -11, "y": -16}, {"x": -11, "y": -15}, {"x": -11, "y": -2}, {"x": -11, "y": -1}, {"x": -11, "y": 10}, {"x": -11, "y": 11}, {"x": -10, "y": -15}, {"x": -10, "y": -14}, {"x": -10, "y": -1}, {"x": -10, "y": 10}, {"x": -10, "y": 11}, {"x": -9, "y": -14}, {"x": -9, "y": -11}, {"x": -9, "y": -10}, {"x": -9, "y": -1}, {"x": -9, "y": 11}, {"x": -9, "y": 20}, {"x": -9, "y": 21}, {"x": -9, "y": 26}, {"x": -9, "y": 27}, {"x": -8, "y": -10}, {"x": -8, "y": -9}, {"x": -8, "y": -2}, {"x": -8, "y": -1}, {"x": -8, "y": 0}, {"x": -8, "y": 11}, {"x": -8, "y": 20}, {"x": -7, "y": -23}, {"x": -7, "y": -11}, {"x": -7, "y": -10}, {"x": -7, "y": -9}, {"x": -7, "y": -2}, {"x": -7, "y": -1}, {"x": -7, "y": 0}, {"x": -7, "y": 3}, {"x": -7, "y": 4}, {"x": -7, "y": 5}, {"x": -7, "y": 18}, {"x": -7, "y": 19}, {"x": -7, "y": 20}, {"x": -6, "y": -22}, {"x": -6, "y": -16}, {"x": -6, "y": -10}, {"x": -6, "y": -1}, {"x": -6, "y": 0}, {"x": -6, "y": 4}, {"x": -6, "y": 5}, {"x": -5, "y": -22}, {"x": -5, "y": -17}, {"x": -5, "y": -16}, {"x": -5, "y": 5}, {"x": -5, "y": 24}, {"x": -5, "y": 27}, {"x": -4, "y": 6}, {"x": -4, "y": 27}, {"x": -4, "y": 28}, {"x": -4, "y": 29}, {"x": -3, "y": -25}, {"x": -3, "y": -13}, {"x": -3, "y": -4}, {"x": -3, "y": 11}, {"x": -3, "y": 29}, {"x": -3, "y": 30}, {"x": -2, "y": -25}, {"x": -2, "y": -14}, {"x": -2, "y": -13}, {"x": -2, "y": -4}, {"x": -2, "y": 0}, {"x": -2, "y": 11}, {"x": -2, "y": 30}, {"x": -1, "y": -21}, {"x": -1, "y": -17}, {"x": -1, "y": -16}, {"x": -1, "y": -15}, {"x": -1, "y": -14}, {"x": -1, "y": -13}, {"x": -1, "y": 10}, {"x": -1, "y": 11}, {"x": -1, "y": 23}, {"x": -1, "y": 24}, {"x": -1, "y": 25}, {"x": 0, "y": -17}, {"x": 0, "y": -16}, {"x": 0, "y": 5}, {"x": 0, "y": 23}, {"x": 0, "y": 24}, {"x": 1, "y": -29}, {"x": 1, "y": -26}, {"x": 1, "y": -25}, {"x": 1, "y": -16}, {"x": 1, "y": -10}, {"x": 1, "y": -9}, {"x": 1, "y": -5}, {"x": 1, "y": 1}, {"x": 1, "y": 2}, {"x": 1, "y": 5}, {"x": 1, "y": 6}, {"x": 1, "y": 13}, {"x": 1, "y": 14}, {"x": 2, "y": -30}, {"x": 2, "y": -29}, {"x": 2, "y": -26}, {"x": 2, "y": -25}, {"x": 2, "y": -24}, {"x": 2, "y": -5}, {"x": 2, "y": -4}, {"x": 2, "y": -3}, {"x": 2, "y": -2}, {"x": 2, "y": -1}, {"x": 2, "y": 1}, {"x": 2, "y": 2}, {"x": 2, "y": 6}, {"x": 2, "y": 7}, {"x": 2, "y": 13}, {"x": 2, "y": 14}, {"x": 2, "y": 19}, {"x": 3, "y": -19}, {"x": 3, "y": -4}, {"x": 3, "y": -3}, {"x": 3, "y": 24}, {"x": 4, "y": -26}, {"x": 4, "y": -20}, {"x": 4, "y": -19}, {"x": 4, "y": -8}, {"x": 5, "y": -26}, {"x": 5, "y": -15}, {"x": 5, "y": -14}, {"x": 5, "y": 11}, {"x": 5, "y": 12}, {"x": 5, "y": 16}, {"x": 6, "y": -26}, {"x": 6, "y": -14}, {"x": 6, "y": -13}, {"x": 6, "y": 2}, {"x": 6, "y": 11}, {"x": 6, "y": 12}, {"x": 6, "y": 17}, {"x": 7, "y": -26}, {"x": 7, "y": -22}, {"x": 7, "y": -13}, {"x": 7, "y": -8}, {"x": 7, "y": -7}, {"x": 7, "y": -2}, {"x": 7, "y": 1}, {"x": 7, "y": 2}, {"x": 7, "y": 11}, {"x": 7, "y": 17}, {"x": 7, "y": 18}, {"x": 8, "y": -30}, {"x": 8, "y": -26}, {"x": 8, "y": -23}, {"x": 8, "y": -22}, {"x": 8, "y": -21}, {"x": 8, "y": -20}, {"x": 8, "y": -7}, {"x": 8, "y": -6}, {"x": 8, "y": -5}, {"x": 8, "y": -3}, {"x": 8, "y": -2}, {"x": 8, "y": -1}, {"x": 8, "y": 0}, {"x": 8, "y": 1}, {"x": 8, "y": 2}, {"x": 8, "y": 16}, {"x": 8, "y": 17}, {"x": 8, "y": 18}, {"x": 9, "y": -23}, {"x": 9, "y": -20}, {"x": 9, "y": -7}, {"x": 9, "y": -6}, {"x": 9, "y": 0}, {"x": 9, "y": 17}, {"x": 10, "y": -8}, {"x": 10, "y": -7}, {"x": 11, "y": -18}, {"x": 11, "y": -12}, {"x": 11, "y": -11}, {"x": 11, "y": -9}, {"x": 11, "y": -8}, {"x": 11, "y": -7}, {"x": 11, "y": 3}, {"x": 11, "y": 4}, {"x": 11, "y": 5}, {"x": 11, "y": 12}, {"x": 11, "y": 13}, {"x": 11, "y": 14}, {"x": 12, "y": -29}, {"x": 12, "y": -28}, {"x": 12, "y": -11}, {"x": 12, "y": -10}, {"x": 12, "y": -5}, {"x": 12, "y": 3}, {"x": 12, "y": 13}, {"x": 12, "y": 14}, {"x": 13, "y": -29}, {"x": 13, "y": -28}, {"x": 13, "y": -1}, {"x": 14, "y": -24}, {"x": 14, "y": -23}, {"x": 14, "y": -22}, {"x": 14, "y": -20}, {"x": 14, "y": -19}, {"x": 14, "y": -2}, {"x": 14, "y": -1}, {"x": 14, "y": 0}, {"x": 15, "y": -23}, {"x": 15, "y": -20}, {"x": 15, "y": -19}, {"x": 15, "y": -2}, {"x": 15, "y": -1}, {"x": 16, "y": -1}, {"x": 17, "y": -15}, {"x": 17, "y": -14}, {"x": 17, "y": -13}, {"x": 17, "y": -12}, {"x": 17, "y": -11}, {"x": 17, "y": 2}, {"x": 17, "y": 3}, {"x": 17, "y": 4}, {"x": 18, "y": -20}, {"x": 18, "y": -15}, {"x": 18, "y": -14}, {"x": 18, "y": -13}, {"x": 18, "y": -12}, {"x": 18, "y": 2}, {"x": 18, "y": 3}, {"x": 19, "y": -26}, {"x": 19, "y": -25}, {"x": 19, "y": -19}, {"x": 20, "y": -30}, {"x": 20, "y": -26}, {"x": 20, "y": -25}, {"x": 20, "y": -18}, {"x": 20, "y": -17}, {"x": 20, "y": -5}, {"x": 20, "y": -4}, {"x": 20, "y": 7}, {"x": 20, "y": 8}, {"x": 21, "y": -30}, {"x": 21, "y": -17}, {"x": 21, "y": -4}, {"x": 21, "y": 8}, {"x": 22, "y": -14}, {"x": 22, "y": -13}, {"x": 22, "y": -4}, {"x": 22, "y": 8}, {"x": 23, "y": -27}, {"x": 23, "y": -14}, {"x": 23, "y": -13}, {"x": 23, "y": -12}, {"x": 23, "y": -5}, {"x": 23, "y": -4}, {"x": 23, "y": -3}, {"x": 23, "y": 0}, {"x": 23, "y": 1}, {"x": 24, "y": -26}, {"x": 24, "y": -14}, {"x": 24, "y": -13}, {"x": 24, "y": -12}, {"x": 24, "y": -4}, {"x": 24, "y": -3}, {"x": 24, "y": 1}, {"x": 24, "y": 2}, {"x": 25, "y": -25}, {"x": 25, "y": -20}, {"x": 25, "y": -19}, {"x": 25, "y": -13}, {"x": 25, "y": -4}, {"x": 25, "y": 2}, {"x": 26, "y": -20}, {"x": 26, "y": -19}, {"x": 26, "y": 3}, {"x": 27, "y": 3}, {"x": 28, "y": -28}, {"x": 28, "y": -17}, {"x": 28, "y": -16}, {"x": 28, "y": -7}, {"x": 29, "y": -17}, {"x": 29, "y": -16}, {"x": 29, "y": -7}, {"x": 30, "y": -20}, {"x": 30, "y": -19}, {"x": 13, "y": -31}, {"x": 24, "y": -31}, {"x": -30, "y": -1}, {"x": 27, "y": 4}, {"x": 28, "y": 3}, {"x": -12, "y": 31}, {"x": 31, "y": -26}, {"x": 31, "y": -17}, {"x": -26, "y": -5}, {"x": -31, "y": 8}, {"x": 31, "y": -8}, {"x": 26, "y": 5}, {"x": -31, "y": 17}, {"x": -31, "y": 26}, {"x": 1, "y": -31}, {"x": -14, "y": 31}, {"x": -28, "y": -3}, {"x": -27, "y": -4}, {"x": -24, "y": 31}, {"x": 17, "y": 14}, {"x": 31, "y": -24}, {"x": 3, "y": -31}, {"x": -31, "y": 1}, {"x": 14, "y": -31}, {"x": 31, "y": -15}, {"x": -13, "y": -18}, {"x": 31, "y": -6}, {"x": -31, "y": 10}, {"x": -5, "y": -26}, {"x": -31, "y": 19}, {"x": 15, "y": 16}, {"x": -22, "y": 31}, {"x": 16, "y": 15}, {"x": -31, "y": 28}, {"x": 16, "y": -31}, {"x": -7, "y": 31}, {"x": -18, "y": 31}, {"x": -7, "y": -24}, {"x": 20, "y": -31}, {"x": 31, "y": -31}, {"x": 14, "y": 17}, {"x": 31, "y": -22}, {"x": -31, "y": 3}, {"x": 31, "y": -13}, {"x": -5, "y": 31}, {"x": -31, "y": 12}, {"x": -31, "y": 21}, {"x": -25, "y": -6}, {"x": 31, "y": -29}, {"x": -17, "y": -14}, {"x": 31, "y": -20}, {"x": 3, "y": 28}, {"x": 4, "y": 27}, {"x": -31, "y": 5}, {"x": -31, "y": 14}, {"x": -28, "y": 31}, {"x": -19, "y": -12}, {"x": 10, "y": -31}, {"x": 1, "y": 30}, {"x": 2, "y": 29}, {"x": -15, "y": 31}, {"x": -26, "y": 31}, {"x": -20, "y": -11}, {"x": 31, "y": -27}, {"x": -4, "y": -27}, {"x": 12, "y": -31}, {"x": 23, "y": -31}, {"x": -1, "y": -30}, {"x": -11, "y": 31}, {"x": -31, "y": 7}, {"x": 24, "y": 7}, {"x": 25, "y": 6}, {"x": -31, "y": 16}, {"x": 27, "y": -31}, {"x": -6, "y": -25}, {"x": 25, "y": -31}, {"x": -29, "y": -2}, {"x": -9, "y": 31}, {"x": 22, "y": 9}, {"x": 23, "y": 8}, {"x": 29, "y": -31}, {"x": 31, "y": -25}, {"x": -31, "y": 0}, {"x": -31, "y": 9}, {"x": 13, "y": 18}, {"x": 31, "y": -4}, {"x": 2, "y": -31}, {"x": -9, "y": -22}, {"x": -31, "y": 30}, {"x": -8, "y": -23}, {"x": 6, "y": -31}, {"x": 12, "y": 19}, {"x": -31, "y": 2}, {"x": 4, "y": -31}, {"x": -18, "y": -13}, {"x": -11, "y": -20}, {"x": -19, "y": 31}, {"x": -10, "y": -21}, {"x": -30, "y": 31}, {"x": 10, "y": 21}, {"x": 8, "y": -31}, {"x": 31, "y": -11}, {"x": 11, "y": 20}, {"x": 19, "y": -31}, {"x": 31, "y": -1}, {"x": 31, "y": -2}, {"x": 30, "y": -31}, {"x": -31, "y": 23}, {"x": -17, "y": 31}, {"x": 21, "y": -31}, {"x": -2, "y": 31}, {"x": -1, "y": 31}, {"x": -13, "y": 31}, {"x": 31, "y": -18}, {"x": -21, "y": -10}, {"x": 31, "y": -9}, {"x": 31, "y": 0}, {"x": 0, "y": 31}, {"x": -31, "y": 25}, {"x": -23, "y": -8}, {"x": -22, "y": -9}, {"x": 30, "y": 1}, {"x": 31, "y": -16}, {"x": -27, "y": 31}, {"x": -24, "y": -7}, {"x": 31, "y": -7}, {"x": 11, "y": -31}, {"x": 0, "y": -31}, {"x": -31, "y": 18}, {"x": -23, "y": 31}, {"x": 20, "y": 11}, {"x": -31, "y": 27}, {"x": 21, "y": 10}, {"x": 15, "y": -31}, {"x": 26, "y": -31}, {"x": -2, "y": -29}, {"x": -10, "y": 31}, {"x": -21, "y": 31}, {"x": 19, "y": 12}, {"x": 31, "y": -23}, {"x": 31, "y": -14}, {"x": 17, "y": -31}, {"x": 28, "y": -31}, {"x": -6, "y": 31}, {"x": 31, "y": -5}, {"x": -31, "y": 11}, {"x": -3, "y": -28}, {"x": -31, "y": 20}, {"x": -8, "y": 31}, {"x": 18, "y": 13}, {"x": -31, "y": 29}, {"x": -4, "y": 31}, {"x": 31, "y": -30}, {"x": -12, "y": -19}, {"x": 31, "y": -21}, {"x": 8, "y": 23}, {"x": -31, "y": 4}, {"x": 5, "y": -31}, {"x": 9, "y": 22}, {"x": 31, "y": -12}, {"x": 31, "y": -3}, {"x": -31, "y": 13}, {"x": -31, "y": 22}, {"x": -14, "y": -17}, {"x": -20, "y": 31}, {"x": -31, "y": 31}, {"x": 6, "y": 25}, {"x": 7, "y": 24}, {"x": 7, "y": -31}, {"x": 18, "y": -31}, {"x": -16, "y": 31}, {"x": -16, "y": -15}, {"x": 22, "y": -31}, {"x": -15, "y": -16}, {"x": 31, "y": -28}, {"x": -25, "y": 31}, {"x": 31, "y": -19}, {"x": -29, "y": 31}, {"x": 5, "y": 26}, {"x": -31, "y": 6}, {"x": 31, "y": -10}, {"x": 9, "y": -31}, {"x": 29, "y": 2}, {"x": -31, "y": 15}, {"x": -3, "y": 31}, {"x": -31, "y": 24}], "restrictions": {"turn_radius": false, "plane_collisions": false, "time_limit": 60.0}}'

    

def recvall(sock):
    data = b''
    while True:
        data_chunk = sock.recv(15000)
        data+=data_chunk
        if len(data) > 13000:
            break
    return data.decode("utf-8")

data = recvall(sock)

# parse JSON data
parsed_data = json.loads(data)

no_fly_zones = parsed_data["no_fly_zones"]
planes = parsed_data["planes"]
airports = parsed_data["airports"]
game_id = parsed_data["id"]

print("ID:", game_id)
print("TOTAL PLANES:", len(planes))


blocked = []
for no_fly_zone in no_fly_zones:
    no_fly = (no_fly_zone["x"], no_fly_zone["y"])
    blocked.append(no_fly)

for bl in blocked:
    hm[bl]["blocked"] = True

# for he, value in hm.items():
#     mpl.plot_hex(
#         he,
#         fill=value["blocked"] or value["price"] > 1,
#         fillcolor="grey" if value["blocked"] else "lightgreen",
#         edgecolor="lightgrey",
#     )


def steps_to_directions(steps):
    
    command = []
    for idx in range(len(steps) - 1):
        
        # NW, NE, E, SE, SW, W
        if (steps[idx + 1].pos[0] > steps[idx].pos[0] and
            steps[idx + 1].pos[1] == steps[idx].pos[1]):
            command.append("E")
            
        if (steps[idx + 1].pos[0] < steps[idx].pos[0] and
            steps[idx + 1].pos[1] == steps[idx].pos[1]):
            command.append("W")
        
        if (steps[idx + 1].pos[0] < steps[idx].pos[0] and
            steps[idx + 1].pos[1] > steps[idx].pos[1]):
            command.append("NW")
        
        if (steps[idx + 1].pos[0] > steps[idx].pos[0] and
            steps[idx + 1].pos[1] < steps[idx].pos[1]):
            command.append("SE")
        
        if (steps[idx + 1].pos[0] == steps[idx].pos[0] and
            steps[idx + 1].pos[1] < steps[idx].pos[1]):
            command.append("SW")
        
        if (steps[idx + 1].pos[0] == steps[idx].pos[0] and
            steps[idx + 1].pos[1] > steps[idx].pos[1]):
            command.append("NE")
    
    return command

def direction_block(direction, start_pos):
    x,y = start_pos
    
    blocked_pos = []
    
    # E => E, SE, NE
    if direction == "E":
        blocked_pos.extend([(x-1, y+1), (x-1, y), (x, y-1)])
    # W => W, SW, NW
    if direction == "W":
        blocked_pos.extend([(x, y+1), (x+1, y), (x+1, y-1)])
    # NW => NW, W, NE
    if direction == "NW":
        blocked_pos.extend([(x+1, y), (x+1, y-1), (x, y-1)])
    # SE => SE, SW, E
    if direction == "SE":
        blocked_pos.extend([(x-1, y), (x-1, y+1), (x, y+1)])
    # SW => SW, W, SE
    if direction == "SW":
        blocked_pos.extend([(x-1, y+1), (x, y+1), (x+1, y)])
    # NE => NE, E, NW
    if direction == "NE":
        blocked_pos.extend([(x+1, y-1), (x, y-1), (x-1, y)])
    return blocked_pos


def return_airport(target):
    return (airports[target]["x"], airports[target]["y"])


airports_blocked = []
for b in airports:
    bl = (b["x"], b["y"])
    airports_blocked.append(bl)

for bl in airports_blocked:

    hm[bl]["blocked"] = True


        
paths = []
plane_id = 0
for plane in planes:
    # {'direction': 'NW', 'x': 8, 'y': -9, 'target': 7, 'fuel': 49}
    start_pos = (plane["x"], plane["y"])
    target_air = return_airport(plane["target"])
    fuel = plane["fuel"]
    direction = plane["direction"]
   
    direction_blocked = direction_block(direction, start_pos)
    for bl in direction_blocked:
        hm[bl]["blocked"] = True
    
    hm[target_air]["blocked"] = False

    start = geks.Hex(start_pos)
    target = geks.Hex(target_air)
    # mpl.plot_hex(start, fill=True, fillcolor="lightblue")
    # mpl.plot_hex(target, fill=True, fillcolor="orange")

    path, nstep = geks.dijkstra_path(
        hm,
        start,
        target,
        distance=100,
        block_func=lambda y, x: hm[x]["blocked"],  # walls condition
        cost_func=lambda y, x: hm[x]["price"],  # cost of movement
    )
    
    
    paths.append({"plane_id": plane_id, "start_direction": direction, "steps": path})
    plane_id += 1

    # mpl.plot_path(path, width=1, color="darkblue")
    # print("FUEL:", fuel - nstep)

    
def sortlist(list_to_sort: list):
    x = [list(x) for x in zip(*list_to_sort)]
    return x


steps = []
for path in paths:
    steps.append(steps_to_directions(path["steps"]))




num_steps = []
for step in steps:
    num_steps.append(len(step))
    
n = max(num_steps)

# print(steps)

for step in steps:
    if len(step) < n:
        difference = n - len(step)
        fill = [step[-1]] * n
        result = [sublist[:n] + fill[len(sublist):] for sublist in steps]


commands = []
for command in sortlist(result):
    message = json.dumps({"type": "Command", "command": command})
    commands.append(message)


for command in commands:
    data = bytes(f"{command}\n",encoding="utf-8")
    sock.send(data)
    print(sock.recv(1024).decode())


sock.close()


 
# Render map
# mpl.plot_hexmap(hm, ("#1F3C41", "#3B727C"), lambda x: hm[x])
# mpl.plot_hexmap(
#     hm, ("#D1BE9D", "#B9A37E", "#64513B"), lambda x: hm[x]
# )

# mpl.show()

```