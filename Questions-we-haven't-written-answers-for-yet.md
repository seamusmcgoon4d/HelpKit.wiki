# Questions we haven't written answers for yet, but might come back and fill out later

* Write function that converts numbers to words. That is, function accepts integer (other larger numerical data type if requested) and outputs the string/word equivalent of that number. For example, if 123 is the input, then "One hundred twenty-three" should be the output

* Write function that takes two singularly linked lists as inputs. Each node contains a single-digit integer number. Add the numbers in the lists together as though you were adding numbers on paper:

```
[head ptr] -> [1] -> [2] -> [3]
[head ptr] -> [4] -> [5]
output: [head ptr] -> [1] -> [6] -> [8]
(because 123 + 45 = 168)
```

* Write function that detects if linked list has a loop in it:

```
               ---------------------------
               |                          |
               v                          |
[head ptr] -> [node] -> [node] -> [node] -|
```

* Write functions that calculate fibonacci. Write a function that calculates it iteratively and one that calculates it recursively.
```
Fibonacci sequence: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, ...
Each number is the sum of the previous two numbers in the sequence.
```

* Why are recursive functions used? That is, why would you choose to write a function recursively as opposed to iteratively, or why would a recursive function be used at all?
```
The answer I gave talked about having the algorithm divide the problem in half, then those halves in half and so on. Divide and Conquer type of technique.
```

* What's an example for when/why you'd use a queue or a stack? That is, examples for when you'd use one instead of the other, or what is a usage example for each one.

* How would you calculate INT_MAX? (If you wanted to find the numerical value without looking it up).
```
Ints are 4 bytes.
Each byte is 8 bits:
1 byte = _ _ _ _  _ _ _ _ (0's or 1's)

INT_MAX:
 v (sign bit)
 0111 1111 1111 1111 1111 1111 1111 1111
|         |         |         |          |
  1 byte    1 byte     1 byte    1 byte

INT_MAX = 2^31

We can split exponents up:
2^31 = 2^10 * 2^10 * 2^10 * 2^1
     = 1024 * 1024 * 1024 * 2 = 2,147,483,648 (minus 1 for sign bit) = 2,147,483,647
(And because 2,147,483,648 would be 1000 0000 0000 0000 0000 0000 0000 0000)
```
