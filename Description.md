This software is currently VERY-alpha. It is missing many important features.

**Licensing:**

While dashcam itself is not open source software, it does make use of ffmpeg. In order to make this project work on the target hardware, it is necessary to modify ffmpeg. Since ffmpeg is licensed under GPL, those modifications must be provided in source code form, and thus they will be provided as patch file(s) in this repository.

This software is not redistributable. It may be obtained only through this repository. While there are no access controls to prevent you from downloading the software, it is NOT free software, and permission to download the software must be granted prior to downloading it (honor system). To request permission to download this software, you should create a new ISSUE in the issue tracker associated with this repository. No "me too" requests. You want permission, you create your own issue.

**Status:**

Alpha. This software is missing many features that are necessary in order to provide fully autonomous and easily managed experience. There also are bugs.

**Description:**

This software is intended to be an autonomous DashCam recording service for Android CAR RADIOS. I currently own a Jo*ing U_L_1_2_8_N_2 car radio. Please excuse the formatting of that string, I'd prefer the manufacturer not find this software, since I believe that the unit has been intentionally crippled to prevent software like this from working. The manufacturer of that device claims that the only dashcam that is compatible, is the one that they sell, which records video onto its own sdcard with a non-standard filesystem and data structure, thus making it incredibly inconvenient, and unreliable, and completely defeats the purpose of attaching a dashcam to the unit.

Luckily, the unit ships with the Linux UVCVIDEO driver, which is the driver supporting the vast majority of USB video cameras. The /dev/video* devices created are also set universally accessible (which is terrible security, but at least means that we don't need to jump through any major hoops to access the camera)

HOWEVER, somewhere along the line, things break down in a very debilitating manner.

This is the camera I'm working with (well actually, I have a slightly older version of it with 720p);
https://www.amazon.com/ELP-fisheye-Raspberry-microphone-security/dp/B01E8OWZM4/

On my laptop, "ffmpeg ... -c:v copy ... outputfile.mkv" works flawlessly. On the car radio, the timestamps go absolutely berserk, resulting in a flood of "non-monotonous DTS in the output stream" errors, and completely wrecked timestamps and unplayable files. Well, nearly unplayable, since mplayer is kind-of able to deal with them, but not well. While ffmpeg has a bunch of different parameters that promise to do things like ignoring the timestamps, copying the timestamps without modification, regenerate the timestamps... none of them actually have any impact on the problem. And the issue? GPL violating closed source BROKEN fork of the Linux kernel. Shame on most of Chinese manufacturers for doing this. I HATE YOU.

But the good news is that this isn't the end of the world. If ffmpeg can *detect* messed up timestamps, then it surely can be ALTERED to fix them, which is what I'm doing with my aforementioned source modified version of ffmpeg. Basically, when it comes time to write the packet (frame), ignore whatever timestamp the packet comes with, and write a new one. Currently, I just have it set up to take *previous* timestamp + frame duration and use that for the current frame's timestamp, however this is slightly inaccurate. Basically, the frame duration is rounded to the nearest whole number, which is causing it to lose a tiny bit of time between every subsequent frame and will result in a slow time skew. I will be improving the accuracy so that it no longer has time skew, but as a first step, at least the videos are playable and *look* perfectly normal.

So right now what this program does, is it starts up an instance of ffmpeg, and begins capturing from a UVCVIDEO camera, by default, at /dev/video5. These videos are named according to the current time, and are clock time segmented into 1-minute per video, single stream, mkv files, containing the UNMODIFIED Motion JPEG frames as provided by the camera. There is ABSOLUTELY NO transcoding being performed, so CPU utilization is extremely low. In other words, a good start.

**TO DO List:**

(not in order of priority)  
1) **DONE, untested** alarm/timer based sdcard cleanup. If free space is less than, say 1 GB, delete oldest files first until free space > 1 GB.  
2) **PARTIAL, check box to protect** file management. List of all current video files, each selectable and clickable. If clicked, launch intent to play it back. If selected (including multi-select), buttons to DELETE or PROTECT (from automatic cleanup).  
3) setup UI to list and select/configure all available cameras and audio devices.  
4) Ffmpeg is capable of storing multiple video streams per mkv file, so if you have multiple cameras (say one front and one rear), it can record the streams from both. I suspect that this won't work correctly with my current timestamp hack.  
5) **DONE, semi-tested (laptop)** fix the timestamp hack.  
6) store a GPS track. I haven't decided exactly how I'm going to do this yet, maybe a subtitle track?  
7) reduced mjpeg framerate. This is an interesting one -- it doesn't seem possible to tell the camera to capture at, for example, 3fps... however, since mjpeg is just a sequence of jpeg images, we could achieve a lower framerate by simply deleting frames and adjusting the timestamps and frame durations accordingly. Dropping from 30 to 3 fps will make the video less smooth, but would reduce the storage requirements by 90%. Obviously, the user will have to be able to control this.

**Possible flaws/failures/bugs:**

I've observed at after roughly 1.5 hours, I get some write errors to the sdcard, and the kernel responds by remounting the sdcard as READ ONLY. I have to track down why this is happening. One interesting observation is that it is at the point where the sdcard is filled to 50%. The card is 16 GB. It is also very consistent. So I'm thinking possibilities; (a) bad sdcard, (b) that horrid vfat filesystem, (c) our friend, the broken GPL violating kernel, (d) aliens.

Update on the problem of quitting after 1.5 hours... Today, I managed to fill the card all the way. Mainly, this is because I didn't wipe it before starting out, so it was already half filled. Obviously, since I don't have the free space management alarms in place yet, ffmpeg died at that point. Wiped the card and restarted recording, and it it went for only a very short time and quit -- same error writing to the sdcard. Remounted it, and its working again as expected. A funny thing about flash memory is that they try to wear level it, which means reorganizing where things are written to it. So because this time it struck right near the beginning after giving it a write pattern likely to impact the wear leveling, I'm leaning towards "defective card". Note that not all sdcards have wear leveling built in -- it isn't actually part of their spec. This particular card was a Kingston, which is a sort-of ok brand for flash memory, which will be the type to include wear leveling. However, I have previously had problems with this particular SKU (got a bunch of them all at once -- probably was a bad batch). I'll pick up a new card and see how that goes.

SD cards are funny animals. There are actually two chips in each one of them, and they are layered. The flash memory consumes basically the full space within the chip, and over part of it, there is an ARM core. Yeah, there is a bloody ARM core in an SDCARD!!!

I ordered some Sandisk "High Endurance" 64 GB SDXC cards. After running the numbers, these should be good for about 20 years worth of dashcamming (based on video rates and how much we drive).