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
