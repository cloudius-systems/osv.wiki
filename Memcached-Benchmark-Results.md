## Latest Results
### January 06, 2014

* server 4x Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz, 16GB
* average over 5 executions

Test | TPS (average) | TPS (Standard Deviation)
-----|------------|-----
OOTB Linux+memcached	|	116,952	|	4165
OSv+memcached	|	168,113	|	863 

Relative results

Test | score
-----|-------
OOTB Linux+memcached	|	1.00
OSv+memcached	|	1.44


### How we run this tests:
* Two identical machines (see server above), connected with 10Gbps cable
* Memcache on OSv: 
```
sudo scripts/run.py -m6G -c1 -b bridge4 -nv -e "memcached.so -u root -t 1 -m 5048"
```
* Memcache on Linux: 
```
OSV_BRIDGE=bridge4 sudo -E qemu-kvm -nographic -m 6G -smp 1 -device virtio-blk-pci,id=blk0,bootindex=0,drive=hd0,scsi=off -drive file=fedora.img,if=none,id=hd0,aio=native,cache=none -enable-kvm -cpu host,+x2apic -netdev tap,id=hn0,script=../osv/scripts/qemu-ifup.sh,vhost=on -device virtio-net-pci,netdev=hn0,id=nic1memcached -u root -t 1 -m 5048	
```
* running the test
```
memaslap -s 10.0.4.53 -T 3 --concurrency 120 -t 60s --udp
```
