Work with the Raspbbery Pi camera module:

Connect your camera module and configure in accordance to the instruction provided in the Raspberry Pi Documentation (enable it in ```raspi-config```).

If it's visible as ```/dev/videoN``` (```N``` is some number, usually ```0``` if you do not have UVC devices connected to USB), you are free to go ahead. If this file is not available, then execute:

```plain
$ sudo modprobe bcm2835-v4l2
```

Please note that above will create video file only once. To make it permanent you need to run it at the boot time (e.g. by including this in ```/etc/rc.local```). 

More details on kernel camera module can be found [here](http://www.raspberrypi.org/forums/viewtopic.php?t=62364).

Now you can freely to use Webcam Capture API on your RasPi.


## How To Use with VLC

Depending on what capture driver you want to use, you need to have appropriate software installed on your Pi.

```plain
$ sudo apt-get update
$ sudo apt-get install vlc
$ sudo apt-get install oracle-java7-jdk
```

Use the following artifacts:

* com.github.sarxos:webcam-capture:jar:0.3.10
* org.slf4j:slf4j-api:jar:1.7.2
* com.github.sarxos:webcam-capture-driver-vlcj:jar:0.3.10
* uk.co.caprica:vlcj:jar:2.4.1
* net.java.dev.jna:jna:jar:4.1.0

