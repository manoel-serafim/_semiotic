---
description: Performance Optimization With Enhanced RISC – Performance Computing
---

# \_power\_pc

## Why should you learn PowerPC ?

It is fun! Besides that it has a really simple architecture and also an easy to learn ISA/assembly language. It is a good first. Also, because of its power efficiency, reliability, and performance, it is commonly used in applications such as network routers, automotive systems, industrial controllers, and telecommunications equipment.&#x20;

## Registers

The PowerPC® 32-bit architecture has 32 32-bit General Purpose Registers and 32 64-bit Floating Point Registers. There are also special registers for branching, exception handling, and other purposes.

### General Purpose

<table data-header-hidden><thead><tr><th width="113"></th><th width="156"></th><th></th></tr></thead><tbody><tr><td>R0</td><td>General Purpose</td><td>volatile</td></tr><tr><td>R1</td><td>Stack Pointer</td><td>dedicated</td></tr><tr><td>R2</td><td>TOC* pointer</td><td>dedicated</td></tr><tr><td>R3-R4</td><td>Return Values</td><td>volatile</td></tr><tr><td>R5-R10</td><td>Function Parameters</td><td>volatile</td></tr><tr><td>R11-R12</td><td>Function Link</td><td>volatile</td></tr><tr><td>R13</td><td>SysCalls </td><td>reserved</td></tr><tr><td>R14-R31</td><td>General Purpose</td><td>nonvolatile</td></tr></tbody></table>

Volatile registers are like temporary scratchpads for the processor. They're assumed to get wiped out whenever a function is called, so the function doesn't bother saving their contents. On the other hand, nonvolatile and dedicated registers are more permanent. If a function messes with them, it has to make sure to put them back the way they were before the function ends.

### Special Purpose

This are used for branch instructions, compares, and looping. Check them out:

<table data-header-hidden><thead><tr><th></th><th></th><th data-hidden></th></tr></thead><tbody><tr><td>Link Register</td><td>The return Instruction Pointer at the end of a function call</td><td></td></tr><tr><td>Condition Register</td><td>Similar to the CPSR. Indicates Zero, Carry, Negative and Overflow</td><td></td></tr><tr><td>Counter Register </td><td>Loop count decrement and branching.</td><td></td></tr></tbody></table>

## PowerPC Instruction Set

The PowerPC ISA features a range of instructions, including integer arithmetic, floating-point operations, memory access, branching, and logical operations. One notable aspect of PowerPC architecture is its endianess flexibility. Endianness refers to the byte order in which data is stored and retrieved in memory. PowerPC processors can operate in either big-endian or little-endian mode

### Reverse Engineering PowerPC

To learn PowerPC assembly, we'll reverse engineer a binary from a real embedded system. This process will help us identify the most commonly used instructions. Let's start by reverse engineering the firmware from a device that uses this architecture.

### [TL-WDR4900 V1](https://openwrt.org/toh/hwdata/tp-link/tp-link_tl-wdr4900_v1)

<figure><img src="../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

The TP-Link TL-WDR4900 V1 router features the Freescale P1014, a single-core CPU specifically designed for embedded networking applications. Operating within the 533 MHz to 800 MHz performance range, this CPU belongs to the PowerPC architecture family. The Freescale P1014 is built on the package architecture of the PowerPC 8540, known as the MPC8540, produced by NXP/Freescale.

By extracting the firmware from this router, we can analyze the compiled binaries that reside in its filesystem to identify the most frequently used PowerPC instructions. This process will provide some insights into the instruction set and usage patterns in PowerPC-based systems.

<figure><img src="../../.gitbook/assets/tl-wdr4900-v2_serial.jpg" alt=""><figcaption><p>You can see the CPU in this image.</p></figcaption></figure>

#### Router Firmware:

Download the firmware in the TP-Link [site](https://www.tp-link.com/us/support/download/tl-wdr4900/#Firmware) and then unzip it:

<figure><img src="../../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

Then lets extract the firmware:

```shell
binwalk -e wdr4900nv1_tether_en_3_14_7_up_boot\(130424\).bin
```

With the firmware extracted we will be able to shop for one specific binary there:

```bash
cd wdr4900.extracted/squashfs-root/usr/bin/
```

<figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption><p>Here you can see that the signatures are actually from a big endial powerpc executable.</p></figcaption></figure>

I have choosed the HTTPD executable, as it is not stripped. Feel free to choose a different binary if that is what you fancy. To list all the functions within this binary, you can:

```bash
gdb-multiarch -ex 'set architecture powerpc:common' -ex 'info functions' -batch httpd
```



Next to reverse the binary of a specific function to the power pc assembly:

```bash
gdb-multiarch -ex 'set architecture powerpc:common' -ex 'disas httpd' -batch httpd
```

Following you will find the explained output, a tip to understanding what the instructions are doing is to see the register tables to understand for what they are used:

| Address    | Offset | Instruction                           | Explanation                                                                                      |
| ---------- | ------ | ------------------------------------- | ------------------------------------------------------------------------------------------------ |
| 0x1002d928 | <+0>   | stwu r1,-96(r1)                       | Store the updated stack pointer and allocate space on the stack for local variables.             |
| 0x1002d92c | <+4>   | mflr r0                               | Move the link register to r0, saving the return address.                                         |
| 0x1002d930 | <+8>   | stmw r29,84(r1)                       | Store multiple word registers (r29 to r31) into the stack frame.                                 |
| 0x1002d934 | <+12>  | stw r0,100(r1)                        | Store r0 (which contains the return address) on the stack.                                       |
| 0x1002d938 | <+16>  | bl 0x10008bf0 \<httpInit>             | Branch to the function `httpInit`, which initializes the HTTP server.                            |
| 0x1002d93c | <+20>  | cmpwi cr7,r3,0                        | Compare the return value of `httpInit` with 0.                                                   |
| 0x1002d940 | <+24>  | beq cr7,0x1002d958 \<httpd+48>        | Branch to the instruction at offset <+48> if the comparison is equal, indicating an error.       |
| 0x1002d944 | <+28>  | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002d948 | <+32>  | addi r3,r3,-1162                      | Add -1162 to r3, preparing an error message address.                                             |
| 0x1002d94c | <+36>  | bl 0x100d3420 puts@plt                | Branch to the `puts` function to print the error message.                                        |
| 0x1002d950 | <+40>  | li r3,-1                              | Load the immediate value -1 into r3, indicating an error.                                        |
| 0x1002d954 | <+44>  | b 0x1002da80 \<httpd+344>             | Branch to the cleanup and exit code at offset <+344>.                                            |
| 0x1002d958 | <+48>  | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002d95c | <+52>  | lis r4,4110                           | Load the immediate value 4110 into the upper half of r4.                                         |
| 0x1002d960 | <+56>  | addi r4,r4,-1245                      | Add -1245 to r4, preparing the first alias configuration.                                        |
| 0x1002d964 | <+60>  | addi r3,r3,-1145                      | Add -1145 to r3, preparing the first alias configuration.                                        |
| 0x1002d968 | <+64>  | bl 0x1000bf68 \<httpAliasConfAdd>     | Branch to the function `httpAliasConfAdd` to add the first alias configuration.                  |
| 0x1002d96c | <+68>  | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002d970 | <+72>  | lis r4,4110                           | Load the immediate value 4110 into the upper half of r4.                                         |
| 0x1002d974 | <+76>  | addi r4,r4,-1143                      | Add -1143 to r4, preparing the second alias configuration.                                       |
| 0x1002d978 | <+80>  | addi r3,r3,-1146                      | Add -1146 to r3, preparing the second alias configuration.                                       |
| 0x1002d97c | <+84>  | bl 0x1000bf68 \<httpAliasConfAdd>     | Branch to the function `httpAliasConfAdd` to add the second alias configuration.                 |
| 0x1002d980 | <+88>  | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002d984 | <+92>  | lis r4,4110                           | Load the immediate value 4110 into the upper half of r4.                                         |
| 0x1002d988 | <+96>  | addi r4,r4,-1131                      | Add -1131 to r4, preparing the third alias configuration.                                        |
| 0x1002d98c | <+100> | addi r3,r3,-1128                      | Add -1128 to r3, preparing the third alias configuration.                                        |
| 0x1002d990 | <+104> | bl 0x1000bf68 \<httpAliasConfAdd>     | Branch to the function `httpAliasConfAdd` to add the third alias configuration.                  |
| 0x1002d994 | <+108> | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002d998 | <+112> | lis r4,4110                           | Load the immediate value 4110 into the upper half of r4.                                         |
| 0x1002d99c | <+116> | addi r4,r4,-1118                      | Add -1118 to r4, preparing the fourth alias configuration.                                       |
| 0x1002d9a0 | <+120> | addi r3,r3,-1115                      | Add -1115 to r3, preparing the fourth alias configuration.                                       |
| 0x1002d9a4 | <+124> | bl 0x1000bf68 \<httpAliasConfAdd>     | Branch to the function `httpAliasConfAdd` to add the fourth alias configuration.                 |
| 0x1002d9a8 | <+128> | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002d9ac | <+132> | lis r4,4110                           | Load the immediate value 4110 into the upper half of r4.                                         |
| 0x1002d9b0 | <+136> | addi r4,r4,-1105                      | Add -1105 to r4, preparing the fifth alias configuration.                                        |
| 0x1002d9b4 | <+140> | lis r29,4110                          | Load the immediate value 4110 into the upper half of r29.                                        |
| 0x1002d9b8 | <+144> | addi r3,r3,-1102                      | Add -1102 to r3, preparing the fifth alias configuration.                                        |
| 0x1002d9bc | <+148> | bl 0x1000bf68 \<httpAliasConfAdd>     | Branch to the function `httpAliasConfAdd` to add the fifth alias configuration.                  |
| 0x1002d9c0 | <+152> | addi r3,r29,-1090                     | Add -1090 to r3, preparing the sixth alias configuration.                                        |
| 0x1002d9c4 | <+156> | mr r4,r3                              | Move r3 to r4, preparing the sixth alias configuration.                                          |
| 0x1002d9c8 | <+160> | bl 0x1000bf68 \<httpAliasConfAdd>     | Branch to the function `httpAliasConfAdd` to add the sixth alias configuration.                  |
| 0x1002d9cc | <+164> | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002d9d0 | <+168> | lis r4,4110                           | Load the immediate value 4110 into the upper half of r4.                                         |
| 0x1002d9d4 | <+172> | addi r4,r4,-1079                      | Add -1079 to r4, preparing the seventh alias configuration.                                      |
| 0x1002d9d8 | <+176> | addi r3,r3,-1076                      | Add -1076 to r3, preparing the seventh alias configuration.                                      |
| 0x1002d9dc | <+180> | bl 0x1000bf68 \<httpAliasConfAdd>     | Branch to the function `httpAliasConfAdd` to add the seventh alias configuration.                |
| 0x1002d9e0 | <+184> | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002d9e4 | <+188> | addi r3,r3,-1061                      | Add -1061 to r3, preparing the eighth alias configuration.                                       |
| 0x1002d9e8 | <+192> | mr r4,r3                              | Move r3 to r4, preparing the eighth alias configuration.                                         |
| 0x1002d9ec | <+196> | bl 0x1000bf68 \<httpAliasConfAdd>     | Branch to the function `httpAliasConfAdd` to add the eighth alias configuration.                 |
| 0x1002d9f0 | <+200> | lis r31,4110                          | Load the immediate value 4110 into the upper half of r31.                                        |
| 0x1002d9f4 | <+204> | addi r3,r1,8                          | Add 8 to r1, preparing to get the password configuration.                                        |
| 0x1002d9f8 | <+208> | crclr 4\*cr1+eq                       | Clear the condition register bit.                                                                |
| 0x1002d9fc | <+212> | bl 0x1006c51c \<swGetPasswordCfg>     | Branch to the function `swGetPasswordCfg` to get the password configuration.                     |
| 0x1002da00 | <+216> | addi r3,r31,-1053                     | Add -1053 to r31, preparing the password configuration.                                          |
| 0x1002da04 | <+220> | addi r4,r1,40                         | Add 40 to r1, preparing the password configuration.                                              |
| 0x1002da08 | <+224> | addi r5,r1,56                         | Add 56 to r1, preparing the password configuration.                                              |
| 0x1002da0c | <+228> | bl 0x1001c704 \<httpPwdConfAdd>       | Branch to the function `httpPwdConfAdd` to add the password configuration.                       |
| 0x1002da10 | <+232> | lis r30,4110                          | Load the immediate value 4110 into the upper half of r30.                                        |
| 0x1002da14 | <+236> | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002da18 | <+240> | addi r4,r31,-1053                     | Add -1053 to r31, preparing the control configuration.                                           |
| 0x1002da1c | <+244> | addi r5,r30,-14775                    | Add -14775 to r30, preparing the control configuration.                                          |
| 0x1002da20 | <+248> | addi r3,r3,-1047                      | Add -1047 to r3, preparing the control configuration.                                            |
| 0x1002da24 | <+252> | bl 0x10023a04 \<httpCtrlConfAdd>      | Branch to the function `httpCtrlConfAdd` to add the control configuration.                       |
| 0x1002da28 | <+256> | addi r4,r31,-1053                     | Add -1053 to r31, preparing the control configuration.                                           |
| 0x1002da2c | <+260> | addi r5,r30,-14775                    | Add -14775 to r30, preparing the control configuration.                                          |
| 0x1002da30 | <+264> | addi r3,r29,-1090                     | Add -1090 to r29, preparing the control configuration.                                           |
| 0x1002da34 | <+268> | bl 0x10023a04 \<httpCtrlConfAdd>      | Branch to the function `httpCtrlConfAdd` to add the control configuration.                       |
| 0x1002da38 | <+272> | lis r31,4110                          | Load the immediate value 4110 into the upper half of r31.                                        |
| 0x1002da3c | <+276> | lis r5,4096                           | Load the immediate value 4096 into the upper half of r5.                                         |
| 0x1002da40 | <+280> | addi r5,r5,25864                      | Add 25864 to r5, preparing the RPM configuration.                                                |
| 0x1002da44 | <+284> | addi r4,r31,-1041                     | Add -1041 to r31, preparing the RPM configuration.                                               |
| 0x1002da48 | <+288> | li r3,2                               | Load the immediate value 2 into r3, indicating the RPM configuration.                            |
| 0x1002da4c | <+292> | bl 0x10006088 \<httpRpmConfAdd>       | Branch to the function `httpRpmConfAdd` to add the RPM configuration.                            |
| 0x1002da50 | <+296> | lis r4,4110                           | Load the immediate value 4110 into the upper half of r4.                                         |
| 0x1002da54 | <+300> | addi r4,r4,-1036                      | Add -1036 to r4, preparing the filesystem configuration.                                         |
| 0x1002da58 | <+304> | addi r3,r31,-1041                     | Add -1041 to r31, preparing the filesystem configuration.                                        |
| 0x1002da5c | <+308> | bl 0x100063b8 \<httpFsConfAdd>        | Branch to the function `httpFsConfAdd` to add the filesystem configuration.                      |
| 0x1002da60 | <+312> | li r3,1                               | Load the immediate value 1 into r3, indicating the default filesystem.                           |
| 0x1002da64 | <+316> | bl 0x10015ae4 \<httpFileSetDefaultFs> | Branch to the function `httpFileSetDefaultFs` to set the default filesystem.                     |
| 0x1002da68 | <+320> | lis r3,4110                           | Load the immediate value 4110 into the upper half of r3.                                         |
| 0x1002da6c | <+324> | lis r4,4110                           | Load the immediate value 4110 into the upper half of r4.                                         |
| 0x1002da70 | <+328> | addi r4,r4,-1008                      | Add -1008 to r4, preparing the upload configuration.                                             |
| 0x1002da74 | <+332> | addi r3,r3,-1019                      | Add -1019 to r3, preparing the upload configuration.                                             |
| 0x1002da78 | <+336> | bl 0x1002c880 \<httpUploadConfAdd>    | Branch to the function `httpUploadConfAdd` to add the upload configuration.                      |
| 0x1002da7c | <+340> | bl 0x1000bc44 \<httpServerStart>      | Branch to the function `httpServerStart` to start the HTTP server.                               |
| 0x1002da80 | <+344> | addi r11,r1,96                        | Add 96 to r1, preparing for cleanup and return.                                                  |
| 0x1002da84 | <+348> | b 0x100d2898 <\_restgpr\_29\_x>       | Branch to the instruction that restores general-purpose registers and returns from the function. |

By looking at this we can see that The function `httpd` initializes an HTTP server, adding various configurations and finally starting the server. Each branch instruction (`bl`) calls a specific configuration function, such as `httpInit`, `httpAliasConfAdd`, `httpPwdConfAdd`, `httpCtrlConfAdd`, `httpRpmConfAdd`, `httpFsConfAdd`, `httpUploadConfAdd`, and `httpServerStart`. The `cmpwi` and `beq` instructions check for errors during initialization, and if an error is detected, the function prints an error message and exits. The stack is set up and torn down at the beginning and end of the function, respectively.



## Conclusion

Don't worry about the amount of material—we've covered a lot, but it's all manageable. Disassembling and reverse engineering are actually a lot of fun and help you grasp how things really work. PowerPC is almost dead for the main consumer market. However here you can see some applications:

| Link                                                                                                                         | Description                                                                                                 |
| ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [NXP PowerPC Processors](https://www.nxp.com/products/processors-and-microcontrollers/power-architecture:POWER-ARCHITECTURE) | NXP's PowerPC processors and microcontrollers.                                                              |
| [Green Hills Software Integrity-178](https://www.ghs.com/products/safety_critical/integrity_178_tump.html)                   | Green Hills Software's Integrity-178 safety-critical operating system, which supports PowerPC architecture. |

Now that you have this knowledge, and with a little more research, you could create a version of the httpd function with malware inside, check for any malicious actions, or even customize it to do something extra like turning on a LED when it finishes.

You're not just understanding how the device operates—you're gaining the ability to tweak and make it even more interesting!
