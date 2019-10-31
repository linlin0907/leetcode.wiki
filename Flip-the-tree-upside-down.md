Given a binary tree where all the right nodes are either leaf nodes with a sibling(a left node that shares the same parent node) or empty, flip it upside down and turn it into a tree where the original right nodes turned into left leaf nodes. Return the new root.  
``` 
Input:
                            1   
                           / \   
                          2   3   
                         / \     
                        4   5     
Output:   
                                   4   
                                  / \    
                                 5   2   
                                    / \   
                                   3   1      
    
 Pattern: At each node
              A                      B
            /   \        ->        /   \
           B     C                C     A
```
```python
def upside_bst(root):
    if not root:
        return root
    if not root.left and not root.right:
        return root
    left_tree = upside_bst(root.left)
    root.left.right = root
    root.left.left = root.right
    root.left = None
    root.right = None
    return left_tree
```
      