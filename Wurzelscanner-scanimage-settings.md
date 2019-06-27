
#### Experimenting with different settings

So far the best results are achieved with the following settings (Epson Perfection 1250 Photo):

```
pi@raspberrypi:~ $ time scanimage --speedup-switch=no -B1000 --mode=color --resolution=300 --format=tiff -l0 -t0 -x210 -y297 --depth=14 --warmup-time=1 -v >test.tiff
scanimage: scanning image of size 2480x3507 pixels at 48 bits/pixel
scanimage: acquiring RGB frame
scanimage: read 52184160 bytes in total
Closing device
Calling sane_exit
scanimage: finished

real    2m18.641s
user    0m4.558s
sys     0m13.081s
```

Epson Perfection 2480 Photo on raspi Model 3B:
8 bit vs 16 bit dosn't make a noticable difference. So we chose 8 bit for storage reasons.
```
pi@raspberrypi:~ $  time scanimage -B1000 --mode=color --resolution=300 --format=tiff -l0 -t0 -x210 -y297 --depth=8 -v >test8bit.tiff
scanimage: scanning image of size 2480x3507 pixels at 24 bits/pixel
scanimage: acquiring RGB frame
scanimage: min/max graylevel value = 0/199
scanimage: read 26092080 bytes in total
```