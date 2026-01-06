On Linux install latest https://developer.nvidia.com/sdk-manager
Set jumper to 2-3 pin for flashing

![[2023050900007.png]]

![[2023050900008.png]]

Flash Linux 

reboot/ remove jumper

```
apt-get update
apt-get full-upgrade
# https://rnext.it/jetson_stats/
pip3 install -U jetson-stats
apt-get install chromiun-browser firefox
```

w/o full-upgrade you will get snap error `cannot locate matchpathcon`
https://www.youtube.com/watch?v=x6bccF3xtRE

