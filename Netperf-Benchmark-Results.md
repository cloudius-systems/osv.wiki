## Latest Results
* Date: Dec 30, 2013
* OSv Commit 9b72ad475e9af40231615e10754d9f6d05aeb8bb
* Linux 3.12.5-302.fc20.x86_64
* Server: 8 x Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz, 16GB RAM

Results

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
 | Mbps | Mbps | Tps | Tps     
OSv - 1 cpu	|	36,413	|	81,401	|	67,609	|	80,293
OSv - 4 cpu	|	13,195	|	82,714	|	63,070	|	72,144
Linux - 1 cpu	|	40,765	|	72,711	|	46,974	|	4,9262
Linux - 4 cpu	|	34,551	|	74,333	|	46,632	|	4,7008

Relative results			

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
OSv - 1 cpu	|	1	|	1	|	1	|	1
OSv - 4 cpu	|	0.36	|	1.02	|	0.93	|	0.9
Linux - 1 cpu	|	1.12	|	0.89	|	0.69	|	0.61
Linux - 4 cpu	|	0.95	|	0.91	|	0.69	|	0.59


Conclusions:
* Linux guest throughput for TCP/UDP RR is significantly lower than OSv guest

## Older Results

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
