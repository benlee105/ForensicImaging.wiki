If for some reason you need to convert from VHDX to VHD (e.g. to mount as a drive in Windows)

1. Run powershell with admin rights
2. Convert-VHD -Path "..\in.vhdx" -DestinationPath "..\out.vhd"