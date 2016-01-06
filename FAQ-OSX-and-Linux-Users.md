## Installation

* [How to write, save and quit with vi editor](https://github.com/jhu-ep-coursera/fullstack-course1-module1/wiki/FAQ#how-to-write-save-and-quit-with-vi-editor)
* [Installing Phantom JS in OSX El Capitan](https://github.com/jhu-ep-coursera/fullstack-course1-module1/wiki/FAQ#installing-phantom-js-in-osx-el-capitan)

 

***
### How to write, save and quit with vi editor

This are the basic command to use vi editor:

**Create/edit a file:** vi filename

If the filename exists, you will be editing the file if not, it will create a new file

**Moving arround:**
Vi works in two modes: command mode and insert mode. Command mode allows you to move arround.

To enter text, in command mode, type the command **i** and you will be able to type text.

To exit insert mode, press "**Esc**" button

**To save a file:**

In command mode, type **:w** press enter

This will save the edits to the file but will not colse vi

**Quit vi:**

In command mode, type **:q** 

You will be prompt if you want to save the file before quitting, press Y/N

If you want to quit without saving, in command mode, type **:q!**

**Aditional references:**

[Vi Cheat Sheet](http://www.lagmonster.org/docs/vi.html)

[How to use vi Editor](https://www.washington.edu/computing/unix/vi.html)
***

### Installing Phantom JS in OSX El Capitan
I have Apple OS X - El Capitan and I did the following and looks like it's working:

sudo npm -g install phantomjs2

When I executed this command, If failed installing.... it never finished but the phantomjs v2 gets downloaded to this directory

/usr/local/lib/node_modules/phantomjs2/phantomjs/phantomjs-2.0.0-20141016-macosx.zip-extract-1447034534278/phantomjs-2.0.0-20141016

It will contain a bin and examples directory

Go into the bin directory where you will find the phantomjs file 50MB approximately.

Check in what directory phantomjs file located:

which phantomjs (i got = /usr/local/bin/phantomjs but this file points to: /usr/local/lib/node_modules/phantomjs2/bin/phantomjs)

As root (sudo cp) copy the downloaded phantomjs file to this directory (in my case = /usr/local/lib/node_modules/phantomjs2/bin/). NOTE: the last part, phantomjs is the file name. Don't include it.

Check that this file is executable. If it is not executable, use chmod to make it executable.

Phantomjs should be installed now.

Try

phantomjs --version

Please check out this thread for more information on this particuar issue:
[https://github.com/Homebrew/homebrew/issues/44535](https://github.com/Homebrew/homebrew/issues/44535)