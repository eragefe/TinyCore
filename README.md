1. Copy or download the extension files
Copy both files to:

 /mnt/mmcblk0p2/tce/optional/
gmrender-resurrect.tcz
gmrender-resurrect.tcz.dep

3. Download the extension and all dependencies

 tce-load -w /mnt/mmcblk0p2/tce/optional/gmrender-resurrect.tcz

5. Install the extension

 tce-load -i /mnt/mmcblk0p2/tce/optional/gmrender-resurrect.tcz

7. Enable automatic loading at boot
Add this line to

/mnt/mmcblk0p2/tce/onboot.lst:
 gmrender-resurrect.tcz

9. Configure automatic startup
Make sure /opt/bootlocal.sh starts the renderer after the system has initialized:

 /usr/local/bin/gmediarender -f "GDis DAC" --gstout-audiosink=alsasink --gstout-audiodevice=hw:0,0
