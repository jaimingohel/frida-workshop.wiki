## Background

Before you get started, you will need to make sure you have the following prerequisites:

* A computer running macOS, Linux, or Windows
* A device running Android 10.0 or newer, or an emulator running Android 10.0 or newer
* The Frida Python package installed on your computer (`pip3 install frida`)
* [Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
* [jadx-gui](https://github.com/skylot/jadx)

## Setting up a Frida server on your Android device

Now, you will need to set up a Frida server on your Android device. The Frida server is a small daemon that runs on your device and allows Frida to communicate with it.


### Get CPU architecture of your device/emulator

`adb shell getprop ro.product.cpu.abilist`

OR

`adb shell getprop ro.product.cup.abi`

Sample output: `arm64-v8a`

### Frida Setup

First off, download the latest `frida-server` for Android from our [releases
page](https://github.com/frida/frida/releases) and uncompress it.

```bash
unxz frida-server.xz
```

Now, let's get it running on your device:

```bash
$ adb root # might be required
$ adb push frida-server /data/local/tmp/
$ adb shell "chmod 755 /data/local/tmp/frida-server"
$ adb shell "/data/local/tmp/frida-server &"
```

Some apps might be able to detect the frida-server location. Renaming the
frida-server binary to a random name, or moving it to another location
such as /dev may do the trick.

For the last step, make sure you start frida-server as root, i.e. if you are
doing this on a rooted device, you might need to *su* and run it from that
shell.

### A quick smoke-test
Now, on your desktop it’s time to make sure the basics are working. Run:

```bash
$ frida-ps -U
```

This should give you a process list along the lines of:

```bash
  PID  Name
-----  -------------------------------------------------------------
 9877  Google Play Store                                             
10092  Phone                                                         
 4591  abb                                                           
 1842  adbd                                                          
 8972  android.ext.services                                          
 1511  android.hardware.atrace@1.0-service                          
 8718  android.hardware.audio.service                               
 1741  android.hardware.authsecret@1.0-service                      
 1742  android.hardware.bluetooth@1.1-service.sim 
```

Great, we’re good to go then!

Source: https://frida.re/docs/android/
