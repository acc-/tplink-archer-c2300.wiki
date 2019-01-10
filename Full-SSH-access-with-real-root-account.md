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
transfer the new dropbear binary to /usr/sbin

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

## Enjoy
Reboot and pray to have a working router with ssh enabled over network :)