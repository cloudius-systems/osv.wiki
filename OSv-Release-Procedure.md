Make sure you have release tag checked out:

```
$ ./scripts/osv-version.sh 
v0.08
```

Clean up your working tree:

```
$ git clean -x -f -d
```

Update submodules:

```
$ git submodule update --init -f --recursive
```

Build Capstan images:

```
$ ./scripts/build-capstan-images
```

The command builds Capstan images in ``build/release/capstan``.

Build standalone virtual machine images:

```
$ ./scripts/build-vm-images
```

The command builds standalone images in ``build/release/standalone``.

Upload Capstan images:

```
$ ./scripts/upload-capstan-release
```

Upload standalone images:

```
$ ./scripts/upload-standalone-release
```

Upload OSv to Google Cloud Storage:

```
$ ./scripts/upload-gce-release
```

Upload OSv EC2 AMIs:

https://github.com/cloudius-systems/osv/wiki/Upload-OSv-AMI-from-EC2-instance

Finally, remember to update:
* Upload CLI binary to S3 and publish the link to it on Wiki/site
* download links on the web site [osv.io/downloads](osv.io/downloads) 
* publish release announcement in Wiki -  [release 0.10 example](https://github.com/cloudius-systems/osv/wiki/OSv-Release-0.10)
* Add latest AMI list to the Wiki - [[Latest-EC2-AMI-list]])
* Update [API on the osv.io site](osv.io/api/swagger-ui/dist/index.html) 

Send a mail to the osv-dev list, Twitter, etc 

### Post release
* Deregister old AMI from EC2 [EC2::Images::AMI](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Images:) 
* Remove old stand alone images from [S3](https://console.aws.amazon.com/s3/home?region=us-east-1)
* Internally publish S3 download image statistics
