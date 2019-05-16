### HashMap
* To insert values and check for null for first insert
```
if (!map.containsKey(key)) {
    map.put(key, new ArrayList<>());
}
map.get(key).add(s);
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