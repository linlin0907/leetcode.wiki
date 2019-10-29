             10
           /    \
          5      15
         / \    /  \
        2   7  12  20 
一共需要3个list，一个用来存当前层的信息(q)，一个用来存下一层的信息(next), 一个存待print的信息(line)。   
对于当前层的root，逐个从q中pop出来并把左右子树存到next里，之后将root的value存到line里，直到q为空。    
将line中的数据打印出来，然后将next的值赋给q,并且清空next和line,之后继续之前的操作直到没有下一层。 

```python
def level(root):
    q = [root] #current level
    next = [] #next level below current
    line = [] #content to print
    while q:
        head = q.pop(0)
        if head.left:
            next.append(head.left)
        if head.right:
            next.append(head.right)
        line.append(head.val)
        if not q:
             print(line)
             if next:
                 q = next
                 next = []
                 line = []
```
Time Complexity: 只遍历了一遍O(n)    
Space Complexity: O(max(len(q)))
