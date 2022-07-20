## STL
* Vector
* Map
 
Iterate over map:
``

* Priority Queue
 ```
priority_queue(ClassName, vector<ClassName, Comparator>)
class Comparator
{
    bool operator() (ClassName& c1, ClassName& c2) {
        // This will make the priority queue a min priority queue maintaining chronological ordering
        return c2.field <= c1.field;
        // This will make the priority queue a max priority queue maintaining chronological ordering
        //return c2.field > c1.field;
    }
};
 ```

