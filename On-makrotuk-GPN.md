1. wg iface
```
/interface/wireguard/add \
    name=wg-vpn \
    private-key="PrivateKey" \
    listen-port=0 \
    disabled=no
```

2. wg peer
```
/interface/wireguard/peers/add \
    interface=wg-vpn \
    public-key="PublicKey" \
    preshared-key="PresharedKey" \
    endpoint-address=Endpoint \
    endpoint-port=EndpointPort\
    allowed-address=0.0.0.0/0 \
    persistent-keepalive=25
```

3. ip addr bound to wg iface
```
/ip/address/add \
    address=Address \
    interface=wg-vpn \
    network=AddressNet
```

