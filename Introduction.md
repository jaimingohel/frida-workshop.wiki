## Welcome to the FRIDA Workshop wiki!

This training is designed for individuals who wish to initiate their journey into mobile app instrumentation, particularly for Android applications. Upon completion of this training, participants should be proficient in the following skills: enumerating loaded classes with Frida, listing methods and properties of a class, hooking the target function, dumping function parameters, manipulating instances, modifying parameter values, and altering function behavior.

Throughout the training, we will guide attendees through the dynamic instrumentation process, clarifying its functioning within the Android ecosystem using FRIDA. We will assist them in configuring their devices/VMs to establish a functional environment before delving into the actual training. The training level is set to cater to beginners to intermediate skill levels.

### What is Dynamic binary instrumentation?

Dynamic binary instrumentation (DBI) can be thought of as a technique used by a spy organization to gather information about the inner workings of rival organization.

![Dynamic Binary Instrumentation Analogy](https://raw.githubusercontent.com/jaimingohel/frida-workshop/main/images/DBI%20Analogy.png)

In this analogy, the rival organization is like a compiled program, and the spy organization is like a DBI tool. Just as the spy gathers information by observing and interacting with the rival organization, the DBI tool gathers information by analyzing and modifying the compiled program.

### Introduction to Frida and dynamic instrumentation

Frida is a dynamic instrumentation tool that allows you to manipulate the behavior of running processes on a device. It works by injecting a JavaScript library into the process, which gives you access to the process's memory and allows you to manipulate its behavior in real-time.

Dynamic instrumentation is a powerful technique that can be used for a wide range of purposes, such as reverse engineering, penetration testing, and automating tasks. In this workshop, we will focus on using Frida for reverse engineering Android apps.

![Dynamic binary instrumentation with FRIDA](https://raw.githubusercontent.com/jaimingohel/frida-workshop/main/images/DBI.png)
