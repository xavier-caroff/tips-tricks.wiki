Currently the last version of VS Code is not working on Raspbian buster (black screen), we need to install a previous version (1.29).

First, install last version:
```
curl -s https://packagecloud.io/install/repositories/headmelted/codebuilds/script.deb.sh | sudo bash
curl -L https://code.headmelted.com/installers/apt.sh | sudo bash
```

Then revert to a previous version which is working:
```
sudo apt-get purge code-oss
sudo apt-get install code-oss=1.29.0-1539702286
```

To prevent upgrade:
```
sudo apt-mark hold code-oss
```

To revert previous command:
```
sudo apt-mark unhold code-oss
```
