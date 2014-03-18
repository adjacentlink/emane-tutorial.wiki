## Purpose
The purpose of this demonstration is to provide an introduction to the three major EMANE subsystems and the applications and tools which make up the EMANE emulator.

## Background
The EMANE emulator consists of three major subsystems:

* [Emulation Processong](https://github.com/adjacentlink/emane/wiki/Introduction#emulation-processing)
* [Application/Emulation Transport Boundary Processing](https://github.com/adjacentlink/emane/wiki/Introduction#applicationemulation-transport-boundary-processing)
* [Event Processing](https://github.com/adjacentlink/emane/wiki/Introduction#event-processing)

## Demonstration

This demonstration consists of a series of activities used to introduce core EMANE concepts.

### Activity 1 - Let's have a look around
Lets start up our first demonstration, Demonstration 0.
1. Change directory into the Demonstration 0 directory  
```
[me@demo emane-demo-examples]$ cd 0
```
2. Take a look at the contents of the demonstration directory  
```
[me@demo 2]$ ls
bypassmac.xml     gpsdlocationagent1.xml     platform1.xml
bypassnem.xml     gpsdlocationagent2.xml     platform2.xml
bypassphy.xml     Makefile                   routing1.conf
demo-start        NO-host-emaneeventservice  routing2.conf
demo-stop         NO-node-emane              transportdaemon1.xml
eelgenerator.xml  NO-node-emaneeventd        transportdaemon2.xml
eventdaemon1.xml  NO-node-emanetransportd    transvirtual.xml
eventdaemon2.xml  NO-node-gpsd
eventservice.xml  NO-node-routing
```  
The first thing that you probably notice is all the *NO-node-** files and the *NO-host-emaneeventservice* file. The presence of these empty files prevents the experiment work flow from starting certain applications.

| File | Prevented Action If Present|
|------|--------|
|*NO-node-emane*| Do not run *emane* even if an appropriate configuration input file is present.|
|*NO-node-emane\<NODEID\>*| Do not run *emane* even if an appropriate configuration input file is present. Ignore *NO-node-emane*, if present.|
|*NO-node-emanetransportd*| Do not run *emanetransportd* even if an appropriate configuration input file is present.|
|*NO-node-emanetransportd\<NODEID\>*| Do not run *emanetransportd* even if an appropriate configuration input file is present. Ignore *NO-node-emanetransportd*, if present.|
|*NO-node-emaneeventd*| Do not run *emaneeventd* even if an appropriate configuration input file is present.|
|*NO-node-emaneeventd\<NODEID\>*| Do not run *emaneeventd* even if an appropriate configuration input file is present. Ignore *NO-node-emaneeventd*, if present.|
|*NO-node-routing*| Do not run the routing application even if an appropriate configuration input file is present.|
|*NO-node-routing\<NODEID\>*| Do not run the routing application even if an appropriate configuration input file is present. Ignore *NO-node-routing*, if present.|
|*NO-node-iperf*| Do not run *iperf* even if an appropriate configuration input file is present.|
|*NO-node-iperf\<NODEID\>*| Do not run *iperf* even if an appropriate configuration input file is present. Ignore *NO-node-iperf*, if present.|
|*NO-node-mgen*| Do not run *mgen* even if an appropriate configuration input file is present.|
|*NO-node-mgen\<NODEID\>*| Do not run *mgen* even if an appropriate configuration input file is present. Ignore *NO-node-mgen*, if present.|

Similarly, the presence of certain *NO-host-** files will prevent certain host actions. 

| File | Prevented Action If Present|
|------|--------|
|*NO-host-emane*| Do not run *emane* even if an appropriate configuration input file is present.|
|*NO-host-emanetransportd*| Do not run *emanetransportd* even if an appropriate configuration input file is present.|
|*NO-node-emaneeventservice*| Do not run *emaneeventservice* even if an appropriate configuration input file is present.|

We will be deleting some of these files shortly, but first lets identify the configuration input files for the EMANE emulator applications.

### Emulation Processing Related Configuration

*platform1.xml* and *platform2.xml* are the input configuration files for the emulator instances ([*emane*](https://github.com/adjacentlink/emane/wiki/Man-Page-emane) application) that will run on *node-1* and *node-2*, respectively.

Let's take a look at *platform1.xml*. 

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

  <nem id="1" definition="bypassnem.xml">
    <param name="platformendpoint" value="127.0.0.1:8201"/>
    <param name="transportendpoint" value="127.0.0.1:8301"/>
    <transport definition="transvirtual.xml">
      <param name="address" value="10.100.0.1"/>
      <param name="mask" value="255.255.255.0"/>
    </transport>
    </nem>
</platform>
```

The first six parameters are used to [configure](https://github.com/adjacentlink/emane/wiki/Configuring-the-Emulator#configuration-parameters) the emulator:

* [otamanagerchannelenable](https://github.com/adjacentlink/emane/wiki/Configuring-the-Emulator#otamanagerchannelenable)
* [otamanagerdevice](https://github.com/adjacentlink/emane/wiki/Configuring-the-Emulator#otamanagerdevice)
* [otamanagergroup](https://github.com/adjacentlink/emane/wiki/Configuring-the-Emulator#otamanagergroup)
* [eventservicegroup](https://github.com/adjacentlink/emane/wiki/Configuring-the-Emulator#eventservicegroup)
* [eventservicedevice](https://github.com/adjacentlink/emane/wiki/Configuring-the-Emulator#eventservicedevice)
* [controlportendpoint](https://github.com/adjacentlink/emane/wiki/Configuring-the-Emulator#controlportendpoint)

The *\<nem\>* element is used to tell the emulator which NEMs to create, how to configure them, and how to connect them to their respective transport boundary.

In this example, this instance of the emulator will instantiate NEM 1 and will transmit messages destined for it's respective transport boundary to *127.0.0.1:8301*. Likewise, it will listen on an endpoint bound to *127.0.0.1:8201* for messages sent by it's respective transport boundary. These transport messages are sent via UDP datagrams.

In order to determine which NEM plugins to instantiate to build NEM 1, the emulator will look at the XML file referenced by the *definition* attribute: *bypassnem.xml*.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE nem SYSTEM "file:///usr/share/emane/dtd/nem.dtd">
<nem>
  <mac definition="bypassmac.xml"/>
  <phy definition="bypassphy.xml"/>
  <transport definition="transvirtual.xml"/>
</nem>
```
The Bypass Radio Model is the EMANE equivalent of *Hello World!*. It serves no other purpose than to allow us to demonstrate NEM composition and emulator application roles without getting bogged down with the particulars of radio waveforms.

Looking at the this file we can see that this NEM instance will be composed of a *\<mac\>* and *\<phy\>* , also referenced by XML file. When you see the element *\<mac\>* in these XML files think of it as the lowest layer of a radio waveform model, i.e. the parts concerned with channel access schemes, retries, segmentation, fragmentation, etc.

Looking closer at *bypassmac.xml* we find the end of the indirection amusement ride.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mac SYSTEM "file:///usr/share/emane/dtd/mac.dtd">
<mac library="bypassmaclayer"/>
```
Here the *library* attribute tells the emulator to load the *libbypassmaclayer.so* plugin in order instantiate this NEM's MAC layer.

At any point where you use an XML element with a *definition* attribute you can specify configuration for the element that will override any configuration parameters found in the referenced XML file. We'll see examples of this later.

If you were to compare *platform1.xml* with *platform2.xml* you would find they are virtually identical.

```
[me@demo 0]$ diff platform1.xml platform2.xml 
11c11
<   <nem id="1" definition="bypassnem.xml">
---
>   <nem id="2" definition="bypassnem.xml">
15c15
<       <param name="address" value="10.100.0.1"/>
---
>       <param name="address" value="10.100.0.2"/>
```

The obvious difference is the NEM *id* attribute. All NEMs must have a unique id. The id functions as an emulation transceiver MAC address. The all 1's NEM id 65535 is the NEM broadcast address and NEM id 0 is invalid.

The other difference has to do with the Transport Boundary *address* parameter. We'll cover that in the next section.

### Application/Emulation Transport Boundary Processing Related Configuration

*transportdaemon1.xml* and *transportdaemon2.xml* are the input configuration files for the transport boundary instances (*emanetransportd* application) that will run on *node-1* and *node-2*, respectively.

### Event Processing Related Configuration

*eventdaemon1.xml* and *eventdaemon2.xml* are the input configuration files for the event agent instances (*emaneeventd* application) that will run on *node-1* and *node-2*, respectively.

*eventservice.xml* is the input configuration files for the event service instance (*emaneeventservice* application) that will run on the host.


