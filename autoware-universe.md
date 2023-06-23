Autoware Universe


https://autowarefoundation.github.io/autoware-documentation/main/installation/additional-settings-for-developers/

## WSL 

WSL does not have systemd. I have Windows 10, but I don’t think it is different in Windows 11.
Every time you start the WSL distro you have to start the docker service

``` r 
sudo service docker start
```

https://github.com/autowarefoundation/autoware/tree/main/ansible/roles/docker_engine#manual-installation
