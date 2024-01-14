## 0. Prerequisites
* You should have linux on your machine
* You should also have a text editor
* This assumes that you've been following the file structure [here](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/Installing-all_seaing_vehicle).

## 1. Downloading MOOS
Download MOOS into your home directory. 
```
cd 
svn co https://oceanai.mit.edu/svn/moos-ivp-aro/trunk/moos-ivp
```
If you don't have subversion on your machine (i.e. if the `svn` command doesnt work), you can download it with the following. 
```
sudo apt-get install subversion
sudo apt-get install libapache2-svn
```
You can update your software at any point using the following. 
```
cd ~/moos-ivp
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
cd ~/moos-ivp
./build-moos.sh
./build-ivp.sh
```

After running this, you should see about 100 new executables in the `~/moos-ivp/bin/` directory. The following commands should show this list. 
```
cd ~/moos-ivp/bin/
ls
```

## 4. Updating Your Shell Path

Now that you've downloaded a bunch of stuff, you need a way to run it! Your shell path is a list of locations that your shell will look at for things to run. 

First, make sure that you have a text editor and that you know how to launch it. 

Then, you want to find your `.bashrc` file. To do this, list all files and directories in your home directory:
```
cd
ls -a
```

If you don't already have a `.bashrc` file, then you can copy the one [here](https://oceanai.mit.edu/ivpman/pmwiki/pmwiki.php?n=Help.CMDEnv).

Otherwise, you want to add the MOOS executables to your shell path. To do this, open your `.bashrc` file using your text editor, and add these lines to the end of your file using your path to `moos-ivp/bin` and `moos-ivp/scripts`. 
```
PATH=$PATH:~/moos-ivp/bin
PATH=$PATH:~/moos-ivp/scripts
export PATH
```

Then, open a new terminal and run 
```
source ~/.bashrc
```
so that changes to your `.bashrc` are reflected. 

Finally, to check that everything works, type `which MOOSDB` and `which pHelmIvP`. The result should be `/home/<username>/moos-ivp/bin/MOOSDB` and `/home/<username>/moos-ivp/bin/pHelmIvP`.

## 5. Run an Example Mission
Launch the "alpha" mission. 
```
cd ~/moos-ivp/ivp/missions/s1_alpha
pAntler --MOOSTimeWarp=10 alpha.moos
```

## 6. Clone into `moos-ivp-arcturus`
Run the following.
```
cd ~/arcturus
git clone git@github.com:ArcturusNavigation/moos-ivp-arcturus.git
```

## 7. More Environment Variables
Open your `.bashrc` file with your text editor and add the following lines. Note that this assumes you are using the recommended file structure [here](https://github.com/ArcturusNavigation/all_seaing_vehicle/wiki/Installing-all_seaing_vehicle).
```
PATH=$PATH:~/arcturus/moos-ivp-arcturus/bin
PATH=$PATH:~/arcturus/moos-ivp-arcturus/scripts
export PATH
export IVP_IMAGE_DIRS=~/arcturus/moos-ivp-arcturus/images/
```

Run `source ~/.bashrc` so that your changes are reflected. 

> This page is heavily based on [Lab 1](https://oceanai.mit.edu/ivpman/pmwiki/pmwiki.php?n=Lab.ClassSetup) of 2.680 at MIT. 