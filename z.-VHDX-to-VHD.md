If for some reason you need to convert from VHDX to VHD:

1. Run powershell with admin rights
2. Convert-VHD -Path "..\in.vhdx" -DestinationPath "..\out.vhd"