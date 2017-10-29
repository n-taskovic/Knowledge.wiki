### Mounting Apple HFS+ Filesystem on Linux

```
mount -t hfsplus -o remount,force,rw /media/ntaskovic/Elements

mount -t hfsplus -o force,rw /dev/sdb1 /mnt/Elements
```

### Mounting NFS On Linux

```
mount macbp.deeptek.lan:/Users/ntaskovic/Music /mnt/MacMusic

mount tplink.deeptek.lan:/mnt/sda3 /mnt/TPLinkMedia
```