### Comparator

### HashMap
* To insert values and check for null for first insert
```
List<Integer> list = map.getOrDefault(key, new ArrayList<>());
list.add(val);
map.put(key, list);
```
* HashMap values() returns Collection<V>, to put in a list:
```
List<Integer> list = new ArrayList(map.values());
```
or
```
list.addAll(map.values());
```
* Iterate over the map:
```
for(Map.Entry<String, List<String>> entry : map.entrySet()) {
    entry.getValue();
    entry.getKey();
}
```
* Iterate over the keys:
```
for(String key : map.keySet()) {
    int val = map.get(key);
}
```

### Priority Queue
* The default behavior of PriorityQueue is max heap. To override use Comparator.
```
PriorityQueue<Integer> pq = new PriorityQueue<>((e1,e2) -> {
    return e1 - e2;});
List<Integer> list = new ArrayList<>();
IntStream.range(0, a.length).forEach(i -> list.add(a[i]));
pq.addAll(list);
```
Returning e1 - e2 will form max heap. Return e2 - e1 to form min heap.
### Collection
To sort a collection:
```
Collections.sort(list,[comparator]);
```
List of integer array can be declared
```
List<int[]> list = new ArrayList<>();
```
List toArray() method returns Object[]. To get the int[][] use:
```
list.toArray(new int[0][]);
```
### Regular Expression
* Use escape character for split function, i.e. to split a string based on '.' need to use:
```
str.split('\\.');
```
* For splitting based on spaces, need to check if the space, tab and all the whitespace need to considered. Also need to take all the spaces not just only one occurance of it.
* To split on multiple occurrences of whitespace:
```
str.split('\\s+');
or
str.split('[\s]+');
```
* Just to split on multiple occurances of space:
```
str.split(' +');
```