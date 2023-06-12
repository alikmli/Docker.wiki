## Introduction ##

Docker containers and virtual machines are both ways of deploying applications inside environments that are isolated from the underlying hardware. The chief difference is the level of isolation.

The main difference between a virtual machine (VM) and a container is that a container does not require a kernel or a complete operating system. Instead, it borrows many things from the hardware layer. The benefit of this approach is that VM runs a complete operating system which incurs overhead, white containers do not. However, in VMs, isolation is very high.

Docker is easy to deploy and allows you to get the same environment for a project through image files. You can run your app without engaging the environment and versioning of dependencies.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/container-vms.webp)