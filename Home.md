# <img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamBlack.png" width="40"/>&nbsp;&nbsp;YuCam

## Guide
This document gives all details about YuCam House Surveillance System and DIY guide. All you need is a Raspberry Pi, SDCard and Pi compatible camera to make it work.

### What is YuCam
YuCam is a Raspberry Pi based House Surveillance System. Web front end for configure management and 24x7 monitoring, OpenCV + Python driven back end for variety video related functions and special effects. One matter thing about YuCam is that all video data belong to you, not any IT giants. 
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamStarter.png"/>

YuCam is designed for modern easy daily use without any coding experience, not a concept proving demo for geeks. All the DIY process only need to focus on DIYer's personal desire to meet their own indoor or outdoor requirements. Have fun and make your house safer, You Can!
It is great to have your support of the development of YuCam: making a small donation.  <form action="https://www.paypal.com/cgi-bin/webscr" method="post" target="_top">
<input type="hidden" name="cmd" value="_s-xclick" />
<input type="hidden" name="hosted_button_id" value="88X4QR7KEL5RS" />
<input type="image" src="https://www.paypalobjects.com/en_AU/i/btn/btn_donateCC_LG.gif" border="0" name="submit" title="PayPal - The safer, easier way to pay online!" alt="Donate with PayPal button" />
<img alt="" border="0" src="https://www.paypal.com/en_AU/i/scr/pixel.gif" width="1" height="1" />
</form>


### Getting Started
Before you start the DIY process, there are some basic information here:
- Currently YuCam only provide three tested Raspberry Pi model(Pi ZeroW, Pi 3 and Pi 4) sdcard images to download, becaused these three models are most popular ones with WIFI and bluetooth support;
- Size of the SD card will mostly decide storage period and classic 10 or higher speed SD card promise a better performance;
- Motion detection based recording mechanism meets a much smaller storage space requirement but monitoring a busy area will make it a live recording and consume the storage fast.
- Visiting YuCam System from Internet need a public IP and a port mapping to allow incoming HTTP request on port 8000. Different home routers have different settings for that;

#### Hardware List
Hardware            | Details
------------------- | ----------------------------
Raspberry Pi Zero W | Low performance with motion pictures recording with video playback support. Small but get job done.
Raspberry Pi 3 | High performance with motion videos recording and playback. Could Support more than one camera.
Raspberry Pi 4 | Best Pi you can find for now. 
Power Adapter | A 5 Volt, 2.6 Amp power adapter is required to keep Raspberry Pi + Camera running stably. Most mobile USB chargers are not recommended as they are normally lower than 2 Amp output.
SD card | 32GB as an example: 5 days storage period for facing a not busy street.
Pi Camera | There are two versions to choose, version 1 is a little bit cheaper. Or you can find any other Pi compatible cameras.
Web Camera | Not all the USB Web Cameras have been tested for compatible reason, but Logitech normally is acceptable.
Project Box | For outdoor application, a sealed well project box should be employed to make sure the hardware inside safe from any environment hassle.
Monitor | Any tablet, mobile, smart TV with a relative modern web browser(Chrome, FireFox, Safari) can be used as a 24x7 monitor with YuCam.    


#### DIY with Fun
The fun of DIY should come with a smooth process without too much uncommon knowledge involved. YuCam is trying to make that happen.

Basically, DIYer only need to know following things:
- how to connect cameras to a Raspberry Pi;
- how to write a image file to a SD card;
- how to edit text file on a SD card (for setting WIFI);
- how to find out Raspberry Pi IP address on your local network; 

## Main Features List
YuCam is not just a motion detection based camera management system. There are many wonderful functions and special effects can be applied to make your surveillance routine fun and protect your and others privacy.

### Live Stream
24x7 surveillance is a basic function available as long as your local network is in a healthy state. More than one device with web browser can get video streaming simultaneously, make every family member happy.  

### History Footage
All the motion triggered recording, manual recording and time lapse recording can be listed as daily based history list and filtered by different type. You can find the event you care quickly in this sort-by-time Youtube like list. 

### Motion Detection
Motion detection can be restricted in one or more rectangle areas on the screen, and you decide to turn on or off the sound alert when there is a situation detected in a area. Remember, focus on a smaller area will largely reduced storage space as less movement will be focus and captured by the system. For example, your front door or garage entrance. Only caring about your interested areas is a good habit. 

### Filter Effects
Currently, there are three filters available in YuCam system. You need to use them wisely to avoid performance issues. You know what, you can even apply more than one filter at the same time.

Filter      | Effect            | Description
----------- | ----------------- | ---------------------------------
Blur   | Make the whole screen or indicated areas blur | You don't want to make whole screen blur if you are using Pi Zero W. It hurts performance.
Black & White | Make the whole screen or indicated area lose colors | You can enjoy the black and white old school images when you apply this filter.
Mosaic | Minecraft world | For any reason you want to make the whole screen or special areas become Minecraft world, this is the filter you need. Careful: it is a performance killer.

### Gadget Support
Gadget allow user to customize content to show on the screen, static content or dynamic content. YuCam supports three gadgets for now.

Gadget | Content            | Description
------ | ------------------ | -----------------------------------
Timestamp | Date and time string | Show a date and time string on the screen is always a good practice in surveillance domain.
Text | Customized text string | Show a colorful string on your camera image as a reminder or to do info.
Picture | Image file | Put a image as a decoration to your camera image, and you can make it transparent. You can upload images into YuCam Media Library.

### Time Lapse
Time lapse give you the ability to record the world in a jumping mode. You can set a jumping period with second unit to record some scenes with slow processing program such as building a house. Only one image frame will be recorded per jumping period.

### Web-based UI
YuCam comes with Web-based UI. This makes sure any device can play with YuCam easily. Chrome, Fireforx and Safari have been tested to support YuCam Web UI. Do not matter you are working with PC, SmartTV, Mobile or Tablet, as long as you can find a web browser on it.  

### Camera Support
Raspberry Pi compatible cameras are working well with YuCam. Logitech web cam are normally acceptable as well. You can connect more than one camera to one Raspberry Pi with YuCam, as long as the performance is not sacrificed.

### Footage Recording
In terms of different Pi you are using, there are two kind of footage recording mode. One is picture based and another is video based. You should always choose picture mode for Pi Zero W.

Recording Mode | Explanation
-------------- | -----------
Picture | Only three frames per second will be recorded. enough to observation and surveillance scenario but some quick activity might not be recorded.
Video | Recording 10 to 20 frames per second depends on Pi 3/4 hardware performance.

- For Raspberry Pi Zero W, picture mode is the default choice as the performance is limited by the CPU and memory.
- For Raspberry Pi 3/4, video mode is default setting and you can switch to picture mode if you want to save storage space.

Although you can manually change the default setting for recording mode. but you should aware the consequence.

### Bluetooth Low Energy Device Detection
This feature is still under further design and development. At this moment, YuCam just list all Bluetooth Low Energy devices around it. Only Bluetooth 4.0+ Low Energy devices will be recognized.

## ScreenShots
1. Main UI with menu.
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamMainMenu.png"/>

2. Main UI with settings panel.
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamSettings-Main.png"/>

3. Main UI with filters panel.
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamFilters-Main.png"/>

4. Main UI with motion panel.
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamMotion-Main.png"/>

5. Main UI with histories panel.
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamHistories-Main.png"/>

6. Main UI with time lapse panel.
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamTimeLapse-Main.png"/>

7. Main UI with gadgets panel.
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamGadgets-Main.png"/>

8. Main UI with bluetooth panel. (Not available in the first version yet)

9. Main UI with media library panel.
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamMediaLibrary-Main.png"/>

## Installation
Time to show your nimble fingers. Just following the steps below and you will be fine.

### preparation Check List: 
1. One Raspberry Pi Zero W or Raspberry Pi 3/4 in your hand;
2. One classic 10 or faster micro SD card, at least 512 MB;
3. One Raspberry Pi power adapter which can guarantee 5 volt and at least 2.2 amp;
4. One Raspberry Pi Camera with ribbon cable or any compatible USB web cam;
5. One project box with wall mounting attachments (optional).
6. Desire of making yourself a surveillance camera system (Important).

### Installation Steps 
1. Download correct YuCam image for your Raspberry Pi: [Zero W](https://github.com/yu-iotlab/YuCam/releases/download/0.8.1/sdcard_Buildroot201911_Rpi0w_FAST_YuCam20200321_0.8.1.img.7z) , [Pi 3](https://github.com/yu-iotlab/YuCam/releases/download/0.8.1/sdcard_Buildroot201911_Rpi3_FAST_YuCam20200321_0.8.1.img.7z) , [Pi 4](https://github.com/yu-iotlab/YuCam/releases/download/0.8.1/sdcard_Buildroot201911_Rpi4_FAST_YuCam20200321_0.8.1.img.7z);
2. Burning downloaded image to your SD card. Depend on your Operating System, there are different ways to make it.

Operating System | How to burning the image
---------------- | ------------------------
Windows | One article to teach from Raspberry Pi: [Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)
Linux | One article to teach from Raspberry Pi: [Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)
Mac OS | One article to teach from Raspberry Pi: [Mac OS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)

There are lots of tutorial to lead you and this is another one from [SparkFun](https://learn.sparkfun.com/tutorials/sd-cards-and-writing-images/all)

3. Config wifi on your burned SD card: you need to put your SD card into SD card reader on your computer and edit content of wpa_supplicant.conf file. 

#### Editing Before:
```
country=AU
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
	ssid="YourSSID"
	psk="YourPassword"
}
```
#### Editing After:
```
country=AU
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
	ssid="RealWifiSSID"
	psk="WifiPassword"
}
```
> *make sure you have the correct wifi SSID and password if you are not using Raspberry Pi 3/4 with a ethernet cable.

4. Connect all the hardware together and insert your SD card into the Raspberry Pi.
You would achieve something like this:
 ![Raspberry Pi Zero W](...)
or this:
 ![Raspberry Pi 3](...)

5. Time to power up your Raspberry Pi and wait for a while. You may need to wait for 10 minites or longer if you are using a big capacity SD card like 32 GB. As the YuCam system will try to extend the SD Card at the first booting and unfortunately it is a slow process.

6. You can see the light on if your camera has one on it, which means the camera start working. What you need to do is finding out the IP of your Raspberry Pi. There are many free tools can help you to do this:

Tool                | How to do it
--------------------| ------------  
Advanced IP Scanner | Download it from the [official web site](http://www.advanced-ip-scanner.com/) and install it. By running it, this scanner will list all your network devices with IP info.
Angry IP Scanner | Download it from the [web site](https://angryip.org/) and install it. You will get all your network devices ip addresses.

7. Open a web browser(Chrome, Firefox or Safari) on your computer, input the IP address, port (e.g. 192.168.0.11:8000) and hit enter. Tada, you can see the main UI of YuCam now. Congratulations!

## Configuration
All the default configurations in YuCam are ready after the first booting. And you always can change settings to make your YuCam suit you better. 

### General Setting
1. Camera Selection: Yes, you can have more than one camera connected to your Raspberry Pi as long as the performance can be accepted by yourself. After you choose the camera here, the live video stream will be switched to the camera and all the settings will aim the selected camera.
2. Resolutions: You camera may support a long list of different resolutions. But YuCam restrict to three most common ones: 640x480 and 1280x720. 640x480 is the default one and 1280x720 can work well with Pi Zero W and Pi 3. About 1920x1080, it is in experiment and not published at the moment.
3. Flip: If you want to upside down you video content or flip horizontal, here is your dream comes true.
4. TimeZone: You should select correct timezone for yourself here if you want to show a local time in your live video images or footages.
5. Change admin password: There is only one user called admin (case-sensitive)available in the system, and default password is as same as the username. You should change the password after your first booting.
6. Reboot: If you want to manually upgrade the system or change WIFI setting with wpa_supplicant.conf or anything wen to west, you can reboot your Pi with this button at anytime. System will start running after the reboot automatically.

### Filter Setting
There are three filters available in YuCam: Blur, Black and White, and Mosaic. You need to activate every filter separately to make them work and beware that Pi Zero W has no enough CPU strength to play with Blur and Mosaic filters.
In two ways to apply a filter:

Working Mode | Description
------------ | -----------
Whole Image  | It is default setting, the whole video image area will be applied with filter effect.
Filter Areas | You can create one or more rectangle areas for a filter to make sure the filter effect will only be available in those areas.

There is a radius parameter you can set for affecting the filter result. 

### Motion Setting
Motion detection is a popular tech to help reduce useless footage recording in surveillance domain. Recording action will only happen when there are some detectable movements happen in the zone. YuCam reckon it is a have-to ability to supply considering we don't want to have an expensive stack storage for our house surveillance.
Just like filter function, you can active or deactivate motion detection function and you can take the whole screen to perform motion detection or create areas to monitor the movements. In practical, having your own interested motion zone is a good idea, especially your camera is facing a busy street. Focus your motion detection area on your front door will largely reduce storage space and ignore meaningless movements out of the area.
1. Detection Scale: Set to zero will deactivate motion detection. 6% is a properly value to track small stuff on the screen. You can make a big number to track big movement only. For example, 50% will only be triggered as the movement object occupied 50% of video image.
2. Recording Mode: For the sake of performance, you can choose recording mode: Picture or Footage. Picture mode is a better choice for Pi Zero W as the hardware is restricted. Footage mode is the default choice for Pi 3.
3. Show Motion: This setting will turn on/off the motion detecting rectangle in your live video stream and footage.
4. Movement Alert: When you open a browser to do a 24x7 monitoring, any movement detected will trigger a sound alert. But be careful, it could be annoying.

### History Setting
In history panel, you can manage all the recording footages in storage period. All different recording footages types in YuCam are in the table below.

Recording Type       | Description
-------------------- | -----------
Time Lapse Recording | There is only one time lapse recording all the time and it always shows up on the top of histories list.
Manual Recording | When you click recording button manually during the live video stream process, YuCam will record and generate footages for you.
Motion Recording | All the motion detected movements are recorded as footage in the YuCam system.
Motion Alert Area Recording | If you mark a motion area for sounding alert, system will mark those footages as a special type, make sure they are more easier to be located as they could be important event related, such as intruders.

1. Trigger Type: Filter the histories list to show indicated recording type only.
2. History Date: Histories list only show today's footage by default, you can choose yesterday or before as long as it is in your recording period.
3. Period: Storage period is decided by the capacity of your SD card and busy rate your camera facing.
4. Reserved: To make sure the system can run smoothly, reserved space is needed and footage recording will be stopped if the available space on your SD card is lower than this setting.
5. Free Disk Space: You will have an idea about the free space on the sdcard of you Pi. You should shorten you Storage Period if you feel the free disk space is not enough to support it.
6. Clean Histories: will keep only the last 24 hours recording on your sdcard and remove all old recordings which include Motion Triggered, Manually Triggered and Time Lapse.

> *All the footage downloading function is triggered by video playing action. Download button will be available when user click a video footage to play.

#### Live and History control buttons

-Live (red title) 
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamVideo-LiveButtons.png"/>

-History (blue title)
<img alt="YuCam" title="YuCam" src="https://github.com/yu-iotlab/YuCam/blob/master/images/YuCamVideo-HistoriesButtons.png"/>

### Time Lapse Setting
Time lapse is a fun function to allow YuCam user to record a brief vidoe history with the camera. By indicating a recording gap, YuCam system will record video images between those gaps in storage period. User can set FPS to generate and download the time lapse footage.  
1. User can activate or deactivate this function.
2. Gap: 60 seconds is a default setting, which means recording one image every minute. User can change it bigger or smaller but please aware the capacity of the SD card.
3. FPS: All images recorded by time lapse function can be put together and generate a video footage. FPS will be the footage FPS.
4. Restart TimeLapse: Want to restart time lapse from now on, you can do it from here. 

### Gadget Setting
Gadget give users ability to custom the video images: live and footage.

Gadget Type | Description
----------- | -----------
Timestamp   | User can show a timestamp anywhere in the video images. Font size, color and background color can be defined by user.
Text        | User can treat the video images as a white board, leave text messages on it and recorded in footages.
Picture     | Want to put your cute baby picture on one corner of the video images? YuCam can help you out. Transparent effect is available.  

1. Of course you can activate or deactivate gadgets you created.
2. Every gadget can have a unique name for better management.
3. User can decide the size, color and transparent effects for gadgets.

### Media Library Setting
User can upload pictures to YuCam system, then create picture gadget with those pictures. Media Library is design to fulfil this purpose. You can upload pictures and manage pictures in this panel. 

### Advanced Setting
...

## Upgrade
...

## Troubleshooting
...

## Get in Touch
Please feel free to contact us [yu.iotlab@gmail.com]([yu.iotlab@gmail.com) or follow us on [Facebook](https://www.facebook.com/YuIoTLAB/),[Twitter](https://twitter.com/YuLAB70894523).

