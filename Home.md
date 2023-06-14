## Introduction ##

Docker containers and virtual machines are both ways of deploying applications inside environments that are isolated from the underlying hardware. The chief difference is the level of isolation.

The main difference between a virtual machine (VM) and a container is that a container does not require a kernel or a complete operating system. Instead, it borrows many things from the hardware layer. The benefit of this approach is that VM runs a complete operating system which incurs overhead, white containers do not. However, in VMs, isolation is very high.

Docker is easy to deploy and allows you to get the same environment for a project through image files. You can run your app without engaging the environment and versioning of dependencies.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/container-vms.webp)

## What is a container? ##

Simply put, a container is a sandboxed process on your machine that is isolated from all other processes on the host machine. 

So a container is :

* Is a runnable instance of an image. You can create, start, stop, move, or delete a container using the DockerAPI or CLI.
* Can be run on local machines, virtual machines, or deployed to the cloud.
* Is portable (can be run on any OS).
* Is isolated from other containers and runs its own software, binaries, and configurations.

## What is a container image? ##

When running a container, it uses an isolated filesystem. This custom filesystem is provided by a container image. Since the image contains the container’s filesystem, it must contain everything needed to run an application - all dependencies, configurations, scripts, binaries, etc. The image also contains other configurations for the container, such as environment variables, a default command to run, and other metadata.

So A Docker image is a file used to execute code in a Docker container. Docker images act as a set of instructions to build a Docker container, like a template. Docker images also act as the starting point when using Docker. An image is comparable to a snapshot in virtual machine (VM) environments.

## Docker image use cases ##

A Docker image has everything needed to run a containerized application, including code, config files, environment variables, libraries, and runtimes. When the image is deployed to a Docker environment, it can be executed as a Docker container. The docker run command creates a container from a specific image.

Docker images are a reusable asset -- deployable on any host. Developers can take the static image layers from one project and use them in another. This saves the user time because they do not have to recreate an image from scratch.

## Docker container vs. Docker image ##

A Docker container is a virtualized runtime environment used in application development. It is used to create, run and deploy applications that are isolated from the underlying hardware. A Docker container can use one machine, share its kernel and virtualize the OS to run more isolated processes. As a result, Docker containers are lightweight.

A Docker image is like a snapshot in other types of VM environments. It is a record of a Docker container at a specific point in time. Docker images are also immutable. While they can't be changed, they can be duplicated, shared, or deleted. The feature is useful for testing new software or configurations because whatever happens, the image remains unchanged.

Containers need a runnable image to exist. Containers are dependent on images because they are used to construct runtime environments and are needed to run an application.

People who own software can containerize their apps and share them on Docker Hub. To access these images, you can visit Docker Hub.

## Setting up Environment and using Docker ##

for start you can install docker using docker website instructions.
