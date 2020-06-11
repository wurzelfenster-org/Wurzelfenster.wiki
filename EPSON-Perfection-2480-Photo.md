
Here are specific steps for installation EPSON Perfection 2480 Photo scanner. Mostly followed instructions from:  https://wiki.ubuntuusers.de/Scanner/Epson_Perfection/

What you may see after connecting the scanner to your RPi is that it will be detected by lsusb and find-scanner tools, but not by scanimage -L.

I used to use EPSON 1250 PHOTO scanner, which worked without the need of any additional drivers and uses the `epson2` settings. EPSON 2480 however requires a specific binary and uses the `snapscan` settings. 

  sudo apt-get update && sudo apt-get upgrade
  sudo apt-get install sane
  sudo apt-get install imagemagick
  sudo apt-get install libsane sane-utils xsane

Check if the scanner is detected:
  dmesg | grep EPSON
  lsusb
  usb-devices
  scanimage -L

Make sure the `epson2` and `snapscan` settings are not commented out in:

  sudo nano /etc/sane.d/dll.conf 

Download the bin file from: https://wiki.ubuntuusers.de/Scanner/Epson_Perfection/ and put it in:

  sudo mkdir /usr/share/sane/snapscan
  sudo cp /home/pi/Downloads/Esfw41.bin /usr/share/sane/snapscan/
  sudo chmod 755 /usr/share/sane/snapscan/*

edit the snapscan.conf file and update the path to the binary file you just copied:

  sudo nano /etc/sane.d/snapscan.conf 

reboot the RPi and test:

  sudo reboot now
  scanimage -L
  scanimage --mode=color --resolution=300 --format=png -v >test.png

Not sure if it's required but it you may want to add user `pi` to the `scanner` group:
  sudo usermod -a -G scanner pi