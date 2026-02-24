# Binary Tree Patterns

## Two Thinking Modes

### 1. Traversal Mode (遍历思维)

Process at specific positions during traversal:

```java
void traverse(TreeNode root) {
    if (root == null) return;
    
    // Pre-order position: process before recursion
    System.out.println(root.val);
    
    traverse(root.left);
    
    // In-order position: process between left and right
    System.out.println(root.val);
    
    traverse(root.right);
    
    // Post-order position: process after recursion
    System.out.println(root.val);
}
```

**When to use**: Path sum, node counting, value aggregation.

### 2. Divide and Conquer (分解问题思维)

Recursive function returns subproblem results:

```java
// Define: count nodes in tree rooted at 'root'
int count(TreeNode root) {
    if (root == null) return 0;
    
    int leftCount = count(root.left);
    int rightCount = count(root.right);
    
    // Combine results
    return leftCount + rightCount + 1;
}

// Define: max depth of tree rooted at 'root'
int maxDepth(TreeNode root) {
    if (root == null) return 0;
    
    int leftDepth = maxDepth(root.left);
    int rightDepth = maxDepth(root.right);
    
    return Math.max(leftDepth, rightDepth) + 1;
}
```

**When to use**: Tree construction, subtree problems, diameter.

## Core Patterns

### Tree Traversal

```java
// Level-order (BFS)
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
```

### Binary Search Tree (BST)

```java
// Validate BST
boolean isValidBST(TreeNode root) {
    return isValidBST(root, null, null);
}

boolean isValidBST(TreeNode root, TreeNode min, TreeNode max) {
    if (root == null) return true;
    if (min != null && root.val <= min.val) return false;
    if (max != null && root.val >= max.val) return false;
    return isValidBST(root.left, min, root) && 
           isValidBST(root.right, root, max);
}

// Search in BST
TreeNode searchBST(TreeNode root, int val) {
    if (root == null) return null;
    if (root.val == val) return root;
    if (root.val > val) return searchBST(root.left, val);
    return searchBST(root.right, val);
}

// Insert into BST
TreeNode insertIntoBST(TreeNode root, int val) {
    if (root == null) return new TreeNode(val);
    if (root.val > val) root.left = insertIntoBST(root.left, val);
    else root.right = insertIntoBST(root.right, val);
    return root;
}
```

### Serialization

```java
// Serialize (pre-order)
String serialize(TreeNode root) {
    if (root == null) return "#";
    return root.val + "," + serialize(root.left) + "," + serialize(root.right);
}

// Deserialize
TreeNode deserialize(String data) {
    Queue<String> queue = new LinkedList<>(Arrays.asList(data.split(",")));
    return build(queue);
}

TreeNode build(Queue<String> queue) {
    String val = queue.poll();
    if (val.equals("#")) return null;
    TreeNode node = new TreeNode(Integer.parseInt(val));
    node.left = build(queue);
    node.right = build(queue);
    return node;
}
```

## Common Problems

### Path Problems

```java
// Path sum (root to leaf)
boolean hasPathSum(TreeNode root, int targetSum) {
    if (root == null) return false;
    if (root.left == null && root.right == null) {
        return root.val == targetSum;
    }
    return hasPathSum(root.left, targetSum - root.val) ||
           hasPathSum(root.right, targetSum - root.val);
}

// Max path sum (any path)
int maxPathSum(TreeNode root) {
    int[] max = new int[]{Integer.MIN_VALUE};
    maxGain(root, max);
    return max[0];
}

int maxGain(TreeNode node, int[] max) {
    if (node == null) return 0;
    
    int leftGain = Math.max(maxGain(node.left, max), 0);
    int rightGain = Math.max(maxGain(node.right, max), 0);
    
    int priceNewPath = node.val + leftGain + rightGain;
    max[0] = Math.max(max[0], priceNewPath);
    
    return node.val + Math.max(leftGain, rightGain);
}
```

### Lowest Common Ancestor (LCA)

```java
TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;
    
    TreeNode left = lowestCommonAncestor(root.left, p, q);
    TreeNode right = lowestCommonAncestor(root.right, p, q);
    
    if (left != null && right != null) return root;
    return left != null ? left : right;
}
```

### Tree Construction

```java
// Build from preorder and inorder
TreeNode buildTree(int[] preorder, int[] inorder) {
    return build(preorder, 0, preorder.length - 1,
                 inorder, 0, inorder.length - 1);
}

TreeNode build(int[] preorder, int preStart, int preEnd,
               int[] inorder, int inStart, int inEnd) {
    if (preStart > preEnd) return null;
    
    int rootVal = preorder[preStart];
    int index = find(inorder, rootVal);
    int leftSize = index - inStart;
    
    TreeNode root = new TreeNode(rootVal);
    root.left = build(preorder, preStart + 1, preStart + leftSize,
                      inorder, inStart, index - 1);
    root.right = build(preorder, preStart + leftSize + 1, preEnd,
                       inorder, index + 1, inEnd);
    return root;
}
```
