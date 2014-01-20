## Latest Results
### Date January 09, 2014
* OSv Commit 2d93af3be98513b249fb037094fdaee0a5dfbcf8
* Linux 3.12.5-302.fc20.x86_64 
* Server: 8 x Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz, 16GB RAM
Results (average of 5 runs)

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
 | Mbps | Mbps | Tps | Tps     
OOTB Linux - 1cpu	|	35,082	|	77,843	|	42,213	|	44,199
OOTB Linux - 4cpu	|	33,525	|	78,860	|	41,565	|	42,521
Linux Firewall disabled - 1cpu	|	31,966	|	80,084	|	43,183	|	44,173
Linux Firewall disabled - 4cpu	|	37,637	|	78,318	|	45,906	|	47,170
OSv - 1cpu	|	33,553	|	84,861	|	72,300	|	82,701
OSv - 4cpu	|	22,473	|	87,679	|	66,546	|	74,368

Relative results, compare to OOTB Linux 1 CPU

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
OOTB Linux - 1cpu	|	1.00	|	1.00	|	1.00	|	1.00
OOTB Linux - 4cpu	|	0.96	|	1.01	|	0.98	|	0.96
Linux Firewall disabled - 1cpu	|	0.91	|	1.03	|	1.02	|	1.00
Linux Firewall disabled - 4cpu	|	1.07	|	1.01	|	1.09	|	1.07
OSv - 1cpu	|	0.96	|	1.09	|	1.71	|	1.87
OSv - 4cpu	|	0.64	|	1.13	|	1.58	|	1.68

## Older Results
### Date: Dec 30, 2013
* OSv Commit 9b72ad475e9af40231615e10754d9f6d05aeb8bb
* Linux 3.12.5-302.fc20.x86_64
* Server: 8 x Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz, 16GB RAM

Results (average of 5 runs)

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
 | Mbps | Mbps | Tps | Tps     
Linux OOTB - 1 cpu	|	35,121	|	79,594	|	42,092	|	44,218
Linux OOTB - 4 cpu	|	31,603	|	75,364	|	41,327	|	41,967
OSv - 1 cpu	|	35,981	|	81,617	|	67,695	|	80,846
OSv - 4 cpu	|	13,811	|	79,410	|	64,336	|	73,529
Custom Linux[1] - 1 cpu 	|	37,426	|	78,573	|	47,360	|	49,183
Custom Linux - 4 cpu 	|	35,727	|	74,917	|	46,596	|	48,134

Relative results, compare to OOTB Linux 1 CPU

Test | TCP STREAM | UDP STREAM | TCP RR | UDP RR
-----|------------|------------|--------|-------
Linux OOTB - 1cpu	|	1.00	|	1.00	|	1.00	|	1.00
Linux OO TB - 4cpu	|	0.90	|	0.95	|	0.98	|	0.95
OSv - 1 cpu	|	1.02	|	1.03	|	1.61	|	1.83
OSv - 4 cpu	|	0.39	|	1.00	|	1.53	|	1.66
Custom Linux - 1 cpu 	|	1.07	|	0.99	|	1.13	|	1.11
Custom Linux - 4 cpu 	|	1.02	|	0.94	|	1.11	|	1.09

Conclusions:
* OSv have significant gain for TCP/UDP round robin over any other OS

[1] Disabled firewall, validating its not causing the difference between the two OS.


### Date: Dec 25, 2013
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
