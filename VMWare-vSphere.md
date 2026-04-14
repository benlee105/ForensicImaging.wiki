## Suspend from vSphere
1. Use the vSphere Client to connect to an ESXi host or vCenter Server as an administrative user.
2. Select a virtual machine in the inventory.
3. Open the console tab, and take a screenshot.
4. Right-click the virtual machine, and select Power - Suspend.
5. Wait for the Suspend virtual machine task to complete.
6. Collect .vmss, .vmsn and .vmem for memory
7. Collect .vmdk for virtual hard disk

## Suspend from ESXi
1. Log in to the ESXi Shell as root.
2. Obtain a list of all registered and running virtual machines using command `vim-cmd vmsvc/getallvms`
3. Identify the affected VM and note down its ID
4. Suspend the Virtual Machine through CLI using the ID from step 3 with command `vim-cmd vmsvc/power.suspend VMID`

## Export as OVF/OVA
1. Sysadmin may recommend exporting to OVF/OVA format instead.
2. Forensically image the VM's virtual memory first, as they'll need to shutdown the VM.
3. After obtaining the OVF/OVA file, decompress it with `tar -xvf filename.ovf` or unzip with 7Zip

## Reference
1. [Steps from Broadcom on suspending Virtual Machine](https://knowledge.broadcom.com/external/article/326327/suspending-a-virtual-machine-on-esxesxi.html)
2. [VMDK folder location on ESXi](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere-sdks-tools/8-0/virtual-disk-development-kit-programming-guide/virtual-disk-interfaces/vmdk-file-location.html)
3. [Volatility 3 background on .vmss, .vmsn and .vmem](https://github.com/volatilityfoundation/volatility3/issues/815)
4. [Export to OVF/OVA](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/8-0/vsphere-virtual-machine-administration/deploying-ovf-templatesvsphere-vm-admin.html)