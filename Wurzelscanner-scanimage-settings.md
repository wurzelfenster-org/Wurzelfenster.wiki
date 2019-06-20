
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