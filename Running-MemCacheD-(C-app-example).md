Building memcached on OSV

To compile memcached on OSV, grab the following three files from this Google Docs directory:

	memcached.tgz [1]
	bootfs.manifest.patch [2]
	build.mk.patch [3]

[1] https://docs.google.com/file/d/0B8i2Dnh_m55KcTlKNmkzcHRwaXc/edit?usp=sharing

[2] https://docs.google.com/file/d/0B8i2Dnh_m55KQzB5VzVLbHRSd2M/edit?usp=sharing

[3] https://docs.google.com/file/d/0B8i2Dnh_m55KQ2o5NkJ5V095QlE/edit?usp=sharing

Open memcached.tgz in the OSV root directory (it will open source files in tools/memcached).
Apply the patches to bootfs.manifest and build.mk.

memcached.tgz is a subset of Memcached 1.4.15 that we need to compile it, and the makefile patch builds it into a shared object, to be put in /memcached.so in the image.

Running memcached on OSV
To run memcached on a single vCPU, do

    sudo scripts/run.py -c1 -nv -m2G -e "java.so -jar /java/cli.jar run /memcached.so -t 1 -u root"

Recently, dhcpd starts within the kernel, so the cli is no longer needed:

    sudo scripts/run.py -c1 -nv -m2G -e "/memcached.so -t 1 -u root"

> Notes: 
>
>The “-n” option is necessary for enable the network, and “-v” does it with the more efficient kernel-side virtio implementation (vhost-net) instead of user-space virtio implementation in qemu. The “sudo” is needed for setting up the network.

We run memcached.so inside the CLI only because the CLI is the one that sets up the IP address. Otherwise, memcached.so doesn’t actually need the CLI.

The “-t 1” option to memcached tells it to use one thread, on the one available CPU. Strangely, while memcached’s documentation recommends using one thread per CPU (or fewer), its default is to use 4 threads, ignoring the number of CPUs...

To run memcached on 2 vCPUs (for example), do
sudo scripts/run.py -c2 -nv -m2G -e "java.so -jar /java/cli.jar run /memcached.so -t 2 -u root"

> NOTE: with the new CLI, the command to run memcached through the CLI is longer, and looks like this:
sudo scripts/run.py -c2 -nv -m2G -e "java.so -cp /java/cli-1.0.jar:/java/cloudius-1.0.jar com.cloudius.cli.main.RhinoCLI run /memcached.so -t 2 -u root"



Memaslap benchmark
The following measurements use the “memaslap” benchmark. Note the “a” in its name (“memslap”, without an a, is a different and much less advanced bechmark). memaslap is part of the libmemcached package on Fedora.
Memaslap has countless benchmarking option, here is one useful combination:

    memaslap -s 192.168.1.117 -T 3 --concurrency 60 -t 60s --udp

Notes:
192.168.1.117 is the IP address I used on the 192.168.1.0/24 bridged network we used between our two server machines (the VM is running on the haswell machine, memaslap is running on the old machine).
“-T 3” uses two threads on the load-generation machines. Our load generator is slower than the tested machine, so for top TPS results, we should use more threads on the tester than the testee.
“--concurrency” means how many in-flight requests to make. Should be a multiple of the “-T” option.
“-t 60s” runs the benchmark for 60 seconds.
The workload defaults to 90% read requests and 10% write requests, with key size 64 bytes, and value size 1024 bytes (but note that in the default workload, as many as 60% of the get requests result in a miss).
The “--udp” makes requests (both set and get) using UDP instead of the default TCP.

Memaslap results

    Single vCPU
    OSV Guest, 
    1/9/2013


On haswell: 

    sudo scripts/run.py -c1 -nv -m2G -e "java.so -cp /java/cli-1.0.jar:/java/cloudius-1.0.jar  com.cloudius.cli.main.RhinoCLI run /memcached.so -t 1 -u root"

On server: 

    memaslap -s 192.168.1.117 -T 3 --concurrency 60 -t 60s --udp


Results (TPS):  228125, 244614, 230587 => avg: 234442

Linux guest (Fedora 18, also running one one vcpu, vhost-net, running mecached -t 1 -u root)
1/9/2013.

On haswell: 

    ./run3 1 memcached -t 1 -u root


On server: 

    memaslap -s 192.168.1.103 -T 3 --concurrency 60 -t 60s --udp

Results (TPS): 

    217226, 223009, 213730=> avg: 217,988
    Two vCPUs
    OSV Guest,
    1/9/2013.

On haswell: 

    sudo scripts/run.py -c2 -nv -m2G -e "java.so -cp /java/cli-1.0.jar:/java/cloudius-1.0.jar com.cloudius.cli.main.RhinoCLI run /memcached.so -t 2 -u root"

On server: 

     memaslap -s 192.168.1.117 -T 3 --concurrency 60 -t 60s --udp

Results (TPS): 187223, 191455, 190783   => avg: 189820
Sep. 2 results: low, 225214, 221173, 219487

Sep. 2 
“Degenerate” memcached,
   removing stats: low, 238798, 229220, 226186
   removing poll after low, 233000,     (doesn’t help)
   read() in one thread and using a queue to transfer batches to threads:

## Example for other C apps:
https://github.com/cloudius-systems/osv/blob/master/tools/netperf/netperf.txt