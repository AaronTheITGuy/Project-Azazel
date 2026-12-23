# Project Azazel  
Project Azazel is the name I've given my personal homelabbing project. Built to address my needs surrounding things such as storage space, media hosting services, and a technical environment to call my own, Project Azazel is meant to do all of that and more, with scalability in mind so that as my needs grow, so too will Azazel. This repository will serve as personal documentation as well as a public resource for those who are interested in homelabbing themselves
  
## Overview  
This project originally began as a way to repurpose parts leftover from upgrading my PC. I wanted to give those parts a second life outside of sitting in a random drawer or a landfill. Now it's become a passion project that includes the following:  
- Network-attached storage  
- Media hosting  
- Remote access and monitoring  
- Subnetting, DNS, and DHCP configurations  
- Power redundancy  
- Data backups and redundancy  
- Network booting for testbenches  
- More to come as my needs grow  
  
## Rack Layout  
From top to bottom, my server includes the following:  
- Gl-iNet Flint 3 router (up high above the rack)  
- 1U PDU  
- 1U 24 port patch panel  
- 1U fanless managed switch (TP-Link SG2428LP)
- 1U UPS (CyberPower CP700PFCRM1U)  
- 2U drawer unit  
- 4U server chassis (Sliger CX-4712)
  
## The Server; Azazel  
### Hardware  
- Intel Core i7 12700KF  
- ASRock B760 Pro RS/D4  
- RTX 3070  
- 48GB DDR4 RAM  
- 7TB of HDD storage, single redundancy (similar to RAID 5), XFS filesystem
- 500GB of NVMe storage for array caching in a mirrored configuration (similar to RAID 1) BTRFS filesystem
- 240GB of mirrored sata SSD storage for the boot drive, ZFS filesystem
- SFP+ NIC for 10Gbps transfer speeds directly connected to my main PC (via M.2 to PCIe riser cable)  
- LSI SAS 9300-8i HBA for reliable high speed reads/writes to and from the array

Disclaimer: The CPU and GPU selected for this build are not the most power-efficient choices for my intended workload. However, these components were repurposed from a previous system upgrade to reduce costs and avoid unnecessary electronic waste. That being said, it also adds plenty of overhead should I decide to explore VMs or LLMs
  
### Software/Services  
- Unraid OS  
- Jellyfin for media hosting  
- Tailscale for remote access  
- iVentoy to host network booting
- Gmail-based server event notifications with archival alert logging
- UPS monitoring so that Azazel will trigger a graceful shutdown in the event of a power outage
- Windows 10 VM with Nero Vide, Shutter Encoder, and MediaInfo for disc authoring and burning (up to 50GB Blu-Ray discs)
- Internal DNS resolution via AdGuard on router
- Handbrake container complete with a profile specialized for disc burning and an automatic video conversion configuration. Version used is “HandBrake-for-Nvidia” for out-of-the-box Nvidia compatibility

### Plugins
- Appdata Backup
- CA Mover Tuning
- Tailscale (redundancy in case the docker container fails in any way)
- Community Applications
- File Activity V2
- GPU Statistics
- Nvidia Driver
- Open Files V2
- Spinup Tracer
- Unassigned Devices
- User Scripts
  
### Data Loss Prevention  
- Previously mentioned redundancy in my array and cache  
- External USB 3.0 SSD (NTFS) to store backups of:  
  - My main PC's boot drive (automatic, monthly)  
  - Unraid's boot volume (automatic, monthly)  
  - Appdata folder on the cache SSD (automatic, monthly)  
  - Recovery database  
  - Data recovery map
- Internal 500GB Sata SSD (BTRFS) to serve as a mirror to the USB backup drive  
- The recovery database is a database built in SQLite that includes information on how to rebuild my data or configurations that either have no decent backup solution or none at all, including:  
  - All media including titles, release years, resolutions, and sub libraries  
  - Drive records including brand names, drive types, models, serial numbers, storage capacities, roles, in-system location, usage status (active or inactive), condition on acquisition, and installation date  
  - ISO file records including the kernel, OS name, version, and a download link
- The data recovery map is a markdown file that outlines in detail the following:  
  - Headers to categorize data recovery paths  
  - Multiple access routes should one of the NICs go down  
  - Steps to take to recover that data once the backup location has been reached
- Set up Robocopy in Task Scheduler on PC to backup smaller folders from the backup SSD to OneDrive on login
- DVD-R with any small files that don't get updated often (license keys, script backups, etc.)
  
## The Network  
Due to the limitation of the main house router being inaccessible to me as far as administrative access goes and physical access is currently unavailable, I've been forced to get a little creative. Thus, my networking situation is as follows:  
- Wireless backhaul from the main router into my subnet router
- 24 port managed switch featuring gigabit speeds and 4 SFP ports  
- Custom CAT6a ethernet cables for all devices in my bedroom, terminated at a patch panel within the rack  
- Internal domain names for my PC and server for reliable server access

I previously had a wired connection from the main router to my personal one, but my family and I have since moved houses. I once again lack an ethernet jack in my bedroom, so wireless is my only option for right now
  
## Living Space Accommodations  
Since my rack will be residing in my bedroom for the foreseeable future, I've taken the following measures to ensure I can still live comfortably  
- Fanless switch  
- Quiet UPS  
- 4U chassis to allow plenty of room for 120mm fans, which are vastly quieter than traditional server fans  
- 3D printed shrouds to cover any lights, such as the light on my PDU power switch for example  
- Disk spindown in Unraid to reduce heat produced by the array  
- CPU undervolt to limit heat output  

## To Conclude...
As of today, this is as far as this project has gone. However, that's not to say I'm finished. Azazel has been specifically designed to grow alongside me, so stay tuned for any and all future upgrades and improvements for Azazel

## Changelog
5/24/2026 - Upgraded from WiFi WAN backhaul to a wired ethernet connection  

5/26/2026 - Added inside/outside pictures of the server, updated array capacity, removed Plex, updated router placement  

5/29/2026 - Added sata mirror for recovery USB SSD, added UPS monitoring, added mention of M.2 to PCIe riser cable for SFP+ NIC  

6/1/2026 - Added images "drive-database.png" and "Drive-groupID-legend.png"  

6/2/2026 - Updated Unraid from 7.2.4 to 7.3.1, upgraded boot drive from USB drive to mirrored sata SSD pool  

6/3/2026 - Specified filesystems, added picture of drive bays  

6/5/2026 - Added "Future Goals And Upcoming Projects.md", moved images to "Images" folder  

6/7/2026 - Added robocopy from Backup SSD to OneDrive

6/7/2026 - Updated images

9/19/2026 - Removed wired backhaul, added DVD backup

9/22/2026 - Updated Network Diagram, added VM info, updated array capacity to 7TB, updated router location, updated drive allocation DB image

9/24/2026 - Added DNS image, specified AdGuard as DNS host

9/26/2026 - Added Shutter Encoder

12/18/2026 - Removed mention of generator post-move, removed handbrake in VM and replaced with dedicated container

12/23/2026 - Added “Plugins” section
