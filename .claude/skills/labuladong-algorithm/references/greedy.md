# Greedy Algorithm Patterns

## Core Principle

**Greedy choice property**: Local optimal choices lead to global optimum.

**When to use**: Problems with optimal substructure where greedy choice is provably correct.

## Common Patterns

### 1. Interval Scheduling

```java
// Maximum number of non-overlapping intervals
int eraseOverlapIntervals(int[][] intervals) {
    if (intervals.length == 0) return 0;
    
    // Sort by end time
    Arrays.sort(intervals, (a, b) -> a[1] - b[1]);
    
    int count = 1;
    int end = intervals[0][1];
    
    for (int i = 1; i < intervals.length; i++) {
        if (intervals[i][0] >= end) {
            count++;
            end = intervals[i][1];
        }
    }
    
    return intervals.length - count;
}

// Minimum number of arrows to burst balloons
int findMinArrowShots(int[][] points) {
    if (points.length == 0) return 0;
    
    Arrays.sort(points, (a, b) -> Integer.compare(a[1], b[1]));
    
    int arrows = 1;
    long end = points[0][1];
    
    for (int i = 1; i < points.length; i++) {
        if (points[i][0] > end) {
            arrows++;
            end = points[i][1];
        }
    }
    
    return arrows;
}

// Meeting rooms II (minimum rooms needed)
int minMeetingRooms(int[][] intervals) {
    if (intervals.length == 0) return 0;
    
    int n = intervals.length;
    int[] starts = new int[n];
    int[] ends = new int[n];
    
    for (int i = 0; i < n; i++) {
        starts[i] = intervals[i][0];
        ends[i] = intervals[i][1];
    }
    
    Arrays.sort(starts);
    Arrays.sort(ends);
    
    int rooms = 0;
    int endPtr = 0;
    
    for (int i = 0; i < n; i++) {
        if (starts[i] < ends[endPtr]) {
            rooms++;
        } else {
            endPtr++;
        }
    }
    
    return rooms;
}
```

### 2. Gas Station

```java
// Can complete circuit
int canCompleteCircuit(int[] gas, int[] cost) {
    int n = gas.length;
    int totalTank = 0, currTank = 0, start = 0;
    
    for (int i = 0; i < n; i++) {
        totalTank += gas[i] - cost[i];
        currTank += gas[i] - cost[i];
        
        if (currTank < 0) {
            start = i + 1;
            currTank = 0;
        }
    }
    
    return totalTank >= 0 ? start : -1;
}
```

### 3. Jump Game

```java
// Can reach end
boolean canJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > maxReach) return false;
        maxReach = Math.max(maxReach, i + nums[i]);
    }
    return true;
}

// Minimum jumps to reach end
int jump(int[] nums) {
    int jumps = 0, currEnd = 0, farthest = 0;
    
    for (int i = 0; i < nums.length - 1; i++) {
        farthest = Math.max(farthest, i + nums[i]);
        
        if (i == currEnd) {
            jumps++;
            currEnd = farthest;
        }
    }
    
    return jumps;
}
```

### 4. Assign Cookies

```java
int findContentChildren(int[] g, int[] s) {
    Arrays.sort(g);
    Arrays.sort(s);
    
    int child = 0, cookie = 0;
    
    while (child < g.length && cookie < s.length) {
        if (s[cookie] >= g[child]) {
            child++;
        }
        cookie++;
    }
    
    return child;
}
```

### 5. Partition Labels

```java
List<Integer> partitionLabels(String s) {
    int[] last = new int[26];
    for (int i = 0; i < s.length(); i++) {
        last[s.charAt(i) - 'a'] = i;
    }
    
    List<Integer> result = new ArrayList<>();
    int start = 0, end = 0;
    
    for (int i = 0; i < s.length(); i++) {
        end = Math.max(end, last[s.charAt(i) - 'a']);
        if (i == end) {
            result.add(end - start + 1);
            start = end + 1;
        }
    }
    
    return result;
}
```

### 6. Reconstruct Queue by Height

```java
int[][] reconstructQueue(int[][] people) {
    // Sort by height descending, then by k ascending
    Arrays.sort(people, (a, b) -> {
        if (a[0] != b[0]) return b[0] - a[0];
        return a[1] - b[1];
    });
    
    List<int[]> result = new ArrayList<>();
    for (int[] person : people) {
        result.add(person[1], person);
    }
    
    return result.toArray(new int[0][]);
}
```

### 7. Candy Distribution

```java
int candy(int[] ratings) {
    int n = ratings.length;
    int[] candies = new int[n];
    Arrays.fill(candies, 1);
    
    // Left to right
    for (int i = 1; i < n; i++) {
        if (ratings[i] > ratings[i - 1]) {
            candies[i] = candies[i - 1] + 1;
        }
    }
    
    // Right to left
    for (int i = n - 2; i >= 0; i--) {
        if (ratings[i] > ratings[i + 1]) {
            candies[i] = Math.max(candies[i], candies[i + 1] + 1);
        }
    }
    
    int total = 0;
    for (int c : candies) total += c;
    return total;
}
```

### 8. Monotone Increasing Digits

```java
int monotoneIncreasingDigits(int n) {
    char[] digits = String.valueOf(n).toCharArray();
    int marker = digits.length;
    
    for (int i = digits.length - 1; i > 0; i--) {
        if (digits[i] < digits[i - 1]) {
            marker = i;
            digits[i - 1]--;
        }
    }
    
    for (int i = marker; i < digits.length; i++) {
        digits[i] = '9';
    }
    
    return Integer.parseInt(new String(digits));
}
```

### 9. Remove K Digits

```java
String removeKdigits(String num, int k) {
    if (k == num.length()) return "0";
    
    Stack<Character> stack = new Stack<>();
    
    for (char c : num.toCharArray()) {
        while (k > 0 && !stack.isEmpty() && stack.peek() > c) {
            stack.pop();
            k--;
        }
        stack.push(c);
    }
    
    // Remove remaining k digits from end
    while (k > 0) {
        stack.pop();
        k--;
    }
    
    // Build result
    StringBuilder sb = new StringBuilder();
    while (!stack.isEmpty()) {
        sb.append(stack.pop());
    }
    sb.reverse();
    
    // Remove leading zeros
    while (sb.length() > 1 && sb.charAt(0) == '0') {
        sb.deleteCharAt(0);
    }
    
    return sb.toString();
}
```

## Greedy vs DP

| Feature | Greedy | Dynamic Programming |
|---------|--------|---------------------|
| **Decision** | Make best local choice | Consider all subproblems |
| **Optimality** | Not always optimal | Always optimal |
| **Speed** | Faster (usually O(n log n)) | Slower (usually O(n²) or O(2^n)) |
| **Proof** | Need to prove greedy choice property | Optimal substructure |
| **Examples** | Interval scheduling, Huffman | Knapsack, edit distance |

## When to Use Greedy

1. **Interval problems**: Sort by end time, greedy choice works
2. **Resource allocation**: Local optimal often leads to global optimal
3. **Proof by contradiction**: Assume greedy fails, derive contradiction
4. **Exchange argument**: Can always exchange optimal solution to greedy solution

## Common Mistakes

1. **Assuming greedy works**: Always verify with proof or counterexample
2. **Wrong sorting order**: Critical for interval problems
3. **Missing edge cases**: Empty input, single element
4. **Integer overflow**: Use long for large sums
