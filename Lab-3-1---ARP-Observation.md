>  In this lab I used commands to view the ARP cache, ping computers and view and analyze how the ARP requests and Responses would take place and update the cache. 

#### Commands:  

==arp -a== : Displays all connections my computer had made previously and has stored in ARP table. 

==arp -d== : Deletes the ARP cache on local computer. 

==Ping== : sends a request to confirm a connection to another computer with ICMP packet, should receive one back if works. 

**In this lab a VM while recommended was not required, and viewing the computers on the network when pinging one at times firewalls would prevent the pings from going through. ARP broadcast different from ICMP.**

Default Gateway: 192.168.1.250

**Deliverables 1, and 2:**

ARP broadcast source and destination MAC address.

<img width="619" height="459" alt="Git1" src="https://github.com/user-attachments/assets/eb63ead0-6b7e-44b8-a926-0cb1d86c551f" />

The Reply: 

<img width="686" height="464" alt="Git2" src="https://github.com/user-attachments/assets/014740c8-7faa-460c-899f-fcbe1680a868" />


For **Deliverable 3** the whether it is the ARP request or reply, it is simply responding to and confirming that it received the message from the other IP address/Computer. It is responding, my IP address is at this MAC address. It asks all the computes who this IP belongs to, it than responds back that that address is at said MAC address. 

**Deliverable 4**: 
<img width="1030" height="316" alt="Screenshot 2025-09-12 155533" src="https://github.com/user-attachments/assets/ac1248ed-4b16-4ed2-98d0-afb218db47c6" />


Deliverable 5 Drawing: 
![drawing](https://github.com/user-attachments/assets/ea07fbe3-b352-485e-ae48-c0efda93da87)



**Deliverable 6**: I would send a request to my Default gateway, and from there the router would do the rest, I would never see the MAC address on googles end. To see the MAC address on googles end you would have to do some very illegal things. 