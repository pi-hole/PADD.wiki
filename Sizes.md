PADD will display on screens that anywhere from 20x10 characters to over 80x26 characters.

As your screen gets smaller, you’ll be presented with less information… however, you’ll always get the most important details:
- The status of your Pi-hole (is it online, in need of an update?),
- How many ads have been blocked,
- Your hostname and IP, and
- Your CPU’s current load.

It will also run in the following modes (shown further below):
- Pico
- Nano
- Micro
- Mini
- Tiny
- Slim
- Regular
- Mega

## Sizing Your PADD
How PADD will display on your screen depends on the size of the screen in *characters*, not *pixels*! PADD doesn’t care if it is running on a 5k Retina display on your $5,000 iMac Pro or on a $5 display you bought on eBay.

If you want to change how PADD displays on a small display attached to your Raspberry Pi, use
```bash
sudo dpkg-reconfigure console-setup
```
to configure your font settings to an ideal size for you.

If you want to change how PADD displays through a terminal emulator (PuTTY, Terminal.app, iTerm2, etc.), resize your window or play with font sizes in your app of choice.

## The Sizes

The first three sizes are the “SI unit” sizes. You can tell which version is running based on the  prefix *before* the PADD logo at the top of the display.

The second three sizes are the two “original” PADD sizes (mini and regular) as well as a modified regular version (slim). You can tell which version is running based on the name *after* the PADD logo.

### Pico
![PADD](https://jpmck.com/img/padd/1pico.png)
Pico (p) is 20x10 characters.

### Nano
![PADD](https://jpmck.com/img/padd/2nano.png)
Nano (n) is 24x12 characters.

### Micro
![PADD](https://jpmck.com/img/padd/3micro.png)
Micro (µ) is 30x16 characters.

### Mini
![PADD](https://jpmck.com/img/padd/4mini.png)
Mini is 40x18 characters.
Chronometer2’s baby.

### Tiny
![PADD](https://jpmck.com/img/padd/4mini.png)
Tiny is 53x20 characters.

### Slim
![PADD](https://jpmck.com/img/padd/5slim.png)
Slim is 60x21 characters.

Slim should be helpful for some users with with screens that are a little short (see the cut off logo [here](https://imgur.com/a/AU4IO1e) for example.)

### Regular
![PADD](https://jpmck.com/img/padd/6regular.png)
Regular is 60x22 characters.

The OG Chronometer2! Regular takes up the entire screen on a 3.5" Adafruit PiTFT using the Terminus font at 8x14.

### Mega
![PADD](https://jpmck.com/img/padd/6regular.png)
Mega is 80x26 characters.
