**On Mac OS**

1) Install required packages
```
$ brew install go qemu git
```
2) Setup environment variable
```
$ echo 'export GOPATH=$HOME/go'    >>  $HOME/.profile
$ echo 'export PATH=$PATH:$GOPATH/bin'  >> $HOME/.profile
$ source  $HOME/.profile
```
3) Install capstan
```
$ go get github.com/cloudius-systems/capstan/capstan
```
**On Linux**

1) Install required packages

Note: More go packages can be found [here](http://code.google.com/p/go/downloads/list): 
```
$ wget http://go.googlecode.com/files/go1.2.1.linux-amd64.tar.gz
$ sudo tar -C /usr/local -xzf go1.2.1.linux-amd64.tar.gz
$ sudo yum install qemu-system-x86 git
```

2) Setup environment variable
```
$ echo 'export GOPATH=$HOME/go'  >>  $HOME/.profile
$ echo 'export PATH=$PATH:$GOPATH/bin:/usr/local/go/bin' >>  $HOME/.profile
$ source $HOME/.profile
```


3) Install capstan
```
$ go get github.com/cloudius-systems/capstan/capstan
```