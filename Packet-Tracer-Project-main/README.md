Here is a professionally styled, comprehensive `README.md` file for your **Swift-Ex Logistics Engine** project repository. It includes all the architecture details, complexities, and features directly from your report so it stands out beautifully on GitHub.

```markdown
# Swift-Ex Logistics Engine 🚚💨

An advanced, high-performance C++ simulation engine designed to automate real-world courier workflows[cite: 1]. The system features secure user access, priority-based parcel scheduling, real-time tracking, dynamic pathfinding with obstacle rerouting, and programmatic exception handling[cite: 1].

Built entirely **without relying on Standard Template Library (STL) containers**, this repository serves as a robust implementation of core Data Structures and Algorithms (DSA) optimized for operational scale[cite: 1].

---

## 🚀 Key Features

* **Priority-Based Dispatching** — Automatically queues and sorts cargo using an array-based binary Min-Heap to ensure highest priority shipments exit the hub first[cite: 1].
* **Dynamic Route Optimization** — Computes optimal, lowest-cost geographic delivery paths across a 6-zone layout using a custom Dijkstra’s algorithm implementation[cite: 1].
* **Real-Time Obstacle Rerouting** — Allows immediate terminal-driven road blockages/openings with automated instant path recalculation and ETA updating[cite: 1].
* **O(1) Rapid Registry Lookup** — Houses an array-chained Hash Table consisting of 101 prime buckets for high-speed parcel metadata retrieval and updates[cite: 1].
* **Granular Trace & Audit System** — Employs a Singly Linked List configuration per parcel to store continuous, chronological status history while actively searching for and correcting priority inversions[cite: 1].
* **Secure Console Environment** — Features a strict `getch()` password masking terminal interface with a 3-attempt hard system lockout[cite: 1].
* **Persistent Storage Architecture** — Implements an automatic file-stream system (`swift_manifest.txt`) providing complete operational persistence across reboots[cite: 1].

---

## 🏙️ Network Grid Topology

The network consists of **6 primary distribution zones (0-5)** configured with the following baseline edge distances[cite: 1]:

* **[0] Central Hub** $\rightarrow$ Connected to: North (10 km), East (12 km)[cite: 1]
* **[1] North Zone** $\rightarrow$ Connected to: Hub (10 km), South (15 km)[cite: 1]
* **[2] South Zone** $\rightarrow$ Connected to: North (15 km), West (10 km)[cite: 1]
* **[3] East Zone** $\rightarrow$ Connected to: Hub (12 km), Suburbs (25 km)[cite: 1]
* **[4] West Zone** $\rightarrow$ Connected to: South (10 km), Suburbs (8 km)[cite: 1]
* **[5] Suburbs** $\rightarrow$ Connected to: East (25 km), West (8 km)[cite: 1]

> **ETA Formula:** $\text{Time (minutes)} = \text{Distance (km)} \times 12$[cite: 1]

---

## 🧠 Architectural Overview & Complexities

The system follows a strict modular structure dividing operational scopes safely without memory cross-contamination[cite: 1]:

| Module | Core Responsibility | Key Data Structure | Algorithmic Complexity |
| :--- | :--- | :--- | :--- |
| **Security Module** | Authentication & Masking[cite: 1] | Character Stream (`getch()`)[cite: 1] | $O(1)$ Access[cite: 1] |
| **Sorting Hub** | Priority Processing Queue[cite: 1] | Binary Min-Heap[cite: 1] | $O(\log n)$ Insertion/Extraction[cite: 1] |
| **Registry Module** | High-speed Indexing & Search[cite: 1] | Hash Table (101 Buckets)[cite: 1] | $O(1)$ Average Lookup[cite: 1] |
| **Tracking Module** | Lifecycle History Retention[cite: 1] | Singly Linked List[cite: 1] | $O(1)$ Add Event[cite: 1] |
| **Routing Engine** | Shortest-Path Calculation[cite: 1] | Graph (Adjacency List)[cite: 1] | $O(V^2)$ via Dijkstra[cite: 1] |

---

## 🛠️ Installation & Compilation

### Prerequisites
* GCC Compiler (`g++`) supporting **C++11** or higher[cite: 1].
* Windows OS terminal환경 (uses `<windows.h>` for console management and delays)[cite: 1].

### Step-by-Step Execution
1. Clone your GitHub repository to your local drive.
2. Open your terminal inside the directory containing the source files and compile via:
   ```bash
   g++ -std=c++11 main.cpp -o swift_ex_engine

```

3. Run the compiled executable:
```bash
./swift_ex_engine

```



---

## 🎮 Navigation Commands

Upon passing the security screen (Default Key: `admin123`), users access a menu-driven terminal workspace supporting these actions:

1. **`[ADD] Shipment`** — Enlists a unique parcel tracking ID, explicit priority integer (1-3), structural weight, and its targeted destination zone.


2. **`[DISPATCH] Next Cargo`** — Extracts the supreme priority element from the heap array and paths it forward.


3. **`[TRACK] Search ID`** — Queries the Hash Table registry to display the complete historical event log of a parcel.


4. **`[AUDIT] Missing Items`** — Scans the manifest tracking network to locate stalled items or flag potential priority inversions.


5. **`[GRID] Network Map`** — Renders the comprehensive network mapping topology along with real-time route path block statuses.


6. **`[BLOCK/OPEN] Road`** — Toggles edge accessibility variables between two zones to force immediate alternative path re-routing.


7. **`[FORCE] Manual ID`** — Explicitly overrides priority parameters to target a standalone item for immediate terminal dispatch.


8. **`[ETA] Live Distance`** — Evaluates live path status to estimate the arrival minute metrics based on remaining kilometers.


9. **`[EXIT] Save & Off`** — Safely dumps internal records to text files and securely breaks system loops.



---








### Author



* **Sidra Attique**






