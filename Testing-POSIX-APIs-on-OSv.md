OSv aims to support most if not all POSIX APIs except for fork() and some other
Please, check [all details here](https://github.com/cloudius-systems/osv/wiki/OSv-Linux-ABI-Compatibility)

To that intent, we built a set of sample applications that uses POSIX APIs to test OSv behaviour

In order to execute those tests, please, run the following command:
```console
netto@morpheus:~/Desktop/osv/osv-tomcat9$ ./scripts/build check
...
  TEST tst-wait-for.so                     OK  (7.069 s)
  TEST tst-without-namespace.so            OK  (2.618 s)
  TEST tst-yield.so                        OK  (2.981 s)
  TEST tst-zfs-mount.so                    OK  (0.756 s)
OK (119 tests run, 271.007 s)
```

To test an specific case (note, you need to run build check first):
```console
netto@morpheus:~/Desktop/osv/osv-tomcat9$ ./scripts/test.py --name tst-pthread.so
  TEST tst-pthread.so                      OK  (1.186 s)
OK (1 test run, 1.187 s)
```