# Deliverable

Being the final sprint of this milestone, I will be finishing my work with my IoT devices. At this point, my goals have become exceptionally clear, and I have trimmed the fat off of my project. In doing so, I have decided to work solely with Amazon devices for this project. Focusing on these devices alone allows me to focus my results, and obtain more information on the devices during the course of my work. At the end of this sprint, I will have acquired a dataset from my devices, and I will have analyzed it candidly while judging security, data collection/exposure, and user benefit.

# Objectives

* Interface with Amazon Echo
* Interface with Amazon Smart Plug
* Analyze results from hardware hacking
* Obtain data stored by Amazon
* Compile findings

# References

* [SOC Datasheet](https://github.com/JackLeonard802/CCC-412/blob/main/221ball_j95q_50_v01m.pdf )
* [Smart Plug Component Datasheet](https://www.diodes.com/assets/Datasheets/ABS20M.pdf)
* [Another Smart Plug Component Datasheet](https://datasheet.lcsc.com/szlcsc/On-Bright-Elec-OB2222MCPA_C89629.pdf)
* [3rd Gen Echo Dot FCC info](https://fccid.io/2AOAG-3668)
* [Amazon Echo Dot or the Reverberating Secrets of IoT Devices](https://www.ccs.neu.edu/home/noubir/publications-local/GN2021.pdf)

# Interface with Amazon Echo

Interfacing with the Amazon Echo proved to be a much more daunting task than originally expected. The original plan here was to extract the chip from the device, then use an eMMC reader to capture an image of the chip. However, we were unable to obtain the correct eMMC component in time for this project. Instead, we opted to investigate the I2C bus on the device.

## I2C

Using the I2C interface was very hands-on, and allowed me to get in some good practice with soldering. The essential idea behind the task was to solder wires to the pads of the interface on the PCB, then attach those pads to a USB head, then plug the device into a system to try to interface with it via the command line. Here in the picture below, you can see the USB heads that we were working with.

![IMG_1872](https://user-images.githubusercontent.com/71239122/235029256-62dfb757-93f7-4341-9326-245952ea22bb.jpg)

Note the VCC, D+, D-, and GND text on the PCB and their corresponding pins. These pins associate with power, data out, data in, and ground, respectively. I was required to solder the wires attached to the pins to their corresponding I2C pads on the PCB in order to get the USB connection to work. Here is an image of the PCB with two of these wires attached:

![IMG_1873](https://user-images.githubusercontent.com/71239122/235029636-ad546fce-02ef-4234-9d8d-82eab7884de0.jpg)

### Here is a close-up image of the wires attached to their pads:

![IMG_1874](https://user-images.githubusercontent.com/71239122/235029676-b80bf4cf-be9e-4df4-ae75-08b68538e518.jpg)

### Finally, here is the device wired up to the computer:

![IMG_1877](https://user-images.githubusercontent.com/71239122/235029925-bd0c09d3-74a6-45f9-8408-86a806393d09.jpg)

Now, I2C proved to be very finnicky. We tried a number of different methods, however we were entirely unable to get the USB device to be recognized by Windows. This meant that we would also be unable to mount the device as attachable storage in VMWare. All of the tools needed to analyze the device with this method were located on a Kali VM, so we had to scrap the idea (after more than an hour of trying to get it connected). However, the IoT Lead at the Leahy Center realized that there was another method of extraction that we could use in order to have some fruit from our labor.

## Chip-Off

After trying for hours with I2C, we decided that the best course of action would be to extract the SOC from the device. The plan here was to extract the chip from the PCB, then probe the BGA connectors using a nifty tool called the VR table. This would allow us to interface with the chip of the device, as the BGA connectors were all associated with different functions in the chip. Luckily, we were able to find a diagram and associated table of the BGA connectors on the chip before we began extraction. This allowed us to verify that it was actually possible to interface with the chip using this method, and it allowed us to formulate a loose plan regarding the steps we would take once the chip was extracted. The document containing the diagram and table of the chip can be found in my references section.

The extraction of the chip went relatively smoothly. In order to extract the chip, we preheated the PCB by suspending it over a current of hot air (285 degrees Celsius) for about 15 minutes. After it was sufficiently heated, we doused the chip in flux and used a handheld heat gun to blast the chip with even hotter air (425 degrees Celsius). This effectively melted the solder on the chip and allowed us to remove it with tweezers. During the process, we had two worries:

1. A major concern was that the chip would not budge. This worry became valid for a moment, as it took multiple attempts and half an hour of work to extract the chip. During many of the extraction attempts, the chip did not move at all. However, we were eventually able to remove it.
2. The second major concern was dropping the chip. Given the temperature of the chip, if it was dropped immediately after extraction it would re-solder to the PCB, most likely in a location that would render it unusable. Thankfully, this did not happen, and the eventual extraction went smoothly.

I did not attempt the chip extraction given the delicate nature of the techniques needed to be successful. However, below you can see an image of the IoT Lead extracting the chip successfully.

![IMG_1883](https://user-images.githubusercontent.com/71239122/235034922-0a882c70-7696-4da0-a331-0cc88a738416.jpg)

### After the extraction, we used some isopropyl alcohol and a toothbrush to clean the chip of the remaining flux:

![IMG_1888](https://user-images.githubusercontent.com/71239122/235035579-518c247e-47aa-47bd-9483-cf92cf695f73.jpg)


### And here is the chip:

![IMG_1884](https://user-images.githubusercontent.com/71239122/235035307-00778daa-e34d-4091-aaa3-21df7e3ae738.jpg)

After referencing the document containing the functions of the BGA connectors, we created a labeled image of the chip. Here you can see the DAT0 (data), CLK (clock), CMD (command), VCC (I/O power), VCCQ (core power), and VSS (ground) connectors, all of which needed to have contacts attached in order to interface with the chip.

![image (2)](https://user-images.githubusercontent.com/71239122/235025838-a3ac999a-cb59-45cd-a0a6-4c5f219694d5.png)

### After identifying the proper contact points, we mounted the chip to the VR Table to attempt to interface with it

![IMG_1891](https://user-images.githubusercontent.com/71239122/235086587-40a4b2c0-49ba-4835-bc18-297c69c06bb9.jpg)

### Here is a magnified picture of the chip mounted on the VR table

![IMG_1892](https://user-images.githubusercontent.com/71239122/235087015-a9a7f612-7344-4be1-837a-247743aa260b.jpg)

Despite our best efforts, we were unable to extract any useful information from the chip. This is largely due to software errors associated with the Riff device. This is a device that probes the chip, and interprets the data received. Because of time constraints and a lack of other options that could have been viable for extracting data, we decided to abandon this facet of the project. That being said, I still learned quite a bit over the course of this hardware extraction, so I do not feel that my efforts were unrewarded.

# Interface with Amazon Smart Plug

Unfortunately due to time constraints, I was unable to perform any kind of interfacing with the Amazon Smart Plug. However, that did not stop me from making the most progress I could with the device. As it turns out, Amazon smart plugs are incredibly resilient, and they do not like to be opened up. We found this out the hard way in the lab, as it took us multiple sessions to make any significant progress with the device. We even tried tearing it apart with pliers, to no avail. We ended up resorting to taking a soldering iron cutting it open (in a very well ventilated environment), and this worked incredibly well. Here's a picture of the end result:

![IMG_1761](https://user-images.githubusercontent.com/71239122/235038199-306f66fb-c567-4bb8-b2ce-5b23c77c6c17.jpg)

Of the limited investigation that I did surrounding this device, I found that the only potential SOC for the device was located on the wireless antenna. Here's a low-quality image of the chip taken with the aid of a microscope:

![IMG_1879](https://user-images.githubusercontent.com/71239122/235038452-575930c3-4e3f-4e77-b3be-2406c2eff69e.jpg)

Note the rightmost chip with 8 feet. This is a flash chip, and after the unsuccessful interfacing attempts with the Echo Dot, we decided that it would be worth our while to attempt to interface with this chip. The method we used did not require any soldering, and instead we were able to attach wires directly to the feet using miniature clamps. To interface with this setup, we attached the wires to a device called the Affinity Badge. This device allows for a few different interfacing methods, including UART, SPI, I2C, and JTAG. The method we used to attempt this was with SPI. Here are the results:

## We blew it up

![IMG_1900](https://user-images.githubusercontent.com/71239122/235090445-fc1fce4b-0c97-472a-a083-2ec13ec2e54a.jpg)

So that happened. Turns out when you put the smart plug into an outlet when the SOC 8 chip is connected, it fries the Affinity Badge. Note the hole melted into the chip in the image above. Not our brightest move, but definitely a flashy one (literally).

Jokes aside, this caused us to scrap this method of data extraction. As with the chip extraction on the Echo Dot, valuable lessons were learned here. on the plus side, I get to keep it as a Badge of honor (get it?).


# Obtain data stored by Amazon

When requesting my Echo and Alexa data from Amazon, I expected to be met with personal data that had been stored by the company, some of which would be questionable. What I did not expect was the quantity and quality of data that I was presented with. The resulting data came in a ZIP folder that was 250MB in size, and the folder contained over 2600 individual files. Most of these files can be found [here](https://github.com/JackLeonard802/CCC-412/tree/main/Alexa) (note that I have excluded the most personal data such as geolocation, audio files, etc.).

The data that Amazon has collected and stored is borderline disturbing. The files in the folder that I downloaded are mostly CSVs with records containing timestamps dating back to the day that I first plugged in my device 3 years ago. Here are some examples of data that I discovered in these files:

* A record of every device ever associated with my Amazon account
* Every SSID that my Echo Device has been connected to
* Spotify account data
* Email addresses associated with services used by the Echo, but in no way used by my Amazon account
* Every action ever conducted within the Alexa app, down to the most mundane
* Limited details of my mobile device
* Geolocation data in coordinates. The error margin is 300 meters, however every set of coordinates was disturbingly accurate.
* Audio recordings of everything I have ever said to the Echo (over 2500)
* Transcripts of everything said to/by the Echo. Some entries do not contain the activation phrase ("Alexa")
* Self-learning data
* Energy usage of applicable connected devices

Simply put, this is a lot of data that is probably unnecessary for Amazon to store. It frankly feels like a violation that this much data exists within Amazon's databases, and I am hard pressed to come up with any reasoning for why it would be stored (we'll get to that later).

# Analysis results

Through my investigations into Amazon IoT devices, it has felt like shady behavior is around every corner. As I found during my investigation in the fall semester, Amazon devices are incredibly active on the network side of things, with an absurd number of packets being sent over the course of just seconds. Additionally, actions such as packets that should travel over the LAN instead being sent for pit stops in Ashburn, VA (the location of one of Amazon's datacenters) show that this company is going out of its way to collect data from users. This we knew. However, amount of data and the items that are being collected are certainly a cause for concern.

Given that Amazon effectively has documentation on everything I have ever done with my IoT devices, it is a safe assumption that they are collecting and storing this data for other users, as well as other data from other Amazon sources (AWS, Prime Video, Amazon Shopping, etc.). This begs the question: with such massive amounts of data to store, how is it possible for the company to afford to retain it? It cannot be ignored that Amazon is a monstrously wealthy company. At the time of writing (4/28/2023), the company has the 5th largest market cap in the world ($1.126 T). However, the cost of storing this data is guaranteed to cause a significant dent in their profit margins. Knowing the company and the executives who run it, it only makes sense that they would explore every possible outlet to increase their revenue. I believe that Amazon makes a profit from utilizing user data for advertising both internally and by selling it to external advertisers. This should come as no surprise, as a major facet of Amazon's business model is advertising. However, the privacy violations conducted by the company are not the only matter at hand.

Should Amazon become the victim of a serious cyberattack, it is certainly possible that critical user data could be accessed. This of course assumes that the data is unencrypted. However, encrypting and decrypting such large amounts of data is yet another task that requires incredible amounts of resources and money. Additionally, as could be seen by jailbreaking and iPad, it is very likely that some sensitive user data is stored on mobile devices, and if someone's device were to be accessed by a malicious actor it is not unforeseeable that they would attempt to extract information about their target using this method. Yet another potential attack angle that exists due to Amazon's obsession with collecting user data is through the network traffic that is sent/received by their IoT devices. If a malicious actor were to intercept and interpret network communications that contained sensitive user data, they could potentially user the information for nefarious purposes.

All told, the widespread and blanketing collection of user data executed by Amazon's IoT devices puts the personal security of their users on the line, and exposes them to attack angles that the average user would be completely oblivious to. It will very likely take a wakeup call to change the internal operations and data collection policies of Amazon, whether that comes in the form of a cyberattack, legislation, or an internal policy shift. At this point in time, we can only be vocal about our rights to privacy, adjust our habits to ensure that our data is protected, and hope that Amazon is wise enough to keep our best interests in mind.