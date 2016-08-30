# 1. Initialinzing startup the SCONE
   The router SCONE(Software Component Of NetFPGA) is a user level router.

**1.1 Setup the cpuhw file**
* A text file named cpuhw must exist in the sw directory that you execute the scone binary.

      The format is as follows:  <interface name>  <ip address>  <ip mask>  <mac address>

      An example: eth0 192.168.0.2 255.255.255.0 00:00:00:00:00:01


        
    * Inside SCONE the interfaces are typically named and referred to as eth0-3, which correspond to the nf2c0-3 ports.

    * (Optional) Specify a text file containing static routes 

        A text file containing static routes to be added on startup can be specified from the command line using the '-r' parameter, ie '-r rtable.netfpga'. The format is as follows:
            <net> <next hop> <mask> <outgoing interface name>
        An example:
            192.168.130.14 192.168.130.9 255.255.255.254 eth1

    * (Optional) Specify a file to log packets in pcap format 

        Specify a file using the '-l' command line parameter, ie '-l scone.log', all packets received by SCONE will be logged using pcap format to this file. This file can be opened and examined using Wireshark. Note packets that take the hardware forwarding path will not appear in this log file.




