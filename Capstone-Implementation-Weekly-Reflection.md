# Week 02

This week, I focused on research aspects of my first sprint. I began researching how to use tools like FTK Imager and Rekall, but immediately ran into a problem. In order to use these tools with the devices I have, I will need to have some way to interface with them. So, I decided to pivot my research in a new direction. I will be dedicating a portion of this sprint to investigating ways to interface with the devices I have, and a couple of methods I have investigated are JTAG and chip-off. Both of these methods involve interacting with the hardware of the devices, an require tools that I do not have currently at my disposal. For these reasons, I will need the assistance of the Leahy Center IoT lab.

Through my research, as well as work I have done in class, I have gained proficiency in the use of FTK imager to obtain forensic images of storage devices, to a point in which I feel comfortable using it in tandem with binwalk to analyze the contents of the devices I have once I have access to their internal storage. Once I have the ability to access the storage of these devices with the help of the Leahy Center, I will be able to efficiently analyze these devices.

# Week 03

This week, I spent the most time investigating different tools that I could use for memory analysis of the devices I have, and these included the Rekall and Volatility frameworks. Additionally, I began reviewing an image of an Asus router to understand where logs are stored and how its logging system works. Finally, I took steps to schedule a time with the Leahy Center to gain access to their IoT lab and understand the work that they do and the tools that they use.

Most of the time I spent working on this project this week involved investigating the Volatility and Rekall frameworks. Based on what i've found, these frameworks will become useful for analyzing the memory of the devices I investigate, and both offer a number of tools that can enhance my ability to understand the results which I acquire. However, I believe that in the coming weeks the majority of my time will be spent acquiring the images needed to use these tools effectively. This is why I hope to become involved with the IoT division of the Leahy Center as soon as possible. Despite the fact that I have not yet put the knowledge I have acquired to practical use, I believe that I have become much more prepared for the coming weeks, and I will be able to quickly acquire the technical abilities needed to analyze the devices I have at hand.

# Week 04

This week, I finalized my progress in this sprint. This involved scheduling a time to meet with the IoT Lead at the Leahy Center, Investigating FTK Imager, investigating X-Ways forensics, and investigating device logs with an image I had on hand. I found that X-Ways forensics may lend itself more to this project than FTK Imager. This is because that despite it is more complicated to use, it offers a great deal of features that are not present in FTK Imager.

During my investigation into device logging, I found that the image I had on hand was not useful enough to provide any meaningful insight into the types of logs IoT devices may keep. This is because the image I had was an unused firmware image, and did not contain a location for logs to be stored as none had yet been generated. I will attempt to gather logs from another device during my next sprint for the same purpose.

I have not yet solidified a meeting time with the IoT lab at the Leahy Center. However, I have gotten into contact with the IoT Lead, and will most likely schedule a time to meet in this coming week. From there, I will almost certainly have access to the tools and techniques from the lab at my disposal for this project.

# Week 05

This week was very productive, and served as an appropriate kickoff for the second sprint. The majority of what I accomplished this week took place in the IoT lab at the Leahy Center. On Friday, 2/17, I spent over an hour in the lab discussing the tools and techniques that are used by the analysts in the lab. The IoT Lead introduced me to tools like DB Browser and DCode. Additionally, we covered the use of hardware hacking techniques by examining a number of different PCBs, including some that are similar to those of devices I have in my possession.

Another important concept that we discussed was the way in which IoT devices interact with mobile phones. Through the use of a jailbroken/rooted phone, one is able to access the data files for the apps that these devices use, and a great deal of user info can be extracted from these files through the use of tools like FTK imager. This coming week I will be spending more time in the lab and if all goes to plan I will be learning the specifics of hardware hacking and learning the practical applications of UART, JTAG, and Chip-off.

# Week 06

Since I was unable to schedule a time to work in the IoT Lab this week, I mainly focused on reviewing the materials that were provided to me by the IoT lead at the Leahy Center. These mainly included books and Youtube videos directed at the subject of the practical applications of hardware hacking. One of the links I was given was to a video series which can be found here: https://www.youtube.com/watch?v=LSQf3iuluYo&list=PLoFdAHrZtKkhcd9k8ZcR4th8Q8PNOx7iU. This is essentially a step-by-step tutorial for hardware hacking, and contains a wealth of information that I can use for this project. Additionally, I was given a link to a conference that the Leahy Center conducted that discusses IoT security, and that can be found here: https://www.youtube.com/watch?v=qBZ-JSFA314.

I was also given recommemndations for two books. I have briefly reviewed these, and they seem to be filled with information that will help me to answer any questions I have or resolve any issues that come up during my investigation. The books are as follows:

* The IoT Hacker's Handbook: A Practical Guide to Hacking the Internet of Things, by Aditya Gupta
* Practical IoT Hacking, by  Fotios Chantzis.

Although I was unable to spend time in the IoT lab at the Leahy Center this week, I believe that it was still productive due to the time I was given to review the resources that we provided to me.

# Week 07

This week was far less productive than I would have liked it to be. Due to scheduling conflicts, I was unable to spend any time in the Leahy Center IoT Lab. However, I was able to schedule a time this coming week to spend time there. This lab session will mainly be a hands-on hardware hacking tutorial, courtesy of the IoT lead. We will likely be using one of the devices that is at the Leahy Center already, and we will be covering UART, JTAG, and Chip-Off techniques to cover all bases and extract as much data as possible. I have finished reviewing the materials that were provided to me by the IoT Lead, and thus I have a solid foundation of knowledge for the coming sessions.

# Week 09

This week, I spent time investigating the I2C interface that can be found on PCBs. This is the interface that is used for testing on the Amazon Echo, and likely other Amazon products as well. If I can utilize this interface in my investigation, I may be able to save the time and effort it takes to utilize chip-off. Additionally, I started investigating the feasibility of using an Amazon Smart Plug in my project, and so far things seem to be looking up. If I can link the usage data between the Amazon Echo and Amazon Smart Plug, I will be able to gather some interesting data.

# Week 10

This week, I spent time jailbreaking an iPad and learning where the application data of the device is stored. I used a website called Phoenixpwn to obtain the jailbreak, then sideloaded it to the iPad. I was able to quickly download a feature to the iPad after this which enabled me to browse the entire filesystem of the device. After poking around, I found that the application data is stored in the location /var/mobile/Containers/Data/Application. However, it appears that the names of the apps are encoded, so it is taking a long time to find the applications I need to investigate. If I can get time in the IoT lab again this week, i should be able to ask the IoT Lead about this and see if he can offer any insight.

# Week 11

This week, I spent a lot of time in the IoT lab at the Leahy Center working on interfacing with the Amazon devices I have at my disposal. During this, I spent a lot of time learning how to solder, learning about the different techniques used for interfacing with a device, and most importantly working to extract the internal components from the IoT devices I have. The majority of the latter event was spent trying to (literally) break into the Amazon Smart Plug. The outer casing on this device proved to be the most resilient piece of plastic I have ever put my hands on, and before this week ends I will need to resort to using a hacksaw to gain access to the internals of the device. The chip-off process for the Amazon Echo is going well, and the IoT team at the Leahy Center has proved that the task is possible by extracting the chip from a previous model. Given the similarities between the PCBs in the Echo devices, I suspect that the extraction will go smoothly with the help of the IoT lead.

# Week 12

This week has been extremely productive so far. With the help of the IoT Lead at the Leahy Center (and a soldering iron), I was able to open up the Amazon Smart Plug and examine the internals. From what I can tell, the SOC of the device lies of the wireless antenna, which is most interesting. Additionally, I was able to download and examine the app data of the Amazon App with my jailbroken iPad, which showed some interesting results. Finally, I was able to access my stored account data by requesting it from Amazon. I compiled the current state of my findings into a poster to be displayed at the capstone conference this Saturday. The next steps for this project are to create a chip analysis diagram of one or multiple devices, perform chip-off on the Amazon echo, and finally compile and analyze my findings.