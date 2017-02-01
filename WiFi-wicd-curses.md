# Installazione e configurazione software wicd-curses

Sito di Riferimento: [http://www.raspyfi.com/wi-fi-on-raspberry-pi-a-simple-guide/](http://www.raspyfi.com/wi-fi-on-raspberry-pi-a-simple-guide/)

Since the Raspberry Pi comes only with a wired network, it could be useful for lot of us to get it wi-fi ready. Wi-fi on Raspberry Pi can be achieved with little effort and at cheap expences.
We do only require a compatible wi-fi dongle, and the best candidate for the job is the Edimax EW-7811Un.
These are the features:

Supports 150 Mbps 802.11n, so if you have a N network, you’ll have enough bandwith to stream even Hi-res FLACs
Low power consumption, it can work directly attached to the Pi withouth a powered usb hub
Works automatically with Raspbian, since it’s drivers are included
It’s very small, so there’s plenty of space left on the Pi to attach your USB DAC or USB Dongle
It’s quite cheap, you can find easily at prices above 10 euros (see later)
You can buy it [here](http://www.amazon.com/gp/product/B003MTTJOY/ref=as_li_tf_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B003MTTJOY&linkCode=as2&tag=ras05-20) on Amazon .

Now we’ll start the setup of the WI-Fi on Raspberry Pi. RaspyFi comes with Wicd-curses already installed and running, this a user friendly gui  wi-fi setup utility. With Wicd-curses the setup of Wi-Fi on Raspberry Pi is simple and straightforwarding. You should access the Pi’s shell, this can be done in 2 ways:



`sudo apt-get update`

`sudo apt-get install wicd-curses`

`sudo wicd-curses`

You’ll get a list of the wireless network found by the Raspberry PI


![Img1](http://www.raspyfi.com/wp-content/uploads/2013/03/raspberrywi-fi.png)

Now, you can select your Wi-fi Network, just highlight it with arrow keys and press right arrow key to edit its properties:

![img2](http://www.raspyfi.com/wp-content/uploads/2013/03/raspberrywi-fi1.png)

Now you’ve Wi-Fi on Raspberry Pi! Feel confident to try other wi-fi dongles other than the one suggested here. You can check the [Raspberry Pi compatiblity list.](http://elinux.org/RPi_VerifiedPeripherals#Working_USB_Wifi_Adapters)





