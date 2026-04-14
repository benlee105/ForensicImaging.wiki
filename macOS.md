## Triage Acquisition
Consider https://github.com/LETHAL-FORENSICS/macos-collector
  
## Memory Acquisition (No tools)
Work in progress.

## Acquisition (No Forensics Tools)
Launch Terminal in macOS then run the commands below
| Command | Explanation |
| --- | --- |
| `diskutil list` | This is to obtain: <br> /dev/diskX number for disk drive you want to image <br> And location of external storage disk to output image to |
| `dd if=/dev/diskX of=/<external harddisk path>.<filename>.dd` | **if** is the /dev/diskX number for disk drive you want to image <br> **of** is the external storage disk you want to output image to |
  
## Reference
1. https://www.cyberciti.biz/faq/how-to-create-disk-image-on-mac-os-x-with-dd-command/
  
## Acquisition (With Forensics tools)
[Sumuri Recon ITR](https://sumuri.com/software/recon-itr/) or [Cellebrite Digital Collector](https://cellebrite.com/en/digital-collector/).  
  
Follow your tool's instructions.