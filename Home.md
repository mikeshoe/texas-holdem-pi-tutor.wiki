Welcome to the texas-holdem-tutor wiki!

All development was completed on OSX using the homebrew python 2.7 installation.  The python libraries that are shipped with OSX are out of date so homebrew seemed easier than hacking the OS packages.  

#Steps to setup localhost for development
1. Install homebrew - <http://brew.sh/>
    * /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
2. Install homebrew python 
    * brew install python
3. Install OpenCV & it's dependencies
    * brew tap homebrew/science
    * brew install opencv

This project runs fine on standard linux as well.  We haven't tried windows but I suspect you will not run into problems as long as you are able to install an up to date opencv package.  Everything else is standard python coding. 

#How To Play
1. Run driver program ./src/app/main.py
2. Place player hole cards face up on scanning surface
3. Press Return to scan cards and display pre-flop analysis 
4. Press Return to show the flop cards (randomly drawn from virtual deck) & post flop analysis
5. Press Return to show the turn card & post-turn analysis
6. Press Return to show the river card & post-river analysis
7. Press Return to analyze another hand or 'q' to quit


#Project Bill of Materials
1. Raspberry pi Zero
2. Raspberry pi camera board
3. Standard size paper box or equiv.
4. Zip ties to hold everything in place
5. 1 Deck of standard playing cards

![](https://raw.githubusercontent.com/mikeshoe/texas-holdem-tutor/master/src/app/images/tutor-front.jpg)
![](https://raw.githubusercontent.com/mikeshoe/texas-holdem-tutor/master/src/app/images/tutor-side.jpg)
