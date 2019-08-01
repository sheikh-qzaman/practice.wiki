* To find value of 2^h, 1 << h. So it works by this, If we left shift x once, that means x * 2. Now we have to find 2^h, i.e. 2^3 = 2*2*2. Basically, if we left shift 1, h times we get 1 << h = 2^h.
* To find mid in binary search, use lo + (hi - lo) / 2 instead of (lo + hi) / 2 as it will overflow if hi is near or Integer.MAX_VALUE
* Overlap intervals: 
```
private boolean overlap(Interval i1, Interval i2) {
    return (Math.min(i1.end, i2.end) >
            Math.max(i1.start, i2.start));
}
```
