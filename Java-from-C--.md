TBD
currently checking it but only with codeblocks so far technical problems to run both

First what you will need to have are changes in a compiler. Since this mix of java and C++ use a library from java in C++ code you need to link that library. If you use code blocks like me you can do this by going to: Settings-> Compiler..-> Search directories and add two paths to where you have jdk(mentioned from now as pathToJdk.
Things you have to add are:
```
"pathToJdk\include"
"pathToJdk\include\win32"
```sh

Example here:

![obraz](https://user-images.githubusercontent.com/24940166/32193374-596c7c0a-bdb7-11e7-81a8-aea9aaf6c499.png)