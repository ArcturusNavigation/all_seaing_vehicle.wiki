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

Now that you've downloaded a bunch of stuff, you need a way to run it! Your shell path is a list of locations that your shell will look at for things to run. 

First, make sure that you have a text editor and that you know how to launch it. 

Then, you want to find your `.bashrc` file. To do this, go into your home directory then type
```
ls -a
```

If you don't already have a `.bashrc` file, then you can copy the one [here](https://oceanai.mit.edu/ivpman/pmwiki/pmwiki.php?n=Help.CMDEnv)

Otherwise, you want to add the MOOS executables to your shell path. To do this, open your `.bashrc` file using your text editor, and add these lines to the end of your file using your path to `moos-ivp/bin` and `moos-ivp/scripts`. 
```
PATH=$PATH:~/path/to/moos-ivp/bin
PATH=$PATH:~/path/to/moos-ivp/scripts
export PATH
```

Then, open a new terminal and run 
```
source .bashrc
```
so that changes to your `.bashrc` are reflected. 

Finally, to check that everything works, type `which cmake`. The result should be `/opt/local/bin`.

## 5. Run an Example Mission
Launch the "alpha" mission. 
```
cd moos-ivp/ivp/missions/s1_alpha
pAntler --MOOSTimeWarp=10 alpha.moos
```

This page is heavily based on [Lab 1](https://oceanai.mit.edu/ivpman/pmwiki/pmwiki.php?n=Lab.ClassSetup) of 2.680 at MIT. 