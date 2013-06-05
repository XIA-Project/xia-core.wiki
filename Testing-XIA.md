To keep XIA stable, new features should include a unit test and when possible a functional test.

## Unit Testing
We are currently evaluating [googletest](http://code.google.com/p/googletest/) as our unit testing framework.

### Install googletest
The following instructions are for Ubuntu. See the google test site for installing on other platforms.
    sudo apt-get install cmake libgtest-dev
    cd /usr/src/gtest && sudo cmake . && sudo make && sudo mv libg* /usr/lib/ && cd -



