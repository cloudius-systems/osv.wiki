### EC2 modes of operation ###
Since it is based on Xen, EC2 has two modes of operation: Paravirtualization (PV), and Hardware assisted Virtualization (HVM). PV is a work in progress, and actually [quite exciting to work with](https://github.com/cloudius-systems/osv) but it currently cannot boot. You are welcome to help by [Forking us on github](https://github.com/cloudius-systems/osv). Here, we will tell you how to run HVM images.

### Preparation of HVM Images ###
However possible to run native Linux HVM images, it is a lot easier to adapt Microsoft Windows images, which is what we do. You can build your own custom OSv image and upload it into EC2, merely replacing the disk of a Windows VM with an OSv disk. Instructions on how to do this will be available soon.

### OSv AMIs ###
For direct links to latest OSv AMI list: [[OSv 0.09 EC2 AMI list]]

For other versions, go to [EC2](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#LaunchInstanceWizard:), click the Community AMIs tab, and look for OSv.
Choose your favorite OSv Virtual Appliance and version. 

1. launch an AMI 
1. Select instance type
1. Proceed (Next) to set Configure Instance Details.
1. Proceed (Next) to set Add Storage.
1. Proceed (Next) to set Tag Instance. 
1. Proceed (Next) to set Security Group. **Make sure to enable SSH on port 22.**
1. click Review and Launch.
1. click Launch.
1. create a new key-pair or use an existing one

*You are good to go!*

* Launch your instance 
* Click "Instances" to watch the new OSv instance status: Once it move to state "running" you can connect to it.
* Copy the public DNS name available on the instance dashboard.

### Connect to a running instance
```
ssh -i your-key-pair.pem your-public-dns.amazonaws.com
```
## Creating your own Image ##
To upload your own image, use the release-ec2.sh script found under the scripts directory. For the different options call
```
scripts/release-ec2.sh --help
```

Note that only row image format is supported on EC2. so make sure to compile with
```
make img_format=raw
```