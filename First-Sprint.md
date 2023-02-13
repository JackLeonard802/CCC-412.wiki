# Deliverable Statement

The goal of this sprint is to expand on my forensic investigation abilities by using tools and techniques that I did not cover during the fall semester. Using tools like FTK Imager and X-Ways I will be able to examine the storage of IoT devices in greater depth, and help build my imaging skills. I also will be investigating tools like Rekall and Volatility to building memory analysis skills. Finally, I will investigate device logs to view the events that take place and are tracked over the course of a device's use.

# Objectives

* Investigate FTK Imager
* Investigate X-Ways Forensics
* Investigate Volitility
* Investigate Rekall
* Investigate device logs
* Contact the Leahy Center about using the IoT lab

# References

* https://www.volatilityfoundation.org/
* https://www.varonis.com/blog/how-to-use-volatility
* http://www.rekall-forensic.com/
* https://github.com/google/rekall
* https://www.jtag.com/jtag-boundary-scan-firmly-based-on-ieee-standards/
* https://www.xjtag.com/about-jtag/what-is-jtag/
* https://www.binary-intel.com/services/jtag-chip-off-forensics/chip-off_forensics/
* https://www.nist.gov/system/files/documents/2020/08/21/CFTT%20-%20JTAG%20and%20Chip-Off%202019.pdf


# Investigate FTK Imager

FTK Imager is a program that can be used for image creation and analysis. It features a number of capabilities, some of which include:

* Disk Imaging
* Evidence Collection
* File System Analysis
* File Carving
* Hash Verification
* Command-Line Support

While FTK Imager is a relatively simple application to use, it features some limited functionality that may take away from its usefulness in this project.

# Investigate X-Ways Forensics

X-Ways Forensics is a digital forensics suite, and can be used for a number of different forensic tasks. Some of its capabilities include:

* disk imaging
* file recovery
* file analysis
* data carving
* metadata extraction
* registry analysis
* memory analysis
* email analysis

X-Ways forensics can also handle a number of difficult-to-work-with mediums, including:
* encrypted files
* damaged drives
* reformatted drives
* overwritten drives

X-Ways is a much more powerful application than FTK Imager, however it is not as easy to use. That aside, I feel that it would lend itself more to the goals of my project than FTK Imager.

# Investigate Volitility

Volatility is a framework for memory forensics that can be used for memory analysis.
The following factors are involved in memory analysis with Volatility:

* Memory Acquisition: Obtain the target system's memory image. This can be accomplished through a variety of methods, including live acquisition and cold acquisition.
* Image Recognition: Determine the type of memory image being analyzed. Volatility can read and write a variety of image formats, including raw memory dumps, hibernation files, and crash dumps.
* Profile Selection: Select the best profile for the target system. Volatility includes a plethora of profiles for various operating systems and versions, such as Windows, Linux, and Mac OS X.
* Data Extraction: Use Volatility to extract information from the memory image, such as the process list, network connections, loaded modules, and other key data.
* Analysis and Interpretation: Analyze the extracted data to identify any malicious activity or other indicators of compromise, such as malware, rootkits, and other forms of attacker behavior.
* Reporting: Generate a report that documents the results of the memory analysis, including any findings, recommendations, and other key information.


# Investigate Rekall

Rekall is a powerful and adaptable memory forensics framework that offers a wide range of capabilities for analyzing device memory. Rekall's key capabilities include the following:

* Memory Acquisition: Rekall offers tools for capturing memory images of both live and offline systems, including physical memory and swap space.
* Memory Examining: Rekall offers a comprehensive set of memory analysis capabilities, including the ability to examine the process list, network connections, loaded modules, and other critical information about the state of a system.
* Volatility Analysis: Rekall includes plugins that enable analysts to perform volatility analysis, which is a technique for extracting information from memory images in order to identify artifacts of malicious activity such as malware, rootkits, and other forms of attacker behavior.
* Scripting and Automation: Rekall includes a powerful scripting interface that makes it simple to automate complex analysis tasks, such as custom memory analysis plugins, data collection and reporting automation, and more.
* Memory Mapping: Rekall allows you to visualize a system's memory layout, including the virtual address space of processes, the physical memory layout, and other important details about the system's memory.
* Memory Forensics Reports: Rekall can generate detailed memory forensics reports that document the results of a memory analysis, including system state information, volatility analysis results, and other key findings.


# Investigate device logs

Using the techniques from last semester, I analyzed the contents of the Asus router's firmware and search for a location where logs would be stored. Unfortunately, I was unable to find any existing location where they would be located. However, I was able to find a tmp directory. From what I know about linux systems, I can assume that logs would be stored in /tmp/var. In the files found using binwalk, I was able to find a symlink for var linking to /tmp/var, however it was inactive. Since this is an unused firmware image I believe that the directory simply hasn't been created yet.

# Contact the Leahy Center about using the IoT lab

## JTAG

JTAG (Joint Test Action Group) is a standardized interface for testing and debugging digital circuits such as microprocessors, microcontrollers, and system-on-chip (SoC) devices. It allows access to the device's internal memory and peripheral registers, as well as control over the execution of the device's program.

JTAG is commonly used in electronics engineering and computer hardware development to test and debug integrated circuits and devices. It is also used in the forensic examination of electronic devices to extract data and obtain information about the device's internal state.

The JTAG interface is made up of a collection of test points on the device that can be accessed with a JTAG debugger or a JTAG emulator. These test points allow test probes to be inserted and used to control and monitor the device's operations.

##  Chip-off

Chip-off is a physical extraction method that involves removing the chip from the device and connecting it to a special interface.
When the device is not operational, the data is encrypted, or the JTAG interface is not available or functional, chip-off is typically used. Physically removing the chip from the device takes more time and specialized equipment, but it may provide access to more complete or undamaged data.

## Scheduling

I was able to get in contact with the IoT Lead at the Leahy Center about setting up a time to enter the lab and discuss the services that they offer. However, I was unable to set up this time during the duration of this sprint. I am expecting to solidify a time for this during the second sprint.
