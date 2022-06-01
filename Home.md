Welcome to the Net_practice wiki!

### 1. Usefull links 
1. [Soraia's notion](https://soraianovaes.notion.site/NetPratice-93dc27b925024d229723170ee3f3d726)
2. [IPV4 addressing course](https://www.youtube.com/playlist?list=PLAp37wMSBouCU49LV0qFbItufigjYk-sp)
3. [Solved chalenges](https://github.com/lpaube/NetPractice)
4. [IP calculator](https://www.calculator.net/ip-subnet-calculator.html) 

### 2. Netpractice components

|  Components             |       What a hell is that               |
| -------------------     | -------------------  |
|  ![image](https://user-images.githubusercontent.com/62228465/171299638-812d9bbc-14a3-493e-8a32-fd47ac2ed408.png)            |  1. Client: is the machine (user agent for web) 2. Interface:  the mechanism by which a user interacts with an application, service, or system    |
| ![image](https://user-images.githubusercontent.com/62228465/171299990-3baffa05-647c-40b7-9729-5498f436fea9.png)             |   Facing interfaces must have the same mask and be at the same usable range of hosts to communicate                                                    | 
|![image](https://user-images.githubusercontent.com/62228465/171300567-1e6ebc47-ae17-4772-b0ea-a4d8698d6404.png)              | A switch is a device utilized to connect devices at the same network. Unlike a router, the switch does not have an interface as it only distributes packets to your local network and cannot communicate directly with a network outside your own.                                                      |                                                  
| ![image](https://user-images.githubusercontent.com/62228465/171300494-d07de33c-3bf7-42ea-8e8a-fdfcd6ab8436.png)             | interfaces connected by a switch must have the same mask and be at the same usable range of hosts to communicate since they are in a unique network.    |
| ![image](https://user-images.githubusercontent.com/62228465/171300907-1f532b09-deb7-40b1-b560-a10967b1dc50.png)             | Routers are used to connect multiple devices at the same network as a switch but with a bonus of connecting multiple networks. The Router has an interface for each network to which it is connected. These interfaces must have different maks so that the range of possible IP addresses on one of your interfaces does not overlap |
|![image](https://user-images.githubusercontent.com/62228465/171304193-fec353a9-0ec9-4ee7-99af-9d382f14ef7b.png)              | A client can have a Routing table composed by destination in the left box, and Next-hop in the right. A routing table is stored in a router or in a host and it lists the routes to specific networks. Destination specifies a  neet address in which a host is the package's final destination. Meanwhile, next-hop refers to the closest router a packet can pass through.|
| ![image](https://user-images.githubusercontent.com/62228465/171304894-db135bd9-b978-4ad9-9b03-70ef0842b89d.png)             | the `default == 0.0.0.0/0` route will use the next-hop address to send packages in its way without providing a specific destination. it is compatible with any network|
|![image](https://user-images.githubusercontent.com/62228465/171305892-7a2b01bc-4555-4c1f-ba2a-10a6918a4acf.png)              | the internet behaves like a router but the interfaces directly connected to it cannot assume a Restricted or Private IPS (`10.0.0.0/8  172.16.0.0/12  192.168.0.0/16`) |



