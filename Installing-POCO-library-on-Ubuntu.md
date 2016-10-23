[Home](Home) / [Tutorials](Tutorials)

#Installing POCO library on Ubuntu

POCO is a C++ library containing useful components that make building C++ programs easier.  To following steps will guide you in installing POCO in your Ubuntu environment.

1. Ensure you have make 4.1.  See the [Updating gmake on Ubuntu](Updating gmake on Ubuntu) tutorial if your version is not up to date.

1. download the POCO c++ source file from `https://pocoproject.org/download/` and extract them to the `/tmp` directory

1. navigate to the directory you just extracted.  In my case this is achieved by issuing the following command:

   ```cd /tmp/poco-1.7.6-all/```

1. Issue the following command to build the library:
   ```
   ./configure
   gmake -s
```

