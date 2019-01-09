Original firmware is based on OpenWrt, however when you backup the settings, these are not the nice .tar.gz files we're used to. After a few nights of analysis, I discovered that backup procedure follows the steps listed below.

Please refer to [scripts](https://github.com/acc-/tplink-archer-c2300/tree/master/scripts) for ready to use scripts converting between binary file (download from original firmware "Backup") and xml page (reflecting /config/ files structure)

The steps are:
1. downloads the current config from user-config nvram partition. File can be read with this command, outputting the content to cfg.bin:
```
nvrammanager -r cfg.bin -p user-config
```
2. decrypts and decompresses the file to xml format, command syntax:
```
openssl aes-256-cbc -d -K 2EB38F7EC41D4B8E1422805BCD5F740BC3B95BE163E39D67579EB344427F7836 -iv 360028C9064242F81074F4C127D299F6 -in cfg.bin | openssl zlib -d -out cfg.xml
```
3. converts xml structure to config/ files
4. removes accountmgnt and cloud_config files - these one store the credentials
5. recreates xml structure from files
6. compresses and crypts the file, command syntax:
```
openssl zlib -in newcfg.xml | openssl aes-256-cbc -K 2EB38F7EC41D4B8E1422805BCD5F740BC3B95BE163E39D67579EB344427F7836 -iv 360028C9064242F81074F4C127D299F6 -out newcfg.bin
```
7. calculates md5 binary file (16 bytes) of product name "Archer C2300", see these commands to get it:
```
root@AC2300:/root# cat /tmp/productinfo | grep product_name
product_name:Archer C2300

root@AC2300:/root# echo -n "Archer C2300" | md5sum
b37598ac5105ea9974fc6634a4c92a76 -
```
8. concatenates md5 file + newcfg.bin file into "mid.bin" file, syntax:
```
cat /tmp/product_name_md5_file /tmp/ori-backup-userconf.bin > /tmp/mid-backup-userconf.bin
```
9. compresses and encrypts the resulting file again, using the same AES keys:
```
openssl zlib -in /tmp/mid-backup-userconf.bin | openssl aes-256-cbc -K 2EB38F7EC41D4B8E1422805BCD5F740BC3B95BE163E39D67579EB344427F7836 -iv 360028C9064242F81074F4C127D299F6 -out /tmp/save-backup-userconf.bin
```

The output file /tmp/save-backup-userconf.bin is being served and downloaded by user.



BTW. AES keys are stored plaintext in lua file ;)
```
root@AC2300:~# ls -al /usr/lib/lua/luci/model/crypto.lua
-rwxr-xr-x    1 root     root          3671 Nov 21  2017 /usr/lib/lua/luci/model/crypto.lua

root@AC2300:~# strings /usr/lib/lua/luci/model/crypto.lua  | head -22
LuaQ
require
luci.sys
nixio
luci.util
module
luci.model.crypto
package
seeall
aes-256-cbc
openssl zlib -e %s | openssl
 -e %s
openssl
 -d %s %s | openssl zlib -d
 -e %s %s
 -d %s %s
-in %q
-k %q
-kfile /etc/secretkey
2EB38F7EC41D4B8E1422805BCD5F740BC3B95BE163E39D67579EB344427F7836
360028C9064242F81074F4C127D299F6
 -iv
```