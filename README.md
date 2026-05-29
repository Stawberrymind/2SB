2SB- Dual Content Hardware-Switched USB-C Drive.

What is 2SB?
2SB is a custom USB-C Flash Drive, or more commonly called a Pendrive. To the device, it behaves like a single USB Drive, but the content in it completely changes based on the position of the switch, which is used to change which NAND Flash we're using.
This eliminates the need for partitions, software or menus, nothing like that. Only one storage chip NAND Flash) is active at a point in time!

How does it work? Is it magic?!
No! Surprisingly enough, it's not magic. To understand how it works, let's first understand the components of a Flash Drive;
1. A port to connect to a device
2. USB Controller Chip- Which controls the flash chips
3. NAND Flashes- The little storage chips that actually store the data

So here, what really is happening is that we have two Independent Samsung NAND Flash chips (8 GB each), and both of them share the same data bus (data connection wires) to the Alcor USB Controller. And there is a switch, a sliding switch, which controls which Chip's "CE Pin" is active; meanwhile, the other one gets pulled to LOW, meaning inactive, so the active chip responds to the commands from the Controller!
So this eliminates software partitions, just simple hardware magic!
Refer to this flowchart for better understanding!
<img width="1169" height="313" alt="image" src="https://github.com/user-attachments/assets/574cd910-5998-4bda-b38d-ca1ace639f6f" />
