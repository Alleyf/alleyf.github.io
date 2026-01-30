# Graph Algorithms

## Graph Representation

```java
// Adjacency list
Map<Integer, List<Integer>> graph = new HashMap<>();

// Add edge
void addEdge(int u, int v) {
    graph.computeIfAbsent(u, k -> new ArrayList<>()).add(v);
    graph.computeIfAbsent(v, k -> new ArrayList<>()).add(u); // Undirected
}

// Adjacency matrix (for dense graphs)
int[][] graph = new int[n][n];
```

## Graph Traversal

### DFS

```java
void dfs(int node, Map<Integer, List<Integer>> graph, Set<Integer> visited) {
    visited.add(node);
    System.out.println(node);
    
    for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
        if (!visited.contains(neighbor)) {
            dfs(neighbor, graph, visited);
        }
    }
}

// Iterative DFS
void dfsIterative(int start, Map<Integer, List<Integer>> graph) {
    Set<Integer> visited = new HashSet<>();
    Stack<Integer> stack = new Stack<>();
    stack.push(start);
    
    while (!stack.isEmpty()) {
        int node = stack.pop();
        if (visited.contains(node)) continue;
        visited.add(node);
        System.out.println(node);
        
        for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                stack.push(neighbor);
            }
        }
    }
}
```

### BFS

```java
void bfs(int start, Map<Integer, List<Integer>> graph) {
    Set<Integer> visited = new HashSet<>();
    Queue<Integer> queue = new LinkedList<>();
    queue.offer(start);
    visited.add(start);
    
    while (!queue.isEmpty()) {
        int node = queue.poll();
        System.out.println(node);
        
        for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                queue.offer(neighbor);
                visited.add(neighbor);
            }
        }
    }
}
```

## Cycle Detection

```java
// Directed graph (using DFS states)
boolean hasCycleDirected(int n, int[][] edges) {
    Map<Integer, List<Integer>> graph = buildGraph(n, edges);
    int[] state = new int[n]; // 0=unvisited, 1=visiting, 2=visited
    
    for (int i = 0; i < n; i++) {
        if (state[i] == 0 && dfsHasCycle(i, graph, state)) {
            return true;
        }
    }
    return false;
}

boolean dfsHasCycle(int node, Map<Integer, List<Integer>> graph, int[] state) {
    if (state[node] == 1) return true;  // Back edge found
    if (state[node] == 2) return false; // Already processed
    
    state[node] = 1; // Mark as visiting
    for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
        if (dfsHasCycle(neighbor, graph, state)) return true;
    }
    state[node] = 2; // Mark as visited
    return false;
}

// Undirected graph
boolean hasCycleUndirected(int n, int[][] edges) {
    Map<Integer, List<Integer>> graph = buildGraph(n, edges);
    boolean[] visited = new boolean[n];
    
    for (int i = 0; i < n; i++) {
        if (!visited[i] && dfsHasCycleUndirected(i, -1, graph, visited)) {
            return true;
        }
    }
    return false;
}

boolean dfsHasCycleUndirected(int node, int parent, Map<Integer, List<Integer>> graph, boolean[] visited) {
    visited[node] = true;
    
    for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
        if (!visited[neighbor]) {
            if (dfsHasCycleUndirected(neighbor, node, graph, visited)) return true;
        } else if (neighbor != parent) {
            return true;
        }
    }
    return false;
}
```

## Topological Sort

```java
// Kahn's algorithm (BFS)
List<Integer> topologicalSort(int n, int[][] edges) {
    Map<Integer, List<Integer>> graph = new HashMap<>();
    int[] inDegree = new int[n];
    
    for (int[] edge : edges) {
        graph.computeIfAbsent(edge[0], k -> new ArrayList<>()).add(edge[1]);
        inDegree[edge[1]]++;
    }
    
    Queue<Integer> queue = new LinkedList<>();
    for (int i = 0; i < n; i++) {
        if (inDegree[i] == 0) queue.offer(i);
    }
    
    List<Integer> result = new ArrayList<>();
    while (!queue.isEmpty()) {
        int node = queue.poll();
        result.add(node);
        
        for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            inDegree[neighbor]--;
            if (inDegree[neighbor] == 0) queue.offer(neighbor);
        }
    }
    
    return result.size() == n ? result : new ArrayList<>(); // Empty if cycle exists
}

// DFS-based
List<Integer> topologicalSortDFS(int n, int[][] edges) {
    Map<Integer, List<Integer>> graph = buildGraph(n, edges);
    boolean[] visited = new boolean[n];
    boolean[] visiting = new boolean[n];
    List<Integer> result = new ArrayList<>();
    
    for (int i = 0; i < n; i++) {
        if (!visited[i] && !dfsTopo(i, graph, visited, visiting, result)) {
            return new ArrayList<>(); // Cycle detected
        }
    }
    Collections.reverse(result);
    return result;
}

boolean dfsTopo(int node, Map<Integer, List<Integer>> graph, boolean[] visited, boolean[] visiting, List<Integer> result) {
    if (visiting[node]) return false; // Cycle
    if (visited[node]) return true;
    
    visiting[node] = true;
    for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
        if (!dfsTopo(neighbor, graph, visited, visiting, result)) return false;
    }
    visiting[node] = false;
    visited[node] = true;
    result.add(node);
    return true;
}
```

## Union Find (Disjoint Set)

```java
class UnionFind {
    int[] parent;
    int[] rank;
    int count;
    
    public UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        count = n;
        for (int i = 0; i < n; i++) parent[i] = i;
    }
    
    public int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // Path compression
        }
        return parent[x];
    }
    
    public boolean union(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;
        
        // Union by rank
        if (rank[px] < rank[py]) {
            parent[px] = py;
        } else if (rank[px] > rank[py]) {
            parent[py] = px;
        } else {
            parent[py] = px;
            rank[px]++;
        }
        count--;
        return true;
    }
    
    public boolean connected(int x, int y) {
        return find(x) == find(y);
    }
    
    public int getCount() {
        return count;
    }
}

// Number of provinces
int findCircleNum(int[][] isConnected) {
    int n = isConnected.length;
    UnionFind uf = new UnionFind(n);
    
    for (int i = 0; i < n; i++) {
        for (int j = i + 1; j < n; j++) {
            if (isConnected[i][j] == 1) {
                uf.union(i, j);
            }
        }
    }
    return uf.getCount();
}
```

## Dijkstra (Shortest Path)

```java
// Standard Dijkstra
int dijkstra(int n, int[][] edges, int start, int end) {
    Map<Integer, List<int[]>> graph = new HashMap<>();
    for (int[] edge : edges) {
        graph.computeIfAbsent(edge[0], k -> new ArrayList<>()).add(new int[]{edge[1], edge[2]});
    }
    
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[start] = 0;
    
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    pq.offer(new int[]{start, 0});
    
    while (!pq.isEmpty()) {
        int[] curr = pq.poll();
        int node = curr[0], d = curr[1];
        
        if (d > dist[node]) continue;
        if (node == end) return d;
        
        for (int[] neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            int next = neighbor[0], weight = neighbor[1];
            if (dist[node] + weight < dist[next]) {
                dist[next] = dist[node] + weight;
                pq.offer(new int[]{next, dist[next]});
            }
        }
    }
    return dist[end] == Integer.MAX_VALUE ? -1 : dist[end];
}

// Network delay time
int networkDelayTime(int[][] times, int n, int k) {
    Map<Integer, List<int[]>> graph = new HashMap<>();
    for (int[] time : times) {
        graph.computeIfAbsent(time[0], x -> new ArrayList<>()).add(new int[]{time[1], time[2]});
    }
    
    int[] dist = new int[n + 1];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[k] = 0;
    
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    pq.offer(new int[]{k, 0});
    
    while (!pq.isEmpty()) {
        int[] curr = pq.poll();
        int node = curr[0], d = curr[1];
        if (d > dist[node]) continue;
        
        for (int[] neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            int next = neighbor[0], weight = neighbor[1];
            if (dist[node] + weight < dist[next]) {
                dist[next] = dist[node] + weight;
                pq.offer(new int[]{next, dist[next]});
            }
        }
    }
    
    int max = 0;
    for (int i = 1; i <= n; i++) {
        if (dist[i] == Integer.MAX_VALUE) return -1;
        max = Math.max(max, dist[i]);
    }
    return max;
}
```

## Minimum Spanning Tree

### Kruskal's Algorithm

```java
int kruskal(int n, int[][] edges) {
    // edges: [u, v, weight]
    Arrays.sort(edges, (a, b) -> a[2] - b[2]);
    
    UnionFind uf = new UnionFind(n);
    int mstWeight = 0;
    int edgesUsed = 0;
    
    for (int[] edge : edges) {
        if (uf.union(edge[0], edge[1])) {
            mstWeight += edge[2];
            edgesUsed++;
            if (edgesUsed == n - 1) break;
        }
    }
    
    return edgesUsed == n - 1 ? mstWeight : -1;
}
```

### Prim's Algorithm

```java
int prim(int n, int[][] edges) {
    Map<Integer, List<int[]>> graph = new HashMap<>();
    for (int[] edge : edges) {
        graph.computeIfAbsent(edge[0], k -> new ArrayList<>()).add(new int[]{edge[1], edge[2]});
        graph.computeIfAbsent(edge[1], k -> new ArrayList<>()).add(new int[]{edge[0], edge[2]});
    }
    
    boolean[] visited = new boolean[n];
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    pq.offer(new int[]{0, 0}); // [node, weight]
    
    int mstWeight = 0;
    int edgesUsed = 0;
    
    while (!pq.isEmpty() && edgesUsed < n) {
        int[] curr = pq.poll();
        int node = curr[0], weight = curr[1];
        
        if (visited[node]) continue;
        visited[node] = true;
        mstWeight += weight;
        edgesUsed++;
        
        for (int[] neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (!visited[neighbor[0]]) {
                pq.offer(neighbor);
            }
        }
    }
    
    return edgesUsed == n ? mstWeight : -1;
}
```

## Bipartite Graph Check

```java
boolean isBipartite(int[][] graph) {
    int n = graph.length;
    int[] colors = new int[n]; // 0=uncolored, 1=color1, -1=color2
    
    for (int i = 0; i < n; i++) {
        if (colors[i] != 0) continue;
        
        Queue<Integer> queue = new LinkedList<>();
        queue.offer(i);
        colors[i] = 1;
        
        while (!queue.isEmpty()) {
            int node = queue.poll();
            for (int neighbor : graph[node]) {
                if (colors[neighbor] == colors[node]) return false;
                if (colors[neighbor] == 0) {
                    colors[neighbor] = -colors[node];
                    queue.offer(neighbor);
                }
            }
        }
    }
    return true;
}
```

## Eulerian Path/Circuit

```java
// Hierholzer's algorithm
List<Integer> findEulerianPath(int n, int[][] edges) {
    Map<Integer, PriorityQueue<Integer>> graph = new HashMap<>();
    int[] inDegree = new int[n];
    int[] outDegree = new int[n];
    
    for (int[] edge : edges) {
        graph.computeIfAbsent(edge[0], k -> new PriorityQueue<>()).offer(edge[1]);
        outDegree[edge[0]]++;
        inDegree[edge[1]]++;
    }
    
    // Find start node
    int start = 0;
    for (int i = 0; i < n; i++) {
        if (outDegree[i] - inDegree[i] == 1) {
            start = i;
            break;
        }
    }
    
    LinkedList<Integer> result = new LinkedList<>();
    dfsEuler(start, graph, result);
    return result;
}

void dfsEuler(int node, Map<Integer, PriorityQueue<Integer>> graph, LinkedList<Integer> result) {
    PriorityQueue<Integer> neighbors = graph.getOrDefault(node, new PriorityQueue<>());
    while (!neighbors.isEmpty()) {
        int next = neighbors.poll();
        dfsEuler(next, graph, result);
    }
    result.addFirst(node);
}
```

## Common Applications

1. **Course Schedule**: Topological sort
2. **Alien Dictionary**: Topological sort with character ordering
3. **Redundant Connection**: Union find
4. **Cheapest Flights**: Dijkstra with k stops constraint
5. **Evaluate Division**: Union find with weights
