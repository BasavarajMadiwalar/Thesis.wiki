# The following options are explored for the implementation of mDNS packet forwarding mechanism.

1. Buffer OPC-UA server generated mDNS Packets in Controller and Install Flows and PacketOut Buffered Packets once the coordinator device is identified.
2. Buffer OPC-UA server generated mDNS Packets in Controller and respond on behalf of coordinator with mDNS probe messages.   

## Probable Implementation Steps for first option. 

1. Once we receive mDNS packets from OPC-UA server, we will buffer them inside controller.
2. Next, we will figure out the coordinator device.
3. Next we will set the flow rule to forward the mDNS Packets towards coordinator identified in Step 2. 
4. Next we setup reverse path from the identified coordinator to all the OPC-UA server that will register with identified coordinator. 
5. Step 4 is achieved in a way similar to implementing multi-cast flow. On each switch, we will create a rule that behaves similar to IGMP grouping mechanism.
6. For example, if we have identified on switch 1, hosts connected to port 5 and 10 will talk to coordinator 1. Then a rule specifying, any packet with src ip of coordinator and dstip of 224.0.0.251 will be forwarded to these two ports.    
    