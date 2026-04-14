## Disk Acquisition (No Forensics Tools)
| Command | Explanation |
| --- | --- |
| `lsblk` OR `sudo fdisk -l` | This is to obtain: <br> /dev/sd**X** or disk drive you want to image <br> And location of external storage disk to output image to |
| `dd if=/dev/sdX of=/<external harddisk path>.<filename>.dd` | **if** is the /dev/sd**X** letter for disk drive you want to image <br> **of** is the external storage disk you want to output image to |

## Triage Acquisition
Work in progress  
https://www.magnetforensics.com/blog/linux-forensics-artifacts-every-investigator-should-know/

## Memory Acquisition
Work in progress