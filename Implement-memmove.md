# Question
````c++
void memmove(void* source, void* destination, size_t size);
````
The interviewer asks you to implement the memmove function from C. The purpose of this function is to move the data from a destination to a source, given a size of data in bytes to move. You should ask if the destination and source pointers can be the same and whether they can overlap.

# Solution #1
````c++
void memmove(void* source, void* destination, size_t size)
{
  // Convert to non void pointer to use pointer arithmetic
  char* s = static_cast<char*>(source);
  char* d = static_cast<char*>(destination);

  // Copy over each character (1 byte), copy exactly size bytes
  for(int x = 0; x < size; ++x)
  {
    *d = *s;
    d++;
    s++;
  }
}
````
This solution is the first answer you should give. It is very simple and basic. This solution does not account for when source and destination point to the same memory or there memory overlap. You can easily implement this with a while loop if you wish as well.

# Solution #2
````c++
void memmove(void* source, void* destination, size_t size)
{
  if(source == destination)
    return;

  // Convert to non void pointer to use pointer arithmetic
  char* s = static_cast<char*>(source);
  char* d = static_cast<char*>(destination);

  if(s > d)
  {
    // Copy each byte (char = 1 byte), copy exactly size bytes
    for(int x = 0; x < size; ++x)
    {
      *d = *s;
      d++;
      s++;
    }
  }
  else // (s < d)
  {
    // Copy each byte in reverse
    s = s + size - 1;
    d = d + size - 1;

    for(int x = 0; x < size; ++x)
    {
      *d = *s;
      d--;
      s--;
    }
  }
}
````
This solution is a good next step because it accounts for when destination and source are the same. And when source memory is overlapping with the destination memory, solving the case where you might overwrite some of the memory in source while trying to write to destination and losing some of the data values.