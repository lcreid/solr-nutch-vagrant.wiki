# Introduction
[Edit: These notes were made before I learned Packer, and with less understanding of how to build base boxes. This section is preserved as a reminder about what I was thinking. I also want to follow up on a couple of the "before you package the box" notes, to see if the Packer post-processor does them.]

These are rough notes about creating a Vagrant base box for VirtualBox, once you've built a working Vagrant machine in VirtualBox.

# Background
There are a number of good descriptions of how to create a base box:

* https://blog.engineyard.com/2014/building-a-vagrant-box
* https://scotch.io/tutorials/how-to-create-a-vagrant-base-box-from-an-existing-one

These describe how to turn a VirtualBox virtual machine into a base box. However, I found there were a few things that weren't clear to me. Part of my confusion may have been because I built the original VirtualBox machine using Vagrant.

When you create a Vagrant machine and provision it using the Vagrantfile, you need to put
```ruby
config.ssh.insert_key = false
```
in the Vagrantfile. This will stop Vagrant from changing the ssh key in the VM the first time you start it. A symptom of this being wrong is when you try to start the base box the first time, and you get a bunch of "Authentication failed. Retrying..." messages.

Memory of the VM seems to be set right. 

The port forwarding of anything other than ssh gets lost. If your base box expects to forward other ports, you need to add that to the Vagrantfile. The command to box the machine requires a Vagrantfile. One will be generated, but it won't have the port forwarding.

When designing the machine, you have to consider that everything has to be on the disk image. If you want to have things in the `/vagrant` folder, accessible to the host machine, then that would have to be done via provisioners in the Vagrantfile.

Here's some worthwhile commands to run before packaging the box:
``` bash
sudo apt-get -y update
sudo apt-get -y upgrade
sudo apt-get clean
sudo dd if=/dev/zero of=/EMPTY bs=1M
sudo rm -f /EMPTY
cat /dev/null > ~/.bash_history && history -c && exit
```

Once you're ready to package, shut down the VM:
``` bash
vagrant halt
```
Go to the directory where you want to do the packaging (where you have the Vagrantfile). Get the name of the VM:
``` bash
VBoxManage list vms
```
Output:
```
"New Raxados" {f3e8f9ba-85c2-437f-8fef-bb4bea318db5}
"rails-dev-box_default_1394837769492_90534" {4283c68d-4f03-417c-ad42-0a0846f344f6}
"suneidojs-vagrant_default_1439670611893_91728" {117e5368-e138-428b-ba9e-cc23251aca7e}
"solr-nutch-vagrant_default_1444139385643_94208" {8d019604-8ddc-4c72-875d-95ff0827a4be}
```
And then package the machine:
``` bash
vagrant package --base solr-nutch-vagrant_default_1444139385643_94208 --output solr-nutch-vagrant.box
```
Now test it out:
``` bash
vagrant box add solr-nutch-vagrant solr-nutch-vagrant.box
vagrant init solr-nutch-vagrant
vagrant up
```
