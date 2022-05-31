# Level 5

at this level, we are handling static routing -a form of routing that occurs when a router uses a manually-configured routing entry, rather than information from dynamic routing traffic- so, will be useful to keep in mind the rules to assign the IP address to the router:

1. All the LAN and WAN should be in different networks (or should not repeat the same networks)
2. Router Ethernet IP and the LAN network assigned should be in the same network
3. Both of the interfaces of the router facing each other should be in the same network
4. All the interfaces of routers should be in different network

### Problem
in client A Routes box we have to set:
     at the left box  : (0.0.0.0/0) default -> matches with everybody and indicates we send to all networks
     at the right box : the same IP of interface R1  (3º rule)
in client B routes box we just have to put the same IP of interface R2 since default it is already in the left box.
Besides that we follow the rules learned at the previous levels to allow the communication between A1 --> R1 and B1 --> R2
![image](https://user-images.githubusercontent.com/62228465/171075884-c5dfc70f-05af-4767-8ab7-7c02e1df8860.png)


