# Implement memmove

## Question
````c++
void memmove(void* source, void* destination, size_t size);
````
The interviewer asks you to implement the memmove function from C. The purpose of this function is to move the data from a destination to a source, given a size of data in bytes to move. You should ask if the destination and source pointers can be the same and whether they can overlap.