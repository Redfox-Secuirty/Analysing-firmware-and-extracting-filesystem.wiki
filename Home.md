Firmware is an embedded piece of software used in hardware devices to control their functionality, typically stored in nonvolatile memory and designed to provide specific instructions to allow for certain tasks to be accomplished by specific hardware devices.

# **Firmware Analysis**

Firmware analysis provides several advantages, including vulnerabilities like sensitive data exposures and preventing device compromise or data tampering. It enhances security by detecting malicious activities and offers insights into firmware operation. Additionally, it enables simulated pen testing without physical devices, facilitating cost-effective security assessments. Overall, firmware analysis plays a vital role in strengthening the security of devices and systems, safeguarding them against potential threats.

## **Steps:**

Extracting and analysing firmware filesystems involves several steps to understand the internal components and functionalities of a device's firmware. Here is a summary of the process:

> * **Firmware Acquisition:** 

o Obtain the firmware image from the device or manufacturer’s website.

o Ensure the firmware is legitimate and untampered.

> * **Firmware Extraction:**
 
o **Identify the File System:** Use tools to determine the type of filesystem used in the firmware (e.g., JFFS2, YAFFS, SquashFS).

o **Extract the Filesystem:** Utilize extraction tools (e.g., binwalk, dd, 7-Zip) to unpack the firmware image and access the file system.

> * **File System Analysis:** 

o **Mount the File System:** Mount the extracted filesystem on a Linux environment for easier exploration.

o **Explore Directory Structure:** Navigate through the directories to understand the layout and contents of the firmware. 

o **Identify Key Files:** Look for important files such as configuration files, executables, scripts, and libraries.

> * **Static Analysis:** 

o **Examine Configuration Files:** Review configuration files for hardcoded credentials, network settings, and other sensitive information.

o **Analyze Executables:** Use reverse engineering tools (e.g., Ghidra, IDA Pro, radare2) to analyze binaries and understand their behaviour.

o **Check for Vulnerabilities:** Look for known vulnerabilities in software components and outdated libraries.

> * **Dynamic Analysis:**

o **Emulate the Firmware:** Use emulation tools (e.g., QEMU) to run the firmware in a controlled environment.

o **Monitor Behavior:** Observe the firmware’s behaviour, network activity, and interactions with other systems.

> * **Report Findings:** 

o **Document Vulnerabilities:** Create detailed reports on any security vulnerabilities or weaknesses discovered.

o **Provide Recommendations:** Suggest mitigation strategies and improvements to enhance the security of the firmware.

By following these steps from Step 1 to Step 4, you can extract and analyse firmware filesystems to detect potential security breaches on devices and bolster their overall security posture.

> * **Step 1: Firmware Acquisition**

For analysis of the firmware, I am using [FW_WRT1900ACSV2_2.0.3.201002_prod ](https://github.com/prokunal/Dumping-Router-Firmware-Image)image.
Clone the repository and extract all files using 7z linux built-in tool.

$ git clone https://github.com/prokunal/Dumping-Router-Firmware-Image

Extracting the firmware image from archive.

`$ 7z x FW_WRT1900ACSV2_2.0.3.201002_prod.zip`

> * **Step 2: Firmware Extraction**

Analysing the firmware using file command.

`$ file FW_WRT1900ACSV2_2.0.3.201002_prod.img`

From the above command, we can find out basic details about the firmware image like legacy mode, firmware architecture, product name, compression type, creation date and entry point.

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/32509f2f-03c4-48ee-ab8e-8d298fe8a56a)

Using strings command to analyse the image.

`$ strings FW_WRT1900ACSV2_2.0.3.201002_prod.img`

From the above command we can analyse the strings to find more details about the firmware.

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/1e6b0f9e-1bb4-40b9-b161-339c8329a356)

Using binwalk tool, we can extract additional data from the firmware image file.

Binwalk is a versatile tool used to identify well-known file signatures within a given file. While its primary function is to analyse file structures, it can also be utilized in areas like Steganography. For this instance, it can uncover hidden files within images.

In context of router analysis, Binwalk proves invaluable for extracting the filesystem, allowing for deeper inspection and potential modification.
$ binwalk -e FW_WRT1900ACSV2_2.0.3.201002_prod.img –run-as=root

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/e968923e-c870-4cbc-b40a-5149eb6b87fc)

From the above command output, it also gives basic information about the firmware, filesystem, like image size, OS, CPU, product name, compression type and the filesystem is JFFS2 in little endian format.

Analysing the extracted file, found two files one is jffs2 filesystem and another one looks like compressed file.

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/f447522d-e1de-46aa-99ee-9040355ba3c2)

Analysing the compressed file 6870 using strings to find more information about this file.

`$ strings 6870`

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/a2ecb2bb-e823-4e76-9dcd-da173e5e0add)

From the above command, it didn’t give much information about the file.

Extracting the content of 6870 file using binwalk.

`$ binwalk -e 6870 –run-as=root`

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/993cf728-16ca-4e15-b5d2-69d190ea48e2)

From the above output, we can assume that this is updated file of the firmware for version 3.10.39.

Analysing the extracted 6870 files, we found that they don’t contain much informational data on it, except 799E38.cpio file which might contain interesting information.

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/dbd20aed-b8cd-4d63-8182-0f39c4f6d85a)

Analysing 799E38.cpio file using strings command.

Cpio stands for "copy in, copy out". It is used for processing archive files such as *.cpio or *.tar and can transfer files in both directions from or into them. Additionally, this command allows accessing archived folders by copying files directly.

`$ strings 799E38.cpio`

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/dc6f937d-228f-40d2-9dc1-1ca9a4c7c0ac)

Analysing 600000.jffs2 file and examining its content.

Using file command to analyse file type.

`$ file 600000.jffs2`

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/35971431-2d60-47f2-afad-0a275b53b848)

From the above output, it shows the filesystem is jffs2 in little endian format.

Journalling Flash File System version 2 or JFFS2 is a log-structured file system for use with flash memory devices.

Mounting the JFFS2 filesystem.

> * Create the block device.

`$ mknod /dev/mtdblock0 b 31 0`

> * Create a directory for the JFFS2 filesystem in /mnt directory.

`$ mkdir /mnt/jffs2_file`

> * Load the required kernel modules, these modules provide the necessary functionality to interact with JFFS2 filesystems and the memory technology devices.

`$ modprobe jffs2`

`$ modprobe mtdram`

`$ modprobe mtdblock`

> * Write the image to /dev/mtdblock0 using dd too.

`$ dd if=600000.jffs2 of=/dev/mtdblock0`

> * Mount the filesystem to /mnt/jffs2_file

`$ mount -f jffs2 /dev/mtdblock0 /mnt/jffs2_file`

> * Jump into the mounted filesystem.

`$ cd /mnt/jfffs2_file`

This command sequence facilitates the extraction and mounting of a JFFS2 filesystem from a router firmware image.

> * It initializes a block device mtdblock for accessing flash memory.

> * Setups a directory to mount the JFFS2 filesystem.

> * Necessary kernel modules (jffs2, mtdram, mtdblock) are loaded to enable interaction with the JFFS2 filesystem.

> * The firmware image is written onto the block size.

> * The JFFS2 filesystem is mounted onto the designated directory.

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/ac4cbd39-9207-4c55-a7f9-27a3312f24e0)

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/a53273c9-50d4-44ae-b5be-b81d8263c264)

> * **Step 3: File System Analysis**

Moving to /mnt/jffs2_file, we can list our mounted file.

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/1f966c6d-0623-473b-b881-8da055d0ea64)

Analysing the bin folder, found out it is using busy box, in this firmware, most of the binary are linked to busy box, looking for other binaries we can assume that it must be using services like sqlite3, smb, http.

**What is busy box? - **

Busy box combines tiny versions of many common UNIX utilities into a single small executable.

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/4713eff0-1d69-4d11-b8ee-94b79db08536)

> * **Step 4: Static Analysis**

Examine etc folder for configuration files.

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/2d27f5f5-5e95-433f-b816-9efe0ce35139)

Analysing the etc folder, we can find many interesting configurations file related to router, analysing the system_defaults file, it contains juicy information and reveals password for http_admin_password and many other.

`$ cat system_defaults | grep password`

![image](https://github.com/Redfox-Secuirty/Analysing-firmware-and-extracting-filesystem/assets/173128884/7a015f75-7237-4fb4-a33f-f031d711184e)

### **TL;DR**

Analyzing firmware and extracting filesystems is a critical process in understanding and securing embedded systems. Through this examination, we've uncovered potential vulnerabilities, identified misconfigurations, and gained insight into the underlying architecture and operations of the device. By systematically dissecting the firmware, we can implement robust security measures, ensure compliance with best practices, and enhance the overall resilience of the system. This comprehensive approach not only fortifies the current security posture but also paves the way for ongoing improvements and proactive threat mitigation in the evolving landscape of cybersecurity.



















