**LAB 1: RAID Calculations**
1. Largest capacity hard drive I found: 22TB for $499
2. Largest capacity SSD I found: 96TB for $3,799
3. Difference between two 4TB hard drives: $60, likely because of the extra 2000 RPM
4. Feature 1: HD has 256MB cache, SSD has 4GB low power cache. Feature 2: HD has SATA 6.0Gb/s interface, SSD has SATA III interface
5. SAN is a network storage solution that is wireless, while NAS is a solution that uses ethernet cables.


**LAB 2: Disk Management**      
This lab had us checking the disks and partitions on the VM. In part one, we used the windows disk management application to see how the disks were partitioned, how the memory was split up amongst them, and what the purpose of each disk was. In part two, we opened diskpart through command prompt to check more in depth information about the disk partitions and how to examine disks much closer. There were a lot of useful commands, including: *list disk* and *list volume* which list the disks and volumes they're split into, *select disk (insert number)* and *detail disk*, which when used together allow you to see accute information about an individual disk, if it is a boot disk, and so on, and *select volume (insert number)* and *filesystems*, which similarly present in depth information on a selected volume. In the final part, we went back to basic command prompt and used the *chkdsk* command, which I'm actually already familiar with after a hard drive failure I suffered a while back. It displays information on the disk and scans the disk for errors and problems in three stages. Overall this lab was pretty simple, and I learned a lot of very useful commands I'll need to keep in my back pocket going forward.
1. File system: The data structure inside a given disk or group of disks that determines where memory is stored.
2. Physical disk: Refers to the physical storage unit in the computer where long term memory is stored.
3. Volume: A storage area or section within a disk group or partition that is labeled and organized with certain items.
4. Partition: Specifically refers to divvying up resources to give to certain parts of the computer. In this case, refers to splitting memory amongst several disks.