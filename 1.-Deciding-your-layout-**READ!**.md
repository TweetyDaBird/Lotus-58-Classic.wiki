## Deciding your layout and optional extra's

To make building the **Lotus58 Glow** a smooth and enjoyable experience, there are a few things you need to decide on before starting the actual build. 

**Some of these choices determine where optional components need to be placed, so its far easier to make these decisions before you start soldering components.**

This is an excellent time to clearly mark which side of each PCB is your backside/component side and which hand each PCB is to avoid confusion when building.

Once marked, close the appropriate jumper for left/right side on each PCB. 

## Optional rotary encoders
**The keyboard supports two rotary encoders, _but only one for each hand_**. 

These can be placed on either the upper corner location, sharing placement with the optional OLED screen, or the thumb-key location, effectively removing one normal key switch from that hand. 

**When using the thumb-key location, the hot-swap socket for this location is blocking the solder points for the encoder, and should not be soldered.**

_Note that placing an encoder in both location simply makes them work as a single encoder with the exact same function, as they are in fact tied to the same pins on the controller._

## Optional OLED screens
**The keyboard supports one OLED screen per hand**, and using an OLED screen together with a encoder on the same hand means the encoder is placed on the thumb-key position, effectively removing one key switch for that hand.

To enable the OLED screens, four solder jumpers needs to be closed on the **front side of the PCB** where the switches will be placed. 

**Note that soldering these jumpers on the wrong side or on both sides of the PCB can potentially damage your controller and/or OLED screen.**

## i2c and/or Serial communication?

The v1.11 PCB supports both serial and i2c communication between the two hands, which are selected by closing one set of jumpers on each hand. 

**Closing both the serial and the two i2c jumpers at the same time, may result in damage to your PCB and controller!**

To use serial for communication between the two hands, close the jumpers marked ‘serial’ on both PCB’s. 

To use i2c for communication between the two hands, close the jumpers marked ‘i2c’ on both PCB’s. 

**Note that when using two OLED screens, you CANNOT use i2c for communication between the two hands, as this will result in an address conflict between the two screen controllers.**

## Optional RGB per key lighting and under glow

**The RGB LED's for the per key lighting form one single string, meaning that for them to function, all RGB LED's have to be soldered.** 
The under-glow RGB LED's are at the end of the chain, and if omitted, the per key lighting works as normal without them. (The reverse however does NOT work, so if you want to use under-glow only, you have to do some creative bridging.)

Once fully soldered, you can enable/disable the different RGB LED's in software as part of the RGB controls. 