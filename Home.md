Welcome to the microkernel2018 wiki!

# Goal

The goal of this project is to implement a microkernel. This means that the majority of the operating system would be running as userspace processes which operate by passing messages through the kernel. We would like to have an init system, a filesystem and a shell to test things out in the OS.

# Languages

We will develop it for ARM and x64 as a multiboot elf. Using GNU assembly and C. Make as the build tool. All the code will be under the MIT free software license.

# Recommended Reading

* [osdev wiki](https://wiki.osdev.org/Expanded_Main_Page)
* **Book** Operating Systems: Design and Implementation - Textbook by Albert S. Woodhull and Andrew S. Tanenbaum
* [xv6 book](https://pdos.csail.mit.edu/6.828/2017/xv6/book-rev10.pdf)
* [ciro's paging tutorial](http://www.cirosantilli.com/x86-paging/)

# Documentation

## Grub and UEFI

* [GRUB Multiboot specification](https://www.gnu.org/software/grub/manual/multiboot/multiboot.html)
* http://www.uefi.org/specifications

## intel assembly

* https://software.intel.com/en-us/articles/intel-sdm
* https://developer.amd.com/resources/developer-guides-manuals/ AMD64 Architecture

## arm assembly

* http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0489i/Cihedhif.html
* http://bob.cs.sonoma.edu/IntroCompOrg-RPi/chp-intro.html
