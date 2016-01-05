## General FAQs

* [Installing Phantom JS in OSX El Capitan](https://github.com/jhu-ep-coursera/fullstack-course1-module1/wiki/Installing-Phantom-JS-in-OSX-El-Capitan/_edit#installing-phantom-js-in-osx-el-capitan)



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