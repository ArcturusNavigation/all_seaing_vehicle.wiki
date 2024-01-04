> **Note:** This page is still in progress!

## 0. Machine Setup
* you should have linux on your machine
* you should also have a text editor

## 1. Downloading MOOS
Download MOOS into your home directory. 
```
cd 
svn co https://oceanai.mit.edu/svn/moos-ivp-aro/trunk/ moos-ivp
```
If you don't have subversion on your machine (i.e. if the `svn` command doesnt work), you can download it with the following. 
```
sudo apt-get install subversion
sudo apt-get install libapache2-svn
```
You can update your software at any point using the following. 
```
cd moos-ivp
svn update
```

## 2. Other Packages 
Install these packages in order to build the software. 
```
sudo apt-get install  g++  cmake  xterm 
sudo apt-get install  libfltk1.3-dev  freeglut3-dev  libpng-dev  libjpeg-dev 
sudo apt-get install  libxft-dev  libxinerama-dev   libtiff5-dev 
```

## 3. Testing

Once the packages are installed, you will be able to build the software, which you can test using the following.
```
cd moos-ivp
./build-moos.sh
./build-ivp.sh
```

After running this, you should see about 100 new executables in the `~/moos-ivp/bin/` directory. The following commands should show this list. 
```
cd moos-ivp/bin/
ls
```

## 4. Updating Your Shell Path

TODO

## 5. Run an Example Mission
Launch the "alpha" mission. 
```
cd moos-ivp/ivp/missions/s1_alpha
pAntler --MOOSTimeWarp=10 alpha.moos
```

This page is heavily based on [Lab 1](https://oceanai.mit.edu/ivpman/pmwiki/pmwiki.php?n=Lab.ClassSetup) of 2.680 at MIT. 