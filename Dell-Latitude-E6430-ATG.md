Welcome to the workstation wiki!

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

General Software  
```
sudo apt install -y hw-probe neofetch wget vim git mesa-utils 
```

Install Software for Fingerprint scanner 
```
sudo apt install -y biometric-driver-community-multidevice fprintd gir1.2-fprint-2.0 libfprint-2-2 libpam-fprintd
```
