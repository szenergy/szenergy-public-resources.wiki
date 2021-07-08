# Cheatsheet

## `rsync`

Hálózatba kötött gépek közötti másolás, pl a jetsonról a saját gépünk `/mnt/c/bag/` mappájába történő másolás progress-barral:

``` r
rsync -avzh --progress nvidia@192.168.1.5:/mnt/storage_1tb/2021-07-02/ /mnt/c/bag/2021-07-02/
```