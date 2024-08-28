OSv can run on the XEN hypervisor in the Hardware-assisted Virtualization (HVM) mode of operation (see https://wiki.xenproject.org/wiki/Xen_Project_Software_Overview#Guest_Types). The author of this wiki page is not a Xen expert, but we think OSv can run specifically in the HVM mode with PV (Paravirtualized) drivers like:
- [Xen clock](https://github.com/cloudius-systems/osv/blob/master/drivers/xenclock.cc)
- [Xen netfront](https://github.com/cloudius-systems/osv/blob/master/bsd/sys/dev/xen/netfront/netfront.cc) - PV front-end driver that interacts directly with a PV back-end networking device driver in the Dom0 kernel
- [Xen blkfront](https://github.com/cloudius-systems/osv/blob/master/bsd/sys/dev/xen/blkfront/blkfront.cc) - PV front-end driver that interacts directly with a PV back-end block device driver in the Dom0 kernel

OSv can run on EC2 Xen-based instances (like `t2.*`) or a local Xen Hypervisor with Linux running on Dom0 (tested with Fedora and Ubuntu).

## Running OSv on XEN-based EC2
The easiest way to deploy OSv to an XEN-based instance is to use the `deploy_to_aws.sh` script as explained [here](https://github.com/cloudius-systems/osv/wiki/Running-OSv-on-EC2#deploying-to-aws) and passing the XEN-based EC2 instance type.

## Running OSv on local XEN Hypervisor
OSv on local XEN Hypervisor requires a machine with Linux installed and then configured to run as Dom0. The author of this page tested it on both Ubuntu and recently Fedora. Please look at [this document](https://docs.fedoraproject.org/en-US/quick-docs/virtualization-getting-started/#_xen) and [that document](https://wiki.xenproject.org/wiki/Fedora_Host_Installation) for some guidance on how to do it.

Once the Linux machine is on and booted with Xen on, one can run OSv using regular `run.py` like so:
```
sudo ./scripts/run.py -p xen
```

or with networking on (provided you set up a bridge):
```
sudo ./scripts/run.py -p xen -nv --script vif-bridge -b virbr0
```

or with a second disk:
```
sudo ./scripts/run.py -p xen --second-disk-image ./disk.raw
```

Adding the dry-run option(`--dry-run`) to those above is going to print the content of the `xl` configuration file:
```
./scripts/run.py -p xen --dry-run
/home/projects/osv/scripts/imgedit.py setargs /home/projects/osv/build/last/usr.img "--rootfs=zfs /libhttpserver-api.so"
xl create \
-c /tmp/tmphq9_o78g

Content of /tmp/tmphq9_o78g
---------------------------
builder='hvm'
xen_platform_pci=1
acpi=1
apic=1
boot='c'
vncdisplay=1
memory=2048
vcpus=4
maxcpus=4
name='osv-4146619'
disk=['/home/projects/osv/build/last/usr.img,qcow2,hda,rw']
serial='pty'
paused=0
on_crash='preserve'
```

Which can be used to start OSv by directly calling the `xl` utility like so:
```
sudo xl create -c /tmp/osv.xl
```

## Running OSv on XCP-NG

## Extra links
### General
- [Xen Project Overview](https://wiki.xenproject.org/wiki/Xen_Project_Software_Overview)
- [Xen History](ttps://wiki.xenproject.org/wiki/Xen_Roadmap/4.4)

### Devices
- https://github.com/avsm/xen-unstable/blob/master/docs/misc/blkif-drivers-explained.txt
- [block device protocol](https://xenbits.xen.org/docs/unstable/hypercall/x86_64/include,public,io,blkif.h.html)

### Tools
- https://xenbits.xen.org/docs/unstable/man/xl.1.html
- https://xenbits.xen.org/docs/unstable/man/xl.cfg.5.html
- https://xenbits.xen.org/docs/unstable/man/xl-disk-configuration.5.html

### OSv mailing list
- [Xen on AArch64 status](https://groups.google.com/g/osv-dev/c/5lfjHkZS-pk/m/iNWX9ZokAgAJ)
- [Problems starting on Xen](https://groups.google.com/g/osv-dev/c/qXK3eIP9NAw/m/1ItfPqLCEgA)

### Relevant issues (mostly closed)
- [run.sh fails to start an OSv instance on Xen HV](https://github.com/cloudius-systems/osv/issues/285)
- [run.py fails on XEN because of losetup failure](https://github.com/cloudius-systems/osv/issues/344)
- [OSv hangs when booting on XEN](https://github.com/cloudius-systems/osv/issues/345)
- [How can I run osv in Xen?](https://github.com/cloudius-systems/osv/issues/550)