# Ip addressing
![image](https://user-images.githubusercontent.com/62228465/173165556-12281719-75bf-4424-828c-a5623428d0bf.png)


### 1. Classes
The IP address can be divided into five classes

![image](https://user-images.githubusercontent.com/62228465/168685608-3568b209-3eb3-45c1-bd7b-5e8f95c2e00c.png)

in turn, each class can be divided in:
* netid (Unique number): determines the net of a group of addresses, everybody at the same net has to be with the same netid and can communicate
* hostid (Assigned to each host, uniquely identifies the machine)

 > routers only communicate with devices in different net, otherwise we have a overlap

![image](https://user-images.githubusercontent.com/62228465/168685740-1f66bf76-af64-47cd-b84d-f4c6e99ee8d9.png)

1. Class A: feel nets but a lot of hosts (big nets)
2. Class B: 
3. Class C: feel hosts but a lot of nets (small and local nets )

### 2. Restricted or Private and Reserved IPS

| Types of transmission |  Definition  |
| -------------------   | ------------------- |
|  Unicast              |  Transmission to a unique host |
|  Multicast            | Transmission to multiple hosts |
|  Broadcast            |  Transmission to everybody at the same network (scream) |
|  Anycast              | Transmission to not a specif host but for the closest host |

|  Restricted or Private IPS (RFC 1918) |  (only available at intern networks) |
| -------------------        | ------------------- |
|  10.0.0.0/8                |                     |
|  172.16.0.0/12             |                     |
|  192.168.0.0/16            |                     |

>  /8  /12  /16 : determines how many computers fit on the net

|  Reserverd IPs          |                      |
| -------------------     | -------------------  |
|  127.0.0.0/8            |  loopback/localhost  |
|  169.254.0.0/16         |  apipa (automatic Ip configured when routers and network are not available)|
|  0.0.0.0                | Initialization IP|
|  255.255.255.255        | General broadcast |


### 3. Subnet mask

Towards the subnet mask, we can distinguish which part is a network and which is a host. Here we compare the subnet mask with the IP address bit to bit, from left to right where 1 represents the network and 0 represents the host.
in synthesis subnet mask just tells the computer where to look for these portions in a given IP address.

> 255-254-252-248-240-224-192-128-0

`255.255.255.0` here network portion is defined as the 3 first octets and host portion as the last octet.

| Class   |  Binary mask                       | Decimal mask         |  CIDR | 
| ------- | ---------------------------------- | -------------------- | ------|
| A       |11111111.00000000.00000000.00000000 | 255.0.0.0            |   /8  |
| B       |11111111.11111111.00000000.00000000 | 255.255.0.0          |   /16 |
| C       |11111111.11111111.11111111.00000000 | 255.255.255.0        |   /24 | 

Example: `192.168.123.132 /24` 

* Ip address      : `192.168.123.132 == 11000000.10101000.01111011.10000100`
* subnet mask     : `/24 == 255.255.255.0 == 11111111.11111111.11111111.00000000`
* Network address : `192.168.123.0 == 11000000.10101000.01111011.0000000`
* Host address    : `000.000.000.132 == 00000000.00000000.00000000.10000100`

CIDR mask: Classless inter-domain routing

`/25 == 255.255.255.128 == 11111111.11111111.11111111.10000000` 25 means tha number 1 apear 25 conseecutive times.

|  Ip groups         |                     | 
| -------------------| ------------------- |
|  net               |  first addresses (smallest possible number)|
|  hosts             |  range addresses    |
|  broadcast         |  last address    (biggest possible number) |

![image](https://user-images.githubusercontent.com/62228465/171235597-2099e8a6-6cdf-4761-b9e8-7cbbfa5f3f2d.png)


| Class   |  Net         |   Host                     |      Broadcast      | 
| ------- | ------------ | --------------------       | ------------------- |
| A       | 10.0.0.0     |[10.0.0.1 - 10.255.255.254] |  10.255.255.255     |
| B       | 172.16.0.0   |[172.16.0.1 - 172.16.255.254]| 172.16.255.255     |
| C       | 192.168.10.0 |[192.168.10.1 - 192.168.10.254]|192.168.10.255| 

https://www.youtube.com/watch?v=eHV1aOnu7oM


