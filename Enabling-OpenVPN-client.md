# OpenVPN
Original OpenVPN binaries is quite old, v2.3.8. The new binary is v2.4.6. Download the files [here](https://github.com/acc-/tplink-archer-c2300)

Installation steps:
- replace /usr/sbin/openvpn
- extract openvpn-libs.tgz into /usr/lib
- replace /etc/init.d/openvpn
- prepare your openvpn client config via uci, sample commands below

## Sample OpenVPN client configuration
```
uci set openvpn.client="openvpn"
uci set openvpn.client.enabled='1'
uci set openvpn.client.client='1'
uci set openvpn.client.dev='tun'
uci set openvpn.client.proto='udp'
uci set openvpn.client.remote='MY_VPN_SERVER_NAME 1194'
uci set openvpn.client.nobind='1'
uci set openvpn.client.ca='/data/openvpn/ca.crt'
uci set openvpn.client.cert='/data/openvpn/client.crt'
uci set openvpn.client.key='/data/openvpn/client.key'
uci set openvpn.client.comp_lzo='yes'
uci set openvpn.client.persist_key='1'
uci set openvpn.client.persist_tun='1'
uci set openvpn.client.verb='3'
uci commit openvpn.client
```

To persist UCI configuration, the easiest is to perform `uci commit` command and then using web interface perform Backup, then Restore with the same file - this will store uci config permanently.