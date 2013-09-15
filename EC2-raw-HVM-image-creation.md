**Following are instructions for OSV bring up on Amazon. They are rather simple because currently almost everything may be done via web pages.**

1. Create an account on Amazon AWS (http://aws.amazon.com).
2. Go to EC2 management console (https://console.aws.amazon.com/ec2/v2/home?region=us-east-1)
3. In instances tab press "Launch Instance" button and choose instance to create, on volumes selection wizard page remove all “ephemeral” devices automatically added and change instance type to m1.small or bigger (Currently OSv supports HVM instances only, we tested with "Microsoft Windows Server 2012 Base"  m1.small)
4. Go to volumes tab and detach original system volume (right click on the volume and choose "detach" in context menu, instance must be stopped)
5. Optionally the original volume may be deleted after detaching, it's not needed

6. Go to S3 console (https://console.aws.amazon.com/s3/home?region=us-east-1#)
7. Create a "bucket" for OSV volumes
8. Download and install Amazon EC2 API tools (http://aws.amazon.com/developertools/351)
9. Configure EC2 API tools (you'll need to define EC2_HOME and JAVA_HOME, see here https://blog.serverdensity.com/installing-ec2-api-tools-on-fedora/)
10. Prepare an OSV image you're going to upload (i.e. build OSv)
11. Use EC2 API to upload the image:
ec2-import-volume build/release/usr.img -f raw -b <bucket name> -w <user key> -O <user id> -W <user key> -o <user id> -z us-east-1a
Grab access credentials (user id and key) from Amazon credentials page (http://docs.aws.amazon.com/AWSSecurityCredentials/1.0/AboutAWSCredentials.html)

12. In EC2 management console go to volumes, choose OSV volume (usually it takes a few minutes for the newly uploaded volume to appear and be ready for attachment), right click --> attach --> choose target instance (the one that was created at step 3), set device field to /dev/sda1.
13. Start the instance with a volume attached via EC2 management console (right click on instance-->start)
14. Use EC2 API to get system's console output:
ec2-get-console-output -W <user key> -O <user id> <instance id>
User ID and key are the same as used during upload
Instance ID is on instances page on EC2 management console
15. Open firewall ports as desired (e.g. port 22 for SSH) - go to “Security Groups” in management console, choose security group associated with OSv instance and add corresponding rules
16. Thats it! If you need to switch OSV volume stop the instance and repeat steps 11-14

