
### Introduction ###

one of the main needs for containerized apps that interact with functions and services on external systems such as VMs and physical servers.

Docker networking is based on an open-source pluggable architecture called the Container Network Model(CNM). libnetwork is Docker’s real-world implementation of the CNM, and it provides all of Docker’s core networking capabilities. Drivers plug into libnetwork to provide speciﬁc network topologies.

### The Big Picture ###

At the highest level, Docker networking comprises three major components:

* ****The Container Network Model (CNM):**** Docker CNM is the design speciﬁcation. It outlines the fundamental building blocks of a Docker network.
* ****libnetwork:**** libnetwork is a real-world implementation of the CNM, and is used by Docker. It’s written in Go and implements the core components outlined in the CNM.
* ****Drivers:**** Drivers extend the model by implementing speciﬁc network topologies such as VXLAN overlay networks.

Let's dive into these three components.

### The Container Network Model (CNM) ###

The CNN Architecture consists of three major building blocks: 

![](https://github.com/alikmli/Docker/blob/main/wiki_images/cnn01.png)


* ****Sandboxes:**** It is an isolated network sta. It includes; Ethernet interfaces, ports, routing tables, and DNS conﬁg.

* ****Endpoints:**** An endpoint connects a container to a network. Each container can have one or more endpoints that link it to different networks. Endpoints are associated with sandboxes and are responsible for managing the container's access to the network, including IP address assignment, DNS resolution, and connectivity.

* ****Networks:**** Networks in CNM are essentially a collection of endpoints. They define the scope within which containers can communicate. Different types of networks (such as bridge, overlay, macvlan, etc.) can be created to facilitate communication between containers on the same network or across different networks.


In summary, the Container Network Model is all about providing networking to containers. The below picture shows how CNM components relate to containers — sandboxes are placed inside containers to provide network connectivity.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/cnn02.png)

Container A has a single interface (endpoint) and is connected to Network A. Container B has two interfaces (endpoints) and is connected to Network A and Network B.  The two containers will be able to communicate because they are both connected to Network A. However, the two endpoints in Container B cannot communicate with each other without the assistance of a Layer 3 router. It’s also important to understand that endpoints behave like regular network adapters, meaning they can only be connected to a single network. Therefore, if a container needs to connect to multiple networks, it will need multiple endpoints.

Note: The network stacks of Containers are completely isolated at the OS level via the sandboxes.

Note: CNM Utilizes Network Namespaces, When Docker creates a container, it utilizes network namespaces to isolate the container's networking environment. Each container gets its own network namespace, which means that the container has its own set of network interfaces, IP addresses, routing tables, etc., isolated from other containers and the host, so CNM utilizes The Network namespace to implement its networking functionality within Docker.

***Libnetwork***

Libnetwork serves as Docker's networking library, implementing the Container Network Model (CNM) and providing a standardized interface for managing container networking. As the CNM implementation, it enables Docker to create, maintain, and manage networks, endpoints, and sandboxes, allowing containers to communicate both internally and externally. Acting as an abstraction layer, Libnetwork facilitates the seamless integration of diverse networking solutions through network plugins, enabling users to extend Docker's networking capabilities with custom functionalities or third-party solutions. Its dynamic configuration capabilities empower users to create and modify networks on the fly without disrupting running containers, offering flexibility and ease in managing complex network architectures within Docker environments.

Libnetwork contains codes of core docker networking. Due to this, it provides the following functions:

* Native Service Discovery
* Ingress-based Container Load Balancing
* Control Plane & Management Plane Function

***Drivers***

Drivers are responsible for the data plane of containers.  For example, connectivity and isolation is all handled by drivers. So is the actual creation of networks. The relationship is shown in:


![](https://github.com/alikmli/Docker/blob/main/wiki_images/drivers.png)

Docker ships with several built-in drivers, known as native drivers or local drivers. Each driver is in charge of the actual creation and management of all resources on its networks. For example, an overlay network called “prod-fe-cuda” will be owned and managed by the overlay driver. it means the overlay driver will be invoked for the creation, management, and deletion of all resources on that network.

### Networks ### 

The following networks are available to you by default when you install docker on your computer, and we will explain here:

* Bridge 
* Host 
* Macvlan
* None

We can see the list of networks in our container using :

```docker
docker network ls
```

also, we can inspect our networks using the:

```docker
docker inspect bridge (or docker network inspect bridge)
```

#### Bridge ####

Docker creates single-host bridge networks with the built-in bridge driver. By default, this is the network
that all new containers will be connected to unless you override it on the command line with the --network ﬂag.

Here is how the default bridge network looks like:


![](https://github.com/alikmli/Docker/blob/main/wiki_images/bridge.jpg)


Within the Docker environment, the Docker host possesses the capability to communicate with all containers using their IP addresses. This communication is facilitated through the presence of the default bridge network, identifiable as 'docker0', which is observable and accessible on the host machine. we can see it using:

```docker
ip address show|grep "docker0"

-- docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> ... state DOWN  . . . 
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
```

During initialization, the Docker engine autonomously identifies an available network subnet on the host system, typically allocated within the 172.17.0.0/16 range, and designates the initial IP address of that network (commonly 172.17.0.1) to the default bridge, docker0. This network infrastructure enables seamless interaction between the Docker host and its containers via their unique IP addresses, forming a fundamental framework for communication within the Docker ecosystem.

Note: state is DOWN when there are no running containers attached to this network interface/bridge.  

Now: Run containers which will automatically be connected to the default bridge, like so:

```docker
docker run --rm  -d  -it  --name bridgeBox busybox
```
Now Inspect the bridge:

```docker
docker network inspect bridge
...
--   "Containers": {
            "a77216eb641faf79af36f1c7384c52625dd07936709f8036c5cc51e3101f0fcc": {
                "Name": "bridgeBox",
                "EndpointID": "07c33f04cff6439ecc4945b1e96b45bdf152adc80447db38cfadc37887fac059",
                "MacAddress": "02:42:ac:11:00:02",
                "IPv4Address": "172.17.0.2/16",
                "IPv6Address": ""
            }
        },
...
```

##### The veth interfaces #####

When containers are started and connected to bridge networks in Docker (or similar containerization platforms), a pair of virtual Ethernet devices known as a veth pair is created to facilitate networking.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/vth.jpg)

Here's how it typically works:

* eth0 inside the Container: One end of the veth pair is assigned to the container itself and appears as the eth0 interface within the container's network namespace. This interface handles the container's networking, including IP addressing, routing, and connectivity within the container.

```docker
docker exec a77216eb641f ip address show|grep "eth*"
```

* vethX connected to the Bridge: The other end of the veth pair is connected to the bridge network (e.g., the default docker0 bridge in Docker). This end of the veth pair is named something like vethX, where X is a randomly generated string or identifier. This veth interface represents the container's connection to the bridge and allows communication between the container and other entities connected to the same bridge, such as other containers or the host system.

```docker
ip address show|grep "veth*"
```

These veth pairs act as a communication channel, with one end residing inside the container's network namespace and the other end connected to the bridge network. They enable networking between containers and the external world by routing traffic between the container and the bridge network, allowing for inter-container communication and connectivity with the host and external networks.

##### Port Mapping #####

So far, we’ve said that containers on bridge networks can only communicate with other containers on the same network. However, you can get around this using port mappings. Port mappings let you map a container to a port on the Docker host. Any traﬃc hiting the Docker host on the conﬁgured port will be directed to the container. 

for example, we can access MySQL using port mapping and our initial data using:

```docker
docker run -d --env="MYSQL_ROOT_PASSWORD=password" --publish 6603:3306 \
--volume="/home/star/sakila.sql:/docker-entrypoint-initdb.d/data.sql" mysql

mysql -u root -p -h localhost -P 6603
```

Note: Mapping ports like this works, but it’s clunky and doesn’t scale. For example, only a single container can bind to any port on the host. this means no other containers on that host will be able to bind to port 6603. this  is one of the reason’s that single-host bridge networks are only useful for local development and very small applications.

##### User-defined" bridge network #####

Users can create their own docker network. It has certain advantages, most importantly service discovery.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/user_bridge.png)

```docker
docker network create mynet
docker network ls
docker network inspect mynet
--         "Subnet": "172.18.0.0/16",
                "Gateway": "172.18.0.1"
```
Also, It should show up as a network interface on the host with the name br-<random-string>.

Now you can run a container and connect it on this network you created just now:

```docker
ocker run --rm  -d  -it --name bridge-01 --network mynet  busybox
docker inspect mynet
```

you can disconnect the container from this network using: 

```docker
docker network disconnect mynet bridge-01
```

Also, you can delete the Network using:

```docker
docker network rm mynet
docker network ls
```
#### Host ####

The Docker "host" network mode is a networking option that allows a container to share the network namespace with the Docker host. When a container is launched with the --network=host flag, it bypasses the Docker networking isolation and directly uses the network stack of the Docker host.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/host.png)

So :
* Container’s network stack is not isolated from the Docker host
* No veth pairs are created on the host. All network interfaces of the host are visible inside the container.
* All routing of the host computer is visible inside the container.
* No IP address is allocated to the container, it shares it with the host.
* Useful to optimize performance, as it does not require NAT between host and container. No “userland-proxy” is created for each port of the container.

```docker
docker run --rm  -d  -it --name bridge --network host busybox
```

#### MACVLAN ####

Connecting containerized applications to external systems and physical networks is crucial for their functionality. Imagine an application that's partly in containers and partly on non-containerized systems, existing on traditional physical networks and VLANs. In this scenario, the containerized parts of the application require a means to communicate with the non-containerized components that are still operating on these established physical networks and VLANs. This connectivity ensures that the different parts of the application, whether containerized or not, can exchange data and work together seamlessly.

The built-in MACVLAN driver was created with this in mind. It makes containers ﬁrst-class citizens on the existing physical networks by giving each one its own MAC address and IP address. We show this in the Figure below.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/macvlan.png)

On the positive side, MACVLAN performance is good as it doesn’t require port mappings or additional bridges you connect the container interface to the host interface (or a sub-interface). However, on the negative side, it requires the host NIC to be in promiscuous mode, which isn’t always allowed on corporate networks and public cloud platforms. So MACVLAN is great for your corporate data center networks (assuming your network team can accommodate promiscuous mode), but it might not work in the public cloud.

For using this network we create a new Docker network with the macvlan driver. However, the macvlan driver needs us to tell it a few things about the network we’re going to associate it with. things like:

* Subnet info
* Gateway
* Range of IPs it can assign to containers
* Which interface or sub-interface on the host to use

The following command will create a new MACVLAN network:

```docker
docker network create -d macvlan --subnet=192.168.1.2/24 --ip-range=192.168.1.0/25\ 
--gateway=192.168.1.1 macvlan100
```

Note: We also used the --ip-range ﬂag to tell the MACVLAN network which sub-set of IP addresses it can assign to containers. This range of addresses must be reserved for Docker and not in use by other nodes or DHCP servers, as there is no management plane feature to check for overlapping IP ranges.

The macvlan100 network is ready for containers, so let’s deploy one with the following command.

```docker
docker run --rm  -d  -it --name bridge-01 --network macvlan100  busybox
```

Note: we can have different VLANs and our containers will connect to them.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/vlans.jpg)

MACVLAN uses standard Linux sub-interfaces, and you have to tag them with the ID of the VLAN they will connect to. (we can use -o parent=eth0.100 option)

#### None ####

In this type, the container networking is completely disabled. No IP, No egress & no ingress traffic. Only loopback device is available and No veth pairs are created on the host. Port-mapping does not take effect. “-p”, and “-P” options are ignored. This type will be used as a security sandbox, to test something in complete isolation.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/none.png)

Let's run a container by connecting it to the "none" network:
```docker
docker run --rm  -d  -it --name bridge-01 --network none  busybox
docker exec bridge-01 ip address show 
```

### Service Discovery ###
 
 As well as core networking, libnetwork also provides some important network services. Service discovery allows all containers to locate each other by name. The only requirement is that they be on the same network.

Under the hood, this leverages Docker’s embedded DNS server and the DNS resolver in each container. Figure below shows container “c1” pinging container “c2” by name.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/dns.png)

Let’s step through the process.

* Step 1: The ping c2 command invokes the local DNS resolver to resolve the name “c2” to an IP address.
All Docker containers have a local DNS resolver.
* Step 2: If the local resolver doesn’t have an IP address for “c2” in its local cache, it initiates a recursive
query to the Docker DNS server. the local resolver is pre-conﬁgured to know how to reach the Docker
DNS server.
* Step 3: the Docker DNS server holds name-to-IP mappings for all containers created with the --name or
--net-alias ﬂags. this means it knows the IP address of container “c2”.
* Step 4: the DNS server returns the IP address of “c2” to the local resolver in “c1”. It does this because the two containers are on the same network — if they were on diﬀerent networks this would not work.
* Step 5: the ping command issues the ICMP echo request packets to the IP address of “c2”.

Every container starting with the --name ﬂag will register its name and IP with the Docker DNS service. it means all containers and service replicas can use the Docker DNS service to ﬁnd each other.

However, service discovery is network-scoped. this means that name resolution only works for containers and Services on the same network. If two containers are on different networks, they will not be able to resolve each other.

you can also you the following options:

* --dns ﬂag: lets you specify a list of custom DNS servers to use in case the embedded Docker DNS server
cannot resolve a query.
* --dns-search: add custom search domains for queries against unqualiﬁed names (i.e. when the query
is not a fully qualiﬁed domain name).

```docker
docker run --rm  -d  -it --name bridge-02 --dns=8.8.8.8\
 --dns-search=nigelpoulton.com busybox
```

Note: The default bridge network in Docker does not support service discovery by name. Containers on the default bridge network can't resolve each other's names directly using Docker's DNS service.

for this first, run two containers using the below command:
```docker
docker run --rm  -d  -it --name bridge-01  busybox
docker run --rm  -d  -it --name bridge-02 busybox
```

now you can acquire the IP address of two containers using:
```docker
docker inspect bridge-01|grep "IPAddress"
docker inspect bridge-02|grep "IPAddress"
```

in the last step, you ping containers in each other using the IP address and their names.

```docker
docker exec bridge-01 ping bridg-02
#ping: bad address 'bridg-02'
docker exec bridge-01 ping 172.17.0.3
#PING 172.17.0.3 (172.17.0.3): 56 data bytes
```

Note: All containers on any docker (bridge) network, are accessible from the host on the network layer.

### Container networks ###

In addition to user-defined networks, you can attach a container to another container's networking  directly.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/nc.png)


The container being joined does not have an IP of it’s own. It joins the IP/network namespace of the main container and No extra veth interfaces are created on the host for the joining containe

Fist we will run an mysql container then another container will join it's network.

```docker
docker run -it -d -e MYSQL_ROOT_PASSWORD=password --name mysql mysql
docker run -d -it --name box-01  --network container:mysql  busybox
```

no let's try :

```docker
docker inspect box-01
docker exec box-01 ping 8.8.8.8
```

