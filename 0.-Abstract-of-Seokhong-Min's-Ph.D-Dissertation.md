## ABSTRACT

## Cross-Layer Design and Performance Analysis for Maximizing Network Capacity of Wireless Mesh Networks

## Seok-Hong Min

## Department of Electronics, Radio Sciences & Engineering and Information Communications Engineering, Graduate School, Chungnam National University, Daejeon, Korea

### (Supervised by Professor Byung-Chul Kim)

In wireless mesh networks, the path of each flow is determined before the data transmission based on some routing strategies. At this moment, an important factor that should be considered is that the link capacity between mesh routers may be changed based on the current interference of the flow of other mesh router. In general, network availability is also influenced from the interference related to the other layers in the protocol stack.


This problem can be relieved in part by using multiple wireless interfaces and multiple wireless channels. But, it cannot solve the problem completely, because the number of interference-free wireless channels for each flow is limited. Additionally, the channel assignment should be performed carefully to reduce interference, but it is very complicated.


Thus, the key point using wireless mesh networks is to increase network capacity by selecting a path that has high data rate and less interference. Also, mesh routers should transmit packets simultaneously as much as possible by scheduling their transmission times based on the spatial reuse concept. This allows the system throughput to maximize by accepting as
many flows as possible.


One of routing strategies usually used in mesh networks is the shortest-path. If this scheme is applied to the SmartGrid system and link scheduling for data transmission along the determined path is applied, then the current available link capacity is not considered and the overall network cannot be fully utilized. Thus, a routing strategy considering the current available link capacity needs to be proposed. At this moment, one important factor is that the link capacity can be varied depending on how we assign link the capacity between mesh routers. That means, if we assign more resources(slots, frequencies, etc.) to one node, then the other nodes within the interference range cannot use same resource. Consequently, the link capacity will be reduced. So, route discovery and resource scheduling should be considered at the same time by the cross-layer design technique. Many optimization solutions using the cross-layer design have been actively suggested to improve the system capacity for the wireless mesh networks.


In this paper, we consider wireless mesh networks and propose JRS-S and JRS-M algorithms which utilize both route discovery and resource allocation at the same time in order to maximize network capacity under wireless mesh networks. The proposed algorithms use a cross-layer design method based on the numerical modeling in order to control data scheduling adaptively at the link layer and find a high data-rate path with minimum interference for each flow at the network layer. We analyzed the optimal capacity using a numerical solution tool and verified that our proposed algorithm can improve the system capacity by distributing a gateway load efficiently and enhance the system availability.

