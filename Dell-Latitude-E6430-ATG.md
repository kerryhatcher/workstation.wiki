Welcome to the workstation wiki!

Ansible Bootstrap

```
sudo apt update
sudo apt upgrade -y
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt update 
sudo apt upgrade
sudo apt install ansible
ansible-galaxy collection install community.general
```



General Software  
```
sudo apt install -y hw-probe neofetch wget vim git mesa-utils software-properties-common ppa-purge
```

Update PCI DB
```
sudo update-pciids
```

Check video card
```
sudo lshw -numeric -C display

sudo lspci -v | grep VGA

glxinfo -B
```



Upload a HW Probe
```
sudo -E hw-probe -all -upload
```



Install Software for Fingerprint scanner 
```
sudo apt install -y biometric-driver-community-multidevice fprintd gir1.2-fprint-2.0 libfprint-2-2 libpam-fprintd
```
