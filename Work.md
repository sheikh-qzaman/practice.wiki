## DPDK:
DPDK is a library which works in conjunction with OVS. In plain OVS the control plane is in user space but the data plane is in kernel space. So when a packet routing entry is missed, there needs to be context switch between from the kernel space to user space. In case of DPDK both control and data plane are in user space. So there are no context switch. Thus improve in performance.
* PMD core allocation needs to take care of NUMA nodes.
### ISRv can't handle multiple queue. Packets drop.
### Hugepage
VM and OVS needs hugepages. The rest of the system uses regular pages. Allocating hugepages upfront limits the system to grow if needed. We can't predict how much RAM is enough. Tomcat/Java also hogs lots of RAM. Dynamic hugepage solves the problem, but if the system memory is fragmented then the performance will not be as good. Also setting up large size of hugepage takes lots of time. Some of the system has very high RAM. Hugepage allocation during after system comes up takes too long, needs to be done during system boots up. 1GB huge pages are better but smaller VM's will waste RAM.
## Cgroup
When sending multicast traffic, the portal becomes very slow. This is because the datapath is being utilized high and portal/tomcat/confd/esc services are not able to get enough resource. So we need to do some profiling. Cgroup creates different slices and each slice can have a predefined share of the cpu. It can go beyond that boundary if available, but should relinquish if other requires. Identifying which processes are resource hungry and which processes are grouped together and put in in same slice.
## Secure Overlay:
If NFVIS sits behind NAT and the orchestrator doesn't have access to NFVIS. So we need to create a secure tunnel with NFVIS and orchestrator. Secure tunnel has tunnel IP and a system IP. When creating the tunnel, we need to know what is the outgoing interface to use. For a zero touch deployment PnP can push the config, but it doesn't know which is WAN interface. We provide a config for setting the wan to wan-br by default, if not pushed. With the case of Dual WAN, any of the wan interface can be the active interface. So another variable to declare the second wan interface. Tunnel will try to establish on the first, if it fails it will try the second one.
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

## Portal Backend, login, authentication, NodeJS
* Set up a nodejs based web server for login and authentication apis. Authentication includes creating a session, storing the session information. Attaching the session information in a cookie. Every request will be checked for the session cookie and express-session will verify the session exists in session store. If present the user is already logged in. express-session de-serialize the session information from the store to req.session. The session cookie was sent by signing with the secret key. So, tampering is not possible. Any attacker need to have the session cookie to use the logged in session. Now even if cookie is not HttpOnly, because of same origin policy of the browser, another site won't be able to access the cookie. But CSRF requests will pass the cookie automatically. For that we need to do CSRF prevention. If the connection is not https, attacker can retrieve the session from cookie with sniffing.
* ConfD uses different apis, Initially set up nginx as proxy for confd. But confd is authenticated by username/password, token not supported. So need to proxy confd apis from nodejs. username password will be attached to cookie session and then passed to confd apis. Instead we can just save the username and password in session and use it.
* If user cookie exist but, session doesn't exist due to server restart, delete cookie and log out.
* Count number of unsuccessful attempts, and block login.
* Change default password.
* proxy requests to confd.