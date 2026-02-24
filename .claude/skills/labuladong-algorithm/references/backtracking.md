# Backtracking & DFS Frameworks

## Core Framework

```java
/* Backtracking template */
void backtrack(Path path, ChoiceList choices) {
    if (meetsEndCondition(path)) {
        result.add(new Path(path));
        return;
    }
    
    for (Choice choice : choices) {
        makeChoice(path, choice);
        backtrack(path, choices);
        undoChoice(path, choice);
    }
}
```

**Three key elements:**
1. **Path**: Choices already made
2. **Choice list**: Current available choices
3. **End condition**: Decision tree base case

## Permutations

```java
List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    List<Integer> path = new ArrayList<>();
    boolean[] used = new boolean[nums.length];
    backtrack(nums, used, path, result);
    return result;
}

void backtrack(int[] nums, boolean[] used, List<Integer> path, List<List<Integer>> result) {
    if (path.size() == nums.length) {
        result.add(new ArrayList<>(path));
        return;
    }
    
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        
        used[i] = true;
        path.add(nums[i]);
        backtrack(nums, used, path, result);
        path.remove(path.size() - 1);
        used[i] = false;
    }
}
```

## Combinations

```java
List<List<Integer>> combine(int n, int k) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(1, n, k, new ArrayList<>(), result);
    return result;
}

void backtrack(int start, int n, int k, List<Integer> path, List<List<Integer>> result) {
    if (path.size() == k) {
        result.add(new ArrayList<>(path));
        return;
    }
    
    // Pruning: only need (k - path.size()) more elements
    for (int i = start; i <= n - (k - path.size()) + 1; i++) {
        path.add(i);
        backtrack(i + 1, n, k, path, result);
        path.remove(path.size() - 1);
    }
}
```

## Subsets

```java
List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}

void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
    result.add(new ArrayList<>(path));
    
    for (int i = start; i < nums.length; i++) {
        path.add(nums[i]);
        backtrack(nums, i + 1, path, result);
        path.remove(path.size() - 1);
    }
}

// With duplicates
List<List<Integer>> subsetsWithDup(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> result = new ArrayList<>();
    backtrack(nums, 0, new ArrayList<>(), result);
    return result;
}

void backtrack(int[] nums, int start, List<Integer> path, List<List<Integer>> result) {
    result.add(new ArrayList<>(path));
    
    for (int i = start; i < nums.length; i++) {
        if (i > start && nums[i] == nums[i - 1]) continue; // Skip duplicates
        path.add(nums[i]);
        backtrack(nums, i + 1, path, result);
        path.remove(path.size() - 1);
    }
}
```

## N-Queens

```java
List<List<String>> solveNQueens(int n) {
    List<List<String>> result = new ArrayList<>();
    char[][] board = new char[n][n];
    for (char[] row : board) Arrays.fill(row, '.');
    backtrack(board, 0, result);
    return result;
}

void backtrack(char[][] board, int row, List<List<String>> result) {
    if (row == board.length) {
        result.add(construct(board));
        return;
    }
    
    for (int col = 0; col < board.length; col++) {
        if (!isValid(board, row, col)) continue;
        
        board[row][col] = 'Q';
        backtrack(board, row + 1, result);
        board[row][col] = '.';
    }
}

boolean isValid(char[][] board, int row, int col) {
    int n = board.length;
    // Check column
    for (int i = 0; i < row; i++) {
        if (board[i][col] == 'Q') return false;
    }
    // Check upper-left diagonal
    for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
        if (board[i][j] == 'Q') return false;
    }
    // Check upper-right diagonal
    for (int i = row - 1, j = col + 1; i >= 0 && j < n; i--, j++) {
        if (board[i][j] == 'Q') return false;
    }
    return true;
}
```

## Sudoku Solver

```java
void solveSudoku(char[][] board) {
    backtrack(board);
}

boolean backtrack(char[][] board) {
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            if (board[i][j] != '.') continue;
            
            for (char c = '1'; c <= '9'; c++) {
                if (!isValid(board, i, j, c)) continue;
                
                board[i][j] = c;
                if (backtrack(board)) return true;
                board[i][j] = '.';
            }
            return false; // No valid choice found
        }
    }
    return true; // All cells filled
}

boolean isValid(char[][] board, int row, int col, char c) {
    for (int i = 0; i < 9; i++) {
        if (board[row][i] == c) return false;
        if (board[i][col] == c) return false;
        if (board[(row/3)*3 + i/3][(col/3)*3 + i%3] == c) return false;
    }
    return true;
}
```

## Island Problems (Flood Fill)

```java
// Number of islands
int numIslands(char[][] grid) {
    int count = 0;
    for (int i = 0; i < grid.length; i++) {
        for (int j = 0; j < grid[0].length; j++) {
            if (grid[i][j] == '1') {
                count++;
                dfs(grid, i, j);
            }
        }
    }
    return count;
}

void dfs(char[][] grid, int i, int j) {
    if (i < 0 || j < 0 || i >= grid.length || j >= grid[0].length) return;
    if (grid[i][j] != '1') return;
    
    grid[i][j] = '0'; // Mark as visited
    dfs(grid, i + 1, j);
    dfs(grid, i - 1, j);
    dfs(grid, i, j + 1);
    dfs(grid, i, j - 1);
}

// Max area of island
int maxAreaOfIsland(int[][] grid) {
    int maxArea = 0;
    for (int i = 0; i < grid.length; i++) {
        for (int j = 0; j < grid[0].length; j++) {
            if (grid[i][j] == 1) {
                maxArea = Math.max(maxArea, dfs(grid, i, j));
            }
        }
    }
    return maxArea;
}

int dfs(int[][] grid, int i, int j) {
    if (i < 0 || j < 0 || i >= grid.length || j >= grid[0].length) return 0;
    if (grid[i][j] == 0) return 0;
    
    grid[i][j] = 0;
    return 1 + dfs(grid, i + 1, j) + dfs(grid, i - 1, j)
             + dfs(grid, i, j + 1) + dfs(grid, i, j - 1);
}
```

## Generate Parentheses

```java
List<String> generateParenthesis(int n) {
    List<String> result = new ArrayList<>();
    backtrack(result, new StringBuilder(), 0, 0, n);
    return result;
}

void backtrack(List<String> result, StringBuilder curr, int open, int close, int max) {
    if (curr.length() == max * 2) {
        result.add(curr.toString());
        return;
    }
    
    if (open < max) {
        curr.append('(');
        backtrack(result, curr, open + 1, close, max);
        curr.deleteCharAt(curr.length() - 1);
    }
    if (close < open) {
        curr.append(')');
        backtrack(result, curr, open, close + 1, max);
        curr.deleteCharAt(curr.length() - 1);
    }
}
```

## Key Techniques

### 1. Pruning (剪枝)

Skip invalid paths early to reduce search space:

```java
for (int i = start; i < n; i++) {
    if (isInvalid(path, i)) continue; // Prune
    makeChoice();
    backtrack();
    undoChoice();
}
```

### 2. Handling Duplicates

Sort first, then skip consecutive duplicates:

```java
Arrays.sort(nums);
for (int i = start; i < nums.length; i++) {
    if (i > start && nums[i] == nums[i - 1]) continue;
    // ...
}
```

### 3. Two Perspectives

**Box perspective** (choose for each position):
```java
// N-Queens: for each row, try all columns
for (int col = 0; col < n; col++) {
    placeQueen(row, col);
    backtrack(row + 1);
    removeQueen(row, col);
}
```

**Item perspective** (choose for each item):
```java
// Subsets: for each number, choose to include or not
for (int i = start; i < nums.length; i++) {
    include(nums[i]);
    backtrack(i + 1);
    exclude(nums[i]);
}
```

## Complexity Analysis

- **Time**: O(N!) for permutations, O(2^N) for subsets
- **Space**: O(N) for recursion stack

## Common Mistakes

1. **Reference vs Value**: Always create new list when adding to result
2. **Base case order**: Check end condition before exploring choices
3. **State reset**: Always undo choice after recursion
4. **Duplicate handling**: Sort array first when handling duplicates
