# Build guide for Lotus58 Glow

### A few pointers for a smooth build.

- Clearly mark your two PCB's with a piece of masking tape or similar so you can keep track of which PCB is for which hand. This is optional, but highly recommended to save you from having to fix easy mistakes like soldering things to the wrong side of the PCB.
- Soldering a socket for your controller makes it easy to remove or replace it without de-soldering it entirely. This is highly recommended if this a first build!
- Before you start building, make a clear decision on which layout you want in terms of the OLED screen and encoders, since this determines where other components should be placed.
- Keep in mind that the keyboard support only one encoder per hand! Placing two encoders will only make them work as if they were the same encoder, since they are in fact tied to the same pins on the controller.

## Building the Basic keyboard

### Step 1. Soldering jumpers for OLED, i2c/serial, and for assigning the PCB to each hand.

**Because the solder jumpers are the lowest 'components' on the PCB, soldering them first is much easier than doing it after other components have been added to the PCB.** 

At the bottom corner of the controller footprint, there is a single solder jumper. This sets an input pin to allow the controller to know if the PCB is for the left or right hand. Close the two pads with a small bead of solder on the **topside of the PCB only**.

For any PCB where the OLED screen will be used, close the four pairs of solder jumpers directly beneath the controller/OLED screen connector on the **topside of the PCB only**. 

_Please note that closing there jumpers on both sides of the PCB, or on the backside may damage the OLED screen or the controller!_

- If using i2c as communication between the two hands, close the two jumpers directly behind the TRRS socket on both PCB's.
- If using Serial, close the one single jumper above the TRRS socket on both PCB's 

_Please note that closing both i2c and serial jumpers at the same time is not recommended!_

### Step 2. Soldering Diodes
Solder the diodes for all the key switches to the **backside** of each PCB, making sure to place them with the correct polarity. The PCB is uniform, with all the diodes except the thumb key pointing the same way.
- If using SMD diodes, the white band on one edge should be placed at the side where the arrow is pointing towards. 
- If using through-hole diodes, the black band is placed where the arrow is pointing. 

**Note for optional encoders** - If using the upper OLED/encoder position you need to solder the diode placed between the controller/TRRS socket. If an encoder is placed on the thumb key location, the encoder button uses the same diode as the key switch it replaces, so this is soldered as normal.

### Step 3. Soldering the hot-swap sockets

Solder all the hot-swap sockets in place to the **backside** of each PCB. Make sure that they sit flush against the PCB, if the holes are somewhat tight from manufacturing, you might need a small amount of force, or even a small file. If the sockets are not flush, mounting the key switches becomes extremely difficult.

**Note for optional encoders** - If you are placing an encoder on the thumb key location, the hot swap socket for this location is blocking the solder points, and should not be soldered.

### Step 4. Soldering TRRS, resistors and capacitors
The TRRS sockets are soldered to the **backside** of each PCB.  
