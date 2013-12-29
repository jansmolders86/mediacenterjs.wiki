Setup Raspberry Pi
-------------	

These are the commands you need to use to build nodejs and all other dependencies on a clean Raspbian distro (http://www.raspberrypi.org/downloads) and set it up to boot in kiosk mode. 

This is a fairly time consuming task as compiling takes a while on the Raspberry Pi.

__Please note a ready to use distro will be available for download very soon.__

This manual is based on the following sources:

http://blogs.wcode.org/2013/09/howto-boot-your-raspberry-pi-into-a-fullscreen-browser-kiosk/
and
https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager
and
https://trac.ffmpeg.org/wiki/How%20to%20compile%20FFmpeg%20for%20Raspberry%20Pi%20(Raspbian)

__Step1: Install dependencies__

  	`sudo apt-get update
	sudo apt-get dist-upgrade
	sudo apt-get install matchbox chromium x11-xserver-utils ttf-mscorefonts-installer xwit sqlite3 libnss3 git subversion texinfo python g++ make checkinstall
	
	mkdir ~/src && cd $_
	wget -N http://nodejs.org/dist/node-latest.tar.gz
	tar xzvf node-latest.tar.gz && cd node-v* #(remove the "v" in front of the version number in the dialog)
	./configure
	checkinstall 
	
	Choose option: 3 (version)
	
	Change the version to the version without the 'v'. Eg: 0.10.24 NOT v0.10.24`
	
	After NodeJS has been built, (which can take some time) 
	`sudo reboot`

__Step2: Download/install MediacenterJS__

	`cd ~/home/pi
	git clone https://github.com/jansmolders86/mediacenterjs
	cd mediacenterjs
	npm install`

	
__Step3: Automatic resolution detection__
	
First set the framebuffer up by adding this to /boot/config.txt:

	`# 1900x1200 at 32bit depth, DMT mode
	disable_overscan=1
	framebuffer_width=1900
	framebuffer_height=1200
	framebuffer_depth=32
	framebuffer_ignore_alpha=1
	hdmi_pixel_encoding=1
	hdmi_group=2`
	
	
Next, add this to /etc/rc.local; it waits for a monitor to be attached to the HDMI socket, probes it for its preferred mode, sets that preferred mode and finally resets the framebuffer ready for X to takeover:

	`# Wait for the TV-screen to be turned on...
	while ! $( tvservice --dumpedid /tmp/edid | fgrep -qv 'Nothing written!' ); do
	bHadToWaitForScreen=true;
	printf "===> Screen is not connected, off or in an unknown mode, waiting for it to become available...\n"
	sleep 10;
	done;

	printf "===> Screen is on, extracting preferred mode...\n"
	_DEPTH=32;
	eval $( edidparser /tmp/edid | fgrep 'preferred mode' | tail -1 | sed -Ene 's/^.+(DMT|CEA) \(([0-9]+)\) ([0-9]+)x([0-9]+)[pi]? @.+/_GROUP=\1;_MODE=\2;_XRES=\3;_YRES=\4;/p' );
	
	printf "===> Resetting screen to preferred mode: %s-%d (%dx%dx%d)...\n" $_GROUP $_MODE $_XRES $_YRES $_DEPTH
	tvservice --explicit="$_GROUP $_MODE"
	sleep 1;
	
	printf "===> Resetting frame-buffer to %dx%dx%d...\n" $_XRES $_YRES $_DEPTH
	fbset --all --geometry $_XRES $_YRES $_XRES $_YRES $_DEPTH -left 0 -right 0 -upper 0 -lower 0;
	sleep 1;`
	
__Step4: Launching Chromium__

With that all done, the installation needs to be told to start-up X using a tailored xinitrc (kept on the boot-partition so that it can easily be edited on a non-Linux machine) by adding the following to /etc/rc.local:

	`if [ -f /boot/xinitrc ]; then
		ln -fs /boot/xinitrc /home/pi/.xinitrc;
		su - pi -c 'startx' &
	fi`
	
And the xinitrc file looks like this:

	`#!/bin/sh
	while true; do

	# Clean up previously running apps, gracefully at first then harshly
	killall -TERM chromium 2>/dev/null;
	killall -TERM matchbox-window-manager 2>/dev/null;
	sleep 2;
	killall -9 chromium 2>/dev/null;
	killall -9 matchbox-window-manager 2>/dev/null;

	# Clean out existing profile information
	rm -rf /home/pi/.cache;
	rm -rf /home/pi/.config;
	rm -rf /home/pi/.pki;

	# Generate the bare minimum to keep Chromium happy!
	mkdir -p /home/pi/.config/chromium/Default
	sqlite3 /home/pi/.config/chromium/Default/Web\ Data "CREATE TABLE meta(key LONGVARCHAR NOT NULL UNIQUE PRIMARY KEY, value LONGVARCHAR); INSERT INTO meta VALUES('version','46'); CREATE TABLE keywords (foo INTEGER);";

	# Disable DPMS / Screen blanking
	xset -dpms
	xset s off

	# Reset the framebuffer's colour-depth
	fbset -depth $( cat /sys/module/*fb*/parameters/fbdepth );

	# Hide the cursor (move it to the bottom-right, comment out if you want mouse interaction)
	xwit -root -warp $( cat /sys/module/*fb*/parameters/fbwidth ) $( cat /sys/module/*fb*/parameters/fbheight )

	# Start the window manager (remove "-use_cursor no" if you actually want mouse interaction)
	matchbox-window-manager -use_titlebar no -use_cursor no &
	
	# Start the window manager (remove "-use_cursor no" if you actually want mouse interaction)
	matchbox-window-manager -use_titlebar no -use_cursor no &

        # Start MediacenterJS
	~/home/pi/mediacenterjs/node server

	# Start the browser (See http://peter.sh/experiments/chromium-command-line-switches/)
	chromium  --app=http://URL.of.your/choice.html

	done;`
	
__Step5: Install FFMpeg__

Building the crosstool-ng
`./configure --prefix=/opt/cross
make
sudo make install
export PATH=$PATH:/opt/cross/bin

mkdir /home/pi/ctng
cd /home/pi/ctng
ct-ng menuconfig`

The menu should show up and you should set up things as instructed by the following walkthrough (checkboxes are selected using the SPACEBAR key and text fields can be edited pressing the ENTER/RETURN key on your keyboard, once you select it with your cursor keys):

`
* Paths and misc options
(Important) Enable "Try features marked as EXPERIMENTAL"
(Optional) Change "Prefix directory" (for example, you can put "/opt/cross/x-tools/${CT_TARGET}" there)
* Target options
(Important) Change "Target architecture" to "arm"
(Important) Leave "Endianness" set to "Little endian"
(Important) Leave "Bitness" set to "32-bit"
* Toolchain options
(Nothing to do here, the defaults are fine)
* Operating system
(Important) Change "Target OS" to "linux"
* Binary utilities
(Optional) Change "binutils version" to "2.21.1a" or whichever is the latest that isn't marked asexperimental
* C compiler
(Optional) Enable "Show Linaro versions (EXPERIMENTAL)". In the "gcc version" field, choose the "linaro-4.6-2012.04 (EXPERIMENTAL) compiler". You're free to choose a different one but this one works well. We do recommend the Linaro versions over the vanilla ones for the RPi
(Optional) Enable "C++" under the group "*** Additional supported languages: ***" if you need g++ tool also built for your RPi toolchain`

Now, exit the configuration tool, save your changes and run:

`ct-ng build`

This will take some time and when it finishes, you should have an ARM compiler, in the "Prefix directory" that you chose above - "/opt/cross/x-tools/${CT_TARGET}", ready to build anything for your RPi. One final step is to add that directory to your PATH:

`export PATH=$PATH:/opt/cross/x-tools/arm-unknown-linux-gnueabi/bin`

It also might help to export one more important environment variable CCPREFIX:
`export CCPREFIX="/opt/cross/x-tools/arm-unknown-linux-gnueabi/bin/arm-unknown-linux-gnueabi-"`

__Compiling libx264__

`cd /my/path/where/i/keep/my/source/code
git clone git://git.videolan.org/x264
cd x264
./configure --host=arm-unknown-linux-gnueabi --enable-static --cross-prefix=${CCPREFIX} --prefix=/my/path/were/i/keep/built/arm/stuff --extra-cflags='-march=armv6' --extra-ldflags='-march=armv6'
make
make install`

__Install FFMPEG__

`cd /my/path/where/i/keep/my/source/code
git clone git://source.ffmpeg.org/ffmpeg.git
cd ffmpeg
./configure --enable-cross-compile --cross-prefix=${CCPREFIX} --arch=armel --target-os=linux --prefix=/my/path/were/i/keep/built/arm/stuff --enable-gpl --enable-libx264 --enable-nonfree --extra-cflags="-I/my/path/were/i/keep/built/arm/stuff/include" --extra-ldflags="-L/my/path/were/i/keep/built/arm/stuff/lib" --extra-libs=-ldl
make
make install`