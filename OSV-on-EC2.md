As of today, OSV support for the Xen Hypervisor is still experimental, and consequently so is EC2. This is provided in a best effort basis, and should not be used to evaluate OSV's stability or benchmark performance (if you want to benchmark OSV on EC2, I can save you the trouble and tell you the result beforehand: we lose)
We are however evolving quickly on that front, and you are welcome to help by [Forking us on github](https://github.com/cloudius-systems/osv)

### EC2 modes of Operation ###
Since it is based on Xen, EC2 has two modes of operation: Paravirtualization (PV), and Hardware assisted Virtualization (HVM). PV is a work in progress, and actually [quite exciting to work with](https://github.com/cloudius-systems/osv) but it currently cannot boot. Here, we will tell you how to run HVM images.

### Preparation of HVM Images ###

However possible to run native Linux HVM images, it is a lot easier to adapt Windows images to run HVM, which is what we do. You can build your own custom OSV image and upload it into EC2, merely replacing the disk of a Windows VM with an OSV disk. Instructions on how to do it can be found [here](https://github.com/cloudius-systems/osv/wiki/EC2-raw-HVM-image-creation)

### OSV AMIs ###

To easy things for you, Cloudius provides ready to use OSV AMIs. 
To use an OSV AMI, just search for "OSv" in EC2 management console when you launch a new instance (don't forget to search in "Public images"). We have created one copy per region, so don't worry about that.
Or 
[Launch](https://github.com/cloudius-systems/osv/wiki/OSv-0.05-EC2-AMI-list) OSv directly in any of the regions


First of all, **select t1.small** as the instance type. The default OSv image with management tools still uses quite a lot of memory, so t1.micro can't handle it. [We would love to make it better, though!](https://github.com/cloudius-systems/osv)

![ec2-select-type](http://www.cloudius-systems.com/images/ec2/Screenshot%20from%202013-09-16%20140739.png)

Moving on, just select any name for your Instance

![ec2-name](http://www.cloudius-systems.com/images/ec2/Screenshot%20from%202013-09-16%20140935.png)

For this demo, we are provided keyless, password authenticated ssh sessions, with a pre-set password.
So in the next screen, choose **Proceed without a Key Pair**:

![ec2-key](http://www.cloudius-systems.com/images/ec2/Screenshot%20from%202013-09-16%20141004.png)

Pick a security group of your choice, either an existing one or a newly created **so long as it has access to port 22**. Please note that as already explained those are technically Windows images. The default Windows security scheme won't open port 22 for you.

![ec2-5](http://www.cloudius-systems.com/images/ec2/Screenshot%20from%202013-09-16%20141057.png)

After that, you should be good to go! To connect to your newly created OSv machine, just wait a bit (Xen boot still takes some time, and Amazon bringup is not that fast either), and then connect over ssh. To find out the ip address, you need to right click the instance, and select *Connect*. This is what you should see: just ignore most of it, since it is all standard Windows instructions, and just copy the address.

**You should be able to connect over ssh at port 22, admin / admin**

![ec2-6](http://www.cloudius-systems.com/images/ec2/Screenshot%20from%202013-09-16%20141853.png)