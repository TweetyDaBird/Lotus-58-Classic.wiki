### Step 1. Soldering jumpers for OLED, i2c/serial, and for assigning the PCB to each hand.

**Because the solder jumpers are the lowest 'components' on the PCB, soldering them first is much easier than doing it after other components have been added to the PCB.** 

- At the bottom corner of the controller footprint, there is a single solder jumper (Marked either 'LH' or 'RH'). This sets an input pin to allow the controller to know if the PCB is for the left or right hand. Close the two pads with a small bead of solder on the **topside/switch side of the PCB only**.

- For any PCB where the OLED screen will be used, close the four pairs of solder jumpers directly beneath the controller/OLED screen connector on the **topside/switch side of the PCB only**. 

- If using i2c as communication between the two hands, close the two jumpers directly behind the TRRS socket on both PCB's.
- If using Serial, close the one single jumper above the TRRS socket on both PCB's **Required when using two OLED screens**

### Step 2. Soldering Diodes

Solder the diodes for all the key switches to the **backside/component side of each PCB**, making sure to place them with the correct polarity. The PCB is uniform, with all the diodes except the diagonal thumb key pointing the same way.
- If using SMD diodes, the white band on one edge should be placed at the side where the arrow is pointing towards. 
- If using through-hole diodes, the black band is placed where the arrow is pointing. Bending the diodes are best made with a small plied or similar. 
- If using through hole diodes, the off-cut excess legs make an excellent pin to permanently solder or socket the controllers, **Save these!!!**

**Read page 1 for notes regarding optional encoders**

### Step 3. Soldering the hot-swap sockets

Solder all the hot-swap sockets in place to the **backside/component side of each PCB**. Make sure to check before soldering that they sit flush against the PCB. If the holes are somewhat tight from manufacturing, you might need a small amount of force to seat them fully, or even using a small file to clean the holes from solder buildup/debris before soldering. 

_If the sockets are not flush, mounting the key switches becomes extremely difficult, and checking before soldering is much easier than de-soldering._

**Read page 1 for notes regarding optional encoders**

### Step 4a. Soldering TRRS, resistors, capacitors and optional reset switch

The TRRS sockets are soldered to the **backside/component side of each PCB**. Resistors R1 & R2 are soldered on the backside to **any PCB where a OLED screen will be used.** Note that the resistors may need to be folded over to the side to lay flat enough to fit under the plates. 

**Read page 1 for notes regarding i2c/serial communication**

The capacitors C1 & C2 are soldered to the backside/component side of *any* PCB using an encoder. Note that the capacitors may needs to be folder over to lay flat enough and fit under the plates. 

**Neither the capacitors or resistors used are directional, so which way they are placed in the holes makes no difference functionally.**

### Step 4b. Optional Reset switch

Soldering the reset switch is optional, and it's really only used for the initial flashing, as with a working firmware/layout a key sequence can be used to put the controller in flashing mode. If used, the switch is soldered to the backside/component side of each PCB.


