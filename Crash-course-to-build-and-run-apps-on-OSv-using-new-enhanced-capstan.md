-- THIS IS VERY PRELIMINARY VERSION --
# Prerequisites
* Download and install capstan
```
wget -O - https://raw.githubusercontent.com/mikelangelo-project/capstan/master/scripts/download | bash
```
* Install QEMU/KVM
```
## On Ubuntu
sudo apt-get install qemu-system-x86 qemu-utils
## On Fedora
sudo yum install qemu-system-x86 qemu-img
## On Mac OSX
brew install qemu
```
* Download OSv kernel and other packages from release notes
```
wget -O - https://raw.githubusercontent.com/wkozaczuk/docker_osv_builder/master/packages/scripts/download_packages.sh | bash -s all
```
# Build and run steps
* Create project directory and underneath meta/package.yaml
* Add your application files
* Run capstan package compose
* Run capstan run