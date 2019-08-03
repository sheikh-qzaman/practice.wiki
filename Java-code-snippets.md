### HashMap
* To insert values and check for null for first insert
```
List<Integer> list = map.getOrDefault(key, new ArrayList<>());
list.add(val);
map.put(key, list);
```
* If values are a collection, add all the values:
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