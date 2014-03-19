## Purpose

This demonstration consists of a series of activities used to introduce the EMANE Shell, RF Pipe Radio Model and general concepts about the emulator physical layer.

## Background

## Activity 1 - Emulation Events

This activity will introduce the precomputed physical layer propagation model and show how to do some basic emulation deployment debugging.

1. Change directory into the Demonstration 1 directory  

  ```
[me@host emane-tutorial]$ cd 1
```

2. Take a look at the EMANE application configuration files

  Let's start with *platform1.xml*.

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

  <nem id="1" definition="rfpipenem.xml">
    <param name="platformendpoint" value="127.0.0.1:8201"/>
    <param name="transportendpoint" value="127.0.0.1:8301"/>
    <transport definition="transvirtual.xml">
      <param name="address" value="10.100.0.1"/>
      <param name="mask" value="255.255.255.0"/>
    </transport>
    </nem>
</platform>
```

  For this demonstration we will be instantiating 10 RF Pipe NEMs. Let's take a look at the referenced NEM definition file *rfpipenem.xml*.

  ```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE nem SYSTEM "file:///usr/share/emane/dtd/nem.dtd">
<nem>
  <mac definition="rfpipemac.xml"/>
  <phy>
    <param name="fixedantennagain"         value="0.0"/>
    <param name="fixedantennagainenable"   value="on"/>
    <param name="bandwidth"                value="1M"/>
    <param name="noisemode"                value="outofband"/>
    <param name="propagationmodel"         value="precomputed"/>
    <param name="systemnoisefigure"        value="4.0"/>
    <param name="subid"                    value="2"/>
    <param name="txpower"                  value="0.0"/>
  </phy>
  <transport definition="transvirtual.xml"/>
</nem>
``` 

  This file resembles the *bypassnem.xml* file we looked at in [[Demonstration 0]]. It references another XML file for the radio model definition the same way *bypassmac.xml* was referenced, but here we see how you configure the emulator [physical layer](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model) used by instances of this NEM definition.

  The eight physical layer configuration parameters you see:

    1. [*fixedantennagain*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#fixedantennagain)
    2. [*fixedantennagainenable*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#fixedantennagainenable)
    3. [*bandwidth*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#bandwidth)
    4. [*noisemode*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#noisemode)
    5. [*propagationmodel*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#propagationmodel)
    6. [*systemnoisefigure*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#systemnoisefigure)
    7. [*subid*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#subid)
    8. [*txpower*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#txpower)

   along with two that your don't, which means defaults are used:

    1. [*frequency*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#frequency)
    2. [*frequencyofinstereset*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#frequencyofinstereset)

   are the more common physical layer configuration items.  For now, let's focus on the [*propagationmodel*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#propagationmodel) parameter.

  This parameter is set to *precomputed*. This means that pathloss events will have to be sent to all the NEMs instantiated as part of the emulation in order for receiving physical layer instances to [determine the receive power](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#receive-power-calculation) (*rxPower*) of each OTA message.  So for this demonstration to function we need to send in pathloss events.

  Taking a look at the *rfpipemac.xml* definition file we can see the remainder of the NEM configuration.

  ```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mac SYSTEM "file:///usr/share/emane/dtd/mac.dtd">
<mac library="rfpipemaclayer">
  <param name="enablepromiscuousmode" value="off"/>
  <param name="datarate"              value="1M"/>
  <param name="jitter"                value="0"/>
  <param name="delay"                 value="0"/>
  <param name="flowcontrolenable"     value="off"/>
  <param name="flowcontroltokens"     value="10"/>
  <param name="pcrcurveuri"
         value="file:///usr/share/emane/xml/models/mac/rfpipe/rfpipepcr.xml"/>
</mac>
```

  Details on the specified configuration parameters can be found on the [RF Pipe Wiki entry](https://github.com/adjacentlink/emane/wiki/RF-Pipe-Model). We'll be modifying some of these parameters as part of a later activity.

3. Start the demonstration with *demo-start*.

  ```
[me@host 1]$ sudo ./demo-start
```

4. Start up the OLSR topology viewer

  ```
[me@host 1]$ ../scripts/olsrlinkview.py &
```
5. Open up a terminal window and ssh into *node-1* and take a look at the routing table.

  ```
[me@host ~]$ ssh node-1
[me@node-1 ~]$ route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
10.99.0.0       0.0.0.0         255.255.255.0   U     0      0        0 eth1
10.100.0.0      0.0.0.0         255.255.255.0   U     0      0        0 emane0
224.0.0.0       0.0.0.0         240.0.0.0       U     0      0        0 bmf0
```

6. Try to ping *radio-10*

  ```
[me@node-1 ~]$ rping radio-10 -c 5
PING radio-10 (10.100.0.10) 56(84) bytes of data.
From radio-1 (10.100.0.1) icmp_seq=1 Destination Host Unreachable
From radio-1 (10.100.0.1) icmp_seq=2 Destination Host Unreachable
From radio-1 (10.100.0.1) icmp_seq=3 Destination Host Unreachable
From radio-1 (10.100.0.1) icmp_seq=4 Destination Host Unreachable
From radio-1 (10.100.0.1) icmp_seq=5 Destination Host Unreachable
--- radio-10 ping statistics ---
5 packets transmitted, 0 received, +5 errors, 100% packet loss, time 4001ms
pipe 4
```

  *What is going on? Is the emulator running?*

  Check to see what is running on *node-1*
  ```
[me@node-1 ~]$ ps ax
  PID TTY      STAT   TIME COMMAND
    1 ?        S+     0:00 /usr/libexec/lxc/lxc-init -- ../scripts/demo-init -s 
   12 ?        Ss     0:00 /usr/sbin/sshd -o PidFile=persist/1/var/run/ssh.pid
   14 ?        Ssl    0:00 emanetransportd -r -d transportdaemon1.xml -l 3 -f pe
   22 ?        Ssl    0:06 emane platform1.xml -r -d -l 3 -f persist/1/var/log/e
   34 pts/0    Ssl+   0:00 emaneeventd -r -d eventdaemon1.xml -l 3 -f persist/1/
   43 ?        S<s    0:00 gpsd -P persist/1/var/run/gpsd.pid -G -n -b /dev/pts/
   48 ?        Ss     0:04 olsrd -f routing1.conf
   54 ?        S+     0:00 mgen input mgen output persist/1/var/log/mgen.out sta
```

  All the expected EMANE applications are running.  If you check *node-10* you will find the same. *So what did we forget?* Pathloss events.

  Is *emaneeventservice* running on the host?

  ```
[me@host ~]$  ps ax | grep emaneeventservic[e]
[me@host ~]$ 
```

  It is not running. That is because the demonstration directory contains *NO-host-emaneeventservice*. But let's pretend for second that we did not realize that we were not sending pathloss events or maybe we were sending them but using the wrong multicast device.  We can use the [EMANE Shell](https://github.com/adjacentlink/emane/wiki/EMANE-Shell), *emansh* (read as *EMANE Shell*), to see why the emulator is dropping packets.

  ```
[me@host ~]$ emanesh node-10 get table '*' phy BroadcastPacketDropTable0 UnicastPacketDropTable0  
nem 10  phy BroadcastPacketDropTable0
| NEM | Out-of-Band | Rx Sensitivity | Propagation Model | Gain Location | Gain Horizon | Gain Profile | Not FOI | Spectrum Clamp |
| 1   | 0           | 0              | 185               | 0             | 0            | 0            | 0       | 0              |
| 2   | 0           | 0              | 180               | 0             | 0            | 0            | 0       | 0              |
| 3   | 0           | 0              | 180               | 0             | 0            | 0            | 0       | 0              |
| 4   | 0           | 0              | 180               | 0             | 0            | 0            | 0       | 0              |
| 5   | 0           | 0              | 181               | 0             | 0            | 0            | 0       | 0              |
| 6   | 0           | 0              | 179               | 0             | 0            | 0            | 0       | 0              |
| 7   | 0           | 0              | 180               | 0             | 0            | 0            | 0       | 0              |
| 8   | 0           | 0              | 179               | 0             | 0            | 0            | 0       | 0              |
| 9   | 0           | 0              | 181               | 0             | 0            | 0            |  0       | 0              |
nem 10  phy UnicastPacketDropTable0
| NEM | Out-of-Band | Rx Sensitivity | Propagation Model | Gain Location | Gain Horizon | Gain Profile | Not FOI | Spectrum Clamp |
```

  *node-10* is reporting drops due to *Propagation Model*. This means the propagation model in use during this demonstration (physical layer [*propagationmodel*](https://github.com/adjacentlink/emane/wiki/Physical-Layer-Model#propagationmodel) configuration parameter) is missing information. Since we are using the *precomputed* model, that means we are missing pathloss values which come from pathloss events.

  We can verify that by checking to see if any of the NEMs have received pathloss events.

  ```
[me@host ~]$ for node in $(seq 1 10); do emanesh node-$node get table '*' phy  PathlossEventInfoTable; done
nem 1   phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
.  
nem 2   phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
.  
nem 3   phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
.  
nem 4   phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
.  
nem 5   phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
.  
nem 6   phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
.  
nem 7   phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
.  
nem 8   phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
.  
nem 9   phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
.  
nem 10  phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
```

7. Send in pathloss events

  We can use the simple event helper script *emaneevent-pathloss* to set the initial pathloss from all nodes to all nodes to 90dB.

  ```
[me@host ~]$ emaneevent-pathloss 1:10 90 -i emanenode0
```

  Now if we use *emanesh* to check the pathloss table for NEM 10 we should see 90dB from all nodes.

  ```
[me@host ~]$ emanesh node-10 get table '*' phy  PathlossEventInfoTable
nem 10  phy PathlossEventInfoTable
| NEM | Forward Pathloss | Reverse Pathloss |
| 1   | 90.0             | 90.0             |
| 2   | 90.0             | 90.0             |
| 3   | 90.0             | 90.0             |
| 4   | 90.0             | 90.0             |
| 5   | 90.0             | 90.0             |
| 6   | 90.0             | 90.0             |
| 7   | 90.0             | 90.0             |
| 8   | 90.0             | 90.0             |
| 9   | 90.0             | 90.0             |
```

8. Verify that you see a fully connect network on your topology viewer and ping around the radio network

9. Once you are finished, stop the demonstration with *demo-stop*.

  ```
[me@host 1]$ sudo ./demo-stop
```
