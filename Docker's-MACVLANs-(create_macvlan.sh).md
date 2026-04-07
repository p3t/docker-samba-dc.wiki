# We need ports – many ports
A active directory DC has to be registered as “Domain Name Service” (DNS) in the network, which requires that the docker-container needs to be accessible via a public IP address, also it needs a lot of ports to be accessible.

I found the following options to do that:

- Run the container in my host-network
- Manually create a new network interface on my host, assign a static IP and route the traffic to my container
- Let docker do the job by using a “[macvlan](https://docs.docker.com/network/macvlan/)” network

The macvlan option seemed to me the most appealing one, as it should work without explicit port-mappings and generates no port-conflicts like the host-network.

# Creating a macvlan-network
Make sure your DHCP server does not use the address range which you plan to use for your containers
Create a new macvlan-bridge network:
```shell
docker network create –d macvlan –o parent=eth0 \
    --subnet 192.168.2.0/24 \
    --gateway 192.168.2.1 \
    --ip-range 192.168.2.160/30 \
    --aux-address “host=192.168.2.160” \
    my-macvlan
```

- eth0 is your network interface
- subnet is the same as you choose for your network in e.g. in your fritzbox router
- gateway the gateway address (usually your router’s address)
- ip-range The range of IP address which can be assigned by docker (not your DHCP) to the containers
- aux-address Auxillary addresses – reserved and not to be used by docker – we come to that later.

There is some [experimental approach](https://gist.github.com/nerdalert/3d2b891d41e0fa8d688c) for receiving an IP address from DHCP but this is not really need for my domain controller.

Now just run your container, e.g.:
```shell
      docker run --rm –d –network my-macvlan --name nginx \
        --hostname nginx \
        --ip 192.168.2.162 \
        --mac-address aa:bb:cc:ee:44:55 \
        nginx:alpine
```

You can check the docker network if the container appears:
```shell
  docker network inspect my-macvlan
```

Check if the nginx can reach your router (you need the alpine-version of nginx for “ping”):
```
  docker exec nginx ping –c 4 192.168.2.1
```

Latest, after the ping, the container should also appear in the active connections of your router’s UI

## No access to the container's IP from the host
You will notice that you cannot reach the nginx from the host where you started it – this is due to the nature of the vlan, which is not accessible through the interface where it is bridged to.

In order to overcome this limitation you can create a new sub-interface on the host and route all requests to this IP range through this interface (and here the aux-address comes into play, as this one is now assigned to this sub-interface):
```shellscript
    sudo ip link add eth0.160 link eth0 type macvlan mode bridge
    sudo ip addr add 192.168.2.160/32 dev eth0.160 
    sudo ip link set eth0.160 up
    sudo ip route add 192.168.2.160/30 dev eth0.160  
```
And voila, you can access nginx e.g. via curl 192.168.2.162 from the host — awesome! ;-)

## Limitations:
You cannot have more than one macvlan bridge network per parent-interface. In order to overcome this limitation you can create a [802.1q trunk bridge mod macvlan](https://docs.docker.com/network/macvlan/#8021q-trunk-bridge-mode) – but for me at home this did not work, as my fritzbox is not a vlan capable router so I could not configure the proper vlan-routings.

# Conclusion
Macvlans are a great feature in docker networking. Using them for assigning my containers a public IP will help me a lot for playing arround with my own virtual infrastructure at home.

# Extended example:
[See the create_macvlan.sh](https://github.com/p3t/docker-samba-dc/blob/master/examples/create_macvlan.sh)