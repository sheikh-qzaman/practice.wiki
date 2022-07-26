## STL
* Vector
* Map
 
Iterate over map:
``

* Priority Queue
 ```
priority_queue(ClassName, vector<ClassName>, Comparator)
class Comparator
{
    bool operator() (ClassName& c1, ClassName& c2) {
        // This will make the priority queue a min priority queue maintaining chronological ordering
        return c1.field >= c2.field;
        // This will make the priority queue a max priority queue maintaining chronological ordering
        //return c1.field < c2.field;
    }
};
 ```
### String
* Tokenize
A stringstream associates a string object with a stream allowing you to read from the string as if it were a stream.
```
    string line = "GeeksForGeeks is a must try";
    vector <string> tokens;
    stringstream sstream(line);
    string tmp;
     
    // Tokenizing w.r.t. space ' '
    while(getline(sstream, tmp, ' ')) {
        tokens.push_back(tmp);
    }
```
