# Network Commands on Linux

## List and modify Network Interaces
```
ip link
```

## View IP addresses assigned to Network Interfaces

```
ip addr

```

## Set IP addresses on Network Interfaces
```
ip addr add 192.168.1.10/24 dev ethd

```

## View Routing Table
```
ip route $ route

```

## Add entry to the Routing Table
```
ip route add 192.168.1.0/24 via 192.168.2.1

```

## Check if IP Forwarding is enabled on a host
```
cat /proc/sys/net/ipva/ip_forward

```
