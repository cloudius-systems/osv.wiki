As of today, OSV support for the Xen Hypervisor is still experimental, and consequently so is EC2. This is provided in a best effort basis, and should not be used to evaluate OSV's stability or benchmark performance (if you want to benchmark OSV on EC2, I can save you the trouble and tell you the result beforehand: we lose)
We are however evolving quickly on that front, and you are welcome to help by [Forking us on github](https://github.com/cloudius-systems/osv)

### EC2 modes of Operation ###
Since it is based on Xen, EC2 has two modes of operation: Paravirtualization (PV), and Hardware assisted Virtualization (HVM). PV is a work in progress, and currently cannot boot. HVM should work most of the time, but currently suffers from performance issues. Here, we will tell you how to run HVM images.

### Preparation of HVM Images ###

However possible to run native Linux HVM images, it is a lot easier to adapt Windows images to run HVM, which is what we do. You can build your own custom OSV image and upload it into EC2, merely replacing the disk of a Windows VM with an OSV disk. Instructions on how to do it can be found [here](https://github.com/cloudius-systems/osv/wiki/EC2-raw-HVM-image-creation)