[Home](Home) / [Tutorials](Tutorials)

#Updating gmake on Ubuntu

This tutorial follows the steps described in a [StackOverflow post on updating gmake](http://stackoverflow.com/questions/31912233/how-to-update-make-3-81-linux)

This assumes that your version is less than 4.1.  These steps will enable you to update your gmake to version 4.1.

1. begin by checking your current version by issuing the following command, note your version:
   ```
make -version
```

1. enter the following commands.  This will create a temp directory for you to download an build gmake
   ```
cd /tmp
wget http://ftp.gnu.org/gnu/make/make-4.1.tar.gz
tar xvf make-4.1.tar.gz
cd make-4.1
./configure
make
sudo make install
cd ..
rm -rf make-4.1.tar.gz make-4.1
```

1. update your profile file so that this version is one used by default.  Use an editor of your choice and edit your profile file.  This file is found at `~/.profile`

1. update the path in the file and save your changes. In my case, the original file was:
   ```
# if running bash
if [ -n "$BASH_VERSION" ]; then
    # include .bashrc if it exists
    if [ -f "$HOME/.bashrc" ]; then
	. "$HOME/.bashrc"
    fi
fi

# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/bin" ] ; then
    PATH="$HOME/bin:$PATH"
fi
```
   I changed it by adding the past `/usr/local/bin` in front of the $PATH in the PATH definition:
   ```
# if running bash
if [ -n "$BASH_VERSION" ]; then
    # include .bashrc if it exists
    if [ -f "$HOME/.bashrc" ]; then
	. "$HOME/.bashrc"
    fi
fi

# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/bin" ] ; then
    PATH="$HOME/bin:/usr/local/bin:$PATH"
fi
```

1. If you check the make version, you should now see 4.1 as the version of make.  Issue the command
   ```
make -version
```
and you should see
   ```
GNU Make 4.1
```
