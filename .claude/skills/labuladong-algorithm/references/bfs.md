# BFS Framework & Applications

## Core Template

```java
/* BFS template */
int bfs(Node start, Node target) {
    Queue<Node> queue = new LinkedList<>();
    Set<Node> visited = new HashSet<>();
    
    queue.offer(start);
    visited.add(start);
    int step = 0;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        
        for (int i = 0; i < size; i++) {
            Node cur = queue.poll();
            
            if (cur.equals(target)) {
                return step;
            }
            
            for (Node neighbor : cur.neighbors()) {
                if (!visited.contains(neighbor)) {
                    queue.offer(neighbor);
                    visited.add(neighbor);
                }
            }
        }
        step++;
    }
    return -1; // Not found
}
```

## Binary Tree Level Order

```java
List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        int levelSize = queue.size();
        List<Integer> level = new ArrayList<>();
        
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}

// Right side view
List<Integer> rightSideView(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;
    
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            if (i == size - 1) result.add(node.val);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
    }
    return result;
}
```

## Shortest Path in Grid

```java
// Minimum path sum (can only move right/down)
int minPathSum(int[][] grid) {
    int m = grid.length, n = grid[0].length;
    int[][] dp = new int[m][n];
    dp[0][0] = grid[0][0];
    
    for (int i = 1; i < m; i++) dp[i][0] = dp[i-1][0] + grid[i][0];
    for (int j = 1; j < n; j++) dp[0][j] = dp[0][j-1] + grid[0][j];
    
    for (int i = 1; i < m; i++) {
        for (int j = 1; j < n; j++) {
            dp[i][j] = Math.min(dp[i-1][j], dp[i][j-1]) + grid[i][j];
        }
    }
    return dp[m-1][n-1];
}

// Shortest path in binary matrix (8 directions)
int shortestPathBinaryMatrix(int[][] grid) {
    int n = grid.length;
    if (grid[0][0] == 1 || grid[n-1][n-1] == 1) return -1;
    
    int[][] directions = {{-1,-1},{-1,0},{-1,1},{0,-1},{0,1},{1,-1},{1,0},{1,1}};
    Queue<int[]> queue = new LinkedList<>();
    queue.offer(new int[]{0, 0});
    grid[0][0] = 1;
    int steps = 1;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            int[] cur = queue.poll();
            if (cur[0] == n-1 && cur[1] == n-1) return steps;
            
            for (int[] dir : directions) {
                int x = cur[0] + dir[0], y = cur[1] + dir[1];
                if (x >= 0 && x < n && y >= 0 && y < n && grid[x][y] == 0) {
                    queue.offer(new int[]{x, y});
                    grid[x][y] = 1; // Mark visited
                }
            }
        }
        steps++;
    }
    return -1;
}
```

## Word Ladder

```java
int ladderLength(String beginWord, String endWord, List<String> wordList) {
    Set<String> wordSet = new HashSet<>(wordList);
    if (!wordSet.contains(endWord)) return 0;
    
    Queue<String> queue = new LinkedList<>();
    queue.offer(beginWord);
    int steps = 1;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            String word = queue.poll();
            if (word.equals(endWord)) return steps;
            
            for (int j = 0; j < word.length(); j++) {
                for (char c = 'a'; c <= 'z'; c++) {
                    String next = word.substring(0, j) + c + word.substring(j + 1);
                    if (wordSet.contains(next)) {
                        queue.offer(next);
                        wordSet.remove(next);
                    }
                }
            }
        }
        steps++;
    }
    return 0;
}

// Bidirectional BFS (optimized)
int ladderLengthBidirectional(String beginWord, String endWord, List<String> wordList) {
    Set<String> wordSet = new HashSet<>(wordList);
    if (!wordSet.contains(endWord)) return 0;
    
    Set<String> beginSet = new HashSet<>();
    Set<String> endSet = new HashSet<>();
    beginSet.add(beginWord);
    endSet.add(endWord);
    int steps = 1;
    
    while (!beginSet.isEmpty() && !endSet.isEmpty()) {
        if (beginSet.size() > endSet.size()) {
            Set<String> temp = beginSet;
            beginSet = endSet;
            endSet = temp;
        }
        
        Set<String> nextSet = new HashSet<>();
        for (String word : beginSet) {
            for (int j = 0; j < word.length(); j++) {
                for (char c = 'a'; c <= 'z'; c++) {
                    String next = word.substring(0, j) + c + word.substring(j + 1);
                    if (endSet.contains(next)) return steps + 1;
                    if (wordSet.contains(next)) {
                        nextSet.add(next);
                        wordSet.remove(next);
                    }
                }
            }
        }
        beginSet = nextSet;
        steps++;
    }
    return 0;
}
```

## Sliding Puzzle

```java
int slidingPuzzle(int[][] board) {
    String target = "123450";
    StringBuilder start = new StringBuilder();
    for (int[] row : board) {
        for (int num : row) start.append(num);
    }
    
    int[][] neighbors = {{1,3},{0,2,4},{1,5},{0,4},{1,3,5},{2,4}};
    
    Queue<String> queue = new LinkedList<>();
    Set<String> visited = new HashSet<>();
    queue.offer(start.toString());
    visited.add(start.toString());
    int steps = 0;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            String cur = queue.poll();
            if (cur.equals(target)) return steps;
            
            int zeroIdx = cur.indexOf('0');
            for (int neighbor : neighbors[zeroIdx]) {
                String next = swap(cur, zeroIdx, neighbor);
                if (!visited.contains(next)) {
                    queue.offer(next);
                    visited.add(next);
                }
            }
        }
        steps++;
    }
    return -1;
}

String swap(String s, int i, int j) {
    char[] chars = s.toCharArray();
    char temp = chars[i];
    chars[i] = chars[j];
    chars[j] = temp;
    return new String(chars);
}
```

## Open the Lock

```java
int openLock(String[] deadends, String target) {
    Set<String> dead = new HashSet<>(Arrays.asList(deadends));
    if (dead.contains("0000")) return -1;
    if (target.equals("0000")) return 0;
    
    Queue<String> queue = new LinkedList<>();
    queue.offer("0000");
    dead.add("0000");
    int steps = 0;
    
    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            String cur = queue.poll();
            if (cur.equals(target)) return steps;
            
            for (int j = 0; j < 4; j++) {
                char c = cur.charAt(j);
                String up = cur.substring(0, j) + (c == '9' ? '0' : c - '0' + 1) + cur.substring(j + 1);
                String down = cur.substring(0, j) + (c == '0' ? '9' : c - '0' - 1) + cur.substring(j + 1);
                
                if (!dead.contains(up)) {
                    queue.offer(up);
                    dead.add(up);
                }
                if (!dead.contains(down)) {
                    queue.offer(down);
                    dead.add(down);
                }
            }
        }
        steps++;
    }
    return -1;
}
```

## Key Differences: BFS vs DFS

| Feature | BFS | DFS |
|---------|-----|-----|
| **Data structure** | Queue | Stack (recursion) |
| **Use case** | Shortest path, level order | All paths, backtracking |
| **Time** | O(V + E) | O(V + E) |
| **Space** | O(V) worst case | O(H) height of tree |
| **Completeness** | Always finds shortest | May not find shortest |

## Optimization: Bidirectional BFS

When target is known, search from both ends:
- Reduces search space from O(b^d) to O(b^(d/2))
- b = branching factor, d = depth
- Always expand the smaller frontier

## Common Mistakes

1. **Not marking visited**: Causes infinite loops
2. **Wrong step counting**: Increment after processing level
3. **State representation**: Use immutable keys for visited set
4. **Bidirectional termination**: Check intersection, not equality
