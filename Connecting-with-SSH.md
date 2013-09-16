SSH is enabled by default on the current builds of OSv.

## Accessing with SSH
User and password are admin/admin. After logging in, you should be greeted with this message:

```text
$ ssh admin@192.168.122.89
admin@192.168.122.89's password: 
  ____   _____
 / __ \ / ____|
| |  | | (_____   __
| |  | |\___ \ \ / /
| |__| |____) \ V /
 \____/|_____/ \_/


[/]% 
```

**Important note**: This should not be used as production configuration. The current host key is not generated per build, and public key authentication was not properly tested yet.

## Changing the credentials

Currently, there's no convenient method to update the credentials. In order to change them, one must edit the file `mgmt/crash/src/main/resources/crash/crash.properties`, and rebuild the project.

These issues will be addressed as soon as possible, in next releases.