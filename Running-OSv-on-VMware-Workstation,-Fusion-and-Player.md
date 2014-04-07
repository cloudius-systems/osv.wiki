##### Case 1: Download OSv Image
[Click here](http://downloads.osv.io.s3.amazonaws.com/cloudius/osv/osv-v0.06.vmw.zip) to download image.

Unzip OSv-vmw.zip, open VMware and import osv.vmx.

##### Case 2: Build OSv Image
```
$ cd src/osv
$ make image=default
$ make osv.vmdk
$ scripts/gen-vmx.sh
```

Copy build/release/osv.vmx and build/release/osv.vmdk to home directory, open VMware and import osv.vmx.