# Steps of instrumentation with frida
- Enumerate loaded classes with frida
- List methods and properties of a class
- Hook the target function
- Dumping function parameters
- Modifying the function behaviour
- Playing around with instances & Modifying the parameter values

## Enumerate loaded classes with frida

- In Frida, `Java.enumerateLoadedClasses()` is a function provided by the Java API. This function allows you to retrieve a list of all currently loaded classes in the Java Virtual Machine (JVM) of the target Android application.

- This function, when called, returns an array of class names that are currently loaded in the JVM of the target application.


### Enumerate all loaded classes
```
// frida -U -f org.secuso.privacyfriendlydicer -l android-list-loaded-classes.js
// Enumerate and print all loaded classes
Java.perform(function () {
    Java.enumerateLoadedClasses({
        onMatch: function (className) {
            console.log("Loaded class:", className);
        },
        onComplete: function () {
            console.log("-------------Enumeration complete!-------------");
        }
    });
});
```
- In this example, the `Java.perform()` function is used to execute the code within a Java context. The `enumerateLoadedClasses()` function is called with an object containing two callback functions:

- `onMatch`: This function is called for each loaded class, and it prints the name of the class.
- `onComplete`: This function is called when the enumeration of loaded classes is complete.



### Enumerate selected loaded classes

```
// frida -U -f org.secuso.privacyfriendlydicer -l listclasses.js
// Enumerate and print selected loaded classes
Java.perform(function () {
    Java.enumerateLoadedClasses({
        onMatch : function(className){
            if(className.includes("Dicer")){
                console.log(className);
            }
            
        },
        onComplete : function(){
            console.log("-------------Enumeration complete!-------------");
        }
    });
});
```
-------------------------------------------------------------------------------------

## List methods and properties of a class

### Method - 1 
- `Java.use()`: `Java.use(className)` function is used to obtain a reference to a Java class in the target application. This function allows you to interact with and manipulate the behavior of Java classes dynamically during runtime. 

- Once you obtain a reference to a class using `Java.use()`, you can access and modify its methods, fields, and other properties.

```
// frida -U -f org.secuso.privacyfriendlydicer -l list-methods-and-properties.js

Java.perform(function () {
    console.log("--- Collecting  ---");
    const activityclass = Java.use("org.secuso.privacyfriendlydicer.ui.MainActivity");

    console.log(activityclass);
    console.log(Object.getOwnPropertyNames(activityclass).join("\n\t")); 
    // https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getOwnPropertyNames
});
```

### Method - 2

`Java.enumerateMethods(query):` enumerate methods matching query, specified as "class!method".

```
// frida -U -f org.secuso.privacyfriendlydicer -l list-methods-and-properties-query-match.js

Java.perform(() => {

  const groups = Java.enumerateMethods('*AES*!*decrypt*')
  // const groups = Java.enumerateMethods('*Main*!*rollDice*')
  // Javascript APIs: https://frida.re/docs/javascript-api/

  // Object
  // console.log(groups)
  
  console.log(JSON.stringify(groups, null, 2));
  //https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify


});
```
-------------------------------------------------------------------------------------

## Hook the target function
- Decompile APK using Jadx and identify target function to hook
- Write coresponding frida script
- Check if function is called or not


```
// Boilerplate code
Java.perform(function() {

    var <class_reference> = Java.use("<package_name>.<class>");
    <class_reference>.<static_method>();

})
```
### Check if function is called
```
// frida -U -f org.secuso.privacyfriendlydicer -l function-call-check.js

Java.perform(function() {

    // Get a reference in myDicer of the class "Dicer"
    var myDicer = Java.use('org.secuso.privacyfriendlydicer.dicer.Dicer');

    myDicer.rollDice.implementation = function(param1, param2) {
        console.log("Function called!");
        // return this.rollDice(param1, param2);
    }

});
```
### Task: Uncrackable Root detection function call check
```
// check if function is called
// frida -U -f owasp.mstg.uncrackable1 -l func-call.js

Java.perform(()=>{
  const rootcheckclass = Java.use("sg.vantagepoint.a.c");

  rootcheckclass.a.implementation = function(){
    console.log("a() function called!");
    return true;
  }
});
```
-------------------------------------------------------------------------------------

### Observing Parameters
```
// frida -U -f org.secuso.privacyfriendlydicer -l observing-parameters.js
Java.perform(function() {

    // Get a reference in myDicer of the class "Dicer"
    var myDicer = Java.use('org.secuso.privacyfriendlydicer.dicer.Dicer');

    myDicer.rollDice.implementation = function(param1, param2) {

        //Print out the parameters.
        send("Parameter 1 = " + param1);
        send("Parameter 2 = " + param2);

        return this.rollDice(param1, param2);
    }

});
```
-------------------------------------------------------------------------------------

### Modifying Parameters
```
// frida -U -f org.secuso.privacyfriendlydicer -l modifying-parameters.js
Java.perform(function() {

    // Get a reference in myDicer of the class "Dicer"
    var myDicer = Java.use('org.secuso.privacyfriendlydicer.dicer.Dicer');

    myDicer.rollDice.implementation = function(param1, param2) {

        //Print out the parameters.
        send("Parameter 1 = " + param1);
        send("Parameter 2 = " + param2);

        return this.rollDice(2, 3);
    }

});
```

### Task: Modify the function's return values

```
// frida -U -f owasp.mstg.uncrackable1 -l func-call.js

Java.perform(()=>{
  const rootcheckclass = Java.use("sg.vantagepoint.a.c");

  rootcheckclass.a.implementation = function(){
    console.log("a() function called!");
    return false;
  }
});
```

-------------------------------------------------------------------------------------

## Playing around with instances & Modifying the parameter values
- We need to work with existing instance sometimes:
 
1. Scan application memory to find the instances
2. `Java.choose(className, callbacks)`: enumerate live instances of the `className` class by scanning the Java heap, where callbacks is an object specifying:

- `onMatch(instance)`: called with each live instance found with a ready-to-use instance.

- `onComplete()`: called when all instances have been enumerated


```
Java.perform(function() {

    // We are scanning the application memory for existing instances of the Class.
    Java.choose('com.example.classname', {
        // onMatch - Callback => If an instance has been found,
        onMatch: function(instance) {
            // code if an instance has been found
            send("An instance of the class has been found = " + instance)

            // Do operations on the found instance
        },
        // onComplete - Callback => Finished scanning the app memory regarding to the instance.
        onComplete: function() {
            send("Frida has finished scanning the application memory for class instances")
        }

    })
})
```
