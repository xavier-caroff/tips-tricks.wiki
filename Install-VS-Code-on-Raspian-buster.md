Currently the last version of VS Code is not working on Raspbian buster (black screen), we need to install a previous version (1.29).

Use the following commands:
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
