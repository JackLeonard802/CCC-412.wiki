# Deliverables

The goal of this sprint is to expand on my forensic investigation abilities by using hardware extraction techniques to analyze the contents of IoT devices and assess their security. With the help of individuals at the Leahy Center, I will have access to a fully-fledged IoT lab that I can use to analyze the devices that I have on-hand. Additionally, I will have access to the resources and knowledge pool of the IoT department, which will help to quickly further my progress towards my end goal of assessing the risk that these devices pose to users. This portion of the project will mainly focus on data acquisition from IoT using digital techniques and from using physical interfaces on the PCBs on the devices

# Objectives

* Research I2C
* Perform Chip-Off on Amazon Echo
* Evaluate Amazon Smart Plug
* Jailbreak IPad


# I2C

In the IoT lab at the Leahy Center, I was able to disassemble the Amazon Echo device, and access the two PCBs within. The IoT lead, whom I was working with, pointed out that there appeared to be an I2C interface on one of the PCBs. We briefly evaluated this as a testing option, but we concluded that more research needed to be done to attempt using it.

I2C in IoT is a serial communication protocol. It is used for data exchange, and allows individual components within a PCB to communicate. I2C is useful because it allows several devices to be linked to a single bus, thus the number of pins needed for interfacing with devices is reduced. For IoT manufacturers, this simplifies design and decreases costs. I2C is a two-wire interface that transmits data between devices synchronously by using a clock signal and a data signal, meaning that there is no strict baud rate. Each device on the bus has its own address, allowing for isolated communication.

After spending more time in the IoT Lab, we concluded that we did not have the nessecary resources at our disposal to attempt to interface with the Amazon Echo device via I2C, Instead, we opted to use chip-off extraction techniques.

# Chip-Off

As stated previously, I was able to disassemble the Amazon Echo device and access the internal components. However, myself and the IoT lead decided that it was risky to remove the chip of the Echo immediately without practice. We opted instead to use an older Echo device that was in the lab, and would also need chip off extraction. We were able to identify the chip that was used as a System on a Chip (SOC) with a quick Google search, and after manipulating the PCB to ensure that the chip was properly exposed, we attempted an extraction. To do this, we preheated the PBC to a very high temperature to warm the components, then used a heat gun to melt the solder attaching the pins of the SOC to the board. This did not work during the my time in the IoT lab, but fortunately the IoT lead was able to extract the chip at a later date. Unfortunately we were not able to analyze the contents of the device because we did not have the proper tools yet. The IoT Lab at the Leahy Center has an AllSocket eMMC153+eMMC169 Data Recovery tool. This is a modular system that allows the user to insert the SOC into the device, then plug it into the USB port on a computer. From there, the SOC can be imaged and analyzed. Unfortunately, the Leahy Center does not yet have the correct module in their inventory.

![IMG_1717](https://user-images.githubusercontent.com/71239122/232163667-45b476d2-8682-40a6-b36d-fa404bf4999a.jpg)
![IMG_1718](https://user-images.githubusercontent.com/71239122/232163674-e329ebc9-e9cc-4e10-8657-961121485563.jpg)


# Smart Plug

From initial investigations, it appears that the Amazon Smart plug will be a device that can provide a good deal of supplemental information for my research. By reviewing the FCC database, I was able to gain perspective on the internals of the device, and from what I understand it can be used for chip-off extraction. Given the interactions between the Amazon Echo and smart plug I discovered in the fall semester, I am curious as to the nature of the data stored within this device.

# Jailbreaking an IPad

At my disposal, I have an IPad mini. I decided to jailbreak this device, as doing so allows root access to the internal filesystem of the device. I was able to download a third-party application on the device in order to accomplish this, and achieved an unteathered jailbreak, meaning that when the device restarts I lose root access. within the filesystem of the device, I was able to locate the directory where app data is stored. Unfortunately, it will take me a long time to parse through this data, mainly because the directories do not share the same name as their parent apps. However, I may be able to remove applications from the device and purge their data in order to save time in this area.