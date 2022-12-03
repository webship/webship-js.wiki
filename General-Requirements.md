> General requirements before installing webship js Apply for once

### 1. Install node js
`sudo apt install nodejs`
### 2. Install yarn
`sudo npm install yarn`
### 3. Install Java
`sudo apt install java`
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