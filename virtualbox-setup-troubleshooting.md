# VirtualBox Setup on Linux Mint: Troubleshooting a Kernel Module Build Failure

## Overview

While setting up my homelab, I ran into an issue installing VirtualBox on Linux Mint. My goal was to use VirtualBox to run Kali Linux as 
my attacker machine and Metasploitable 2 as my target machine so I could practice networking and penetration testing in an isolated
environment.
The VirtualBox installation initially failed because of a kernel module build error. Instead of starting over, I decided to 
troubleshoot the issue and figure out what was causing it. This document goes through the problem I encountered, the steps I took to 
diagnose it, and how I eventually fixed it. 
I also wanted to document this because troubleshooting ended up being a bigger part of setting up the lab than I expected, and it 
gave me some good hand-on experience working with some Linux commands. 

## Environment:
- **Host OS:** Linux Mint 22.3 (Cinnamon)
- **Hardware:** HP Pavilion x360
- **VirtualBox version:** 7.0.16
  ---
  ## Symptom
  After installing VirtualBox using 'apt', the package configuration failed and returned dependency errors:
  '''
  dpkg:dependency problems prevent configuration of virtualbox:
  virtualbox depends on virtualbox-dkms (>=7.0.16-dfsg-2ubuntu1.3) | virtualbox-source (>=7.0.16-dfsg-2ubuntu1.3) | virtualbox- modules;however:
  Package virtualbox-dkms is not configured yet
  ...
  dpkg: error processing package virtualbox (--configure):
  dependency problems - leaving unconfigured

  At first, this showed me that VirtualBox itself was installed, but something was preventing the required kernel modules from being
  properly configured.

  Running:
  'sudo dpkg-reconfigure virtuallbox-dkms'
  returned:
  virtualbox-dkms is broken or not fully installed

  This helped me narrow down the issue to  'virtualbox-dkms', which is responsible for building the kernel modules VirtualBox needs to
  work. Since the module wasn't building correctly. I started checking some of the common causes of DKMS failures. 

  ## Diagnostic Process
  ### 1. Checking Secure Boot
  The first thing I checked was Secure Boot. Secure Boot can prevent third-party kernel modules from loading, so I wanted to make sure
  it wasn't interfering with VirtualBox.
  I checked its status with:
  'mokutil--sb-state'
  Result: 'SecureBoot disabled'
  Since Secure Boot was already disabled, I was able to rule it out and move out to the next possible cause.
  
  ### 2. Checking the Kernel Headers
  Next, I checked whether the correct Linux Kernel headers were installed. DKMS needs the headers that match the currently running 
kernel in order to build the VirtualBox kernel modules.
  First, I checked my current kernel version:
  'uname -r'
  Output:
  '7.0.0-28-generic'
  Then I checked the installed Linux headers:
  'dpkg -l | grep linux-headers'
  The headers for '7.0.0-28-generic' were installed and matched my running kernel. this meant the kernel headers were most likely not
  causing the problem either.

  ### 3. Looking at the DKMS build log
  At this point, the basic error messages weren't giving me enough information to figure out what was actually failing. Instead of
  continuing to guess, I decided to look directly at the DKMS build log.
  I ran:
  'sudo dkms install virtualbox/7.0.16'
  then checked the build log with:
  'sudo cat /var/lib/dkms/virtualbox/7.0.16/build/make.log'
  This gave me a much more detailed error message and helped me find the actual reason the VirtualBox Kernel module wasn't building.
  Error: modpost:module vboxdrv uses symbol kvm_enable_virtualization from namespace module:kvm-amd,kvm-intel, but does not import it.
  Error: mpdpost:module vboxdrv uses symbol kvm_disable_virtualization..
  Error: modpost:module vboxdrv uses symbol cr4_update_irqoff...
  Error:modpost:module vboxdrv uses symbol cr4_read_shadow...
  make[3]:***[.../Module.symvers] Error 1

  ## Root Cause
  After going through the DKMS build log, I found that the problem was related to the kernel version I was running.
  My system was using kernel 7.0.0-28-generic, which was a very recent release. Some changes in this kernel affected symbols that 
  VirtualBox needed for its kenel modules. The version of virtualbox I had installed, 7.0.16, was not fully compatible with these changes.
  The module was able to get through most of the compilation process, but it failed during the final modpost stage.
  This helped me realize that the problem wasn't caused by something I configured incorrectly. It was a compatibility issue between my newer
  Linux kernel and the version of VirtualBox I was using. 

  ## Fix
  Luckily, I still had an older kernel, 6.14.0-37-generic, installed on the system. Instead of modidying VirtualBox's source code, 
  i decided 
  to try running VirtualBox with the older Kernel.
### 1. Booting into the Older Kernel
I restarted the computer and selected advanced options for linux mint from the GRUB menu.
From there, I selected:
6.14.0-37-generic
I did run into another small problem here because my GRUB timeout was set to 0, which meant that the menu wasn't appearing during startup.
I fixed this by editing /etc/default/grub and changing the settings to:
GRUB_TIMEOUT=10
GRUB_TIMEOUT_STYLE=menu
then I updated GRUB:
sudo update-grub
After restarting again, I was able to access the GRUB menu and boot into the older kernel.
### 2. Rebuilding the DKMS Module
Once I was running 6.14.0-37-generic, I tried building the VirtualBoc module again:
sudo dkms install virtualbox/7.0.16
This time the build completed successfully. The VirtualBox modules, including vboxdrv, vboxnetflt, and vboxnetadp, were built and installed without 
the previous error.
This confirmed that the newer kernel was what had been causing the problem.
### 3. Loading the VirtualBox Module
Even though thr module was successfully installed, it still needed to be loaded into the running kernel.
I used:
sudo modprobe vboxdrv
Then I checked that it was actually loaded:
lsmod | grep vbox
I also checked that the VirtualBox device file existed:
ls -l /dev/vboxdrv
After confirming both of these, I launched VirtualBox again and it opened normally without the previous warnings.
### 4. Making the Working Kernel the default
At this point VirtualBox was working, but I didn't want to manually choose the older kernel every time I restarted my computer.
I decided to make 6.14.0-37-generic my default boot option through GRUB.
First, I checked the actual GRUB entries instead of trying to guess their names:
sudo grep 'submenu' /boot/grub/grub.cfg
Then I found the entry for the kernel I wanted:
sudo grep "menuentry' "/boot/grub/grub.cfg
Using those values, I updated GRUB_DEFAULT inside /etc/default/grub to point to the 6.14.0-37-generic kernel.
After making the change, I ran:
sudo update-grub
sudo reboot
Once the computer restarted, i checked the running kernek:
uname -r
it returned:
6.14.0-37 generic
VirtualBox also opened normally, confirming that the system was now automatically booting into the kernel that worked with my VirtualBox 
installation.

## What I learned
The biggest thing I learned from this problem was not to rely on the first error message I see. The original dpkg dependency error made it look 
like I had a package problem, but that wasn't actually the root cause. Looking deeper into the DKMS build log is what eventually showed me
what was really happening.
I also learned that newer ins't always better when it comes to compatibility. A newe Linux kernel can introduce changes that software or 
drivers haven't caught up with yet. Having an older working kernel available gave me another option when the newest one wasn't working with 
VirtualBox.
Most importantly, this gave me practice troubleshooting one possibility at a time. I checked Secure Boot, I checked my kernel headers, I
looked through the DKMS logs, and then tested the older kernel. Going through the problem this way helped me understand what I was doing.
