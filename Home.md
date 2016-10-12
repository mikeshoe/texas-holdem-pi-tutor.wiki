Welcome to the texas-holdem-tutor wiki!

All development was completed on OSX using the homebrew python 2.7 installation.  The python libraries that are shipped with OSX are out of date so homebrew seemed easier than hacking the OS packages.  

#Steps to setup localhost
1. Install homebrew - <http://brew.sh/>
    * /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
2. Install homebrew python 
    * brew install python
3. Install OpenCV & it's dependencies
    * brew tap homebrew/science
    * brew install opencv

This project runs fine on standard linux as well.  We haven't tried windows but I suspect you will not run into problems as long as you are able to install an uptodate opencv package.  Everything else is standard python coding.  

![](https://raw.githubusercontent.com/mikeshoe/texas-holdem-tutor/master/src/app/images/tutor-front.jpg)
![](https://raw.githubusercontent.com/mikeshoe/texas-holdem-tutor/master/src/app/images/tutor-side.jpg)
