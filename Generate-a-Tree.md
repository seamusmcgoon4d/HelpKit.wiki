# Prompt
You have a binary tree. 
You have a function: Insert(parent, child)

Implement your binary tree and the Insert function.

Ex: 

Insert(1, 2) //good

Insert(3, 4) //good

Insert(5, 2) //ERROR

Insert(2, 5) //Good

Insert(2, 3) //Good

Insert(2, 6) //ERROR


Generates a tree like this
````
     1  
    /  
   2   
  / \  
 5   3  
    /  
   4  
````






# Solution

This code may not be compile ready, it's more of the logic that matters here.

First define your binary tree class
```` C++  
class binTree
{
  public:
  binTree(){}
  int Insert(int parentKey, int childKey);

  class node
  {
    public:
      node(int key): _key(key){}
      int _key;
      node *left, *right;
  };

  private:
    std::vector<node*> roots;

    //helper functions for insert.
    int FindNode(int key, node* out);

};
````

Rather than keeping a single root, I'll be keeping track of each root in a vector. As we will have the potential for many roots with the way Insert is given.

Implementation of the insert.
```` C++
//return value is for the level of the given node. 0 = not there, 1 = root, 2 = child
int FindNode(int key, node* out)
{
  //i'm not going to code this out, it's pretty simple though
  //if it exists and is at the root, return 1 and set the out
  //if it exists and is not at the root, return 2 and set the out
  //else 0
}


//returns 0 if good, 1 otherwise.
int Insert(int keyParent, int keyChild)
{
  if(keyParent == keyChild)
  {
    return 1; //item cannot link to itself
  }
  

  node *parent = nullptr, *child = nullptr;

  int resParent = FindNode(int keyParent);
  if(resParent == 0)
  {
    parent = new node(keyParent);
    roots.push_back(parent);
  }
  if(parent-> left && parent->right)
  {
    return 1; //parent has two children already
  }

  int resChild = FindNode(int keyChild);
  if(resChild == 0)
  {
    child = new node(keyChild);
  }
  else if(resChild == 2)
  {
    return 1; //children cannot have two parents
  }

  //remove child from roots list
  for(auto i = roots.begin(); i != roots.end(); ++i)
  {
    if(i->_key == child->_key)
    {
      roots.erase(i);
      break;
    }
  }
 
  //we've already guaranteed that there is at least one open child
  if(parent->left)
    parent->right = child;
  else
    parent->left = child;

  return 0;
}


````

Other functions can be added for more effect, GetRoots, etc. 