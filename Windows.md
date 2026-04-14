## Capture Triage (KAPE)
| Screenshot | Description |
| --- | --- |
| Work in progress | TBD |
  

## Disk Encryption Check (Magnet Encrypted Disk Detector)
1. Download [Magnet Encrypted Disk Detector](https://www.magnetforensics.com/resources/encrypted-disk-detector/)
2. Before any memory or disk drive acquisition, run this first.
  

## Capture Memory (Exterro FTK Imager)
| Screenshot | Description |
| --- | --- |
| <img width="95" height="65" alt="image" src="https://github.com/user-attachments/assets/8a2c55fc-3988-429b-b2a4-0d4d7cdd2cd0" /> | After launching Exterro FTK Imager, click the green RAM icon |
| <img width="331" height="240" alt="image" src="https://github.com/user-attachments/assets/fc80cce1-231f-4cdb-bb27-15ec140db727" /> | Fill in Destination path to your external storage <br> Collect pagefile if you require <br> Then click Capture Memory |
  

## Acquisition of Live Machine (Exterro FTK Imager)
| Screenshot | Description |
| --- | --- |
| <img width="200" height="166" alt="image" src="https://github.com/user-attachments/assets/a7daeabe-0701-4946-8b89-33c619310996" /> | Click File > Create Disk Image |
| <img width="250" height="128" alt="image" src="https://github.com/user-attachments/assets/810a7ae5-7a5d-4abd-b8a4-de92401d2bdc" /> | If disk has no Bitlocker/Full Disk Encryption -> **Physical Drive** <br> If disk has Bitlocker/Full Disk Encryption, and you can obtain the decryption key -> **Physical Drive** <br> If disk has Bitlocker/Full Disk Encryption, and you are unsure whether you can obtain the decryption key -> **Logical Drive**
| <img width="383" height="303" alt="image" src="https://github.com/user-attachments/assets/7e5d12c3-d5f2-435e-a991-3b50098f557f" /> | Choose your drive you want to image |
| <img width="428" height="414" alt="image" src="https://github.com/user-attachments/assets/5f16aaad-4c7e-43a0-b6dc-46b0ec27a404" /> | Tick **Verify images after they are created** <br> Tick **Precalculate Progress Statistics** <br> Then click **Add**
| <img width="240" height="169" alt="image" src="https://github.com/user-attachments/assets/060616ec-e335-4f63-962e-5c66f321a8bf" /> | Choose E01 <br> Click Next |
| <img width="172" height="197" alt="image" src="https://github.com/user-attachments/assets/a2566495-03f6-4fd7-9d5c-68a3e2e8f30f" /> | Fill in Evidence Item Information <br> Click Next |
| <img width="427" height="320" alt="image" src="https://github.com/user-attachments/assets/aed12128-9b3c-4590-8ace-bb993ebcce79" /> | Fill in External drive path & E01 file name <br> Adjust Image Fragment Size and Compression as needed <br> Click Finish |
| <img width="412" height="412" alt="image" src="https://github.com/user-attachments/assets/4f5571a3-23d7-470e-87b1-dbe5e7a64c41" /> | Click Start |

  
## Acquisition of Dead Machine (Sumuri Paladin)
| Screenshot | Description |
| --- | --- |
| Work in progress | TBD |