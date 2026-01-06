On Linux install latest https://developer.nvidia.com/sdk-manager
Set jumper to 2-3 pin for flashing

![[2023050900007.png]]

![[2023050900008.png]]

Flash Linux 

reboot/ remove jumper

```
apt-get update
apt-get full-upgrade

apt-get install chromiun-browser firefox
```

w/o full-upgrade you will get snap error `cannot locate matchpathcon`
https://www.youtube.com/watch?v=x6bccF3xtRE

## JetPack 6.2.1

`apt-get install nvidia-jetpack`
## jtop
https://rnext.it/jetson_stats/

```
pip3 install -U jetson-stats
```

and fix version
`Add "36.4.7": "6.2.1" to NVIDIA_JETPACK`
like https://github.com/rbonghi/jetson_stats/pull/678

Don’t forget to **logout/login** or **reboot** your board
