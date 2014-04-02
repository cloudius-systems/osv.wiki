##### Case 1: Download VM Image
To download: [Note, we will provide this link soon]
```
$ wget http://osv.io/download/OSv-vmw.zip
```
Unzip OSv-vmw.zip, open VMware and import osv.vmx.

##### Case 2: Build VM Image
```
$ cd src/osv
$ make image=default
$ make osv.vmdk
$ scripts/gen-vmx.sh
```

Copy build/release/osv.vmx and build/release/osv.vmdk to home directory, open VMware and import osv.vmx.