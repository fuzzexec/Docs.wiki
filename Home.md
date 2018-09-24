> **************Basic Network Troubleshooting steps on Azure Linux Virtual Machine**************

> Note: VM Image: Cent OS 7.2

***


********Need to make changes in /etc/resolv.conf persistent.********

=> resolv.conf -> Basically , system’s DNS resolver.

Hosts in Azure gets its address from DHCP from Azure along with the DNS servers, so it automatically overwrites resolve.conf after restart of the VM.
To make the changes persistent: edit your /etc/sysconfig/network-scripts/ifcfg-ethX file (whatever your interface is) and add the directive "PEERDNS=no".
Be careful while making changes to this file as it has other parameters too, changing which might break the functionality.

<img src=https://cdn.pbrd.co/images/HFivMO8.png>



********Sending Files********

Sometimes, files needs to be moved from one account to another (in different VMs).

Example: We have a VM that is only locally accessible.
We will have a machine which we will be accessible via WinSCP to access via Public IP of the VM.

Solution: Send the file from the machine with no Public IP to machine with Public IP via “scp”.
Then access the machine with Public IP with WinSCP.

(This might me little tiring, but works. If anyone has any other solution, feel free to add it.)

 
scp username@(Machine IP):(file)(Remote machine)      (dir to save in)(Local machine)

<img src=https://cdn.pbrd.co/images/HFiB2UA.png>

********Layer 4 ping on Linux machine.********

Easier way: “NMAP”, simple and elegant .
It has utility called “nping”.

* --tcp -> TCP probe mode.
* -c -> count, as to how many packets you want to send. 0 -> continuous ping.
* -p -> port.

<img src=https://cdn.pbrd.co/images/HFiBR6P.png>


********Route table in Linux.********

-> netstat -rn (Like “route print” in windows)

<img src=https://cdn.pbrd.co/images/HFiCkf3.png>



********List listening ports: You can use either “netstat” or “ss”, both do the same job.********

=> netstat -ntplu
* -n -> numeric value (do not resolve service names).
* -t -> TCP sockets.
* -u -> UDP sockets.
* -p -> Processes.
* -l -> Listening     

<img src=https://cdn.pbrd.co/images/HFiEkRX.png>

If the list of the listing port is huge, use “grep” to sort the clutter out

 
********SElinux********

Most of the RHEL comes with SELinux (Security-Enhanced Linux), which provides multi-level security.
This sometimes can restrict some services to function.

You can check this via command: getenforce.
 

It have 3 values:
1. Enforced : Actions contrary to the policy are blocked and a corresponding event is logged in the audit log.
2. Permissive : Actions contrary to the policy are only logged in the audit log.
3. Disabled : The SELinux is disabled entirely.

It can be enforced in the file : vi /etc/sysconfig/selinux

 

Make sure that it is “Disabled”.
If it is enforced, disable it and reboot the system.

It usually does not have much affect the functionality of running processes, but this could be used in your troubleshooting step just to a check.
***
