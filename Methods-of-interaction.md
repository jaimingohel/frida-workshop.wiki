Now that the Frida server is set up on your device, you can use Frida to instrument an Android app. 

To interact with android app using Frida, follow these steps:

1. Make sure the Frida server is running on your device
2. Find the package name of the app you want to instrument (e.g. com.example.app)
3. Run the following command to list the processes running on your device: `frida-ps -U`
4. Find the package name of the app you want to instrument in the list of processes.
5. Run the following command to inject Frida into the app's process: 
`frida -U -f com.example.app -l script.js`

In the above example, `com.example.app` is the package name of the app, and `script.js` is the name of the JavaScript script that will be injected into the app's process.

The Frida library should now be injected into the app's process, and you should see a message in the terminal indicating that Frida is running.

## Multiple ways to attach to a running process

### 1. Interactive

1. Run `frida -U -f <Package name>`
2. This creates an interactive shell
3. Write your scripts inside this shell

### 2. Attach script

1. Write the frida script inside the .js file
2. Pass it as an argument using -l option
3. Run `frida -U -f <Package name> -l <agent.js>`
4. The frida script will be executed partially with target application execution

### 3. Python script

- Using Python and JS allows for quick development with a risk-free API. Frida can help you easily catch errors in JS and provide you an exception rather than crashing.

1. Create a python file to spawn the target process
2. Write an agent in JS for the hooking logic
3. Use JS inside your python file to interact with process