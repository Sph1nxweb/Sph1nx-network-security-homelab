# Sph1nx-network-security-homelab
A self-built, isolated virtual lab I created to get more hands-on experience with networking, cybersecurity, and penetration testing. I wanted to build something outside of my school assignments where I could practice what i'm learning and get more comfortable working with different systems and security tools. 

# Lab environment
Component Details
Host OS - Linux Mint 22.3 (Cinnamon)
Hypervisor - VirtualBox 7.0.16
Attacker VM - Kali Linux 
Target VM - Metasploitable 2
Networking - Isolated Internal Network

Both VMs are connected through an internal virtual network. This allows Kali Linux and Metasploitable 2 to communicate with each other while keeping the lab separated from  my actual home network. I chose this setup so I could safely practice scanning, enumeration, and basic penetration testing without affecting other devices on my network. 

# Project Documentation
- setup/virtualbox-setup-troubleshooting.md
   - Documents an issue I ran into while setting up VirtualBox on Linux Mint. VirtualBox failed because of a Kernel module        problem, so I went through the troubleshooting process, figured out what was causing it, and documented how I fixed it.
- recon-report.md
   - Contains my reconnaissance and enumeration process against the Metasploitable VM, including the tools and commands I         used and what I was able to learn about the target.
- screenshots/
   - Screenshots from different parts of the lab, including the setup, troubleshooting, scanning, and testing process. 

# Skills Practiced
through this homelab, I'm getting hands-on practice with:
- Linux system administration and troubleshooting
- Virtual machines and network isolation
- Network scanning and reconnaissance
- Service and port enumeration
- Basic penetration testing concepts
- Using Kali Linux security tools
- Troubleshooting problems instead of of only following setup instructions
- Documenting my process and findings.

# Status
Active: Is currently being built and documented incrementally. 
