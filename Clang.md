# The idea behind the clang
What is the purpose of this page?
To show you tools to auto-format your c++ files with witespaces, tabs etc. with one click or command! And also if every commiter will use it there will be no more faults in clean codes and differences in style in the repo! 👍 

# Clang
http://clang.llvm.org/cxx_status.html
So to start there are many version of this feature. The most basic one in my opinion is simply the "clang" itself that can be downloaded by typing:
```sh
sudo pacman -S clang
```
Then we can use it in our repo. Here is an example
```sh
cd regionalizer/FlagParser/

clang FlagParser.cpp 
```
![obraz](https://user-images.githubusercontent.com/24940166/31839673-700e5c3a-b5e2-11e7-85a7-a2a9100afafb.png)
At the start with this tool we will have a lot of problems with using this tool like it will show us warnings about c++ 11. It is because you can use clang for many version of c++.

Maybe more will be added in the future about this.

# Clang-Format

To first get it we can use the instruction given on the page [https://staxmanade.com/2015/01/how-to-install-clang-format-and-formatting-objective-c-files/](https://staxmanade.com/2015/01/how-to-install-clang-format-and-formatting-objective-c-files/) : 
> rm -rf ./clang-format/ && mkdir -p ./clang-format

> curl 'releases.llvm.org/5.0.0/clang+llvm-5.0.0-aarch64-linux-gnu.tar.xzz' -o './clang-format/clang-format.tar.xz'

> tar xvfJ clang-format/clang-format.tar.xz -C ./clang-format

> rm -f ~/bin/clang-format

> ln -s $(pwd)/$(find clang-format | grep bin/clang-format$) ~/bin/clang-format

> clang-format --help

First command is to create a folder to keep clang-format and delete if it was already created(the first part rm -rf ./clang-format/ is not needed if we create it for the first time)
The second command download the library zipped file from the site. I put the link to get it for arch linux 64 but the full list is here: [http://releases.llvm.org/download.html](http://releases.llvm.org/download.html)
The third command open the zipped file.
The 4th command removes the bin/clang~format folder if we had one. Also not needed if we get it for the first time.
The 5th command "Link the downloaded clang-format command into our ~/bin folder " - I am not really sure how this one works since it outputed error for me.
The last 6th command is the example of clang-format command. If it works it means you are most likely fine with the tool and you start use it.

So lets write the example command using clang-format:
```sh
clang-format -i -style=WebKit *.cpp *.hpp
```
It will make format using WebKit style on all cpp and hpp files in the given folder(NOT THE WHOLE REPO).
What are the styles? [https://clang.llvm.org/docs/ClangFormatStyleOptions.html](https://clang.llvm.org/docs/ClangFormatStyleOptions.html) Here on this page you can check what types of style are and what is each of them.
How can i run the clang in the whole repo?
Well you can:
- use the clang-format.py and vim to do this. 
- enter the following line:
```sh
find regionalizer -iname *.hpp -o -iname *.cpp | xargs clang-format -i -style=WebKit
```
In the second way you can modify on what type of files you will make a change(.hpp and .cpp) and in which style.

Now this was easy way to use the default styles etc but there is a way to the define your own scheme. 
You have to make a ./clang-format file and use it to run the changes in the following way:
TBD
