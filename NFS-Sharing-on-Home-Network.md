## OpenWrt Router Configuration

### Create a Mount Point

Mount point is a location where external storage device content will be mounted.

```
mkdir -p /mnt/Storage
chown -R root.root       /mnt
chmod -R u=rwX,g=rX,o=rX /mnt
```

### Mount External Storage

Mounting external USB flash as a media storage. Mount point is appended to the end of mount points list.

**NOTE**: Use uci `add` command to add new mount point, and index it with -1 as the last one.

```
uci add fstab mount
uci set fstab.@mount[-1].fstype='ext4'
uci set fstab.@mount[-1].uuid='824613c7-7771-4618-8813-3284e188ac82'
uci set fstab.@mount[-1].target='/mnt/Storage'
uci set fstab.@mount[-1].enabled='1'

uci commit fstab
/etc/init.d/fstab restart
```

### Export Storage Media as NFS Share

Export location for this share is `/mnt/Storage/Media`. Location is exported by puting it in the `/etc/exports` configuration file:

```
/mnt/Storage/Media  \
	prot.deeptek.lan(rw,sync,no_subtree_check,all_squash,insecure) \
	macbp.deeptek.lan(rw,sync,no_subtree_check,all_squash,insecure) \
	*.deeptek.lan(ro,async,no_subtree_check,all_squash,insecure) 
```

## Server Configuration

### Create Mount Points

```
mkdir -p /mnt/Media/TLnk
mkdir -p /mnt/Media/McBp

chown -R root.root       /mnt/Media
chmod -R u=rwX,g=rX,o=rX /mnt/Media
```

### Create Export Locations

```
mkdir -p /export/ProtMedia
mkdir -p /export/ElemMedia

chown -R root.root       /export
chmod -R u=rwX,g=rX,o=rX /export
```

### Bind Mount Data to Export Locations

Access is granted only to root/root or root/wheel users/groups.

```
bindfs -u 0 -g 0 -p 0644,a+X /home/ntaskovic/Media /export/ProtMedia
bindfs -u 0 -g 0 -p 0644,a+X /mnt/Elements/Media   /export/ElemMedia
```

### Export Prepared Locations

Locations are exported by putting them in `/etc/exports` configuration file:

```
/export/ProtMedia  *.deeptek.lan(fsid=100,ro,no_subtree_check,all_squash,insecure)
/export/ElemMedia  *.deeptek.lan(fsid=200,ro,no_subtree_check,all_squash,insecure)
```

#### Refresh Exported Locations

```
# Refreshes export locations
exportfs -r

# Lists all exported locations
exportfs -v
```

### Mount Exported NFS Shares

```
mount -t nfs tplink.deeptek.lan:/mnt/Storage/Media    /mnt/Media/TLnk
mount -t nfs macbp.deeptek.lan:/Users/ntaskovic/Music /mnt/Media/McBp
```

## MacOS Laptop Configuration

### Create Mount Points

```
sudo mkdir -p /mnt/Media/Prot
sudo mkdir -p /mnt/Media/Elem
sudo mkdir -p /mnt/Media/TLnk

sudo chown -R root.root       /mnt/Media
sudo chmod -R u=rwX,g=rX,o=rX /mnt/Media
```

### Export NFS Share

This line should be added to the `/etc/exports` file:

```
/Users/ntaskovic/Music -mapall=501:20 \
	prot.deeptek.lan(rw,sync,no_subtree_check,all_squash,insecure) \
	*.deeptek.lan(ro,async,no_subtree_check,all_squash,insecure)
```

### Mount Exported NFS Shares

```
sudo mount -t nfs prot.deeptek.lan:/export/ProtMedia    /mnt/Media/Prot
sudo mount -t nfs prot.deeptek.lan:/export/ElemMedia    /mnt/Media/Elem
sudo mount -t nfs tplink.deeptek.lan:/mnt/Storage/Media /mnt/Media/TLnk
```

## Links

* [Network File System (NFS)](https://wiki.openwrt.org/doc/howto/nfs.server)
* [NFS Server Setup](https://wiki.debian.org/NFSServerSetup)
* [Setup NFS Share on Debian](https://www.vultr.com/docs/setup-nfs-share-on-debian)
* [Configure NFS Server](https://www.server-world.info/en/note?os=Debian_8&p=nfs)
* [How to Setup USB Disk, NFS Server and Bittorrent on OpenWrt Attitude Adjustment and connect from OSX](https://gist.github.com/sindhus/f60a826b0e860fd3aa1a)
* [Network Filesystem (nfs) with OpenWrt](http://bredsaal.dk/network-filesystem-nfs-with-openwrt)
