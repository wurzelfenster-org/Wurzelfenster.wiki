![Alt text](Images/WurzelScanner.jpg?raw=true "Title")

![Alt text](Images/ackerbohne.gif?raw=true "Title")

[more example images](https://github.com/wurzelfenster-org/Wurzelfenster/tree/master/WurzelScanner/Beispiel%20Bilder)

### 1. Prerequisites:

- [Raspberry Pi](https://www.raspberrypi.org/) 
    - If you have an old laptop, you could install [Raspberry Pi Desktop](https://www.raspberrypi.org/downloads/raspberry-pi-desktop/) on it. It gives you RPi with a screen and keyboard ;)
- micro SD card (with Raspian), +=32 GB recommended -more on that later...
- Wurzelfenster A4
- 4 x [3D-Printed G-Clamp](https://www.thingiverse.com/thing:1673030)  (optional)
- seal tape
- scanner
    - make sure your scanner is supported by SANE ([list of supported devices](http://www.sane-project.org/sane-supported-devices.html)) & there is a driver for the raspberry pi (some 3rd party binaries are not available for ARM chips)
    - tested scanners:
        - EPSON perfection 1250 Photo (*)
        - EPSON perfection 1670
        - EPSON perfection 2400 Photo
        - EPSON perfection 2480
        - EPSON perfection 2580

(*) works despite SANE claiming it's incompatible

### 2. Connect to the Pi
Make sure you can somehow talk to your pi, either by connecting keyboard, mouse and a monitor or via ssh
- this might help for a headless setup (without monitor/keyboard/mouse): https://desertbot.io/blog/headless-raspberry-pi-3-bplus-ssh-wifi-setup

### 3. Connect the Pi to the Internet
You have probably done that already :O change your password!

### 4. Install [SANE](http://www.sane-project.org) and [imagemagick](https://imagemagick.org)
SANE is used to communicate with the scanner, imagemagick is used to convert/crop/ the scanned images.
```shell
pi@raspberrypi:~# sudo apt-get update && sudo apt-get upgrade
pi@raspberrypi:~# sudo apt-get install sane
pi@raspberrypi:~# sudo apt-get install imagemagick
```
### 5. Check if the scanner can be found by the pi

```shell
pi@raspberrypi:~# dmesg | grep EPSON
[...]
[  243.136397] usb 1-1.3: Product: EPSON Scanner
[  243.136410] usb 1-1.3: Manufacturer: EPSON

pi@raspberrypi:~# lsusb
[...]
Bus 001 Device 003: ID 0424:ec00 Standard Microsystems Corp.
Bus 001 Device 004: ID 04b8:011d Seiko Epson Corp. Perfection 1260 Photo

root@raspberrypi:~# sane-find-scanner
[...]
found USB scanner (vendor=0x04b8 [EPSON], product=0x011d [EPSON Scanner], chip=LM9832/3) at libusb:001:004
found USB scanner (vendor=0x0424, product=0xec00) at libusb:001:003
[...]

root@raspberrypi:~# scanimage -L
device `plustek:libusb:001:004' is a Epson Perfection 1260/Photo flatbed scanner
```
If your scanner was detected, but is not (yet) supported by sane you are probably missing the firmware file.
For epson perfection scanners try this link: https://wiki.ubuntuusers.de/Scanner/Epson_Perfection/

### 6. Permission problems

#### 6.1 Add user to group scanner
```shell
pi@raspberrypi:~# sudo usermod -a -G scanner pi
```
https://wiki.ubuntuusers.de/Scanner/

#### 6.2 add udev rule
https://wiki.archlinux.org/index.php/SANE

### 7. Create folder to store scanned images
```shell
pi@raspberrypi:~# mkdir scans
```
### 8. Create scanCount.txt file
```shell
pi@raspberrypi:~# touch scanCount.txt
```
### 9. Create scan.sh & make it executable
copy the [scan script](https://github.com/wurzelfenster-org/Wurzelfenster/blob/master/WurzelScanner/Software/scan.sh)

```shell
pi@raspberrypi:~# chmod u+x scan.sh
```
### 10. Install cronjob
```shell
pi@raspberrypi:~# crontab -e

#
#
# m h  dom mon dow   command
MAILTO=""
*/30 * * * *  ~/scan.sh >>~/scan.log 2>&1
```

### 11. Making video:
There are multiple ways of achieving this. One way is to:

#### 11.1 Install [ffmpeg](https://ffmpeg.org/) on your local machine

#### 11.2 Copy PNG files from raspberry pi to your local machine:
```
scp pi@raspberrypi.local:./scans/*.png .
```
If you prefer GUI, you could use tools such as [Cyberduck (Mac/Windows)](https://cyberduck.io/), [FileZilla (all platforms)](https://filezilla-project.org/) or [WinSCP (Windows only)](https://winscp.net/eng/index.php)

#### 11.3 Generate mp4 video (adapt the command accordingly to your filenames):
```
ffmpeg -start_number 0 -i kresse-600-%04d.png -vf format=yuv420p,scale=800x600,fps=25 out.mp4
```

If you want to add a text to the video to show how much time passed, add `drawtext`. The following command assumes 30 minutes span between the images, and generates video of 12 FPS:
```
ffmpeg -start_number 0 -i kresse-600-%04d.png -framerate 12 -vf format=yuv420p,scale=1650x1180,drawtext="fontfile=/Library/Fonts/DroidSansMono.ttf:text='%{eif\:n*(30/60)\:d} h':fontsize=70:fontcolor='white':x=860-text_w/2:y=1000" out_12fps.mp4
```

### 12. Further reading:
compression
https://stackoverflow.com/questions/27267073/imagemagick-lossless-max-compression-for-png

ffmpeg slideshow
https://trac.ffmpeg.org/wiki/Slideshow

if the images (and video) are too dark, you could use ImageMagick's `mogrify` command:
`mogrify -path enh -auto-gamma -auto-level *.png`