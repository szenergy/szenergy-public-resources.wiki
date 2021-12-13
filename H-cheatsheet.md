# Cheatsheet

## `rsync`

Hálózatba kötött gépek közötti másolás, pl a jetsonról a saját gépünk `/mnt/c/bag/` mappájába történő másolás progress-barral:

``` r
rsync -avzh --progress nvidia@192.168.1.5:/mnt/storage_1tb/2021-07-02/ /mnt/c/bag/2021-07-02/
```

## `rosbag record`

[Wiki](http://wiki.ros.org/rosbag/Commandline#rosbag_record)

Pl packet végű, clouddal kezdődő topicokon kívül minden mentése, nagy buffer size mellett:

``` r
rosbag record -a -O szurt_adatok.bag -x "(.*)_packets|cloud(.*)" -b 4096
```

## `rosbag play`

[Wiki](http://wiki.ros.org/rosbag/Commandline#rosbag_play)

Loopolva, rendszeridős szerint hirdetett timestampekkel:

``` r
rosparam set use_sim_time true
rosbag play valami.bag --clock -l
```


## `relay`

[Wiki](http://wiki.ros.org/topic_tools/relay)

Topic lemásolása egy másik topiccá:

``` r
rosrun topic_tools relay /cloud_pcd /left_os1/os1_cloud_node/points
```

## `ntp`

``` r
sudo apt install ntp
```
``` r
sudo apt-get install ntpdate
sudo ntpdate ntp.ubuntu.com
```

## `nmap`
``` r
nmap 192.168.1.0-255
```

## `screen`
``` r
screen -m -d -S roscore bash -c roscore
screen -m -d -S campfly bash -c 'roslaunch drone_bringup campus_fly.launch'
```

- list screen: `screen -ls`
- restore screen:  `screen -r roscore` / `screen -r campfly`
- detach: `Ctrl-a` + `Ctrl-d`
- kill: `killall -9 screen` and `screen -wipe`


## `nmtui`

