Starting with release 0.51 OSv fully supports running Golang applications. In order to run a Golang application on OSv it needs to be build as a shared library like so:

```bash
go build -a -buildmode=c-shared -o app.so app.go
```

The golang program has to export main function to be invoked as program entry by OSv like so in this Golang snippet:
```golang
package main

import (
	"fmt"
	"C"
)

//export GoMain
func GoMain() {
	fmt.Println("Hello World!");
}

func main() {
}
```

Please see full example [here](https://github.com/cloudius-systems/osv-apps/tree/master/golang-example). 

To build OSv image with Golang app using capstan please see this [example](https://github.com/wkozaczuk/docker_osv_runner/blob/master/apps/golang-example/README.md).

### Troubleshooting
Golang applications use directly SYSCALL instructions to make system calls instead of libc and therefore there might still be some missing system calls in OSv. It is pretty trivial to add one as you can see in this [source code](https://github.com/cloudius-systems/osv/blob/d76e530402a18f60383206a158089a7858b88c12/linux.cc#L367-L419).