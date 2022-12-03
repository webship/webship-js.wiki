> General requirements before installing webship js Apply for once

### * Install npm
Ubuntu/debian

`sudo apt install npm`

Other platforms:

Install npm from [Installing npm](https://docs.npmjs.com/cli/v9/commands/npm-install)

### * Install nodejs
Ubuntu/debian

`sudo apt install nodejs`

Other platforms:

Install nodejs from [Installing Nodejs](https://nodejs.org/en/download/package-manager/)

### * Install yarn
_Ubuntu_

`sudo npm install yarn`

Other platforms:

Install yarn from [Yarn Installation](https://classic.yarnpkg.com/en/docs/install#debian-stable)

### 3. Install Java
_Ubuntu_

`sudo apt install java`

Other platforms:

[Java JDK installation](https://docs.oracle.com/en/java/javase/11/install/overview-jdk-installation.html#GUID-8677A77F-231A-40F7-98B9-1FD0B48C346A)

### 4. Download latest chrome driver
```
CHROME_DRIVER_VERSION=$(wget -qO- chromedriver.storage.googleapis.com/LATEST_RELEASE);
echo $CHROME_DRIVER_VERSION;
wget http://chromedriver.storage.googleapis.com/$CHROME_DRIVER_VERSION/chromedriver_linux64.zip
unzip chromedriver_linux64.zip
chmod +x chromedriver
mkdir -p $HOME/.composer/vendor/bin
mv -f chromedriver $HOME/.composer/vendor/bin/
rm chromedriver_linux64.zip
```
### 5. Install/Update chrome driver
```
export CHROME_BIN=/usr/bin/google-chrome
Wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt-get clean
sudo apt-get update
sudo apt-get install dpkg
sudo dpkg -i google-chrome-stable_current_amd64.deb
rm google-chrome-stable_current_amd64.deb
google-chrome --version
```
### 6. Install selenium standalone server
```
cd ~
wget https://github.com/SeleniumHQ/selenium/releases/download/selenium-3.141.59/selenium-server-standalone-3.141.59.jar
```
### 7. Run selenium standalone server
```
java -jar selenium-server-standalone-3.141.59.jar -port 4444
```
_**Note:** Necessary to run it each time webship-js is used_