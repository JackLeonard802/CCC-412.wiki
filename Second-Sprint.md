# Deliverable Statement
The goal of this sprint is to expand on my forensic investigation abilities by using hardware extraction techniques to analyze the contents of IoT devices and assess their security. With the help of individuals at the Leahy Center, I will have access to a fully-fledged IoT lab that I can use to analyze the devices that I have on-hand. Additionally, I will have access to the resources and knowledge pool of the IoT department, which will help to quickly further my progress towards my end goal of assessing the risk that these devices pose to users.

# Objectives

* Meet with the IoT Lead at the Leahy Center
* Analyze Amazon Echo with lab tools
* Assess results of Amazon Echo contents
* Assess traces/impact left on phones from IoT devices

# References

* The IoT Hacker's Handbook: A Practical Guide to Hacking the Internet of Things, by Aditya Gupta
* Practical IoT Hacking, by Fotios Chantzis.
* https://www.youtube.com/watch?v=LSQf3iuluYo&list=PLoFdAHrZtKkhcd9k8ZcR4th8Q8PNOx7iU
  * Hardware Hacking Tutorial: Series by Make Me Hack on YouTube
* https://www.youtube.com/watch?v=qBZ-JSFA314&t=2s
  * Linux Forensics for IoT: Hello World, Joseph Mccormack, Austin Grupposo, OSDFCon 2020: Conference by BasisTech

# Project Board

https://github.com/users/JackLeonard802/projects/5/views/1

# Leahy Center Kickoff Meeting

On Friday, 2/17, I spent over an hour in the IoT lab at the Leahy Center discussing the tools and techniques that are used by the analysts in the lab with the IoT Lead there. He introduced me to tools like DB Browser and DCode. Additionally, we covered the use of hardware hacking techniques by examining a number of different PCBs, including some that are similar to those of devices I have in my possession.

DB Browser is a tool that will certainly come in handy when I start parsing data from the devices that I have in my possession. Essentially, this tool simplifies the process of browsing SQL databases. DCode is another niche tool, but one that will very much come in handy. This tool allows for the conversion of epoch time to other formats. Considering the fact that most IoT devices store time data in this format, I am sure that this tool will become useful for my work.

Another important concept that we discussed was the way in which IoT devices interact with mobile phones. Through the use of a jailbroken/rooted phone, one is able to access the data files for the apps that these devices use, and a great deal of user info can be extracted from these files through the use of tools like FTK Imager. At my disposal, I have an old Motorola Moto X phone running an outdated version of the Android operating system, so one of my future goals is to gain root access to this device and use it for this purpose.

One of the most useful points that was covered during this meeting was the importance of FCC IDs, and the information they can provide. FCC records are public, and thus the identification numbers printed on devices that utilize wireless communication can be looked up, and one can learn a lot about a device from this. This information includes images of both the interior and exterior hardware of the devices, and importantly, the purposes of numbered components on the PCB(s) of the devices. This allows for quick and easy analysis of the device at hand without having to interact with the hardware in any way. Additionally, other online resources can provide information regarding the filesystems of these devices, including information like the number of partitions, the partitioning schemes, and the use of each partition.

# Lab Time 1

This lab time at the Leahy Center was mostly characterized by a demonstration of Chip-Off on an older Amazon echo. Additionally, at this time we examined the internal components of my 3rd Generation Amazon Echo, and prepared for the eventual chip extraction to be carried out at a later date. Unfortunately, I was not able to gather any photos of my work at this time, but I will describe it in as best detail as possible.

We started by looking up the FCC ID of the Amazon Echo Device. This allowed us to examine photos of the devices PCBs in detail before attempting any sort of hardware manipulation. From this investigation, we were also able to determine that the PCB contained diagnostic components in the form of an I2C Bus. one point of interest with this device is the fact that there were 3 separate chips distributed across 2 PCBs.

The next step was to physically examine the Echo. We did this using an number of online guides, and by utilizing a computer repair kit. The device contained 2 PCBs which were connected by a ribbon cable. The first, smaller PCB contained two chips inside of a metal casing, one of which was insulated with thermal paste, both inside and outside of the casing. We assumed that this chip was the main CPU, but this point requires more investigation. The second PCB was larger, almost the width of the device as a whole. This board contained another large chip, as well as a number of much smaller chips, and a ring of LEDs surrounding the outer edge. The backside of this board contained the inputs for the buttons located on the outer casing of the device.

The first, smaller board contained the I2C bus contacts, however we opted to not examine this route of data extraction at this time. Instead, we opted to consider the device for Chip-Off, as all of the chips on the device (save for the much smaller chips on the largest PCB) were the BGA variety, meaning that we would not be able to make contact with the "feet" of the chip to intercept data.

The IoT lead attempted to demonstrate a Chip-Off extraction of the older Amazon Echo, however this turned out unsuccessful. We preheated the PCB to around 245 degrees Celsius, after which the chip was surrounded by flux and heated further to 450 degrees Celsius. When this didn't work, we increased the temperature of the preheat to 300 degrees delicious, to no avail. After these attempts, we agreed that data extraction using I2C may be a more effective method for these devices.
