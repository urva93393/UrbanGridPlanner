# UrbanGridPlanner

**Smart City Network Planner | CS 216L – Data Structures Lab | Java / Eclipse**

UrbanGridPlanner is a menu-driven Java console application that models a fictional city's two-way road network. It provides fast location lookup, graph editing, connectivity checks, minimum spanning tree planning, ambulance routing, and fire-station placement analysis.


Name: Urva
roll number:32

## Project structure

```text
UrbanGridPlanner/
├── src/
│   └── UrbanGridPlanner.java
├── data/
│   └── city.txt
├── screenshots/
│   ├── city-graph.png
│   └── (sample output screenshots)
├── .classpath
├── .project
└── README.md
```

## City graph

![UrbanGridPlanner city road network](screenshots/city-graph.png)

The sample city contains **15 locations and 27 two-way roads**. Distances are in kilometres. Three locations are hospitals.

## Modules

1. **Location Directory (Hashing):** custom polynomial string hash, separate chaining, search/add/delete, connected-road details, collision count and load factor.
2. **City Map (Graph):** adjacency-list and adjacency-matrix views, add/remove road, location/road counts and busiest junction.
3. **Network Check:** BFS and DFS traversal, connected-component reporting, and fewest-road path using BFS.
4. **Fibre Network Planner:** Kruskal with a custom Disjoint Set (path compression and union by rank), and Prim using a custom binary Min-Heap.
5. **Emergency Dispatch:** Dijkstra shortest weighted route from the nearest reachable hospital; supports closing a road and recalculating the route.
6. **Fire Station Planner:** Floyd–Warshall all-pairs shortest distances, selected shortest path, and minimax-distance station recommendation.

## Run in Eclipse

1. Install a JDK (Java 8 or later) and Eclipse IDE for Java Developers.
2. In Eclipse, choose **File → Import → Existing Projects into Workspace**.
3. Select the `UrbanGridPlanner` folder and finish the import.
4. Ensure `data/city.txt` remains in the project root.
5. Open `src/UrbanGridPlanner.java`, right-click, and choose **Run As → Java Application**.

The program loads `data/city.txt` using a relative path. Run it with the project root as the working directory. From a terminal, run:

```bash
javac -d bin src/UrbanGridPlanner.java
java -cp bin UrbanGridPlanner
```

## Input file format

The first line contains the number of locations and roads. Each location line contains `name type` (`H` = hospital, `N` = normal). Each road line contains `from to distance`.

Example:

```text
15 27
Central_Hospital H
North_Medical_Center H
...
Central_Hospital Sector_A1 2.4
```

## Complexity analysis

Let `V` be the number of locations and `E` the number of roads. The hash table has fixed capacity 32 in this lab implementation; expected lookup/insert is O(1) under a reasonable distribution, while worst-case chained lookup is O(V).

| Operation / algorithm | Time complexity | Notes |
|---|---:|---|
| Hash directory search | Expected O(1), worst O(V) | Separate chaining; custom polynomial hash |
| Hash directory insertion | Expected O(1), worst O(V) | Includes chain scan for duplicate key |
| Hash directory deletion | Expected O(1), worst O(V) | Chain scan |
| Build adjacency list / matrix | O(V + E) / O(V² + E) | Matrix initialization dominates matrix build |
| BFS / DFS | O(V + E) | Each vertex and edge visited at most a constant number of times |
| Connectivity components | O(V + E) | BFS across unvisited vertices |
| Fewest-road path (BFS) | O(V + E) | Unweighted edge count |
| Kruskal | O(E log E + E α(V)) | Edge sorting plus Union-Find operations |
| Prim (binary Min-Heap) | O((V + E) log E) | Heap may hold multiple candidate entries |
| Dijkstra (binary Min-Heap) | O((V + E) log E) | Lazy heap entries |
| Floyd–Warshall | O(V³) | O(V²) memory for distance and next-hop matrices |

## Output screenshots

The following screenshots are supplied as visual examples of the console run. Some screenshots show an earlier test run with different location names/data; the executable project and `data/city.txt` in this repository use the UrbanGridPlanner dataset above.

### Location directory and hashing

![Location search](screenshots/location-directory-search.webp)
![Hash table](screenshots/hash-table.webp)
![Location add](screenshots/location-directory-add.webp)
![Location delete](screenshots/location-directory-delete.webp)

### Fibre network planning

![Prim output](screenshots/prim-mst.png)
![Kruskal output](screenshots/kruskal-mst.png)

### Emergency dispatch

![Emergency dispatch](screenshots/emergency-dispatch.webp)
![Emergency road closure](screenshots/emergency-closure.webp)

### Fire station planner

![Floyd Warshall table](screenshots/floyd-warshall.webp)
![Floyd Warshall path](screenshots/floyd-warshall-path.webp)

### Exit

![Exit screen](screenshots/exit.webp)

## Notes

- This is an educational console project, not a real emergency-response system.
- Roads are undirected and all road lengths must be non-negative.
- If the graph is disconnected, spanning-tree modules report that a complete spanning tree cannot be formed.
- Before submission, run each menu option in your own Eclipse environment and capture fresh screenshots of the final dataset. Review the code and be prepared to explain each algorithm during your lab evaluation.
