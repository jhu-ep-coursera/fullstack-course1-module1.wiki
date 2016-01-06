# FAQs

## OSX and Linux
* [How to write, save and quit using vi editor?](#how-to-write-save-and-quit-using-vi-editor)
* [How to install PhantomJS on OSX El Capitan?](#how-to-install-phantomjs-on-osx-el-capitan)   

## Windows
* [What to do when getting the message "Rails update failed"?](#what-to-do-when-getting-the-message-rails-update-failed)

### OSX and Linux
-----------------

#### Q: How to write, save and quit using vi editor?
**A:** Here it is a list of basic vi commands:

**Create/edit a file:**  

```
vi <filename>
```

If the filename exists, you will be editing the existing file; if not, it will create a new file

**Moving arround:**
Vi works in two modes: *command* mode and *insert* mode. *Command* mode allows you to move arround.

To enter text, type the command `i` (for *insert*) and you will be able to type text.

To exit *insert* mode, press **esc** key

**To save a file:**

In *command* mode, type `:w` press **enter**

This will save the edits to the file but will not close vi

**Quit vi:**

In *command* mode, type `:q` 

You will be prompt with a message asking if you want to save the file before quitting. Select **Y/N**

**Aditional references:**

[Vi Cheat Sheet](http://www.lagmonster.org/docs/vi.html)
[How to use vi Editor](https://www.washington.edu/computing/unix/vi.html)
***


#### Q: How to install PhantomJS on OSX El Capitan?

**A:** Install using NPM (Node Package Manager)

```
sudo npm install phantom phantomjs -g
```

If you do not have NodeJS: `brew install node`

If you do not have NPM: `brew install npm`

For more information about this issue and other solutions: https://github.com/Homebrew/homebrew/issues/44535
***


### Windows
-----------

#### Q: What to do when getting the message "Rails update failed"?

**A:** If you encountered an error when trying to run `gem install rails -v 4.2.3`, it will be necessary to download the SSL certificate. 
Instructions here:
[Workaround RubyGems' SSL errors on Ruby for Windows](https://gist.github.com/luislavena/f064211759ee0f806c88)