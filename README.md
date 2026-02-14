# Technical Process: Installing Computer RAM
## Overview
This file will document the process on safely installing new RAM sticks into a desktop PC's motherboard. The process will require one or more sticks of RAM to be installed, as well as a screwdriver, should one be needed to remove the screws holding the side panel of the desktop tower in place, and lastly some form of anti-static-electricity protection to protect the motherboard or RAM sticks from getting fried by static electricity.
## Into the Process
### Step 0: Make sure you get/have the right RAM.
Before starting, find out what type of RAM your motherboard is compatible with. (DDR3, DDR4, DDR5, etc...)
You can find this out either by looking up the specifications of the motherboard you bought (if you are building from scratch or have a new motherboard) or the motherboard specifications of your PC (if you are using a prebuilt/stock PC) from the vendor. 

If applicable or necessary, make sure you buy RAM of the same size and speed (GB & MHz), it is usually easiest to get the same model of RAM as is already installed, usually from the same vendor. This should only be for if you are expanding your existing RAM capacity or are replacing a faulty RAM stick in a dual-channel set. 
### Step 1: Power off your machine.
Before starting the disassembly process, it is imperative to make sure no power is flowing throuth the components. 
1. Shut down your desktop environment if needed.
2. Turn off the power supply from the switch on the back of the tower.
3. Unplug the power supply AC adapter either from the tower or wall outlet.
### Step 2: Open up the side panel.
For this step, make sure you have whatever tool is required to remove the side panel. (Check your vendor's website for a guide if necessary.)
1. Remove any screws holding the side panel in place with a screwdriver if necessary.
2. Keep track of removed screws and sort them based on origin if necessary.
### Step 3: Installing RAM.
Make sure you are wearing/using anti-static-electricity protection, such as anti-static gloves before interacting with **ANY** motherboard components.
1. If necessary, _carefully_ remove any installed conflicting or defective RAM sticks using the pop-up/locking-tab levers on the end of the RAM slots.
2. Make sure the new RAM stick is properly oriented and line up the first cutout on the edge of the stick with a rigid locking tab until the pins on that side of the stick begin to get seated.
3. Carefully press the rest of the RAM stick into the rest of the slot, straightening it out, until the locking lever moves into the second cutout on the opposite end of the stick, then ensure that the locking lever is *fully* closed against the RAM stick.
4. Inspect the RAM slot to make sure all pins are seated before moving on.
5. Repeat the last three steps for any additional RAM sticks you wish to install.
### Step 4: Close up the PC and Reconnect power.
1. Fit the side panel of your PC back in place and, if applicable, reattach it with the removed screws.
2. Plug back in the AC adapter for the PC and turn back on the power supply at the back. 
### Step 5: Configure BIOS/UEFI settings to use the new RAM.
When upgrading your RAM capacity, some computers will default to their last-used capacity of RAM.

Example: A computer using 4x 8GB DDR4 RAM sticks (total of 32GB) is upgraded to use 2x 32GB DDR4 RAM sticks (total of 64GB) but when booted without reconfiguration only detects the first 32GB of RAM installed.

1. After ensuring that the AC adapter is connected and the power supply is switched on, boot up the computer while either holding down or repeatedly pressing the [Del, f2, f10, f12, Esc] key to enter the BIOS menu on startup.
2. Once you have successfuly entered the BIOS menu, press the f7 key to enter the 'advanced settings'.
3. Find and enter the 'memory settings' (NOTE: this tab may be referred to under a different name depending on your motherboard)
4. If the memory you installed has a clock speed (MHz rating) higher than the currently shown memory clock speed, enable XMP/D.O.C.P. (whichever setting your motherboard supports) or 'manual' if neither option is present, then make sure the clock speed matches the MHz rating on the installed RAM.
5. Once finished, navigate to the 'Exit' tab and select 'Save Changes & Reset' to Reboot the machine with the new RAM settings.