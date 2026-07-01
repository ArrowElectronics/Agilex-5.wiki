**Note : This requires a 2GB micro-SD card**

### Copy the bootable image to the SD card using a Windows host
Download the SD card image [sdcard.img](https://axe5-falcon.s3.us-east-1.amazonaws.com/QPDS26.1_REL_AGILEX5_GSRD_PR/sdcard.img)

Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

Select the ___Image File___. Navigate to _sdcard.img_

Press the ___Write___ button

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/win32diskimager.jpg" hspace="40"/>

### Copy the bootable image to the SD card using a Linux host

Download the SD Card Image.

        $ wget https://axe5-falcon.s3.us-east-1.amazonaws.com/QPDS26.1_REL_AGILEX5_GSRD_PR/sdcard.img

Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

Determine the device associated with the SD card on the host. Run the command below before and after inserting the SD card. The new drive letter will show up as /dev/sdx/ where x represents the actual letter (a,b,c,d etc). Substitute the letter x with the actual letter in the dd commands listed below.

        $ cat /proc/partitions

Use dd utility to write the SD image to the SD card. Substitute the letter x with the actual drive letter discovered above.

        $ sudo dd if=$TOP_FOLDER/sd_card/sdcard.img of=/dev/sdx bs=1M status=progress

Flush the changes to the SD card.

        $ sudo sync
<br><br>

| __Component__ | __Location__ | __MD5SUM__ |
| --- | --- | --- |
| sdcard.img | https://axe5-falcon.s3.us-east-1.amazonaws.com/QPDS26.1_REL_AGILEX5_GSRD_PR/sdcard.img | bc27bfcf5b4d71cb7397eaa2a90af5a5 |

<br><br>

***

__Press the back browser button to return__   

  

