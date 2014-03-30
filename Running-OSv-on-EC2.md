As of today, OSv support for the Xen Hypervisor is still experimental, and consequently so is EC2. This is provided in a best effort basis, and should not be used to evaluate OSv's stability or benchmark performance 

We are however evolving quickly on that front, and you are welcome to help by [Forking us on github](https://github.com/cloudius-systems/osv)

### EC2 modes of operation ###
Since it is based on Xen, EC2 has two modes of operation: Paravirtualization (PV), and Hardware assisted Virtualization (HVM). PV is a work in progress, and actually [quite exciting to work with](https://github.com/cloudius-systems/osv) but it currently cannot boot. Here, we will tell you how to run HVM images.

### Preparation of HVM Images ###
However possible to run native Linux HVM images, it is a lot easier to adapt Windows images to run HVM, which is what we do. You can build your own custom OSv image and upload it into EC2, merely replacing the disk of a Windows VM with an OSv disk. Instructions on how to do it can be found [here](https://github.com/cloudius-systems/osv/wiki/EC2-raw-HVM-image-creation)

### OSv AMIs ###
We are providing two type of AMI:
* key-pair enable [AMI](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#LaunchInstanceWizard:ami=ami-3b9da052)
* keyless, password authenticated ssh sessions, with a pre-set password [AMI](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#LaunchInstanceWizard:ami=ami-777b461e) 

Our recommendation is using the first.
Keyless AMI will be deprecated in future releases.

1. launch an AMI 
1. Select **t1.small** or higher as the instance type (micro instance is not supported)
1. Proceed (Next) to set Configure Instance Details
1. Proceed (Next) to set Add Storage
1. Proceed (Next) to set Tag Instance 
1. Proceed (Next) to set Security Group - **make sure to enable SSH on port 22**
1. click Review and Launch
1. click Launch
1. select a key-pair option base on the AMI type you choose earlier:

* For key-pair AMI - create a new key-pair or use an existing one
* For keyless AMI - choose Proceed without a Key Pair.

And you are good to go! 

* Launch your instance 
* Click "Instances" to watch the new OSv instance status: Once it move to state "running" you can connect to it.
* Copy the public DNS name available on the instance dashboard.

### Connect to a running instance
* For a key-pair AMI 

```
ssh -i your-key-pair.pem your-public-dns.amazonaws.com
```
* for key-less AMI

```
ssh your-public-dns.amazonaws.com -l admin
```