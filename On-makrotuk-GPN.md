
1. wg iface
```
/interface/wiregurd/add \
    name=wg0 \
    private-key="PrivateKey" \
    listen-port=0 \
    disabled=no
```

2. wg peer
```
/interface/wiregurd/peers/add \
    interface=wg0 \
    public-key="PublicKey" \
    preshared-key="PresharedKey" \
    endpoint-address=Endpoint \
    endpoint-port=EndpointPort\
    allowed-address=0.0.0.0/0 \
    persistent-keepalive=25
```

3. ip addr bound to wg0
```
/ip/address/add \
    address=Address \
    interface=wg-vpn \
    network=AddressNet
```
4. wg iface to WAN list
5. set prio for dhcp route to 10 /ip/dhcp client/default route distance
6. add default route for wg0 prio 1
7. add routes to dns
