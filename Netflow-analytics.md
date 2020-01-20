# Netflow Analytics

## Tools 

In order to get the netflows for our analyzing we can use the next tools that will help us in this task:

+ Softflowd allows us to send the netflows according to our network data
+ Nfdump has the tools to get and process the netflow files that we have gotten from softflowd

**Settings**
```
sudo systemctl enable nfdump.service
```

## Port Scan Detection


## References
+ https://www.securityartwork.es/2019/02/26/analizando-nuestra-red-iv/#more-27645
+ https://mattjhayes.com/2018/08/19/collecting-netflow-with-nfcapd-and-nfdump/