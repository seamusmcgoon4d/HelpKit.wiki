#prompt
I'm uploading data, lots of data.  
I need to limit the flow. 
Each item is identified by a name. There can be any number of characters and symbols in the name.
There are some things that must be uploaded, some things that I'd rather not have uploaded but I won't freak out if it does, and some things I don't really care about.  


#solution
We're going to work though this one.  

If there are some things that must be uploaded we'll have them written down somewhere. 
If there are some that shouldn't be uploaded we'll have them written as well.

So how can we determine if we need to upload or not.

We could have a list with the name of the object as a key and another value for whether it should be uploaded or not.  
That solution is alright, but it takes a lot of space and would take a lot of time to search the list for each element. In a situation where we have a few million things on the white and black list that could get expensive and take forever.  

How could we eliminate that?  all we need is a yes or no answer as to whether we need to upload or not.  
a hash table would be the ticket.    
How can we make this work though?  

make a hashmap with a size appropriate of the number of elements in the white list.
hash the elements in the white list. how can we do that? convert to guid, then do some magic to change to an index. a quick look up and you can know whether or not to upload.  

What if I have foo in the white list, bar in the black list, and baz in neither and they all get the same index when everything is hashed???   
so what, upload it. The white list must be uploaded, due to pigeon hole we'll have collisions, so if we collide we won't know if it's the whitelist or black list.  
You might be saying but what if at that location we store the name of the type and then walk until no more collisions, comparing the names. No, we don't care. That would be a definite yes/no answer and I'm not interested in wasting the computational power to know for sure.

to condense this solution even farther we can make it an array of ints and treat it like a bit field.