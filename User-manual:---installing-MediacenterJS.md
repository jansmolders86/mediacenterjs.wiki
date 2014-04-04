# Installing and setting up MediacenterJS

Setup Windows
-------------

* Install NodeJS (minimal version 0.10.x)
http://nodejs.org/download/

* Download MediacenterJS from this repository and unzip the contents of the zipfile in a directory of your choice.

* Before doing anything else please download the following zip and place the contents (bin folder) in the root dir of mediacenterjs. 

https://github.com/jansmolders86/mediacenterjs-windows-binaries/archive/master.zip

* After you have downloaded MediacenterJS binaries and placed them in the root of the folder, click on the .bat file (mediacenterjs.bat) to start the project. 

If you close this window, MCJS will stop working. You can also see useful information about what the server is doing, including error messages and other useful information.

Setup Ubuntu 13.x/ Mint 15 / Debian Weezy
-------------

please paste the following commands in your terminal:

```sh
# MediacenterJS Dependencies:
sudo add-apt-repository ppa:chris-lea/node.js
sudo apt-get update
sudo apt-get install python-software-properties python g++ make nodejs sqlite3 -y
```

If you do not have a recent version of FFMPEG installed on your system you need to compile a new build:

```sh
# FFMPEG Dependencies
sudo apt-get update
sudo apt-get -y install autoconf automake build-essential git libass-dev libgpac-dev \
 libsdl1.2-dev libtheora-dev libtool libva-dev libvdpau-dev libvorbis-dev libx11-dev \
 libxext-dev libxfixes-dev pkg-config texi2html zlib1g-dev libmp3lame-dev yasm libopus-dev

mkdir ~/ffmpeg_sources
	
# Install xh264
cd ~/ffmpeg_sources
git clone --depth 1 git://git.videolan.org/x264.git
cd x264
./configure --prefix="$HOME/ffmpeg_build" --bindir="$HOME/bin" --enable-static --disable-asm
make
make install
make distclean
	
# Install FFMPEG
cd ~/ffmpeg_sources
git clone --depth 1 git://source.ffmpeg.org/ffmpeg
cd ffmpeg
PKG_CONFIG_PATH="$HOME/ffmpeg_build/lib/pkgconfig"
export PKG_CONFIG_PATH
./configure --prefix="$HOME/ffmpeg_build" \
   --extra-cflags="-I$HOME/ffmpeg_build/include" --extra-ldflags="-L$HOME/ffmpeg_build/lib" \
   --bindir="$HOME/bin" --extra-libs="-ldl" --enable-gpl --enable-libass \
   --enable-libmp3lame --enable-libtheora --enable-libvorbis \
   --enable-libx264 --enable-nonfree --enable-x11grab
make
make install
make distclean
hash -r
. ~/.profile
```

For more information and troubleshooting: https://trac.ffmpeg.org/wiki/UbuntuCompilationGuide

Setup in OSX
--------------------
Use Homebrew to install ffmpeg. Install Homebrew from here (http://brew.sh/)	
```sh
ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"
sudo chown -R $USER:admin /usr/local  (Homebrew can create syslinks)

brew options ffmpeg ( shows additional options)
brew install ffmpeg --with-fdk-aac --with-ffplay --with-freetype --with-frei0r --with-libass 
--with-libvo-aacenc --with-libvorbis --with-libvpx --with-opencore-amr --with-openjpeg
 --with-opus --with-rtmpdump --with-schroedinger --with-speex --with-theora --with-tools
```

Install MediaCenterJs 
-----------------------
If you use a Git clone of MediacenterJS please use:

```sh
sudo apt-get install git # If you do not have git installed yet
git clone https://github.com/jansmolders86/mediacenterjs.git
cd mediacenterjs
npm install
node server
```

If you want to use NPM to install MediacenterJS use:

```sh
npm install mediacenterjs
cd mediacenterjs
node server
```

Use 'sudo node server' if you use a port below 1000


Folder setup
-------------

The program will boot in setup mode, being accessible on localhost:3000 or 'IP of the server':3000.

SETUP FAQ
-------------

* If you get an 'EACCESS' error, please set the following permissions and run the server using 'sudo'

```sh 
sudo chmod 755 lib/database/mcjs.sqlite
```

* if you get an 'PACKAGENAME is not installed' error, please install the package with NPM. Open a terminal or Command prompt and navigate to the root directory of MediacenterJS and type "npm install PACKAGENAME"

	Example:
	
	> 'Error module 'colors' not found'

        Command:

   	```sh		
	npm install colors
	```
		
* if you get an 'Socket is not open' error on Windows, please place the bin folder inside the MCJS folder. You can download the binaries here: https://github.com/jansmolders86/mediacenterjs-windows-binaries/archive/master.zip

* No audio on Ubuntu: Ubuntu needs 3rd party audio codecs to play mp3.


Running MediacenterJS
-------------
After the initial setup has been completed MediacenterJS will be available on the port you have specified and the language you have chosen.
the server.js will make sure you do not have to restart the actual application (index.js) every time the configuration file changes.

Of course, if you change the port, you need to use that port after the initial setup.