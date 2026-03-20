# Exercises in implementing graphs in Ruby.

## Trees
A tree is a special case of a graphs which satisfy the following requirements:
- Trees are acyclic.
- Trees are fully connected.  There is a single path between any two nodes in the tree.
- Trees with n - nodes have exactly n - 1 edges.
- Trees have a well defined hierarchy, a tree has:
  - Root node
  - Levels
  - Height
  - Depth
  - Subtrees
  - Parent nodes
  - Child nodes
 
Additional Terminology:
- Nodes
- Edges
- Leaves
- Balanced
- Complete
- Full
- Perfect


## Binary Trees / Binary Search Trees (BSTs)

The binary tree is a tree in which each node has no more than two children.  It becomes a binary search tree when 
- The data in the left child is less than the node's data
- The data in the right child is greater than the node's data

### Additional Terminology:
- Degenerate Tree
- Left
- Right

### Traversal
When traversing the binary tree, order can be described as: 
- Preorder Traversal: Data, Left, Right
- Inorder Traveral: Left, Data, Right
- Postorder Traversal: Left, Right, Data

### BSTs
Some specifics to the BST:
- Successor
- Predecessor

## Exercise: Binary Search Tree (BST)

Develop a binary search tree in Ruby with the following methods:
- #initialize: Create a new empty tree.
- #insert: Add a new node to the tree.
- #delete: Remove the first node found having the specified value
- #min: Return the minimum value stored in the tree.
- #max: Return the maximum value stored in the tree.
- #from_array: accepts an array of values and returns a BST
- #to_a: return a list containing all tree values sorted in increasing order.
- #to_s: return a string representation of the tree.
- #find: find and return a node in the tree.
- #includes?: does the tree contain the specified data?
- #empty?: is the tree empty?
- #size: count the number of nodes in the tree
- #height: return the height of the tree.

## Optional, but cool
- #each: implement "each"
- #is_BST?
- #pp: pretty print.  Print an ascii representation of the tree "sideways".

