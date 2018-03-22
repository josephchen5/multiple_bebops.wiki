使用USB線連接
按4下開關
Connecting the Parrot Bebop Drone to a Router (Multiple Bebop's)
press the on/off button 4 times.
ifconfig
出現 usb0 
adb connect 192.168.43.1:9050
adb shell mount -o remount,rw /
cd ~/Documents/multiple_bebops-master-2
快速設定
修改shortpress_3.sh
執行copy_files.sh
. copy_files.sh

參考 copy_files.sh
adb push shortpress_3.sh /bin/onoffbutton/shortpress_3.sh


adb shell
exit