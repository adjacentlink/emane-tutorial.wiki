The following instructions are for installing the EMANE tutorial and its package dependencies.

You can also use the latest [EMANE Demo VM](http://adjacentlink.com/training/emane/emanedemo-0.9.x.20140324-2.tar.bz2) to run the EMANE tutorial.

## <a name='Contents'></a>Contents
* [Fedora 20](#Fedora 20)
* [Ubuntu 14.04 LTS](#Ubuntu 14.04 LTS)

## <a name='Fedora 20'></a>Fedora 20

1. Install EMANE from pre-built packages following these [instructions](https://github.com/adjacentlink/emane/wiki/Install#fedora-20-x86_64) or build from source following these [instructions](https://github.com/adjacentlink/emane/wiki/Build).

2. Install tutorial dependencies:

  ```
# sudo yum install lxc bridge-utils fping gpsd gpsd-clients \
iperf multitail openssh-server tkinter python-pmw python-lxml
```

3. Build and install [pynodestatviz](https://github.com/adjacentlink/pynodestatviz):

  ```
# git clone https://github.com/adjacentlink/pynodestatviz
# cd pynodestatviz
# make rpm
# sudo yum install dist/pynodestatviz-*noarch.rpm
```

4. Build and install [mgen](http://www.nrl.navy.mil/itd/ncs/products/mgen).

5. Build and install [olsrd](http://www.olsr.org/).

6. Clone and build the tutorial:

  ```
# git clone https://github.com/adjacentlink/emane-tutorial.git
# cd emane-tutorial
# make
```

7. Create the common container mount point:

  ```
# sudo mkdir -p /var/lib/emanenode
```

8. Update your */etc/hosts* file to include the following:

  ```
10.99.0.1 node-1
10.99.0.2 node-2
10.99.0.3 node-3
10.99.0.4 node-4
10.99.0.5 node-5
10.99.0.6 node-6
10.99.0.7 node-7
10.99.0.8 node-8
10.99.0.9 node-9
10.99.0.10 node-10
10.99.0.100 node-server
10.100.0.1 radio-1
10.100.0.2 radio-2
10.100.0.3 radio-3
10.100.0.4 radio-4
10.100.0.5 radio-5
10.100.0.6 radio-6
10.100.0.7 radio-7
10.100.0.8 radio-8
10.100.0.9 radio-9
10.100.0.10 radio-10
```

## <a name='Ubuntu 14.04 LTS'></a>Ubuntu 14.04 LTS

1. Install EMANE from pre-built packages following these [instructions](https://github.com/adjacentlink/emane/wiki/Install#ubuntu-1404-lts-amd64) or build from source following these [instructions](https://github.com/adjacentlink/emane/wiki/Build).

2. Install tutorial dependencies:

  ```
# sudo apt-get install lxc bridge-utils mgen fping gpsd gpsd-clients \
iperf multitail olsrd openssh-server python-tk python-pmw python-lxml \
python-stdeb build-essential
```

3. Build and install [pynodestatviz](https://github.com/adjacentlink/pynodestatviz):

  ```
# git clone https://github.com/adjacentlink/pynodestatviz
# cd pynodestatviz
# make deb
# sudo dpkg -i deb_dist/pynodestatviz*.deb
```

4. Clone and build the tutorial:

  ```
# git clone https://github.com/adjacentlink/emane-tutorial.git
# cd emane-tutorial
# make
```

5. Create the common container mount point:

  ```
# sudo mkdir -p /var/lib/emanenode
```

6. Update your */etc/hosts* file to include the following:

  ```
10.99.0.1 node-1
10.99.0.2 node-2
10.99.0.3 node-3
10.99.0.4 node-4
10.99.0.5 node-5
10.99.0.6 node-6
10.99.0.7 node-7
10.99.0.8 node-8
10.99.0.9 node-9
10.99.0.10 node-10
10.99.0.100 node-server
10.100.0.1 radio-1
10.100.0.2 radio-2
10.100.0.3 radio-3
10.100.0.4 radio-4
10.100.0.5 radio-5
10.100.0.6 radio-6
10.100.0.7 radio-7
10.100.0.8 radio-8
10.100.0.9 radio-9
10.100.0.10 radio-10
```