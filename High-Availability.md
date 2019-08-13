## DRBD
* DRBD provides block level replication. The block device can be accessed by only one server.
* If server A is active and B is passive, the link between the servers is down but they are functional, So if B assumes active and A becomes passive, the data replication is not happening. So now, if server B goes down, we can't bring back server A. Because the data is out of sync.

HA Issues:
* The orchestrator maintains the copy of the config it pushes it doesn't sync back, so the config can not be changed.
* The ISRv can be setup in HSRP/VRRP itself, in this case we have to bring the other VM but not using the shared disk.
* Preserve the IP.

## Meeting Notes: 08/12/2019
HA:
Box-level HA or VM level HA. Zone level HA is provided.
VNF state of active/backup state notion should couple-up with ha-notion of VM’s. As long as network can support seamlessness, then we should be ok. Problem is that hypervisor level does not know ha-level. Bottomline is that VM, no matter where firewall/router is out, should be able to reach the network.
Failover model: firewall VM to avoid licensing. No need for disk redundancy here. You can reuse or not reuse disk. All config needs to come from the controller.
VManage - as long as config is the same as pushed by VManage, we should be ok.
Cluster management: ease of provisioning; single portal to manage multiple devices; portal-only option; cannot limit to HA-VM’s only. Needs more discussion.
Come with algorithm at boot-up to detect active/standby
Switchover - multipath route to detect failure; use storage access/route as another option
Monitoring application VM - IP address; reliably detect if application is running or not; ping is the only option; assume that application IP is given, and user will configure the IP in that application.
We will only support Linux or Windows VM’s.
No current DHCP Support within NFVIS ENCS; may need to synchronize MAC address; this may need change in ESC
We can use the same IP when we move the VM (switchover)
 
===========================
Yang:
VLAN for other-system-IP
Need a way to configure VLAN on the bridge
We configure IP on LNA Bridge only currently
In NFVIS we don’t apply IP; only at VM level
Which IP address will be used to talk to other ENCS
 
 
===========================
Other notes on DRBD:
Do we need to carve out a separate physical/logical volume?
Can we launch a VM on the volume?
What is the mechanism for notification from DRBD to HA-agent about state change? We may need to trigger a VM switchover if DRBD decides that something is wrong.
What is the mechanism for notification from HA-agent to DRBD about state change? We may need to trigger a VM switchover if Ha-agent decides that something is wrong.