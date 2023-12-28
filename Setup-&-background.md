### Background

Before you get started, you will need to make sure you have the following prerequisites:

* A computer running macOS, Linux, or Windows
* A device running Android 10.0 or newer, or an emulator running Android 10.0 or newer
* The Frida Python package installed on your computer (`pip3 install frida`)
* [Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
* [jadx-gui](https://github.com/skylot/jadx)

### Setting up a Frida server on your Android device

Before you can use Frida to instrument an Android app, you will need to set up a Frida server on your Android device. The Frida server is a small daemon that runs on your device and allows Frida to communicate with it.


#### Get CPU architecture of your device/emulator

`adb shell getprop ro.product.cpu.abilist`

OR

`adb shell getprop ro.product.cup.abi`

Sample output: `arm64-v8a`

#### 

