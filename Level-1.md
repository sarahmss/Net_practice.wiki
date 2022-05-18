# Level 1
In Level 1 we have to configure computers on the same network.

### Problem:
Unfortunately, initially the  IP address at interface A1 does not have the same network portion as the IP address at interface B1.
to fix this, we need to put A1's ip in the range `[104.99.23.0, 104.99.23.255]`.

similarly, the network portion of the IP address of D1 and C1 also does not match. However, this time, the range changes due to the class change of the subnet mask  (`subnet: 255.255.255.0 --> range: [x.y.z.0, x.y.z.255]` to `subnet: 255.255.0.0 --> range: [x.y.0.0, x.y.255.255]`)

![image](https://user-images.githubusercontent.com/62228465/168930355-2a7d2d3f-7d89-4413-b41d-04aa024d8c05.png)
