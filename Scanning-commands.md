ACK Scanning on Port 80

It is a good way to probe the existence of a firewall and its rule sets. If it finds a live host and an open port, it returns an RST response

```
hpin3 -A <target> -p 80
```
firewall and timestamp
```
hping3 -S 72.14.207.99 -p 80 --tcp-timestam
```