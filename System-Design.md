## Sizes in Bytes for different data types:
| Type          | Size Bytes |
|---------------|------------|
| TINYINT       | 1          |
| INT           | 4          |
| LONG          | 8          |
| VARCHAR(size) | size * 1   |
| DATE          | 1          |
| DATETIME      | 8          |
| TIMESTAMP     | 4          |
|               |            |

* Reading 1 MB sequentially from memory takes about 250 microseconds, while reading from SSD takes 4x and from disk takes 80x longer.

### Handy metrics based on numbers above:
* Read sequentially from disk at 30 MB/s
* Read sequentially from 1 Gbps Ethernet at 100 MB/s
* Read sequentially from SSD at 1 GB/s
* Read sequentially from main memory at 4 GB/s
* 6-7 world-wide round trips per second
* 2,000 round trips per second within a data center

### Back of the envelope calculation shortcuts:
* 10^3 Byets = 1KB
* 10^6 Bytes = 1MB (10^6 = 1 Million)
* 10^9 Bytes = 1GB (10^9 = 1 Billion)
* 10^12 Bytes = 1PB (10^12 = 1 Trillion)
### Hashing:
* MD5 suffers from collision.
* BASE62 is useful over BASE64 for url as base62 only inlcudes (a-Z,0-9).

### SQL vs NoSQL
https://www.mongodb.com/nosql-explained

### HTTP
* HTTP Long Polling https://www.ably.io/concepts/long-polling

## System Design
### Tiny URL
* https://medium.com/@sandeep4.verma/system-design-scalable-url-shortener-service-like-tinyurl-106f30f23a82
