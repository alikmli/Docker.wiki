## Introduction ##

Docker containers and virtual machines are both ways of deploying applications inside environments that are isolated from the underlying hardware. The chief difference is the level of isolation.

The main difference between a virtual machine (VM) and a container is that a container does not require a kernel or a complete operating system. Instead, it borrows many things from the hardware layer. The benefit of this approach is that VM runs a complete operating system which incurs overhead, white containers do not. However, in VMs, isolation is very high.

Docker is easy to deploy and allows you to get the same environment for a project through image files. You can run your app without engaging the environment and versioning of dependencies.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/container-vms.webp)

## Docker Architecture ##

Docker leverages client/server architecture to manage containerized applications. At the heart of this architecture is the Docker daemon, which takes requests from the client and processes them to build, run, and distribute containers. The client and server can operate on the same machine or communicate through RESTful API, enabling developers to manage containers efficiently. so we have:

![](https://github.com/alikmli/Docker/blob/main/wiki_images/docker_arch.png)

Docker daemon provides all the functionality needed to:

* Pull and push images from an image registry
* Make copies of images in local container storage(GraphDB) and add layers to those containers
* Commit containers and remove local container images from the host repository
* Ask the kernel to run a container with the right namespace and cgroup, etc.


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

As we have mentioned so far:

* Compatibility of your software (version and libraries) with your operating system or environment is an issue, so we need a way to handle these compatibilities, and that is where Docker comes in.
* With Docker, we can run our components in an isolated environment called a container, so every component has its dependencies inside its container.
* To make components easily runnable for other developers, you need to set up Docker config.
* Components are in an isolated environment that uses a single kernel.
* The main responsibility of Docker is to manage its containers.

images are accessible throw the Docker registry. A Docker registry is a system for storing and distributing Docker images with specific names.

You can get an image using the following command:

```docker
docker pull hello-world
```
You can run an image using the "run" command. If you do not have the image, it will be downloaded automatically:
```docker
docker run hello-world
```
To see all images, you can use the following command:

```docker
docker images
```

To get a list of your containers, you can use the following command:

```docker
docker container ls -a
```

Now you can see all containers that are running by using the following command:

```docker
docker ps -a //all
```

You can run a command from an image using the following command:

```docker
sudo docker run busybox echo "from busyox ..."
```

You can run a command in interactive mode using the following command:

```docker
docker run -it busybox 
```

useful options for run command:

* -t, --tty :   Allocate a pseudo-TTY
*   -i, --interactive:   Keep STDIN open even if not attached
*    --rm:   Automatically remove the container when it exits

```docker
sudo docker run --rm -it busybox
```
Note that containers are isolated, and each of them is separate from another. If you save a file in a container, it will be removed when you exit from it.

You can run a command in a running container using the following command:

```docker
sudo docker exec eca430601cf1  touch sample.txt
```
Note that in the above command, the container must be running.

To stop a container, you can use the following command:

```docker
docker container stop <container-id>
```

Note that every container you run will exist on your PC, and you must delete them when you're finished using them.

You can  delete a container using :

```docker
sudo docker rm 9ed1ff50aa2e
```

You can  delete all of your containers with an exit status code using:

```bash
sudo docker container prune
```

Also, you can  delete images using :

```bash
sudo docker rmi hello-world
```