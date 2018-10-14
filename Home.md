Welcome to the Multi-threaded_NAT wiki!



* [Introduction](#Introduction)
* [1. Profiling of NAT performance](#1)
* [2. Brief Summary of Local VM setup Instructions](#2)





<h1 id="Introduction">Introduction</h1>
This wiki contains the brief explanation of our single core NAT system performance test and possible implementation of multi-core NAT system.

<h1 id="1">1. Profiling of NAT performance</h1>
## 1.1 Linux Perf tool
During the profiling stage of our project, we choose the [Perf tool](https://perf.wiki.kernel.org/index.php/Tutorial#Introduction) as our powerful performance counter, the perf tool contains multiple different functions, we apply specifically 3 different functions in our test:

``` perf record -ag -e cycles -o data/name_of_flow.data  -- sleep 100``` 

This command with several parameters has the job to analyze the whole system CPUs performance for 100 seconds, taking CPU cycles event as metrics and keep the extra calling relationship between different stacks/functions. This will reveal the performance bottleneck on certain functions easily.

``` perf record  -C 1 -g -e cycles -o data/name_of_flow.data --call-graph dwarf -- sleep 100 ```

The instruction here is that we made a modification to the above command after we met with Tom, and performed performance profiling again. Unlike the original profiling of the entire system CPU, here we specify the specific CPU that we run [fastclick](https://github.com/tbarbette/fastclick). Making the whole profiling effect better and gain more information。

``` perf report -i data/name_of_flow.data -n --stdio --no-children -s pid ```

After we kept the record as name_of_flow.data we can analyze the CPU utilization status we collect sorted by the process without the child function. For readability, the command counts the percentage of each call stack and then ranks from high to low. 

``` perf top -p pid -e event_name ```

Finally, we could view the real-time performance for the specific event of the certain process.

## 1.2 FlameGraphs
***Using only the Perf tool won't show our result vividly based on our own test cases***

As we want to compare the performance of our middle system with and without NAT running in the KVM, so there will be a change trend of our profiling result. In that case, we found a plotting tool named [FlameGraphs](http://www.brendangregg.com/flamegraphs.html), with the help of ```perf script``` to generate the graphs for the system changes as we desired. The whole figure looks like a beating flame, which is the origin of its name. Burning at the tip of the flame is the operation that the CPU is performing, but it should be noted that the color is random and has no special meaning. The vertical indicates the depth of the call stack, and the horizontal indicates the time consumed. Because the call stack is sorted alphabetically in the horizontal direction, and the same call stack will be merged, the larger the width of a grid, the more likely it is to be a bottleneck.

All the plots are stored in ```NAT_IK2200/Profiling Plot/ ```, we carried out 2 separated transport protocols with a different number of flows per set and generated its flamegraphs as the tool provided us.

The command line we use is:

```
perf script -i data/name_of_flow.data | FlameGraph/stackcollapse-perf.pl | FlameGraph/flamegraph.pl > graphs/name_of_flow.svg
```

Conveniently, it's a combined line, 
* for the first part of this command we use ```perf script``` to analyze the perf data and create the collapsed call stack file.
* Then use ```stackcollapse-perf.pl``` in FlameGraphs to collapse the symbols the former file, from folded file to unfolded one.
*  Finally, we generate the flame graph in _.svg_ format.

**SVG** (Scalable Vector Graphics) format of figures is designed as an interactive figure, it has lots of useful functions. For example, it can zoom in/out the whole graph; and with mouse click/fly on a certain box, it will show the function and its percentage of CPU utilization. Here we show the Plot of 50 TCP streams transmitting without/with NAT as an example, you can browse others in our repository:


<p align="center">__50 streams of TCP flow without NAT__</p>


[![tcp](https://github.com/Mr-Hongyi/Multi-threaded_NAT/blob/master/Profiling%20Plot/tcp/tcp_50.svg)](https://fy45.github.io/tcp_50.svg)

<p align="center">__50 streams of TCP flow with NAT__</p>

[![NAT](https://github.com/Mr-Hongyi/Multi-threaded_NAT/blob/master/Profiling%20Plot/tcp/nat_tcp_50.svg)](https://fy45.github.io/nat_tcp_50.svg)


It's obviously to obtain from the graphs that the transmitting process using NAT is taking more of CPU performance than without NAT in the middle.

## 1.3 Differential Plot

As I claimed in the previous section, we want to see the tendency of CPU utilization on different functions for comprehensive analysis. So we introduce the [Differential Flame Graphs](http://www.brendangregg.com/blog/2014-11-09/differential-flame-graphs.html) into our graph analysis.

In the ordinary FlameGraphs, it only indicates the function of the top layer which occupies the largest width. As long as there is a "plateaus", it means that the function may have performance problems.

However, in order to deal with the performance regression problem, it is necessary to continuously switch the contrast between the flamegraph before and after the modification or in different periods and scenes to find out the problem. The red/blue differential flame graphs use two colors to indicate the state, the red indicates the growth, blue indicates attenuation. The principle of coloring is that if the stack frame appears more frequently in ```name_of_flow2. data```, it is marked in red, otherwise, it is marked in blue. The color is filled according to the difference before and after the modification.

In this part, we use the command lines shown below:


```
perf script -i data/name_of_flow.data | FlameGraph/stackcollapse-perf.pl > name_of_flow.folded 
```

and

```
FlameGraph/difffolded.pl -n nat_name_of_flow.folded name_of_flow.folded | FlameGraph/flamegraph.pl --negate > graphs/diff.svg
```

The first line has the same effect as we produce the flamegraph, and the latter one has the meaning of when using the differential flamegraph function for generation, ``` --negate``` is to reverse the color scheme, and transpose of the two .fold files is to based on the pre-modification profile file, and the color of the graph indicates what will happen.

So in this following graph, the width of the figure is as same as the flamegraph when the 50 flows of TCP transmission without NAT. The red boxes are the functions that will increase the usage of CPU while blue boxes functions will decreasing when we have NAT running.

<p align="center">__50 streams of TCP flow Differential FlameGraphs__</p>

[![Differential plot of TCP](https://github.com/Mr-Hongyi/Multi-threaded_NAT/blob/master/Profiling%20Plot/diff/diff-tcp-50.svg)](https://fy45.github.io/diff-tcp-50.svg)

[![second](https://github.com/Mr-Hongyi/Multi-threaded_NAT/blob/master/Profiling%20Plot/diff/diff-tcp-reverse.svg)](https://fy45.github.io/diff1.svg)


The second differential flame graph has a different meaning since the situation of we performed NAT or not has different functions in the script. The second flame graph was produced by 
```
FlameGraph/difffolded.pl -n name_of_flow.folded nat_name_of_flow.folded | FlameGraph/flamegraph.pl > graphs/diff.svg
```
And the width is based on the modified profile file, i.e. system with NAT and the color indicates that it has occurred.

<h1 id="2">2. Brief Summary of VM setup Instructions</h1>

In order to perform different tests at the same time and reduce the overload of our server. We need to prepare a local VM at our own device for some testing. according to our network topology, the VM should be equipped with 3 different ethernet cards, and they are all of the ethernet controller named: "e1000". 

However, in order to increase the flow rate and support multiple queues to for future multi-core NAT deployment, we changed the left and right NICs to the controller ‘vmxnet3’, it needs some configurations modified.

For the reference, I have Mac OS Mojave version system, VMware Fusion, install Ubuntu 16.04 as the test device. The VMware tools are installed in the virtual machine.

The process contains changing the virtual machine configuration _.vmx_ file, locate the right ethernets we want to change and modified the ``` virtualDev = 'vmxnet3' ```, to be careful, I read some articles that using the build-in editor may ruin the file, so we need to backup these files and to edit with ```nano```.

Then the ethernet card has been changed we need to modify them to compatible with multi-queue manually. The [useful link](https://kb.vmware.com/articleview?docid=2020567&lang=en_US) introduced us with the command ```modprobe vmxnet3 num_tqs/num_rqs=2,2```.

For now, the basic setup with ethernet card is ready, we can check the type and multi-queue status by using ```ethtool```:

```
ethtool -i ens160/192
ethtool -S ens160/192

```
## 2.1 NAT VM

There are several setup steps in our own NAT VM, to bind the ethernet card wirh DPDK we need to down the NICs and complish the installation of DPDK with ``` dpdk-setup.sh``` relevant reference on the setup steps can be found [here](https://fast.dpdk.org/doc/pdf-guides-16.04/linux_gsg-16.04.pdf)：


```
sudo ifconfig ens160/192 down
sudo -s
cd ~
cd /root/dpdk-stable-17.11.4/usertools
./dpdk-setup.sh
14-17-20-22-23-23-22-34(27 check)

```


Then according to the [High Speed I/O](https://github.com/tbarbette/fastclick/wiki/High-speed-I-O), the next step is to configure the fastclick to get high performance：

```

cd fastclick/
./configure --enable-multithread --disable-linuxmodule --enable-intel-cpu --enable-user-multithread --verbose CFLAGS="-g -O1" CXXFLAGS="-g -std=gnu++11 -O1" --disable-dynamic-linking --enable-poll --enable-bound-port-transfer --enable-dpdk --enable-batch --with-netmap=no --enable-zerocopy --enable-dpdk-pool --disable-dpdk-packet

```

The important parameter here is ```-O``` ```-O1``` has specific functions on profiling precisely for the system performance, ```-O3``` works better on measurements with flow transmission.

```

make && make install
cd click_config/ (where you put the click scripts)
click --dpdk -c 0x2 -n 1 -- single-core-NAT/dpdk-forwarding (single core setup) 
```

```
Here is the interfaces changes based on my devices, modified to your's：

left_interface     192.168.104.128    00:0c:29:17:ec:a2
right_interface    172.16.216.128     00:0c:29:17:ec:ac


```
## 2.2 Generator/Sink VM
The former topology of our network contains 3 VMs: Generator, Sink and NAT, respectively, as shown in 
![old topology](https://rawgit.com/Fy45/NAT_IK2200/master/topology_old.jpeg)

The job for Generator and Sink is for transceiver the packages. So at this stage, we need to add the routing table with each other's network and let all traffic through the network card ens38/39 which are the former name of our ethernet cards, the IP address marked by the ```via``` is the NIC address on the NAT machine that is connected to generator/sink.

```
Here are the commands based on my devices, modified to your's

sudo ip route add 172.16.216.0/24 dev ens38 via 192.168.104.128
sudo ip route add 192.168.104.0/24 dev ens39 via 172.16.216.128

```

After we changed our topology to the new one, we found out the operations of adding routing table would be unnecessary. The topology has become clear and starightforward since the generator/sink exist in one VM. It appears to work perfectly with [Trex](https://trex-tgn.cisco.com/trex/doc/trex_manual.html#_introduction), which is our measurement tool to collect data. (Installiation guide is in the following section)

![new topology](https://rawgit.com/Fy45/NAT_IK2200/master/topology.png)


### Trex Instructions
```
To install trex v2.43

mkdir trex && cd trex 
wget --no-cache http://trex-tgn.cisco.com/trex/release/v2.43.tar.gz 
tar -zxvf v2.43.tar.gz

```
We need to modify the configuration file to work with our own device and make it as global use.

```
nano v2.43/cfg/simple_cfg.yaml 
(modify it according to your vm address)

e.g.
- port_limit      : 2   #number of ports
  version         : 2   #trex version

  interfaces    : ["03:00.0","0b:00.0"]
  port_info       :  
          - ip         : 172.16.216.130   #local ip address
            default_gw : 172.16.216.128   #DUT ip address, represents the NAT NIC connect to the generator/sink
          - ip         : 192.168.104.131
            default_gw : 192.168.104.128
 
sudo cp cfg/simple_cfg.yaml /etc/trex_cfg.yaml
```

The usage command is easy to understand, under the ``` trex-console``` we can start any transmission with _.yaml_ script files and use the port 0 to send, the duration is 100s.

```
sudo ./t-rex-64 -i (start the server)
sudo ./trex-console
start -f testyaml/conf/xxxx.yaml -p 0 -d 100 （both TCP&UDP flow）
stop

```
In Trex Manual doc, you can find more command to fit your requirements. [Trex Manual Book](https://trex-tgn.cisco.com/trex/doc/trex_book.pdf)

Trex itself also has a GUI interface, it working smoothly on my Mac device, but for the sake of our project to collect data, here we still use the console.

***
To be continued...