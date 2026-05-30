<div allign=center><img width="800" height="590" alt="Untitled - May 30, 2026 at 22 26 08" src="https://github.com/user-attachments/assets/305914a7-1e65-49dc-aa8b-9c49d693255c" /></div>



2SB- Dual Content Hardware Switched USB-C Drive.

1. What is 2SB?
2SB is a custom USB-C Flash Drive, or more commonly called a Pendrive. To the computer, it behaves like a single USB Drive, but the content in it completely changes based on the position of the switch, which is used to change which NAND Flash we're using.
This eliminates the need for partitions, software or menus, nothing like that. Only one storage chip (NAND Flash) is active at a point in time!

2. How does it work? Is it magic?!
No! Surprisingly enough, it's not magic. To understand how it works, let's first understand the components of a Flash Drive (oversimplified);
A port- to connect to a device (USB-C).
USB Controller Chip, which controls the flash chips (Alcor AU6989SN-GT).
NAND Flashes- The little storage chips that actually store the data (Samsung K9G8G08U0M).

So here, what really is happening is that we have two Independent Samsung NAND Flash chips (8 GB each), and both of them share the same data bus (shared connection highway) to the Alcor USB Controller. And there is a switch, a sliding switch, which controls which Chip's "CE Pin" is active; meanwhile, the other one gets pulled to LOW, meaning inactive, so the active chip responds to the commands from the Controller!
So this eliminates software partitions, just simple hardware magic!
Refer to this flowchart for a better understanding!





3. Why did I even think of this and make it?
Honestly, I recently got into the world of Linux distros, and I started carrying 3 USB Drives in my bag at all times of distros, documents, tools, and it got really annoying because I didn't know which was which, and I just wondered if I could get rid of the hassle and have 2 USB drives in the format of one and I could switch between them. I did a bit of research and realised partitions exist; however, for someone who doesn't wanna go through the hassle of that, a physical switch seemed like the best alternative. Then I went to see if I could buy it online, but nothing like that was available, so I built it for myself <3

Components required
I have listed everything in the project; you can find the same in the BOM!
However, about the BOM,
The link for the NAND Flash chips is long because I can't shorten it, and if I change it, the link no longer works. It is also a pack of 5 pieces because it's the only available listing. Sorry for that.

Note: This is just a list of the parts. For the actual links to purchase and more details on the part, please visit the BOM_2SB.csv in the repo :)


No.
Quantity
Description
Part Number
Cost
Total(USD)
1
9
100nF capacitor
0805B104K500NT
0.01
0.09
2
1
1uF capacitor
CGA0402X5R105K100GT
0.01
0.01
3
1
10uF capacitor
CGA0805X5R106K500MT
0.07
0.07
4
2
1N4007 diode
1N4007
0.01
0.02
5
1
GZ1608D601TF ferrite bead
GZ1608D601TF
0.02
0.02
6
1
330Ω resistor
FRC0603J331 TS
0.01
0.01
7
2
10kΩ resistor
RC0603JR-0710KL
0.01
0.02
8
2
5.1kΩ resistor
FRC0402F5101TS
0.01
0.02
9
1
MSK12C02 switch
MSK12C02
0.06
0.06
10
1
AMS1117-3.3 regulator
AMS1117-3.3
0.2
0.2
11
1
AU6989SN-GT USB Controller chip
AU6989SN-GT-GHL 48
13.88
13.88
12
2
K9G8G08U0M NAND Flash Chip
K9G8G08U0M
24.03
24.03
13
1
USB TYPE-C 24P-GTJB 040 Male connector
TYPE-C 24P-GTJB 040
0.136
0.136
14
2
M1.6 X 5mm Phillips Round head Screw
-
0.067
0.134
15
5
FR4-4 Layer PCB (JLCPCB)
-
7.1
7.1
Total
45.8



5. PCB and Schematic
I designed it in EasyEDA, you can find the gerber files in the repo, the schematic is:

And the PCB is a 4-layer PCB with a ground plane as layer 4:

3D Render of the PCB:


