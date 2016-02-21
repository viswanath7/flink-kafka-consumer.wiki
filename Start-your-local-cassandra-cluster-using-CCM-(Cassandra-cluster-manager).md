* Go to the installation directory of your CCM and verify the status of your cluster

`Viswanaths-MacBook-Pro:~ viswanathj$ cd /Users/viswanathj/tools/cassandra-tools/ccm`

* List existing clusters. Current one being indicated with a *

`Viswanaths-MacBook-Pro:ccm viswanathj$ ccm list`

 `*demo`

* Display status of your current cluster

`Viswanaths-MacBook-Pro:ccm viswanathj$ ccm status`

`Cluster: 'demo'`

`---------------`

`node1: DOWN`

`node3: DOWN`

`node2: DOWN`

* As shown below, verify that no other process is using Cassandra's port on your system. List all the processes running on your Mac with corresponding port numbers being used. Unfortunately, C* only shows up as java in tasklist. You probably have JDK installed so _**jps**_ command to find the _**CassandraDaemon**_. In my case, I chose to use 9092 so I'd have no port conflict.

`Viswanaths-MacBook-Pro:ccm viswanathj$ sudo lsof -iTCP -sTCP:LISTEN -n -P`

`Password:`

`COMMAND PID       USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME`

`idea    441 viswanathj  175u  IPv4 0x8463a73fc59e2395      0t0  TCP 127.0.0.1:6942 (LISTEN)`

`idea    441 viswanathj  607u  IPv4 0x8463a73fc676bc9d      0t0  TCP 127.0.0.1:63342 (LISTEN)`

`idea    441 viswanathj  648u  IPv4 0x8463a73fc65e887d      0t0  TCP *:51235 (LISTEN)`

`idea    441 viswanathj  681u  IPv4 0x8463a73fc676287d      0t0  TCP *:49274 (LISTEN)`

`java    462 viswanathj   36u  IPv6 0x8463a73fc236cdad      0t0  TCP *:25835 (LISTEN)`

`java    462 viswanathj   70u  IPv6 0x8463a73fc236d86d      0t0  TCP *:49273 (LISTEN)`


* Create a loop back interface to resolve port conflicts under ~/scripts/loop_alias.sh
Contents of loop_alias.sh shall be as shown below as I'm running nodes on hosts 127.0.0.1, 127.0.0.2 and 127.0.0.3

`#!/bin/bash`

`sudo ifconfig lo0 alias 127.0.0.2 up`

`sudo ifconfig lo0 alias 127.0.0.3 up`

Run it as follows 

`bash ~/scripts/loop_alias.sh`

* Start your cluster by issuing the following command

`ccm start `

* Verify the status of your cluster 

`ccm status`

`Cluster: 'demo'`

`---------------`

`node1: UP`

`node3: UP`

`node2: UP`

* Connect to node2 via CQL shell as shown below 

`ccm node2 cqlsh`

`Connected to demo at 127.0.0.2:9042.`

`[cqlsh 5.0.1 | Cassandra 2.1.1-SNAPSHOT | CQL spec 3.2.0 | Native protocol v3]`

`Use HELP for help.`

`cqlsh>`

