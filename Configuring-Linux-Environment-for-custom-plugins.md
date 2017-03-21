[Home](Home) / [References](References)

# Configuring Linux Environment for custom plugins

It may be necessary to update the configuration of your environment variables in order for your Linux environment to work properly.

### Adding /usr/local/lib to the library path

__When to use__ - Use when libraries in /usr/local/lib are not found.  

   1. First try to updare ldconfig.  see [ldconfig](https://www.lifewire.com/ldconfig-linux-command-4093742), ensure that /etc/ld.so.conf includes /usr/local/lib

   1. If that doesn't work, update /etc/environment and ~/.bashrc, see[Why can't my program find the libraries in “/usr/local/lib”](http://askubuntu.com/questions/165027/why-cant-my-program-find-the-libraries-in-usr-local-lib) ubuntu help post

