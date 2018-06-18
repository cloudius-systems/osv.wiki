-- THIS IS VERY PRELIMINARY VERSION --
# Prerequisites
* Install capstan
```
wget -O - \
  https://raw.githubusercontent.com/mikelangelo-project/capstan/master/scripts/download | bash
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
* Download OSv kernel and other packages
```
wget -O - \
  https://raw.githubusercontent.com/wkozaczuk/docker_osv_runner/master/scripts/download_packages.sh | \
  bash -s all
```
# Build and run steps
1. Create project directory in arbitrary place on your filesystem and underneath it add file meta/package.yaml with following content:
```
name: my-first-osv-app
require:
- osv.openjdk10-java-base
- osv.run-java
```
2. Add your application files
3. Run capstan package compose
4. Run capstan run