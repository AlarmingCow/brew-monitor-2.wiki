Just some notes from setting up a Raspberry Pi server to host this project. I'm doing this with an original Raspberry Pi model B with a 16GB SD card and the newest Raspbian OS (as of 3/20/2016). Git, JDK 1.8u65, and NodeJS 0.10.29 came preinstalled.

First things first, change that default password:
```
passwd
```

Now, get dependencies:
```
curl -s http://get.sdkman.io | bash
sdk install groovy 2.4.5
sdk install grails 3.1.1
sudo apt-get update
sudo apt-get install npm
sudo npm install -g bower
git clone https://github.com/AlarmingCow/brew-monitor-2.git
cd brew-monitor-2/
bower install
```

Running `grails run-app` should download the rest of the dependencies and run the app. There may or may not be enough memory on the RPi to run the application.