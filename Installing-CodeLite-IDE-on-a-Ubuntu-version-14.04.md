[Home](Home) / [Tutorials](Tutorials)

#Installing CodeLite IDE on a Ubuntu version 14.04

Ubuntu version 14.04 is an older version of Ubuntu but is required for the Tegra Tx1 toolkit.  The instructions below detail the steps to install the correct version of the CodeLite IDE onto a desktop running Ubuntu 14.04.

These were taken from this [ask Ubuntu post](http://askubuntu.com/questions/593592/how-to-install-the-latest-version-of-codelite/593604)

1. Add CodeLite public key:
   ```
sudo apt-key adv --fetch-keys http://repos.codelite.org/CodeLite.asc

   ```

1. Add the CodeLite repository for Ubuntu 14.04: 
   ```
sudo apt-add-repository 'deb http://repos.codelite.org/ubuntu/ trusty universe'
   ```

1. Update your system:
   ```
sudo apt-get update
   ```

1. Install Codelite:
   ```
sudo apt-get install codelite
   ```