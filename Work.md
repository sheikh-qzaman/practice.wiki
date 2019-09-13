## DPDK:
DPDK is a library which works in conjunction with OVS. In plain OVS the control plane is in user space but the data plane is in kernel space. So when a packet routing entry is missed, there needs to be context switch between from the kernel space to user space. In case of DPDK both control and data plane are in user space. So there are no context switch. Thus improve in performance.
* PMD core allocation needs to take care of NUMA nodes.
### ISRv can't handle multiple queue. Packets drop.
### With DPDK lldp doesn't work. As the NIC is removed from kernel and put into dpdk driver, lldp doesn't work. Workaround is to put a veth pair in the bridge and mirror the traffic from the nic to the veth. Then apply the lldp on the veth.
### Hugepage
VM and OVS needs hugepages. The rest of the system uses regular pages. Allocating hugepages upfront limits the system to grow if needed. We can't predict how much RAM is enough. Tomcat/Java also hogs lots of RAM. Dynamic hugepage solves the problem, but if the system memory is fragmented then the performance will not be as good. Also setting up large size of hugepage takes lots of time. Some of the system has very high RAM. Hugepage allocation during after system comes up takes too long, needs to be done during system boots up. 1GB huge pages are better but smaller VM's will waste RAM.
## Cgroup
When sending multicast traffic, the portal becomes very slow. This is because the datapath is being utilized high and portal/tomcat/confd/esc services are not able to get enough resource. So we need to do some profiling. Cgroup creates different slices and each slice can have a predefined share of the cpu. It can go beyond that boundary if available, but should relinquish if other requires. Identifying which processes are resource hungry and which processes are grouped together and put in in same slice.
## Secure Overlay:
If NFVIS sits behind NAT and the orchestrator doesn't have access to NFVIS. So we need to create a secure tunnel with NFVIS and orchestrator. Secure tunnel has tunnel IP and a system IP. When creating the tunnel, we need to know what is the outgoing interface to use. For a zero touch deployment PnP can push the config, but it doesn't know which is WAN interface. We provide a config for setting the wan to wan-br by default, if not pushed. With the case of Dual WAN, any of the wan interface can be the active interface. So another variable to declare the second wan interface. Tunnel will try to establish on the first, if it fails it will try the second one.
* Message queue is used to buffer vm notifications and restart queue processing after sudden reboot.
* The client (NFVIS) need to initiate the connection to the ISR otherwise the ISR can't reach NFVIS. Because of timeout after a while headend can't reach NFVIS, so we have to ping the ISR after certain interval.
Single IP:
If we only have one IP available for NFVIS and that has to be given to ISRv then we setup route to access NFVIS through NFVIS. Once NFVIS boots up it'll take the WAN IP. Then when ISRv is deployed in single IP mode, NFVIS will release the IP and ISRv will overtake. But if ISRv goes down or crashes, then NFVIS loses connectivity. So NFVIS has to monitor ISRv and take over the IP if necessary. 
Dual WAN:
If both WAN have DHCP then we'll try getting DHCP IP on both interfaces, whichever succeeded will be the WAN interface. But then we'll have toggling between the WAN interfaces. So we run the dhclient on the first interface, if that fails we run on second one. It'll toggle between the interfaces. Once the system logs in for the first time, there is option to stop the toggling behavior and set the correct WAN interface. If any of the WAN interface is set to manual IP then toggling will stop and the other interface will try to get DHCP IP.
## Dual DHCP:
Dual DHCP Findings and Behavior:
By Default, both wan-br and wan2-br will be on DHCP mode.
Both of the interfaces will try to acquire DHCP IP, after getting IP, a default gateway through that interface will be added to the route table.
The interface which gets IP later will have the route entry at the top of the table.
Even though there are multiple default gateway, only the topmost one will be active. Running config should reflect the current active gateway.
Changes are required in dhclient to achieve supporting dual gateway in the routing table. Currently, dhclient will overwrite the previous default gateway.
In case of setting IP manually to any DHCP interface, default gateway entry should be removed for that interface.
In the event of interface goes down, the default gateway should be removed. The behavior I’ve seen: If i.e. wan-br is getting dhcp IP through GE0-0, turning GE0-0 down, neither stops the dhclient on wan-br nor the removes the IP/Gateway. Only when wan-br is down, the IP and gateway is gone.
Currently with dual WAN we have toggling behavior, where if any of the interface gets DHCP IP the interface stops trying to acquire DHCP IP. With Dual DHCP, that’s not necessary anymore. Both interface will continue to acquire dhcp IP.
The wan IP will be of the interface with active gateway.

1. When the physical interface connected to the wan-br (or any other bridge)
    goes down, you have to remove the corresponding default gateway learned
    from wan-br.
2. If two links are connected to the wan-br (link bundling), then when both the
    links are down, then remove the default gateway learned through the
    port channel interface.
3. Make sure the above works when an interface is administratively shutdown
    or when a cable is removed or the link goes down.
4. We also support DHCP configuration on any bridge in the system (not only
     the wan-br, wan2-br and mgmt. interface). So you should test this logic
     with other types of bridges also.

### Dual DHCP problem with secure overlay:
Secure overlay establishes the tunnel with WAN interface, if with Dual DHCP the active interface changes, then we have to identify the change and re-establish the connection.
## Track State
When a NIC goes down the VM is not aware of the state of the NIC as it is connected to a bridge. So NIC state change needs to be captured. Ifplugd provides a way to put hook on the interface, whenever a interface state changes netconf notification is sent. Then get which bridge the nic is connected and change the state of the interfaces of the VMs on that bridge.
Monitoring
## Performance
* VM are pinned to specific core to increase performance. If multiple cores, they need to be in the same NUMA node otherwise they will have access to different cache.

## Portal, Login, Authentication, Session:
There are several api from different services. Need to have a unified point of access. And also each of the api authentication needs to done at one place.
Set up a reverse proxy at port 80 and based on the url proxy to appropriate server. Authentication is better to done by the gateway api. NodeJS is the gateway server for all portal authentication.

Session:
Set cookie security options
Set the following cookie options to enhance security:

secure - Ensures the browser only sends the cookie over HTTPS.
Note be careful when setting this to true, as compliant clients will not send the cookie back to the server in the future if the browser does not have an HTTPS connection.
httpOnly - Ensures the cookie is sent only over HTTP(S), not client JavaScript, helping to protect against cross-site scripting attacks.
domain - indicates the domain of the cookie; use it to compare against the domain of the server in which the URL is being requested. If they match, then check the path attribute next.
path - indicates the path of the cookie; use it to compare against the request path. If this and domain match, then send the cookie in the request.
expires - use to set expiration date for persistent cookies.
* For every page request, the server session is checked and the cookie session id is also checked. If both exists then the user has an active session and logged in automatically.

## High Availability
* Only two nodes need to be configured in high availability cluster setup.
* After fail-over the other node need to be bring up all the VM(s), so enough resources need to be present.
* Can be configured as active-active where both nodes are running different services, but then after fail-over there need to be enough resource to bring up failed node. It is very important to move the whole service chain, not just partial VM. Because, a service chain consisting of Router and firewall, both need to be in the same host. How to address this?
* If a VM in a service chain fails, do we move the whole service chain or try to recover the VM.
* In case 

## Service Chain Monitoring:
Orchestrator will give the list of VMs, each incoming/outgoing interfaces, network they are connected to, IP on those vNIC, the VLAN information. From there we have to formulate the service chain. First we'll put container and connect to the beginning and end of the service chain. If this connected to a OVS we connect the container to OVS, if to SR-IOV, connect the container to SR-IOV VF of the same pnic. There were issues getting the traffic from SR-IOV as SR-IOV is hair-pinned or in vespa mode. If this service chain is not working, then we go granular and try to pin point the source of issue.
* Some interfaces has multiple sub interfaces, so we need to try all the sub-interfaces with different vlan configuration.
* For container, the gateway will be the interface which is in same bridge, and the destination will be the container on the other end.
* If ASAv is in bridge mode, then the next hop is not ASAv, but the outgoing interface connected to ASAv. So this is L2 service chain. Patent Pending.
* Some router like ISRv doesn't allow ICMP for ping, only TCP, but for Palo Alto network, ping works through ICMP.
* The round trip latency of ping can be used to measure the service chain throughput.
* When we don't get ping, we have to identify the broken link by placing the container with granular chains.
* Constructing the service chain was the difficult part.
* If the IN router interface is a VPN end point, then we cannot send ping, as the container need to establish a VPN tunnel to traffic to be forwarded. Known Issue.
* If a router doesn't broadcast it's routes, then the router before it will not be able to find the next hop. So the before router is not faulty.

## ESC VM Lifecycle
DPDK  hot-mod  dependency•Preserving  mac-address, uuidfor  back-up  / restore
* ESC has VIM driver for different cloud providers, i.e openstack, vcenter, aws. We need to add a VIM driver for KVM based NFVIS platform. On NFVIS there will be lower level apis which VIM driver will talk to for VM/service chain deployment. VimUtils.java
* Read metadata regarding admin password, configuration, security groups (which port to open, which protocol to open) from a file and parse it with json.
Backend Javascript:
Register Image:
Check whether image exists. Create appropriate size volume and volume pool for the image. store the image in the volume
