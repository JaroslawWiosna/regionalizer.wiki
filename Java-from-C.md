### WARNING BEFORE YOU START DOING IT:
Be aware that this is just to run java in C/C++. All the options applied to your compiler will damage any building/running normal c/c++ files so if you will want to run regular c/c++ files after this you will have to clean everything you will add in the following instruction below.

### Before you start coding:

First what you will need to have are changes in a compiler. Since this mix of java and C++ use a library "jni.h" from java in C++ code you need to link that library. If you use code blocks like me you can do this by going to: Settings-> Compiler..-> Search directories and add two paths to where you have jdk(mentioned from now as pathToJdk.
You have to add them in both Compiler and Linker bookmark.
Things you have to add are:
```sh
"pathToJdk\include"
"pathToJdk\include\win32"
```

Example here:

![obraz](https://user-images.githubusercontent.com/24940166/32193374-596c7c0a-bdb7-11e7-81a8-aea9aaf6c499.png)

Now you can have the following problem like me:

I had 32 bits compiler in code::blocks and 64bit jdk(info from stackoverflow https://stackoverflow.com/questions/17070879/jni-java-to-c-in-eclipse-undefined-reference-to-imp-jni-createjavavm12 ) because i get error
obj\Debug\main.o||In function `Z9create_vmPP7JavaVM_':|
C:\workspaceCodeBlocks\callingjavafromc\main.cpp|15|undefined reference to `_imp__JNI_CreateJavaVM@12'| ) in line rv = JNI_CreateJavaVM(jvm, (void**)&env, &args);

The solution is to download the jdk that is for 32 bits Windows and of course change the path you.

Now the next step is to link the jvm.lib from jdk you have downloaded:

![obraz](https://user-images.githubusercontent.com/24940166/32244261-4e09a628-be78-11e7-9f8b-2c20a80588e2.png)

From now on you should be able to build the project but if you will try to run it you will get an error about the next missing thing that is jvm.dll. From what I have read there is a few solutions like adding it to PATH in system etc. but none of them worked for me so far. I have it in jdk but can not link it with code blocks. Also remember to do not download dll from the internet as it may corrupt your system(like can inject virus into your system!). If you do not have it just reinstall jdk.

### About the code:

You will need both java and C++ code,

example can be found here: 

http://hildstrom.com/projects/jni/index.html

or here:

https://www.codeproject.com/Articles/22881/How-to-Call-Java-Functions-from-C-Using-JNI  ( also here is how to modify **to run in C instead of C++** ! -> example below):

For C++:

![obraz](https://user-images.githubusercontent.com/24940166/32195838-eadf837e-bdbe-11e7-9aea-07985e5c701b.png)

For C:

![obraz](https://user-images.githubusercontent.com/24940166/32195876-03cdbf9a-bdbf-11e7-947b-d8641f5b5687.png)

That is worth checking when you have problems like "function 'void invoke_class(JNIEnv*)':| C:\workspaceCodeBlocks\callingjavafromc\main.cpp|31|error: base operand of '->' has non-pointer type 'JNIEnv|"

But basicly tl;dr is that you have:

- one java file with it's structure that is class and within main function and other function
- one C++ file with create jvm function that will create you something like an java instance, one invoke_class where you define all the java classes, functions and arguments you want to pass into this functions, one main where you just run everything





