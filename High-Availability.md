## DRBD
* DRBD provides block level replication. The block device can be accessed by only one server.
* If server A is active and B is passive, the link between the servers is down but they are functional, So if B assumes active and A becomes passive, the data replication is not happening. So now, if server B goes down, we can't bring back server A. Because the data is out of sync.