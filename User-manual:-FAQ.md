# Frequently asked questions

### I'm getting an 'EACCESS' error!

Please set the following permissions and run the server using 'sudo'

```sh 
sudo chmod 755 lib/database/mcjs.sqlite
```

### I'm getting a 'PACKAGENAME is not installed' error.

Please install the package with NPM. 
Open a terminal or Command prompt and navigate to the root directory of MediacenterJS and type "npm install PACKAGENAME"

Example error:
	
	> 'Error module 'colors' not found'

Command to solve example error:

   	```sh		
	npm install colors
	```
		
### I'm getting a 'Socket is not open' error on Windows. 

Please place the bin folder inside the MCJS folder. 
You can download the binaries here: https://github.com/jansmolders86/mediacenterjs-windows-binaries/archive/master.zip

###  I have no audio on Ubuntu. 

Ubuntu needs 3rd party audio codecs to play MP3's.

###  I am getting the following error when trying to play a movie: 

     events.js:72
        throw er; // Unhandled 'error' event
              ^
     Error: spawn ENOENT
        at errnoException (child_process.js:980:11)
        at Process.ChildProcess._handle.onexit (child_process.js:771:34)
     Child process exited

On Windows: Did you use the bat file in the root directory to start the server? This will enable FFMPEG which you need to view media.

On Linux based systems: Please make sure FFMPEG is installed correctly.

