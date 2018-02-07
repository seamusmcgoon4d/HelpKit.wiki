# Question
Write function that takes two singularly linked lists as inputs. Each node contains a single-digit integer number. Add the numbers in the lists together as though you were adding numbers on paper:

[head ptr] -> [1] -> [2] -> [3]    
[head ptr] -> [4] -> [5]    
output: [head ptr] -> [1] -> [6] -> [8]    
(because 123 + 45 = 168)


# Solution #1

If the input lists are already reversed (or you're allowed to reverse them) then the following could be a first solution

https://www.geeksforgeeks.org/add-two-numbers-represented-by-linked-lists/

```` c++
struct Node
{
    int data;
    struct Node* next;
};
 
/* Function to create a new node with given data */
struct Node *newNode(int data)
{
    struct Node *new_node = (struct Node *) malloc(sizeof(struct Node));
    new_node->data = data;
    new_node->next = NULL;
    return new_node;
}
 
/* Function to insert a node at the beginning of the Doubly Linked List */
void push(struct Node** head_ref, int new_data)
{
    /* allocate node */
    struct Node* new_node = newNode(new_data);
 
    /* link the old list off the new node */
    new_node->next = (*head_ref);
 
    /* move the head to point to the new node */
    (*head_ref)    = new_node;
}

/* Adds contents of two linked lists and return the head node of resultant list */
struct Node* addTwoLists (struct Node* first, struct Node* second)
{
    struct Node* res = NULL; // res is head node of the resultant list
    struct Node *temp, *prev = NULL;
    int carry = 0, sum;
 
    while (first != NULL || second != NULL) //while both lists exist
    {
        // Calculate value of next digit in resultant list.
        // The next digit is sum of following things
        // (i)  Carry
        // (ii) Next digit of first list (if there is a next digit)
        // (ii) Next digit of second list (if there is a next digit)
        sum = carry + (first? first->data: 0) + (second? second->data: 0);
 
        // update carry for next calulation
        carry = (sum >= 10)? 1 : 0;
 
        // update sum if it is greater than 10
        sum = sum % 10;
 
        // Create a new node with sum as data
        temp = newNode(sum);
 
        // if this is the first node then set it as head of the resultant list
        if(res == NULL)
            res = temp;
        else // If this is not the first node then connect it to the rest.
            prev->next = temp;
 
        // Set prev for next insertion
        prev  = temp;
 
        // Move first and second pointers to next nodes
        if (first) first = first->next;
        if (second) second = second->next;
    }
 
    if (carry > 0)
      temp->next = newNode(carry);
 
    // return head of the resultant list
    return res;
}
````
Traverse both lists. One by one pick nodes of both lists and add the values. If sum is more than 10 then make carry as 1 and reduce sum. If one list has more elements than the other then consider remaining values of this list as 0. Following is the implementation of this approach.

This solution assumes the returned list is also reversed. Otherwise, you'll have to reverse that list before returning it.

# Solution #2

If forward order is expected rather than reverse order, then another solution is to use recursion

https://www.geeksforgeeks.org/sum-of-two-linked-lists/

```` c++
// A linked List Node
struct Node
{
    int data;
    struct Node* next;
};
 
typedef struct Node node;
 
/* A utility function to insert a node at the beginning of linked list */
void push(struct Node** head_ref, int new_data)
{
    /* allocate node */
    struct Node* new_node = (struct Node*) malloc(sizeof(struct Node));
 
    /* put in the data  */
    new_node->data  = new_data;
 
    /* link the old list off the new node */
    new_node->next = (*head_ref);
 
    /* move the head to point to the new node */
    (*head_ref)    = new_node;
}
 
/* A utility function to print linked list */
void printList(struct Node *node)
{
    while (node != NULL)
    {
        printf("%d  ", node->data);
        node = node->next;
    }
    printf("n");
}
 
// A utility function to swap two pointers
void swapPointer( Node** a, Node** b )
{
    node* t = *a;
    *a = *b;
    *b = t;
}
 
/* A utility function to get size of linked list */
int getSize(struct Node *node)
{
    int size = 0;
    while (node != NULL)
    {
        node = node->next;
        size++;
    }
    return size;
}
 
// Adds two linked lists of same size represented by head1 and head2 and returns
// head of the resultant linked list. Carry is propagated while returning from
// the recursion
node* addSameSize(Node* head1, Node* head2, int* carry)
{
    // Since the function assumes linked lists are of same size,
    // check any of the two head pointers
    if (head1 == NULL)
        return NULL;
 
    int sum;
 
    // Allocate memory for sum node of current two nodes
    Node* result = (Node *)malloc(sizeof(Node));
 
    // Recursively add remaining nodes and get the carry
    result->next = addSameSize(head1->next, head2->next, carry);
 
    // add digits of current nodes and propagated carry
    sum = head1->data + head2->data + *carry;
    *carry = sum / 10;
    sum = sum % 10;
 
    // Assigne the sum to current node of resultant list
    result->data = sum;
 
    return result;
}
 
// This function is called after the smaller list is added to the bigger
// lists's sublist of same size.  Once the right sublist is added, the carry
// must be added toe left side of larger list to get the final result.
void addCarryToRemaining(Node* head1, Node* cur, int* carry, Node** result)
{
    int sum;
 
    // If diff. number of nodes are not traversed, add carry
    if (head1 != cur)
    {
        addCarryToRemaining(head1->next, cur, carry, result);
 
        sum = head1->data + *carry;
        *carry = sum/10;
        sum %= 10;
 
        // add this node to the front of the result
        push(result, sum);
    }
}
 
// The main function that adds two linked lists represented by head1 and head2.
// The sum of two lists is stored in a list referred by result
void addList(Node* head1, Node* head2, Node** result)
{
    Node *cur;
 
    // first list is empty
    if (head1 == NULL)
    {
        *result = head2;
        return;
    }
 
    // second list is empty
    else if (head2 == NULL)
    {
        *result = head1;
        return;
    }
 
    int size1 = getSize(head1);
    int size2 = getSize(head2) ;
 
    int carry = 0;
 
    // Add same size lists
    if (size1 == size2)
        *result = addSameSize(head1, head2, &carry);
 
    else
    {
        int diff = abs(size1 - size2);
 
        // First list should always be larger than second list.
        // If not, swap pointers
        if (size1 < size2)
            swapPointer(&head1, &head2);
 
        // move diff. number of nodes in first list
        for (cur = head1; diff--; cur = cur->next);
 
        // get addition of same size lists
        *result = addSameSize(cur, head2, &carry);
 
        // get addition of remaining first list and carry
        addCarryToRemaining(head1, cur, &carry, result);
    }
 
    // if some carry is still there, add a new node to the fron of
    // the result list. e.g. 999 and 87
    if (carry)
        push(result, carry);
}
````
We have discussed a solution here which is for linked lists where least significant digit is first node of lists and most significant digit is last node. In this problem, most significant node is first node and least significant digit is last node and we are not allowed to modify the lists. Recursion is used here to calculate sum from right to left.

Following are the steps.
1) Calculate sizes of given two linked lists.
2) If sizes are same, then calculate sum using recursion. Hold all nodes in recursion call stack till the rightmost node, calculate sum of rightmost nodes and forward carry to left side.
3) If size is not same, then follow below steps:
….a) Calculate difference of sizes of two linked lists. Let the difference be diff
….b) Move diff nodes ahead in the bigger linked list. Now use step 2 to calculate sum of smaller list and right sub-list (of same size) of larger list. Also, store the carry of this sum.
….c) Calculate sum of the carry (calculated in previous step) with the remaining left sub-list of larger list. Nodes of this sum are added at the beginning of sum list obtained previous step.

Time complexity is O(<size of list 1> + <size of list 2>)

# Solution #3

Convert the lists to ints, then back to a list

This assumes the lists have a size limit that won't cause memory concerns. Perhaps return a null node if the sum would exceed the size limit for the returned list.

```` c++
struct node
{
    int val;
    struct node* next;
};
typedef struct node NODE;

int get_num_from_list(NODE* list)
{
    int num = 0;

    NODE* walker = list;
    while (walker != NULL)
    {
        num = num * 10;
        num += walker->val;
        walker = walker->next;
    }

    return num;
}

NODE* add_node_nums(NODE* num1, NODE* num2)
{
    NODE* sum = (NODE*)malloc(sizeof(NODE));
    NODE* sum_walker = sum;
    sum_walker->next = NULL;
    NODE* num1_walker = num1;
    NODE* num2_walker = num2;
    int n1, n2, sum_int;

    n1 = get_num_from_list(num1);
    n2 = get_num_from_list(num2);

    sum_int = n1 + n2;

    if (sum_int == 0)
    {
        sum->val = 0;
        sum->next = NULL;
        return sum;
    }

    int div = sum_int;
    while (div != 0)
    {
        int mod = div % 10;
        sum_walker->val = mod;

        div = div / 10;
        if (div > 0)
        {
            NODE* prev = (NODE*)malloc(sizeof(NODE));
            prev->next = sum_walker;
            sum_walker = prev;
        }
    }
    sum = sum_walker;

    return sum;
}
````

# Solution #4

If there aren't memory concerns, then we could use a stack

https://algorithms.tutorialhorizon.com/add-two-numbers-represented-by-a-linked-list-numbers-are-stored-in-forward-order/

Approach:
- Get the length of both the lists.
- If lengths are not equal, make them equal by adding nodes with value 0 in front of shorter linked list.
- Append 0 in front Shorter List
- Append 0 in front Shorter List
- Create a global variable carry=0.
- Create a newHead = null;
- newHead will be the starting node of our result linked list and curr node will the reference to the current node on which we are working in our result linked list.
- Now using recursion travel in both the list till the end.
- So now nodes are stores in a stack
- Now while coming back, each node will pop out from the stack in reverse order
- Take node data from both the lists add them along with carry.
- if sum is >=10 , then make carry as 1 and create a new node with sum-10
- Else just create a new Node with sum.
- Add the newly created node to the result linked list with the help of newHead.

```` java
package LinkedList.AddLL;

/**
 * Created by Sumit Jain on 7/10/2016.
 */
public class AddLinkedListForwardOrder {

    public int carry=0;
    public Node newHead = null;
    public Node add(Node h1, Node h2){
        //first we will make sure that both the Linked list has same no of nodes
        // to ensure that we will append 0 in front of shorter list
        int h1Len = getLength(h1);
        int h2Len = getLength(h2);
        if(h1Len>h2Len){
            int diff = h1Len-h2Len;
            while(diff>0){
                Node n = new Node(0);
                n.next = h2;
                h2=n;
                diff--;
            }
        }
        if(h1Len<h2Len){
            int diff = h2Len-h1Len;
            while(diff>0){
                Node n = new Node(0);
                n.next = h1;
                h1=n;
                diff--;
            }
        }

        Node newHead = addBackRecursion(h1, h2);
        //check for the carry forward, if not 0 then we need to create another node for the end
        //example adding 1->1 and 9->9 then recursive function will return 0->0 and carry =1
        if(carry!=0){
            Node n = new Node(carry);
            n.next = newHead;
            newHead = n;
        }
        return newHead;
    }
    public Node addBackRecursion(Node h1, Node h2){
        if(h1==null && h2==null){
            return null;
        }
        addBackRecursion(h1.next, h2.next);
        int a = h1.data + h2.data + carry;
        carry=0;
        //System.out.println(a);
        if(a>=10){
            carry =1;
            a = a%10;
        }
        Node n = new Node(a);
        if(newHead==null){
            newHead =n;
        }else{
            n.next = newHead;
            newHead = n;
        }
        //carry=0;
        return newHead;
    }
    public int getLength(Node head){
        int len=0;
        while(head!=null){
            len++;
            head = head.next;
        }
        return len;
    }
    public void display(Node head){
        Node currNode = head;
        while(currNode!=null){
            System.out.print("->" + currNode.data);
            currNode=currNode.next;
        }
    }
    public static void main(String args[]){
        AddLinkedListForwardOrder l = new AddLinkedListForwardOrder();
        Node h1 = new Node(1);
        h1.next= new Node(1);
        h1.next.next = new Node(1);
        h1.next.next.next = new Node(7);
        System.out.print("First Number : ");
        l.display(h1);
        Node h2 = new Node(9);
        h2.next= new Node(9);
        h2.next.next = new Node(9);
        h2.next.next.next = new Node(9);
        System.out.print("\n Second Number : ");
        l.display(h2);
        Node x = l.add(h1, h2);
        System.out.print("\n Addition : ");
        l.display(x);
    }
}
class Node{
    public int data;
    public Node next;
    public Node(int data){
        this.data = data;
        this.next = null;
    }
}
````
