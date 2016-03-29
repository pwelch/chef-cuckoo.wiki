Example commands for managing a Windows Virtualbox Guest VM.

Assumes:
* VM named Win7
* Windows ISO named Win7DVD.iso

### Create the VM
```
vboxmanage list ostypes|grep Windows
vboxmanage createvm --name Win7 --ostype Windows7_64 --register
```

### Modify the VM
```
vboxmanage modifyvm Win7 --cpus 1 --memory 2048 --vrdeport "5041-5049" \
--vrde on --audio none --vram 32 --acpi on --ioapic on  --rtcuseutc on \
--cpuhotplug on --pae on --hwvirtex on
```

### Create and attach HDD and SATA controller
```
vboxmanage createhd --filename /home/cuckoo/VirtualBox\ VMs/Win7/win7.vdi --size 10240
vboxmanage storagectl Win7 --name "SATA controller" --add sata
vboxmanage storageattach Win7 --storagectl "SATA controller" --port 0 --device 0 --type hdd --medium /home/cuckoo/VirtualBox\ VMs/Win7/win7.vdi
```

### Create IDE controller and attach DVD
```
vboxmanage storagectl Win7 --name "IDE controller" --add ide
vboxmanage storageattach Win7 --storagectl "IDE controller"  --port 0 --device 0 --type dvddrive --medium Win7DVD.iso
```

### Start VM
```
vboxmanage startvm Win7 --type headless
```

### Accessing VM

Use an RDP client such as [this one](https://itunes.apple.com/us/app/microsoft-remote-desktop/id715768417?mt=12)

```
# Find the RDP port
vboxmanage showvminfo "Win7" |grep VRDE:
```

### VM Networking

VM Internet Access
Allow access for the VM as mentioned [here](https://downloads.cuckoosandbox.org/docs/installation/guest/network.html)

```
sudo iptables -A FORWARD -o eth0 -i vboxnet0 -s 192.168.56.0/24 -m conntrack --ctstate NEW -j ACCEPT
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A POSTROUTING -t nat -j MASQUERADE

sudo sysctl -w net.ipv4.ip_forward=1
```

Virtualbox hostonly interface. Fixes [Unable to bind result server error](https://github.com/pwelch/chef-cuckoo/wiki/Troubleshooting#unable-to-bind-result-server-error)
```
# If the hostonly interface vboxnet0 does not exist already.
VBoxManage hostonlyif create

# Configure vboxnet0.
VBoxManage hostonlyif ipconfig vboxnet0 --ip 192.168.56.1 --netmask 255.255.255.0
```

### Saving VM
```
# Take snapshot
VBoxManage snapshot Win7 take Win7Snapshot --pause

# Power off the machine and restore VM
$ VBoxManage controlvm Win7 poweroff
$ VBoxManage snapshot Win7Snapshot restorecurrent
```

### Power off and delete
```
vboxmanage controlvm Win7 poweroff
vboxmanage unregistervm Win7 --delete
```