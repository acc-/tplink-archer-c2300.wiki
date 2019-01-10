# Introduction
This section describes how to turn on remote ssh access with regular root user. You'll need serial adapter connected to perform these steps.

## Updating config xml to enable sys account login
Download Backup bin, convert to xml, update, convert to bin and upload using Restore functionality at web interface.
Modify the <dropbear> section to the one below. It differs from default by having `SysAccountLogin`=on
```
<dropbear>
<dropbear name="dropbear">
<RootPasswordAuth>on</RootPasswordAuth>
<Port>22</Port>
<PasswordAuth>on</PasswordAuth>
<SysAccountLogin>on</SysAccountLogin>
</dropbear>
</dropbear>
```

## Remounting / as read-write
```
mount / -o rw,remount
```

## Copying new dropbear binary
Transfer the new dropbear binary to `/usr/sbin` overwriting the old file (you can backup the old one first if you wish). The easiest way is to transfer the file via pendrive, which will be automatically mounted as /mnt/sd1 when you plug it into the router. Don't forget to `chmod +x /usr/sbin/dropbear` :)

## Accessing /etc read-write
Although you already have / mounted read-write, you don't have a real /etc (as it's copied during boot and mounted as ramfs). To do that, you need to mount original /
```
mkdir /tmp/root
mount -o bind / /tmp/root
```

Once done, edit `/tmp/root/etc/rc.local` and include the command to set root password. The example below sets root password to 'admin'
```
sed -i 's/root:x:0/root:$1$6fOOmpc6$I58ozowznZOkIRazKo6Bq0:16800/g' /etc/shadow
```

I personally created a /data/custom.sh:
```
#!/bin/sh
sed -i 's/root:x:0/root:$1$6fOOmpc6$I58ozowznZOkIRazKo6Bq0:16800/g' /etc/shadow
```

and modified `/tmp/root/etc/rc.local` file to call my script. This gives me the flexibility to modify my own boot scripts without remounting /etc partition. /data is always mounted read-write, so I can modify custom.sh script anytime. The content of my /etc/rc.local file is listed below.
```
root@AC2300:/data# cat /tmp/root/etc/rc.local
# Put your custom commands here that should be executed once
# the system init finished. By default this file does nothing.

tddp &

(/data/custom.sh | tee /data/custom.log) &

exit 0
```

## Enjoy
Reboot and pray to have a working router with ssh enabled over network :)