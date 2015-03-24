#Problem
You have a random number generator that returns between 1 and 100,000.  
This is called 1 million times.
I don't care what numbers are returned or how many times they're returned. I care which numbers are not returned.

#Solution  
Start with the basics    
array of int or bool with 100k elements  
when it's returned mark as 1 or true  
iterate through the array and print out when it's 0  

how can you make it better?  
100k ints is 800k in memory.  
100k bool is 100k in memory.  

a bit field is a better solution.  
100k bits is 12500 bytes, much better.  

##Sub-problem
write a way to index into the bit field.  
what sort of an array did you use? char or int?  


which would be faster in machine using x86?  
int would be better in this case, due to the 32 bit registers.