#Problem
Binary tree

```` c++

class node*
{
  ...
  //some data
  node *left, *right;
  ...
}

class myTree
{
  ...
  node* head;
  ...
}
````

Really simple, really straight forward.   
What if I tweaked the node class a bit?
```` c++

class node*
{
  ...
  //some data
  node *left, *right, *sibling;
  ...
}
````
![Imgur](http://i.imgur.com/9IXtDWL.png)  
Here's a list of the siblings  
A -> 0  
B -> C -> 0  
D -> E -> F -> 0  
g -> H -> I -> 0  


Write an algorithm to link the nodes' siblings.

#Solution
Use BFS to add the children.
````c++
void AddSiblings(node* pRoot)
{
  std::queue<node*> q;
 
  q.push(pRoot);
  q.push(nullptr);

  while(!q.empty())
  {
    node* current = q.front();
    q.pop();
    
    //this check is not normally needed in dfs, but since we push nullptr on to indicate the end of the row, we'll need to check.
    if(q.empty())
      break;

    if(current == nullptr)
    {
      q.push(nullptr);
      continue;
    }

    current->sibling = q.front();
    if(current->left)
      q.push(current->left)
    if(current->right)
      q.push(current->right)
  }
}
````

So that is one solution to the problem.  
There is another that doesn't use the queue.

VARIANT

Alternate the direction that the rows link.