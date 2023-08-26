# RGB power consumption
### Or why you probably shouldn't build a Lotus 58 with both RGB Glow and Per-Key RGB
Obviously you should always build you Lotus the way you want it, and if you want more RGB, that's the way you should build it. But it's a good thing to know why it's not the recommended way, and why I will not build a Lotus to a customer with _both_ soldered in place if ordered through my build service.

## General information
Most DIY builds like the Lotus, split or otherwise, use a Pro Micro controller footprint. The classic Pro Micro uses an Atmel Atmega32u4 MCU, that has an USB 2.0 interface. 

Upgrading it to a rp2040 based pin compatible controller like the Frood, Adafruits KB2040, or any other similar, it in-fact has an USB 1.1 interface instead, so a slight 'downgrade' in max supported speed, or actually bandwidth, which is the relevant change. 

As for actually used data transfer speeds, this is completely irrelevant, as no keyboard will ever need all the bandwidth USB 1.1 offers, and in no way will a keyboard ever need or be able to use a USB 3.0 or faster connection, even if some keyboards commercial do use that standard today (They still use a slower/lower bandwidth connection, even if they use the newer protocol). 

## USB Specification and how they are (not?) followed
The USB Specification (applied to power limits) in its simplest form means a USB device can negotiate it's required of power from the host in 100 mAh steps, and at handshake the host will never deliver more than 100 mAh. The port is then physically protected by a resettable fuse, that protects the PC from damage from a faulty device drawing too much power because of a short or other physical damage. 

That fuse is tripped if too much power is drawn, and the computer needs to be rebooted to reset it. 

### USB 1.1 & 2.0
- Max 500 mAh
- Fused at nominally 500 mAh (500 + 10%, meaning 550 mAh) in reality somewhere 550-750 mAh
- Easily accessible for DIY

### USB 3.x
- Max 900 mAh
- Fused at nominally 900 mAh (990 mAh) in reality most commonly 1000 mAh
- Expensive and complicated to implement for DIY

This means that regardless of what the specification says, that specific port can deliver as much power as the fuse is rated for. Meaning that it is entirely possible to draw more than 500 mAh from a USB 2.0 port, possibly up to 750 mAh without any issue. But it also mean you should not expect to be able to do so, as the spec limits power at 500 mAh. Laptops are commonly known for following the spec more strictly and having a fuse at 550-600 mAh or so, while larger desktops with lots of ports commonly share a (larger) fuse over more than one port, and can be a bit more forgiving.

## Why does the USB specification matter for RGB?
The initial 100 mAh is literally supposed to be enough to start up the MCU and negotiate the actual needed power and the speeds for the communication etc. And in the example of the Lotus 58, using two classic Pro Micro, each Atmega32u4 uses roughly 15-20mAh of power, and any additional OLED's and such keep it well within that range, usually at less than 50 mAh at all times. _That leaves 450 mAh of those 500 mAh to power the RGB._

So what happens if you solder on enough RGB LED's to consume more than those 450 mAh? Well, the fuse trips. Meaning you need to restart your computer. And once you do, and plug the keyboard in again, the cycle repeats. Indefinitely.

## SK6812 mini/mini-e power consumption
Each RGB LED is 'smart' containing a small ship that communicates over the single data line. That means that even if totally switched of and black, it draws some power. The SK6812 mini/mini-e used on Lotus 58 has a typical power consumption of ~5-6 mAh at idle, and ~8-10 mAh when lit at low brightness. At max brightness, they _can_ consume as much as 50 mAh each.

An since they cannot be 'switched' off, needing that power to be able to listen to the command to be turned on or lit up, they simply consume that power by being soldered onto the PCB. And they _try_ to consume that power the instant you plug that USB cable in.

### RGB Glow, 12 SK6812 mini
- Power consumption at idle: 12 * 6 mAh = 72 mAh
- Power consumption at minimal brightness: 12 * 8 mAh = 96 mAh
- Theoretical max consumption: 12 * 50 mAh = **600 mAh**
- Reasonable consumption at 'normal' brightness: 12 * 10 mAh = 120 mAh

### Per-Key, 58 SK6812 mini-e
- Power consumption at idle: 58 * 6 mAh = 348 mAh
- Power consumption at minimal brightness: 58 * 8 mAh = 464 mAh
- Theoretical max consumption: 58 * 50 mAh = **2900 mAh**
- Reasonable consumption at 'normal' brightness: 58 * 10 mAh = **580 mAh**

### Per-Key & RGB Glow, 70 SK6812 mini & mini-e
- Power consumption at idle: 70 * 6 mAh = 420 mAh
- Power consumption at minimal brightness: 70 * 8 mAh = **560 mAh**
- Theoretical max consumption: 70 * 50 mAh = **3500 mAh**
- Reasonable consumption at 'normal' brightness: 70 * 10 mAh = **700 mAh**

Notice how almost _all_ the numbers for combined Glow and Per-Key RGB are above that 450 mAh threshold, and is very likely to overpower the fuse, and making the keyboard unusable? Even just at 'idle' it is close to the limit, and the expected 'normal' number is close to the upper possible limit of 
computers/ports following the spec rather loosely.

And while the expected 'normal' consumption for Per-Key is in-fact also over the limit, meaning on a computer/USB port that follows the spec strictly, it _might_ overpower the fuse, it's fairly unlikely to be an issue in the real world.

The potential max for all scenarios are however ridiculous. Not only would you likely damage your retinas trying to look at your keyboard, and possibly melt the PCB traces to supply that power, even the lowly Glow example is well above what a typical USB port will tolerate. 

## But I can limit the power draw in QMK! No problem!
Sure, it's entirely possible to put a line of code in there to limit the max brightness, keeping that 'normal' figure lower. But QMK can't do anything about the power needed to simply light the RGB's up at a dim glow. 

And limiting the max brightness in software also changes the dynamic brightness, making the adjustment you have a lot less effective, meaning you are stuck with dim and dimmer, not really useful brightness's.

# In conclusion.
### Do whatever you like. But I recommend picking ONE out of the two.