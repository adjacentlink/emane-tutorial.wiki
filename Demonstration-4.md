## Purpose

This demonstration will use the IEEE 802.11abg radio model and the Virtual Transport to demonstrate flow control between a radio model and the transport boundary as a mechanism to convey network bandwidth availability via application socket buffer backup. 

## Background

Background information for this demonstration includes:

 * [IEEE 802.11abg Radio Model](https://github.com/adjacentlink/emane/wiki/IEEE-802.11abg-Model)
 * [Virtual Transport](https://github.com/adjacentlink/emane/wiki/Virtual-Transport)
 * [Flow Control](https://github.com/adjacentlink/emane/wiki/Flow-Control)

## Activity 1 - Flow control in action

Changes were made to the [TUN/TAP](https://www.kernel.org/doc/Documentation/networking/tuntap.txt) driver in kernel version 3.8 which removed support for back-pressure use cases. In order to configure flow control in the Virtual Transport you will have to use [tun_flowctl](https://github.com/adjacentlink/tun_flowctl), a lightly patched version of the TUN/TAP driver which restores back-pressure. 

===

This activity will create two IEEE 802.11abg networks. Each network will be separated by frequency without any interference. Network 1 will contain NEMs 1 and 2, and *will not* have flow control enabled.  Network 2 will contain NEMs 3 and 4, and *will* have flow control enabled.

1. Change directory into the Demonstration 4 directory  

    ```
    [me@host emane-tutorial]$ cd 4
    ```

2. Take a look at *platform1.xml* and *platform3.xml*

    *platform1.xml* and *platform2.xml* are virtually identical. These are the emulator configurations used by Network 1, the non flow control enabled network.

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE platform SYSTEM "file:///usr/share/emane/dtd/platform.dtd">
    <platform>
      <param name="otamanagerchannelenable" value="on"/>
      <param name="otamanagerdevice" value="eth1"/>
      <param name="otamanagergroup" value="224.1.2.8:45702"/>
      <param name="eventservicegroup" value="224.1.2.8:45703"/>
      <param name="eventservicedevice" value="eth1"/>
      <param name="controlportendpoint" value="0.0.0.0:47000"/>

      <nem id="1" definition="ieee80211abgnem.xml">
        <transport definition="transvirtual.xml">
          <param name="address" value="10.100.0.1"/>
          <param name="mask" value="255.255.255.0"/>
          <param name="flowcontrolenable" value="off"/>
        </transport>
        <mac definition="ieee80211abgmac.xml">
          <param name="flowcontrolenable" value="off"/>
        </mac>
        <phy>
          <param name="frequencyofinterest" value="2G"/> 
          <param name="frequency" value="2G"/>
        </phy>
      </nem>
    </platform>
    ```

    Likewise, *platform3.xml* and *platform4.xml* only differ by NEM Id and *vif* address. These are the emulator configurations used by Network 2, the flow control enabled network.

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE platform SYSTEM "file:///usr/share/emane/dtd/platform.dtd">
    <platform>
      <param name="otamanagerchannelenable" value="on"/>
      <param name="otamanagerdevice" value="eth1"/>
      <param name="otamanagergroup" value="224.1.2.8:45702"/>
      <param name="eventservicegroup" value="224.1.2.8:45703"/>
      <param name="eventservicedevice" value="eth1"/>
      <param name="controlportendpoint" value="0.0.0.0:47000"/>

      <nem id="3" definition="ieee80211abgnem.xml">
        <transport definition="transvirtual.xml">
          <param name="address" value="10.100.0.3"/>
          <param name="mask" value="255.255.255.0"/>
          <param name="flowcontrolenable" value="on"/>
          <param name="devicepath" value="/dev/net/tun_flowctl"/>
        </transport>
        <mac definition="ieee80211abgmac.xml">
          <param name="flowcontrolenable" value="on"/>
        </mac>
        <phy>
          <param name="frequencyofinterest" value="3G"/> 
          <param name="frequency" value="3G"/>
        </phy>
      </nem>
    </platform>
    ```

    To enable flow control, you must set configuration in both the radio model and the transport boundary. The configuration parameters are the same for both the IEEE 802.11abg radio model and the RF Pipe radio model.

    1. [*flowcontroltokens*](https://github.com/adjacentlink/emane/wiki/IEEE-802.11abg-Model#flowcontroltokens)
    2. [*flowcontrolenable*](https://github.com/adjacentlink/emane/wiki/IEEE-802.11abg-Model#flowcontrolenable)

    For the Virtual Transport, there is only one configuration parameter.

    1. [*flowcontrolenable*](https://github.com/adjacentlink/emane/wiki/Virtual-Transport#flowcontrolenable)

2. This activity uses *iperf* to illustrate the effects of flow control.

    NEM 2 and NEM 4 will run an *iperf*  server instance.

    ```
    iperf -u -s -i 2 -l 1024
    ```

    NEM 1 and NEM 3 will run an *iperf* client instance.

    *iperf1*
    ```
    iperf -u -c 10.100.0.2 -b 4M -l 1024 -w 1024 -t 10 -i 2
    ```

    *iperf3*
    ```
    iperf -u -c 10.100.0.4 -b 4M -l 1024 -w 1024 -t 10 -i 2
    ```

    From *ieee80211abgmac.xml*, we can see the [*unicastrate*](https://github.com/adjacentlink/emane/wiki/IEEE-802.11abg-Model#unicastrate) is set to 1, which is 1Mbps.

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE mac SYSTEM "file:///usr/share/emane/dtd/mac.dtd">
    <mac name="IEEE 802.11 MAC" library="ieee80211abgmaclayer">
      <param name="mode"                  value="0"/>
      <param name="enablepromiscuousmode" value="off"/>
      <param name="distance"              value="1000"/>
      <param name="unicastrate"           value="1"/>
      <param name="multicastrate"         value="1"/>
      <param name="rtsthreshold"          value="0"/>
      <param name="pcrcurveuri"
             value="file:///usr/share/emane/xml/models/mac/ieee80211abg/ieee80211pcr.xml"/>
      <param name="flowcontrolenable"     value="off"/>
      <param name="flowcontroltokens"     value="10"/>
      <param name="radiometricenable"     value="off"/>
    </mac>
    ```

    We are going to offer a load of 4Mbps using 1024 byte packets for 10 seconds to a network with an instantaneous burst rate of 1Mbps. *Sounds like fun.*

3. Let' start the demonstration and then we'll figure out exactly what we are seeing

    ```
    [me@host 4]$ sudo ./demo-start
    ```

    It will take 30 seconds for the demonstration to start.

4. **Spoiler Alert** After a few seconds, a series of tailed *iperf* log files will be displayed.

    Here is what you'll see after the entire demonstration has run its course.

    NEM 1  *iperf* output  *persist/1/var/log/iperf.log*
    ```
    ------------------------------------------------------------
    Client connecting to 10.100.0.2, UDP port 5001
    Sending 1024 byte datagrams
    UDP buffer size: 4.50 KByte (WARNING: requested 1.00 KByte)
    ------------------------------------------------------------
    [  3] local 10.100.0.1 port 33665 connected with 10.100.0.2 port 5001
    [ ID] Interval       Transfer     Bandwidth
    [  3]  0.0- 2.0 sec   977 KBytes  4.00 Mbits/sec
    [  3]  2.0- 4.0 sec   977 KBytes  4.00 Mbits/sec
    [  3]  4.0- 6.0 sec   976 KBytes  4.00 Mbits/sec
    [  3]  6.0- 8.0 sec   977 KBytes  4.00 Mbits/sec
    [  3]  8.0-10.0 sec   976 KBytes  4.00 Mbits/sec
    [  3]  0.0-10.0 sec  4.77 MBytes  4.00 Mbits/sec
    [  3] Sent 4884 datagrams
    [  3] Server Report:
    [  3]  0.0-12.4 sec  1.28 MBytes   865 Kbits/sec   7.388 ms 3573/ 4884 (73%)
    ```                                                                                                        

    NEM 2  *iperf* output  *persist/2/var/log/iperf.log*
    ```
    ------------------------------------------------------------
    Server listening on UDP port 5001
    Receiving 1024 byte datagrams
    UDP buffer size:  208 KByte (default)
    ------------------------------------------------------------
    [  3] local 10.100.0.2 port 5001 connected with 10.100.0.1 port 33665
    [ ID] Interval       Transfer     Bandwidth        Jitter   Lost/Total Datagrams
    [  3]  0.0- 2.0 sec   211 KBytes   864 Kbits/sec   0.945 ms  512/  723 (71%)
    [  3]  2.0- 4.0 sec   211 KBytes   864 Kbits/sec   1.002 ms  764/  975 (78%)
    [  3]  4.0- 6.0 sec   212 KBytes   868 Kbits/sec   0.961 ms  765/  977 (78%)
    [  3]  6.0- 8.0 sec   211 KBytes   864 Kbits/sec   0.954 ms  767/  978 (78%)
    [  3]  8.0-10.0 sec   211 KBytes   864 Kbits/sec   1.602 ms  764/  975 (78%)
    [  3] 10.0-12.0 sec   210 KBytes   860 Kbits/sec   7.523 ms    1/  211 (0.47%)
    [  3]  0.0-12.4 sec  1.28 MBytes   865 Kbits/sec   7.388 ms 3573/ 4884 (73%)                         
    ```                                                                                                        

    NEM 3  *iperf* output  *persist/3/var/log/iperf.log*
    ```
    ------------------------------------------------------------
    Client connecting to 10.100.0.4, UDP port 5001
    Sending 1024 byte datagrams
    UDP buffer size: 4.50 KByte (WARNING: requested 1.00 KByte)
    ------------------------------------------------------------
    [  3] local 10.100.0.3 port 54969 connected with 10.100.0.4 port 5001
    [ ID] Interval       Transfer     Bandwidth
    [  3]  0.0- 2.0 sec   977 KBytes  4.00 Mbits/sec
    [  3]  2.0- 4.0 sec   977 KBytes  4.00 Mbits/sec
    [  3]  4.0- 6.0 sec   976 KBytes  4.00 Mbits/sec
    [  3]  6.0- 8.0 sec   977 KBytes  4.00 Mbits/sec
    [  3]  8.0-10.0 sec   976 KBytes  4.00 Mbits/sec
    [  3]  0.0-10.0 sec  4.77 MBytes  4.00 Mbits/sec
    [  3] Sent 4884 datagrams
    [  3] WARNING: did not receive ack of last datagram after 10 tries.
    ```
                                                                                                     
    NEM 4  *iperf* output  *persist/4/var/log/iperf.log*
    ```
    ------------------------------------------------------------
    Server listening on UDP port 5001
    Receiving 1024 byte datagrams
    UDP buffer size:  208 KByte (default)
    ------------------------------------------------------------
    [  3] local 10.100.0.4 port 5001 connected with 10.100.0.3 port 54969
    [ ID] Interval       Transfer     Bandwidth        Jitter   Lost/Total Datagrams
    [  3]  0.0- 2.0 sec   210 KBytes   860 Kbits/sec   7.403 ms    0/  210 (0%)
    [  3]  2.0- 4.0 sec   211 KBytes   864 Kbits/sec   7.410 ms    0/  211 (0%)
    [  3]  4.0- 6.0 sec   211 KBytes   864 Kbits/sec   7.411 ms    0/  211 (0%)
    [  3]  6.0- 8.0 sec   210 KBytes   860 Kbits/sec   7.475 ms    0/  210 (0%)
    [  3]  8.0-10.0 sec   206 KBytes   844 Kbits/sec   7.947 ms    0/  206 (0%)
    [  3] 10.0-12.0 sec   210 KBytes   860 Kbits/sec   7.575 ms    0/  210 (0%)
    [  3] 12.0-14.0 sec   209 KBytes   856 Kbits/sec   7.547 ms    0/  209 (0%)
    [  3] 14.0-16.0 sec   209 KBytes   856 Kbits/sec   7.561 ms    0/  209 (0%)
    [  3] 16.0-18.0 sec   208 KBytes   852 Kbits/sec   7.560 ms    0/  208 (0%)
    [  3] 18.0-20.0 sec   209 KBytes   856 Kbits/sec   7.533 ms    0/  209 (0%)
    [  3] 20.0-22.0 sec   208 KBytes   852 Kbits/sec   7.589 ms    0/  208 (0%)
    [  3] 22.0-24.0 sec   209 KBytes   856 Kbits/sec   7.535 ms    0/  209 (0%)
    [  3] 24.0-26.0 sec   208 KBytes   852 Kbits/sec   7.550 ms    0/  208 (0%)
    [  3] 26.0-28.0 sec   207 KBytes   848 Kbits/sec   7.604 ms    0/  207 (0%)
    [  3] 28.0-30.0 sec   208 KBytes   852 Kbits/sec   7.686 ms    1/  209 (0.48%)
    [  3] 30.0-32.0 sec   210 KBytes   860 Kbits/sec   7.479 ms    0/  210 (0%)
    [  3] 32.0-34.0 sec   209 KBytes   856 Kbits/sec   7.506 ms    0/  209 (0%)
    [  3] 34.0-36.0 sec   209 KBytes   856 Kbits/sec   7.522 ms    0/  209 (0%)
    [  3] 36.0-38.0 sec   209 KBytes   856 Kbits/sec   7.527 ms    0/  209 (0%)
    [  3] 38.0-40.0 sec   205 KBytes   840 Kbits/sec   9.524 ms    0/  205 (0%)
    [  3] 40.0-42.0 sec   211 KBytes   864 Kbits/sec   7.447 ms    0/  211 (0%)
    [  3] 42.0-44.0 sec   211 KBytes   864 Kbits/sec   7.470 ms    0/  211 (0%)
    [  3] 44.0-46.0 sec   211 KBytes   864 Kbits/sec   7.549 ms    0/  211 (0%)
    [  3]  0.0-46.7 sec  4.77 MBytes   856 Kbits/sec   7.581 ms    1/ 4884 (0.02%)
    ```

4. *So what happened?*

    Network 1, the non flow control network, lost ~73% of the offered load.  We can verify this using *emanesh* to view the *UnicastPacketDropTable0* for *node-1*.  Since flow control was not enabled, there was no way to hold back sending applications. Application socket send calls never block because their associated socket queues never backup.

    ```
    [me@host 4]$ emanesh node-1 get table nems mac UnicastPacketDropTable0
    nem 1   mac UnicastPacketDropTable0
    | NEM | SINR | Reg Id | Dst MAC | Queue Overflow | Bad Control | Bad Spectrum Query | Flow Control | Duplicate | Rx During Tx | Hidden Busy |
    | 2   | 0    | 0      | 0       | 3573           | 0           | 0                  | 0            | 0         | 0            | 0           |
    ```

    Network 2, the flow control network, lost virtually none of the offered load (0.02%). We can verify this using *emanesh* to view the *UnicastPacketDropTable0* for *node-3*. Having flow control enabled holds back sending applications. When the *vif* runs out of flow control tokens, it stops reading packets from the network device queue. This will eventually lead to application socket buffer backup, which will then cause application socket send calls to block or return *EAGAIN* or *EWOULDBLOCK*.

    ```
    [me@host 4]$ emanesh node-3 get table nems mac UnicastPacketDropTable0
    nem 3   mac UnicastPacketDropTable0
    | NEM | SINR | Reg Id | Dst MAC | Queue Overflow | Bad Control | Bad Spectrum Query | Flow Control | Duplicate | Rx During Tx | Hidden Busy |
    | 4   | 0    | 0      | 0       | 0              | 0           | 0                  | 1            | 0         | 0            | 0           
    ```

7. Once you are finished, stop the demonstration with *demo-stop*.

    ```
    [me@host 4]$ sudo ./demo-stop
    ```
