---
cover: ../.gitbook/assets/kernel.jpg
coverY: 90.74133333333333
---

# KVM

## [Kernel](https://en.wikipedia.org/wiki/Kernel_\(operating_system\))-based [Virtual Machine](https://en.wikipedia.org/wiki/Virtual_machine)

KVM is a Linux kernel module. In the KVM architecture, each guest (virtual machine) is implemented as a process which has its own defined address space. Each VM has private, virtualized hardware, including network cards, storage, and memory. KVM turns the Linux machine into a bare-metal hypervisor. This means that the hardware is managed directly by the hypervisor and the guest operating system. By having KVM on your Linux PC, you are essentially enabling your system to act as a hypervisor, capable of creating and managing virtual machines. KVM works by leveraging hardware virtualization extensions like Intel VT-x or AMD-V. KVM arbitrates access to the CPU and memory.

In short, KVM enhances virtualization speed via host-passthrough. This means that even with a computer having 8GB of RAM and a 4 cored CPU at 2.40GHz, you will be able to run a router and a Windows machine without any considerable lag.

