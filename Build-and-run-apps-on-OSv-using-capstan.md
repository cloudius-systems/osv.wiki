# Prerequisites
You will have best experience following this guide on **Linux** in terms of performance. It is also possible to build and run OSv apps on **Mac/OSX** however especially running apps will be significantly slower due to lack of KVM accelerator. 
Alternatively it is possible to run OSv on Mac on **VirtualBox**  which should yield much better performance than QEMU. However the images produced by capstan need to be converted to vbox/vmdk format.
* Install capstan
```
wget -O - \
  https://raw.githubusercontent.com/mikelangelo-project/capstan/master/scripts/download | \
  bash
```
* Install QEMU/KVM
```bash
# On Ubuntu
sudo apt-get install qemu-system-x86 qemu-utils

# On Fedora
sudo yum install qemu-system-x86 qemu-img

# On Mac OSX
brew install qemu
```
* Download OSv kernel and other packages
```
wget -O - \
  https://raw.githubusercontent.com/wkozaczuk/docker_osv_runner/master/scripts/download_packages.sh | \
  bash -s all
```
# Build and run steps
1. Create project directory and underneath it add file meta/package.yaml with following content:
```yaml
name: my-first-osv-app
require:
- osv.openjdk10-java-base
- osv.run-java
```
2. Add your application files
3. Run capstan package compose
4. Run capstan run