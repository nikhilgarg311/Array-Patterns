# DSA Trees Study Guide for MAANG Interviews

## Pattern 1: Traversals (DFS)

### Problem 1: Binary Tree Inorder Traversal (LeetCode 94)
**Description:** Return the inorder traversal of a binary tree’s nodes’ values. Provide both iterative and recursive solutions.

**Example:**
```
Input: root = [1,null,2,3]
Output: [1,3,2]
```

**Approach:** Recursive DFS (left-root-right) or iterative with an explicit stack.

### Problem 2: Binary Tree Zigzag Level Order Traversal (LeetCode 103)
**Description:** Return the zigzag level order traversal of a binary tree (alternating left-to-right and right-to-left).

**Example:**
```
Input: root = [3,9,20,null,null,15,7]
Output: [[3],[20,9],[15,7]]
```

**Approach:** BFS queue per level; reverse order on odd levels or use deque.

---

## Pattern 2: Level Order (BFS)

### Problem 1: Binary Tree Level Order Traversal (LeetCode 102)
**Description:** Return level-order traversal of node values level by level.

**Example:**
```
Input: root = [3,9,20,null,null,15,7]
Output: [[3],[9,20],[15,7]]
```

**Approach:** Classic BFS with queue; track level size.

### Problem 2: Average of Levels in Binary Tree (LeetCode 637)
**Description:** Return the average value of nodes on each level.

**Example:**
```
Input: root = [3,9,20,15,7]
Output: [3.00000,14.50000,11.00000]
```

**Approach:** BFS with level sum/count or DFS storing depth sums.

---

## Pattern 3: Binary Search Tree (BST) Operations

### Problem 1: Validate Binary Search Tree (LeetCode 98)
**Description:** Determine if tree is a valid BST.

**Example:**
```
Input: root = [2,1,3]
Output: true
```

**Approach:** Inorder must be strictly increasing or pass down min/max bounds.

### Problem 2: Lowest Common Ancestor of a BST (LeetCode 235)
**Description:** Find LCA of two nodes in a BST.

**Example:**
```
Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8
Output: 6
```

**Approach:** Walk from root; move left/right based on node values.

---

## Pattern 4: Lowest Common Ancestor (General Tree)

### Problem 1: Lowest Common Ancestor of Binary Tree (LeetCode 236)
**Description:** Find LCA in a binary tree without BST properties.

**Example:**
```
Input: root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1
Output: 3
```

**Approach:** Postorder recursion returning node when both children contain targets.

### Problem 2: LCA of Deepest Leaves (LeetCode 1123)
**Description:** Find LCA of all deepest leaves.

**Example:**
```
Input: root = [1,2,3,4]
Output: 2
```

**Approach:** DFS returning (height, node); choose node from deeper subtree or current if equal.

---

## Pattern 5: Recursive Tree Construction

### Problem 1: Construct Binary Tree from Preorder and Inorder (LeetCode 105)
**Description:** Build tree from traversal arrays.

**Example:**
```
Input: preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]
Output: [3,9,20,null,null,15,7]
```

**Approach:** Map inorder value → index; recurse with preorder pointer and inorder bounds.

### Problem 2: Construct Binary Tree from Inorder and Postorder (LeetCode 106)
**Description:** Similar reconstruction using inorder and postorder.

**Example:**
```
Input: inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]
Output: [3,9,20,null,null,15,7]
```

**Approach:** Use postorder pointer from end; build right subtree first.

---

## Pattern 6: Tree Diameter / Height

### Problem 1: Diameter of Binary Tree (LeetCode 543)
**Description:** Compute length of longest path between any two nodes.

**Example:**
```
Input: root = [1,2,3,4,5]
Output: 3
```

**Approach:** DFS returns height; update global max left+right heights.

### Problem 2: Binary Tree Maximum Path Sum (LeetCode 124)
**Description:** Find path with maximum sum.

**Example:**
```
Input: root = [-10,9,20,null,null,15,7]
Output: 42
```

**Approach:** DFS returns max gain for parent; global best with left+right+node.

---

## Pattern 7: Balanced Trees

### Problem 1: Balanced Binary Tree (LeetCode 110)
**Description:** Check if tree height difference per node ≤ 1.

**Example:**
```
Input: root = [3,9,20,null,null,15,7]
Output: true
```

**Approach:** DFS returning (height, balanced flag); early exit on imbalance.

### Problem 2: Minimum Height Trees (LeetCode 310)
**Description:** Find tree centers after repeatedly removing leaves (graph view).

**Example:**
```
Input: n = 6, edges = [[0,3],[1,3],[2,3],[4,3],[5,4]]
Output: [3,4]
```

**Approach:** Topological trimming of leaves until ≤2 nodes remain.

---

## Pattern 8: Tree Serialization / Deserialization

### Problem 1: Serialize and Deserialize Binary Tree (LeetCode 297)
**Description:** Convert tree to string and back.

**Example:**
```
Input: root = [1,2,3,null,null,4,5]
Output: same tree
```

**Approach:** Preorder with null markers or BFS encoding; parse accordingly.

### Problem 2: Serialize and Deserialize BST (LeetCode 449)
**Description:** BST-specific serialization.

**Example:**
```
Input: root = [2,1,3]
Output: same tree
```

**Approach:** Preorder string; rebuild using value bounds to avoid null markers.

---

## Pattern 9: Tree Views

### Problem 1: Binary Tree Right Side View (LeetCode 199)
**Description:** Nodes visible from right.

**Example:**
```
Input: root = [1,2,3,null,5,null,4]
Output: [1,3,4]
```

**Approach:** BFS store last node per level or DFS right-first per depth.

### Problem 2: Vertical Order Traversal (LeetCode 987)
**Description:** Traverse tree column-wise with ordering rules.

**Example:**
```
Input: root = [3,9,20,null,null,15,7]
Output: [[9],[3,15],[20],[7]]
```

**Approach:** BFS/DFS tracking column and row; sort by column, row, value.

---

## Pattern 10: Tree + Hashing

### Problem 1: Path Sum III (LeetCode 437)
**Description:** Count paths summing to target (paths can start/end anywhere as long as downward).

**Example:**
```
Input: root = [10,5,-3,3,2,null,11,3,-2,null,1], targetSum = 8
Output: 3
```

**Approach:** Prefix sums with hash map tracking counts while DFS.

### Problem 2: Find Duplicate Subtrees (LeetCode 652)
**Description:** Return roots of subtrees that appear more than once.

**Example:**
```
Input: root = [1,2,3,4,null,2,4,null,null,4]
Output: [[2,4],[4]]
```

**Approach:** Serialize subtrees; use map to detect duplicates.

---

## Pattern 11: Tree + Linked Structure

### Problem 1: Populating Next Right Pointers in Each Node (LeetCode 116/117)
**Description:** Connect nodes at same level.

**Example:**
```
Input: root = [1,2,3,4,5,6,7]
Output: next pointers populated level-wise
```

**Approach:** BFS or O(1) space by using already established next pointers.

### Problem 2: Flatten Binary Tree to Linked List (LeetCode 114)
**Description:** Flatten tree into pre-order linked list in-place.

**Example:**
```
Input: root = [1,2,5,3,4,null,6]
Output: [1,null,2,null,3,null,4,null,5,null,6]
```

**Approach:** Reverse preorder recursion or iterative stack; rewire pointers.

---

## Pattern 12: Tree Search / Backtracking

### Problem 1: Binary Tree Paths (LeetCode 257)
**Description:** Return all root-to-leaf paths.

**Example:**
```
Input: root = [1,2,3,null,5]
Output: ["1->2->5","1->3"]
```

**Approach:** DFS building string; backtrack after visiting child.

### Problem 2: Path Sum II (LeetCode 113)
**Description:** Return root-to-leaf paths summing to target.

**Example:**
```
Input: root = [5,4,8,11,null,13,4,7,2,null,null,5,1], targetSum = 22
Output: [[5,4,11,2],[5,8,4,5]]
```

**Approach:** DFS with current path list; subtract node value; backtrack.

---

## Pattern 13: Tree + Priority / Ordering

### Problem 1: Kth Smallest Element in a BST (LeetCode 230)
**Description:** Return kth smallest value in BST.

**Example:**
```
Input: root = [3,1,4,null,2], k = 1
Output: 1
```

**Approach:** Inorder traversal counting nodes until k; iterative stack.

### Problem 2: Closest Binary Search Tree Value II (LeetCode 272)
**Description:** Return k values closest to target in BST.

**Example:**
```
Input: root = [4,2,5,1,3], target = 3.714286, k = 2
Output: [4,3]
```

**Approach:** Use two stacks for predecessors/successors or inorder array with two pointers.

---

## Pattern 14: Tree DP on States

### Problem 1: House Robber III (LeetCode 337)
**Description:** Max money without robbing adjacent nodes (parent-child).

**Example:**
```
Input: root = [3,2,3,null,3,null,1]
Output: 7
```

**Approach:** DFS returns pair (rob, skip); pick max at root.

### Problem 2: Binary Tree Cameras (LeetCode 968)
**Description:** Minimum cameras to monitor all nodes.

**Example:**
```
Input: root = [0,0,null,0,0]
Output: 1
```

**Approach:** DFS states: has camera, covered, needs camera; place camera when children need coverage.

---

## Pattern 15: Tree + Graph Conversion

### Problem 1: All Nodes Distance K in Binary Tree (LeetCode 863)
**Description:** Return nodes distance K from target.

**Example:**
```
Input: root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, K = 2
Output: [7,4,1]
```

**Approach:** Build parent pointers (DFS/BFS), then BFS from target with visited set.

### Problem 2: Amount of Time for Binary Tree to Be Infected (LeetCode 2385)
**Description:** Infection spreads to adjacent nodes each minute; find total time.

**Example:**
```
Input: root = [1,5,3,null,4,10,6,9,2], start = 3
Output: 4
```

**Approach:** Build graph (child-parent edges) then BFS from start to compute max depth.

---

## Pattern 16: Trie / Prefix Trees

### Problem 1: Implement Trie (LeetCode 208)
**Description:** Design insert/search/startsWith operations.

**Example:**
```
Input: ["Trie","insert","search","search","startsWith","insert","search"], [[],["apple"],["apple"],["app"],["app"],["app"],["app"]]
Output: [null,null,true,false,true,null,true]
```

**Approach:** Each node stores child map and end flag.

### Problem 2: Word Search II (LeetCode 212)
**Description:** Find words from dictionary present on board by adjacent moves.

**Example:**
```
Input: board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]], words = ["oath","pea","eat","rain"]
Output: ["eat","oath"]
```

**Approach:** Build Trie; DFS on board, pruning visited cells; remove words once found.

---

## Pattern 17: Segment / Fenwick Trees

### Problem 1: Range Sum Query - Mutable (LeetCode 307)
**Description:** Support update and range sum queries.

**Example:**
```
Input: ["NumArray","sumRange","update","sumRange"], [[[1,3,5]],[0,2],[1,2],[0,2]]
Output: [null,9,null,8]
```

**Approach:** Segment tree or Fenwick tree storing prefix sums.

### Problem 2: Count of Range Sum (LeetCode 327)
**Description:** Count number of subarray sums within [lower, upper].

**Example:**
```
Input: nums = [-2,5,-1], lower = -2, upper = 2
Output: 3
```

**Approach:** Prefix sums + Fenwick tree or merge sort counting technique.

---

## Pattern 18: Union-Find on Tree-Like Problems

### Problem 1: Redundant Connection (LeetCode 684)
**Description:** Given tree edges with one extra edge, return redundant edge forming cycle.

**Example:**
```
Input: edges = [[1,2],[1,3],[2,3]]
Output: [2,3]
```

**Approach:** Union-Find detect first edge connecting already connected nodes.

### Problem 2: Accounts Merge (LeetCode 721)
**Description:** Merge accounts with shared emails.

**Example:**
```
Input: [["John","johnsmith@mail.com","john_newyork@mail.com"],["John","johnsmith@mail.com","john00@mail.com"],["Mary","mary@mail.com"],["John","johnnybravo@mail.com"]]
Output: merged accounts
```

**Approach:** Union emails; map parent to sorted email list.

---

## Study Tips (Trees)

1. **Master traversals:** Preorder, inorder, postorder, and BFS patterns.
2. **Draw small trees:** Visualizing recursive states prevents mistakes.
3. **Reuse templates:** Many problems reduce to traversal + bookkeeping.
4. **Practice variations:** Same core idea with different twists (e.g., path sums).
5. **Implement data structures:** Build Trie, Segment Tree, Fenwick from scratch.

**Total: 18 patterns × 2 problems = 36 problems to master.**

Good luck with your MAANG preparation! 🌲
