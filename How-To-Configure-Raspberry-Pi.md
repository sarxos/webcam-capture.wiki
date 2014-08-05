Depending on what capture driver you want to use, you need to have appropriate software installed on your Pi.

```plain
sudo apt-get update
sudo apt-get install vlc
sudo apt-get install oracle-java7-jdk
```

still... error...

```plain
pi@raspberrypi ~ $ ls -la
total 2932
drwxr-xr-x 4 pi   pi      4096 May 25 18:43 .
drwxr-xr-x 3 root root    4096 May 25 16:35 ..
-rw------- 1 pi   pi       214 May 25 18:43 .bash_history
-rw-r--r-- 1 pi   pi       220 May 25 16:35 .bash_logout
-rw-r--r-- 1 pi   pi      3243 May 25 16:35 .bashrc
-rw-r--r-- 1 pi   pi       675 May 25 16:35 .profile
drwxr-xr-x 2 pi   pi      4096 May 25 17:47 Desktop
-rw-r--r-- 1 pi   pi      5781 Feb  3 05:07 ocr_pi.png
drwxrwxr-x 2 pi   pi      4096 Mar 10 10:20 python_games
-rw-rw-r-- 1 pi   pi   2955576 May 25 18:31 webcam-capture-example-onejar-0.3.10-SNAPSHOT.jar
pi@raspberrypi ~ $ java -jar webcam-capture-example-onejar-0.3.10-SNAPSHOT.jar GetBitmapFromCamera
Exception in thread "main" java.lang.UnsatisfiedLinkError: JNA native support (com/sun/jna/linux-arm/libjnidispatch.so) not found in resource path (webcam-capture-example-onejar-0.3.10-SNAPSHOT.jar)
	at com.sun.jna.Native.loadNativeLibraryFromJar(Native.java:763)
	at com.sun.jna.Native.loadNativeLibrary(Native.java:737)
	at com.sun.jna.Native.<clinit>(Native.java:129)
	at com.sun.jna.NativeLibrary.<clinit>(NativeLibrary.java:79)
	at uk.co.caprica.vlcj.discovery.NativeDiscovery.discover(NativeDiscovery.java:116)
	at com.github.sarxos.webcam.ds.vlcj.VlcjDriver.initialize(VlcjDriver.java:89)
	at com.github.sarxos.webcam.ds.vlcj.VlcjDriver.initialize(VlcjDriver.java:78)
	at com.github.sarxos.webcam.ds.vlcj.VlcjDriver.<init>(VlcjDriver.java:71)
	at com.github.sarxos.webcam.ds.vlcj.VlcjDriver.<init>(VlcjDriver.java:66)
	at GetBitmapFromCamera.main(GetBitmapFromCamera.java:13)
```