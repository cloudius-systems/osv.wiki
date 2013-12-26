* Date: Dec 25, 2013
* OSv Commit 828ec291a56c975081e99748e13e91a1280bb654
* Linux 3.12.5-302.fc20.x86_64

Results

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
 | Mbps | Mbps | Tps | Tps     
Osv - 1cpu | 35,113 | 16,046 | 70,104 | 78,914 
Linux - 1cpu | 35,248 | 78,681 | 41,930 | 46,167 
Osv - 4cpu | 13,486 | 15,601 | 65,573 | 73,777 
Linux - 4cpu | 32,403 | 76,327 | 46,804 | 45,636 

Relative results			

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
Osv - 1cpu | 1.00 | 1.00 | 1.00 | 1.00
Linux - 1cpu | 1.00 | 4.90 | 0.60 | 0.59
Osv - 4cpu | 0.38 | 0.97 | 0.94 | 0.93
Linux - 4cpu | 0.92 | 4.76 | 0.67 | 0.58

Conclusions:
* OSv throughput is better than Linux for TCP/UDP RR 
* Linux throughput is better than Linux for UDP Stream 