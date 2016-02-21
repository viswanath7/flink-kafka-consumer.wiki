* Go to the installation directory of your CCM and verify the status of your cluster

`Viswanaths-MacBook-Pro:~ viswanathj$ cd /Users/viswanathj/tools/cassandra-tools/ccm`

`Viswanaths-MacBook-Pro:ccm viswanathj$ ccm list`

 `*demo`

`Viswanaths-MacBook-Pro:ccm viswanathj$ ccm status`

`Cluster: 'demo'`

`---------------`

`node1: DOWN`

`node3: DOWN`

`node2: DOWN`


* As shown below, verify that no other process is using Cassandra's port on your system. In my case, I chose to use 9092 so I'd have no port conflict.

`Viswanaths-MacBook-Pro:ccm viswanathj$ sudo lsof -iTCP -sTCP:LISTEN -n -P`

`Password:`

`COMMAND PID       USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME`

`idea    441 viswanathj  175u  IPv4 0x8463a73fc59e2395      0t0  TCP 127.0.0.1:6942 (LISTEN)`

`idea    441 viswanathj  607u  IPv4 0x8463a73fc676bc9d      0t0  TCP 127.0.0.1:63342 (LISTEN)`

`idea    441 viswanathj  648u  IPv4 0x8463a73fc65e887d      0t0  TCP *:51235 (LISTEN)`

`idea    441 viswanathj  681u  IPv4 0x8463a73fc676287d      0t0  TCP *:49274 (LISTEN)`

`java    462 viswanathj   36u  IPv6 0x8463a73fc236cdad      0t0  TCP *:25835 (LISTEN)`

`java    462 viswanathj   70u  IPv6 0x8463a73fc236d86d      0t0  TCP *:49273 (LISTEN)`



