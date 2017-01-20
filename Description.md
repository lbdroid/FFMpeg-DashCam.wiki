This software is currently alpha. It is missing several important features.

**Licensing:**

While dashcam itself is not open source software, it does make use of ffmpeg. In order to make this project work on the target hardware, it is necessary to modify ffmpeg. Since ffmpeg is licensed under GPL, those modifications must be provided in source code form, and thus they will be provided as patch file(s) in this repository.

This software is not redistributable. It may be obtained only through this repository. While there are no access controls to prevent you from downloading the software, it is NOT free software, and permission to download the software must be granted prior to downloading it (honor system). To request permission to download this software, you should create a new ISSUE in the issue tracker associated with this repository. No "me too" requests. You want permission, you create your own issue.

**Status:**

Alpha. This software is missing some features that are necessary in order to provide fully autonomous and easily managed experience. There may also be bugs.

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
1) **DONE** alarm/timer based sdcard cleanup. If free space is less than, say 1 GB, delete oldest files first until free space > 1 GB.  
2) **DONE** file management. List of all current video files, check box to protect from auto-cleanup, click to play, long click to delete.  
3) setup UI to list and select/configure all available cameras and audio devices.  
4) Ffmpeg is capable of storing multiple video streams per mkv file, so if you have multiple cameras (say one front and one rear), it can record the streams from both. I suspect that this won't work correctly with my current timestamp hack.  
5) **DONE** fix the timestamp hack.  
6) **PARTIAL** store a GPS track. I haven't decided exactly how I'm going to do this yet, maybe a subtitle track? I'm not sure if I'm going to bother muxing it into the video files as subtitles. The GPS log is just a text file with a lot of NMEA strings in it, if you need a subset of it, you just cut and paste it. Since every file has a time listed, it is trivial to align it with the video later.  
7) reduced mjpeg framerate. This is an interesting one -- it doesn't seem possible to tell the camera to capture at, for example, 3fps... however, since mjpeg is just a sequence of jpeg images, we could achieve a lower framerate by simply deleting frames and adjusting the timestamps and frame durations accordingly. Dropping from 30 to 3 fps will make the video less smooth, but would reduce the storage requirements by 90%. Obviously, the user will have to be able to control this.

**Possible flaws/failures/bugs:**

<del>Previously was having trouble with the recording stopping at about 1.5 hours and the sdcard going into RO mode. Obviously, it was NOT a flaw in this software, since such a flaw could not cause RO mode. Replaced the card (a 16 GB Kingston SDHC) with a 64 GB Sandisk "Endurance" SDXC (they market these as security camera cards, for "10,000 hours" of full HD recording), and I got past the point where it previously failed.</del>

Problem with recording stopping has been conclusively tied to bad sdcard. Nothing to see here.

**OTHER:**

Note that the device specifications indicate a maximum of a 32GB sdcard, because the SDHC specification indicates a maximum capacity of 32 GB. The SDXC specification indicates a mind boggling 2 TB capacity, but also specifies a proprietary filesystem called "exfat" https://en.wikipedia.org/wiki/ExFAT#Restrictive_licensing_and_software_patents

These Chinese are *really* oddballs about following the letter of the law.
On one hand, they completely disregard the licensing on the Linux kernel, and on the other hand, they don't include exfat filesystem support, presumably because doing so would either require them to pay MS, or pirate it. It isn't as if these things don't ship with a heap of pirated software!

In any case, this really doesn't bother me. vfat is adequate for the capacity, which ANYONE can apply to the card in system settings --> storage --> erase card. Personally, I intend to use something that is significantly more robust -- ext4. But for now (testing), I'm using vfat to make sure that there won't be any issues popping up.


My suspicions regarding the choice of filesystem for SDXC, is that MS blackmailed them (SD association) into it. vfat was adequate for the smaller capacities of SD, and marginally for the larger capacities of SDHC, but having a 4 GB file size limit really is inadequate once you're up into the larger capacities of SDXC -- typical HD movie will come in at around 8-10 GB. That means that they *HAD* to change filesystems. While every SANE person on the planet would agree that a FREE filesystem would be ideal for this, MS certainly REFUSED to implement any such filesystem within their bloated hog of a virus they call "windows". Now that was way back in 2009, I doubt that MS has the sway they used to have in this area now, given how they no longer rule the roost (MANY more units of Android ship every year than mswindows), so likely if this were to be done again now, you'd see a better filesystem choice made... BUT, given the 2 TB capacity on SDXC, there doesn't appear to be any immediately pressing need to generate a new spec. Maybe one day they'll come up with a "version 6.0" specification that adds allowance for a free filesystem.