I have Openstack configured and usable on my physical server in the Freeman lab. It needs to be able to support Windows boxes.

- Enable IP forwarding on my linux box hosting microstack
`sysctl -w net.ipv4.ip_forward=1`
edit sysctl.conf 
`net.ipv4.ip_forward = 1`