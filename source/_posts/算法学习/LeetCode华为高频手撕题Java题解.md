# LeetCode 高频手撕题 · Java 版速刷手册

> 说明：原始清单共 **17 道**题（按做题日期从新到旧排列），以下全部覆盖。
> 全文默认已 `import java.util.*;`；链表/树节点定义见文末附录。
> 每题代码均为「最短 + 最好背」的版本，关键行均有注释。

## 总览速查表

| #   | 题目               | 考点           | 一句话记忆             | 时间             | 空间     |
| --- | ---------------- | ------------ | ----------------- | -------------- | ------ |
| 1   | 1239 串联字符串的最大长度  | 回溯 + 位运算状态压缩 | 26 位掩码判重，DFS 选/不选 | O(2^n)         | O(n)   |
| 2   | 20 有效的括号         | 栈            | 左括号压入对应右括号，弹出比对   | O(n)           | O(n)   |
| 3   | 36 有效的数独         | 哈希/布尔数组去重    | 行、列、宫三组 seen      | O(1)           | O(1)   |
| 4   | 204 计数质数         | 埃氏筛          | 从 i*i 开始划掉倍数      | O(n log log n) | O(n)   |
| 5   | 42 接雨水           | 双指针          | 谁矮先动谁             | O(n)           | O(1)   |
| 6   | 124 二叉树最大路径和     | DFS 后序遍历     | 返回值只给一边，答案可取两边    | O(n)           | O(h)   |
| 7   | 198 打家劫舍         | 动态规划（滚动变量）   | 偷 / 不偷 取 max      | O(n)           | O(1)   |
| 8   | 997 找到小镇的法官      | 图论入度出度       | 出度 0 且入度 n-1      | O(n+m)         | O(n)   |
| 9   | 207 课程表          | 拓扑排序判环       | 能全部出队即无环          | O(n+m)         | O(n+m) |
| 10  | 21 合并两个有序链表      | 双指针 + 哑节点    | 谁小接谁              | O(n+m)         | O(1)   |
| 11  | 647 回文子串         | 中心扩展         | 2n-1 个中心          | O(n²)          | O(1)   |
| 12  | 209 长度最小的子数组     | 滑动窗口         | 达标就缩左边            | O(n)           | O(1)   |
| 13  | 62 不同路径          | 动态规划（一维优化）   | dp[j] += dp[j-1]  | O(mn)          | O(n)   |
| 14  | 1800 最大升序子数组和    | 贪心遍历         | 断了就重开一段           | O(n)           | O(1)   |
| 15  | 238 除自身以外数组的乘积   | 前缀积 + 后缀积    | 两趟扫，不用除法          | O(n)           | O(1)   |
| 16  | 46 全排列           | 回溯           | used 数组 + 撤销现场    | O(n·n!)        | O(n)   |
| 17  | 1493 删掉一个元素后全为 1 | 滑动窗口         | 窗口内最多留 1 个 0      | O(n)           | O(1)   |

---

## 1. LeetCode 1239 串联字符串的最大长度

**考点**：回溯、位运算、状态压缩

**核心思想**：
- 用一个 `int` 的 26 个 bit 表示一个字符串里出现过哪些字母（a→bit0 … z→bit25）。
- 预处理：字符串**自身有重复字母**的直接丢弃（`(mask & bit) != 0` 即重复）。
- 之后只需判断「候选串的掩码 & 当前已选掩码 == 0」，就能 O(1) 判断能不能拼，避免逐字符比对。
- 对每个串做「选 / 不选」的 DFS 回溯。

**复杂度**：时间 O(2^n)（n 为有效串个数，最坏 2^n 个分支），空间 O(n)（递归栈 + 掩码数组）。

```java
class Solution {
    int ans = 0;
    public int maxLength(List<String> arr) {
        List<Integer> masks = new ArrayList<>();
        for (String s : arr) {
            int mask = 0;
            boolean dup = false;
            for (char c : s.toCharArray()) {
                int bit = 1 << (c - 'a');
                if ((mask & bit) != 0) { dup = true; break; } // 自身含重复字符，整体作废
                mask |= bit;
            }
            if (!dup) masks.add(mask); // 只保留无重复字符的串
        }
        dfs(masks, 0, 0, 0);
        return ans;
    }
    // idx：当前决策第几个串；mask：已选字符集合；len：已选总长度
    void dfs(List<Integer> masks, int idx, int mask, int len) {
        if (idx == masks.size()) { ans = Math.max(ans, len); return; }
        dfs(masks, idx + 1, mask, len);                  // 分支一：不选
        int m = masks.get(idx);
        if ((mask & m) == 0)                             // 分支二：与已有字符无交集才可选
            dfs(masks, idx + 1, mask | m, len + Integer.bitCount(m)); // bitCount = 该串长度
    }
}
```

---

## 2. LeetCode 20 有效的括号

**考点**：栈、括号匹配

**核心思想**：遇到左括号，就把**对应的右括号**压栈；遇到右括号时弹出栈顶比对——不匹配或栈空即失败。最后栈必须为空（防止左括号多余）。字符串长度为奇数可提前剪枝。

**复杂度**：时间 O(n)，空间 O(n)。

```java
class Solution {
    public boolean isValid(String s) {
        if (s.length() % 2 == 1) return false;      // 奇数长度必然不匹配
        Deque<Character> stack = new ArrayDeque<>();
        for (char c : s.toCharArray()) {
            if (c == '(')      stack.push(')');      // 压入「期望的右括号」
            else if (c == '[') stack.push(']');
            else if (c == '{') stack.push('}');
            else if (stack.isEmpty() || stack.pop() != c) return false; // 栈空=右括号多余；不等=类型错
        }
        return stack.isEmpty();                      // 栈非空=左括号多余
    }
}
```

---

## 3. LeetCode 36 有效的数独

**考点**：哈希表、矩阵遍历、去重

**核心思想**：一次遍历，维护三组 `boolean[9][9]`：`row[i][num]`、`col[j][num]`、`box[b][num]`，其中宫号 `b = (i/3)*3 + j/3`。任意一组已出现过 → 非法。

**复杂度**：时间 O(81) = O(1)，空间 O(1)。

```java
class Solution {
    public boolean isValidSudoku(char[][] board) {
        boolean[][] row = new boolean[9][9], col = new boolean[9][9], box = new boolean[9][9];
        for (int i = 0; i < 9; i++) {
            for (int j = 0; j < 9; j++) {
                if (board[i][j] == '.') continue;
                int num = board[i][j] - '1';          // '1'~'9' → 0~8
                int b = (i / 3) * 3 + j / 3;          // 所在九宫格编号
                if (row[i][num] || col[j][num] || box[b][num]) return false; // 行/列/宫任一重复
                row[i][num] = col[j][num] = box[b][num] = true;             // 三处同时标记
            }
        }
        return true;                                   // 注意：只判「已填部分」是否冲突，不求解
    }
}
```

---

## 4. LeetCode 204 计数质数

**考点**：埃氏筛、数学

**核心思想**：从 2 开始，若 `i` 仍是质数，就把它的倍数全部划掉；关键优化——从 `i*i` 开始划（`i*2, i*3 …` 已被更小的质数划过）。用 `long` 防 `i*i` 溢出。

**复杂度**：时间 O(n log log n)，空间 O(n)。

```java
class Solution {
    public int countPrimes(int n) {
        boolean[] isPrime = new boolean[n];
        Arrays.fill(isPrime, true);
        int ans = 0;
        for (int i = 2; i < n; i++) {
            if (!isPrime[i]) continue;                 // 已被划掉，不是质数
            ans++;
            if ((long) i * i < n)                      // long 防溢出
                for (int j = i * i; j < n; j += i)     // 从 i*i 开始划掉倍数
                    isPrime[j] = false;
        }
        return ans;
    }
}
```

---

## 5. LeetCode 42 接雨水

**考点**：双指针、单调栈、前后缀最大值

**核心思想（双指针最简版）**：左右指针 + `lMax/rMax` 记录两侧扫过的最大高度。
**谁矮先结算谁**：若 `lMax < rMax`，则位置 `l` 的积水高度一定由左侧最高墙 `lMax` 决定（右侧已有更高的墙兜底），于是 `lMax - height[l]` 就是该柱子的水量，然后 `l++`。反之同理。

**复杂度**：时间 O(n)，空间 O(1)。

```java
class Solution {
    public int trap(int[] height) {
        int l = 0, r = height.length - 1;
        int lMax = 0, rMax = 0, ans = 0;
        while (l < r) {
            lMax = Math.max(lMax, height[l]);          // 更新左侧历史最高
            rMax = Math.max(rMax, height[r]);          // 更新右侧历史最高
            if (lMax < rMax) ans += lMax - height[l++];// 左边界更低：它的水位由 lMax 决定，可结算
            else             ans += rMax - height[r--];// 反之由 rMax 决定
        }
        return ans;
    }
}
```

---

## 6. LeetCode 124 二叉树中的最大路径和

**考点**：二叉树、DFS、递归

**核心思想**：后序 DFS，函数 `gain(node)` 返回「从 node 出发向下延伸的**单边**最大贡献」（若子树贡献为负则砍掉，取 0）。
- 更新全局答案：以 node 为**拐点**，可以同时连接左右子树 → `node.val + left + right`。
- 返回给父节点：只能选左或右**其中一条**边 → `node.val + max(left, right)`。

**复杂度**：时间 O(n)，空间 O(h)（h 为树高，递归栈）。

```java
class Solution {
    int ans = Integer.MIN_VALUE;
    public int maxPathSum(TreeNode root) {
        gain(root);
        return ans;
    }
    // 返回：以 node 为起点向下走的「单边」最大路径和（可为负，父节点处再决定取舍）
    int gain(TreeNode node) {
        if (node == null) return 0;
        int left  = Math.max(gain(node.left), 0);   // 左子树贡献为负就不接
        int right = Math.max(gain(node.right), 0);
        ans = Math.max(ans, node.val + left + right); // 拐点路径：node 同时连左右，可在内部结束
        return node.val + Math.max(left, right);      // 给父节点：只能选一条分支延伸
    }
}
```

> 易错点：全负数时 `ans` 初值必须是 `MIN_VALUE`，且 left/right 取 max(...,0) 不能写漏。

---

## 7. LeetCode 198 打家劫舍

**考点**：动态规划

**核心思想**：`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`（不偷 i / 偷 i）。只依赖前两项 → 滚动成两个变量 `prev`、`curr`。

**复杂度**：时间 O(n)，空间 O(1)。

```java
class Solution {
    public int rob(int[] nums) {
        int prev = 0, curr = 0;                 // prev = dp[i-2]，curr = dp[i-1]
        for (int x : nums) {
            int t = Math.max(curr, prev + x);   // 不偷这家 vs 偷这家（只能接 dp[i-2]）
            prev = curr;
            curr = t;
        }
        return curr;
    }
}
```

---

## 8. LeetCode 997 找到小镇的法官

**考点**：图论、入度与出度

**核心思想**：法官的定义是「不信任任何人（出度 = 0）」且「被其他 n-1 个人信任（入度 = n-1）」。统计入度出度后线性扫描即可，满足条件的至多一人。

**复杂度**：时间 O(n + m)，空间 O(n)。

```java
class Solution {
    public int findJudge(int n, int[][] trust) {
        int[] out = new int[n + 1], in = new int[n + 1];
        for (int[] t : trust) {
            out[t[0]]++;                        // a 信任别人 → 出度 +1
            in[t[1]]++;                         // b 被信任   → 入度 +1
        }
        for (int i = 1; i <= n; i++)
            if (out[i] == 0 && in[i] == n - 1) return i; // 恰好是法官
        return -1;
    }
}
```

---

## 9. LeetCode 207 课程表（判环）

**考点**：有向图判环、拓扑排序、DFS

**核心思想（BFS 拓扑排序）**：`[a, b]` 表示学 a 前要先学 b → 建边 `b → a`，并给 a 的入度 +1。把入度为 0 的课程入队，出队时把后继入度减 1，减到 0 再入队。**能全部出队 ⇔ 无环 ⇔ 能修完**。

**复杂度**：时间 O(n + m)，空间 O(n + m)。

```java
class Solution {
    public boolean canFinish(int numCourses, int[][] prerequisites) {
        List<Integer>[] g = new ArrayList[numCourses];
        Arrays.setAll(g, i -> new ArrayList<>());
        int[] indeg = new int[numCourses];
        for (int[] p : prerequisites) {
            g[p[1]].add(p[0]);                  // 先修课 p[1] → 后修课 p[0]
            indeg[p[0]]++;
        }
        Queue<Integer> q = new ArrayDeque<>();
        for (int i = 0; i < numCourses; i++)
            if (indeg[i] == 0) q.offer(i);      // 无前置依赖，先学
        int cnt = 0;                            // 已出队（已修完）的课程数
        while (!q.isEmpty()) {
            int u = q.poll();
            cnt++;
            for (int v : g[u])
                if (--indeg[v] == 0) q.offer(v);// 前置全部修完，解锁
        }
        return cnt == numCourses;               // 少一个就说明存在环
    }
}
```

---

## 10. LeetCode 21 合并两个有序链表

**考点**：链表、双指针

**核心思想**：哑节点（dummy）统一头节点处理；每次取较小者接到尾部，最后把剩余非空段整体接上（链表天然有序，无需逐个）。

**复杂度**：时间 O(n + m)，空间 O(1)。

```java
class Solution {
    public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0), cur = dummy; // 哑节点避免讨论谁当头
        while (l1 != null && l2 != null) {
            if (l1.val <= l2.val) { cur.next = l1; l1 = l1.next; } // 取小的，并推进该链表
            else                  { cur.next = l2; l2 = l2.next; }
            cur = cur.next;
        }
        cur.next = (l1 != null) ? l1 : l2;      // 剩余部分直接接尾部
        return dummy.next;
    }
}
```

---

## 11. LeetCode 647 回文子串

**考点**：中心扩展法、动态规划

**核心思想**：回文串由「中心」决定，中心共 2n-1 个：n 个单字符中心（奇数长度）+ n-1 个双字符间隙（偶数长度）。从每个中心向两边扩，相同就计数 +1，不同则停。

**复杂度**：时间 O(n²)，空间 O(1)。

```java
class Solution {
    int ans = 0;
    public int countSubstrings(String s) {
        for (int i = 0; i < s.length(); i++) {
            expand(s, i, i);                    // 奇数长度：中心为一个字符
            expand(s, i, i + 1);                // 偶数长度：中心为两字符之间
        }
        return ans;
    }
    void expand(String s, int l, int r) {
        while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) {
            ans++;                              // 每成功扩一步，得到一个新回文串
            l--; r++;
        }
    }
}
```

---

## 12. LeetCode 209 长度最小的子数组

**考点**：滑动窗口、双指针

**核心思想**：右指针不断扩张累加 `sum`；一旦 `sum >= target`，就尝试收缩左边界（同时减掉 `nums[l]`），用 `while` 而非 `if`，保证每次都取到以 r 结尾的最短解。

**复杂度**：时间 O(n)（每个元素进出窗口各一次），空间 O(1)。

```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int l = 0, sum = 0, ans = Integer.MAX_VALUE;
        for (int r = 0; r < nums.length; r++) {
            sum += nums[r];                     // 扩右边界
            while (sum >= target) {             // 达标：尽量缩左边界（用 while 不用 if）
                ans = Math.min(ans, r - l + 1);
                sum -= nums[l++];
            }
        }
        return ans == Integer.MAX_VALUE ? 0 : ans; // 无解返回 0
    }
}
```

---

## 13. LeetCode 62 不同路径

**考点**：动态规划、组合数学

**核心思想**：`dp[i][j] = dp[i-1][j] + dp[i][j-1]`（只能从上方或左方来）。第一行/第一列恒为 1。压缩成一维：`dp[j]` 更新前是「上方」，`dp[j-1]` 是「左方」。

**复杂度**：时间 O(m·n)，空间 O(n)。

```java
class Solution {
    public int uniquePaths(int m, int n) {
        int[] dp = new int[n];                  // dp[j]：当前行第 j 列的路径数
        Arrays.fill(dp, 1);                     // 第一行只能一路向右，全为 1
        for (int i = 1; i < m; i++) {           // 从第二行开始递推
            for (int j = 1; j < n; j++) {
                dp[j] += dp[j - 1];             // 上(旧 dp[j]) + 左(新 dp[j-1])
            }
        }
        return dp[n - 1];
    }
}
```

> 进阶可用组合数 C(m+n-2, n-1)，O(min(m,n)) 时间；但手撕时一维 DP 最稳。

---

## 14. LeetCode 1800 最大升序子数组和

**考点**：数组遍历、贪心

**核心思想**：维护「当前升序段」的和 `cur`。若 `nums[i] > nums[i-1]` 就累加续上，否则说明断了，`cur` 重置为 `nums[i]` 另起一段。全程用 `ans` 取最大。

**复杂度**：时间 O(n)，空间 O(1)。

```java
class Solution {
    public int maxAscendingSum(int[] nums) {
        int cur = nums[0], ans = nums[0];
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] > nums[i - 1]) cur += nums[i]; // 仍严格升序：接上
            else                        cur = nums[i]; // 断掉：从当前元素重开一段
            ans = Math.max(ans, cur);
        }
        return ans;
    }
}
```

---

## 15. LeetCode 238 除自身以外数组的乘积

**考点**：前缀积、后缀积

**核心思想**：禁止除法。答案 `ans[i] = (i 左侧所有数之积) × (i 右侧所有数之积)`。
- 第一趟从左到右：把「左侧积」直接写进 `ans[i]`，用滚动变量 `prefix`（或复用 ans[0]=1）。
- 第二趟从右到左：用滚动变量 `suffix` 乘上去，同时累加 suffix。

**复杂度**：时间 O(n)，空间 O(1)（返回值数组不计入额外空间）。

```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n = nums.length;
        int[] ans = new int[n];
        ans[0] = 1;
        for (int i = 1; i < n; i++)
            ans[i] = ans[i - 1] * nums[i - 1];  // 第一趟：ans[i] 存 i 左侧所有元素的积
        int suffix = 1;
        for (int i = n - 1; i >= 0; i--) {
            ans[i] *= suffix;                   // 第二趟：乘上 i 右侧所有元素的积
            suffix *= nums[i];                  // 滚动维护右侧积
        }
        return ans;
    }
}
```

---

## 16. LeetCode 46 全排列

**考点**：回溯、递归

**核心思想**：`path` 记录当前路径，`used[i]` 标记哪些数已选。每层枚举所有未使用的数，选 → 递归 → **撤销现场**（`remove` 与 `used=false`）。终止时 `path.size() == n`，注意必须 `new ArrayList<>(path)` 拷贝，否则后续回溯会把它改空。

**复杂度**：时间 O(n · n!)（n! 个排列，每个拷贝 O(n)），空间 O(n)（不含结果集）。

```java
class Solution {
    List<List<Integer>> res = new ArrayList<>();
    List<Integer> path = new ArrayList<>();
    boolean[] used;
    public List<List<Integer>> permute(int[] nums) {
        used = new boolean[nums.length];
        dfs(nums);
        return res;
    }
    void dfs(int[] nums) {
        if (path.size() == nums.length) {
            res.add(new ArrayList<>(path));     // 必须拷贝，否则回溯会把已存结果清空
            return;
        }
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue;              // 已选过，跳过
            used[i] = true;
            path.add(nums[i]);                  // 做选择
            dfs(nums);
            path.remove(path.size() - 1);       // 撤销选择
            used[i] = false;
        }
    }
}
```

---

## 17. LeetCode 1493 删掉一个元素以后全为 1 的最长子数组

**考点**：滑动窗口、双指针

**核心思想**：题意等价于「找一个**最多只含 1 个 0** 的最长连续子数组，然后删掉那个 0」。维护窗口内 0 的个数 `zeros`，一旦 > 1 就收缩左边界。由于**必须删掉一个元素**，答案取 `窗口长度 - 1`，即 `r - l`。

**复杂度**：时间 O(n)，空间 O(1)。

```java
class Solution {
    public int longestSubarray(int[] nums) {
        int l = 0, zeros = 0, ans = 0;
        for (int r = 0; r < nums.length; r++) {
            if (nums[r] == 0) zeros++;          // 扩右边界并统计 0
            while (zeros > 1) {                 // 窗口内 0 超过 1 个，收缩左边界
                if (nums[l] == 0) zeros--;
                l++;
            }
            ans = Math.max(ans, r - l);         // 窗口长 (r-l+1) 减掉被删的那个 0
        }
        return ans;
    }
}
```

> 易错点：即使全是 1 也必须删一个，所以答案是 `r - l` 而不是 `r - l + 1`；全 1 数组返回 n-1。

---

## 附录：常用节点定义

```java
// 单链表（LeetCode 21）
class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}

// 二叉树（LeetCode 124）
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    TreeNode() {}
    TreeNode(int val) { this.val = val; }
    TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val; this.left = left; this.right = right;
    }
}
```

## 按专题归类（复盘用）

| 专题 | 题号 |
|---|---|
| 回溯 / DFS | 1239、46、124 |
| 栈 | 20 |
| 哈希 / 数组去重 | 36 |
| 数学 | 204 |
| 双指针 | 42、21 |
| 动态规划 | 198、62、647（也可 DP） |
| 图论 | 997、207 |
| 滑动窗口 | 209、1493 |
| 前缀 / 后缀 | 238 |
| 贪心遍历 | 1800 |
