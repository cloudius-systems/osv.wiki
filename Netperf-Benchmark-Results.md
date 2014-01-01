## Latest Results
* Date: Dec 30, 2013
* OSv Commit 9b72ad475e9af40231615e10754d9f6d05aeb8bb
* Linux 3.12.5-302.fc20.x86_64
* Server: 8 x Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz, 16GB RAM

Results (average of 5 runs)

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
 | Mbps | Mbps | Tps | Tps     
Linux - 1cpu with Firewall	|	35,462	|	75,058	|	45,324	|	47,102
Linux - 4cpu with Firewall	|	37,309	|	69,610	|	45,753	|	46,421
OSv - 1cpu	|	35,981	|	81,617	|	67,695	|	80,846
OSv - 4cpu	|	13,811	|	79,410	|	64,336	|	73,529
Linux without Firewall - 1cpu	|	40,050	|	73,715	|	46,771	|	48,922
Linux without Firewall - 4cpu	|	34,627	|	75,349	|	46,069	|	47,700

Relative results			

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
Linux - 1cpu with Firewall	|	1.00	|	1.00	|	1.00	|	1.00
Linux - 4cpu with Firewall	|	1.05	|	0.93	|	1.01	|	0.99
OSv - 1cpu	                |	1.01	|	1.09	|	1.49	|	1.71
OSv - 4cpu              	|	0.39	|	1.06	|	1.42	|	1.56
Linux without Firewall - 1cpu	|	1.13	|	0.98	|	1.03	|	1.04
Linux without Firewall - 4cpu	|	0.98	|	1.00	|	1.02	|	1.01


![benchmark results 2013/12/30](https://f.cloud.github.com/assets/170200/1829513/943fc7d6-72cc-11e3-9d89-79b523bdcb6a.png)

Conclusions:
* OSv have significant gain for TCP/UDP round robin over any other OS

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
