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

###  Docker File ###

A Docker image contains metadata that allows it to be run as a container. To create a Docker image, we first write a Dockerfile which consists of a series of instructions. We then build the Dockerfile, and the instructions are executed line by line. After the build process is complete, we have our Docker image, which can then be registered in a Docker registry or hub.

* FROM: a base image that will be used for the Docker image being built. It is the first instruction in a Dockerfile and is mandatory.
* COPY or ADD: Copies files and directories from the host into the Docker image.
* ENV: Sets environment variables in the image.
* EXPOSE: Informs Docker that the container will listen on the specified network ports at runtime.
* CMD or ENTRYPOINT: Specifies the command to run when the container starts up.
* RUN: Executes commands in a new layer on top of the current image and creates a new layer with the results.
* LABEL: Adds metadata to the image.

Each instruction in the Dockerfile creates a new layer in the final image, which allows Docker to cache the layers that have already been built and reuse them if possible. This can make the build process faster and more efficient. (it will increase the ci/cd process)

Consider bellow DockerFile : 

```docker
# syntax=docker/dockerfile:1
FROM ubuntu:18.04
LABEL org.opencontainers.image.authors="org@example.com"
COPY . /app
RUN make /app
RUN rm -r $HOME/.cache
CMD python /app/app.py
```

This Dockerfile contains four commands. Commands that modify the filesystem create a layer. The FROM statement starts out by creating a layer from the ubuntu:18.04 image. The LABEL command only modifies the image’s metadata and does not produce a new layer. The COPY command adds some files from your Docker client’s current directory. The first RUN command builds your application using the make command and writes the result to a new layer. The second RUN command removes a cache directory and writes the result to a new layer. Finally, the CMD instruction specifies what command to run within the container, which only modifies the image’s metadata, and does not produce an image layer.

The layers are stacked on top of each other. When you create a new container, you add a new writable layer on top of the underlying layers. This layer is often called the “container layer”. All changes made to the running container, such as writing new files, modifying existing files, and deleting files, are written to this thin writable container layer. The diagram below shows a container based on an ubuntu:15.04 image.


![](https://github.com/alikmli/Docker/blob/main/wiki_images/container-layers.jpg)


So in total The major difference between a container and an image is the top writable layer. All writes to the container that adds new or modified existing data are stored in this writable layer. When the container is deleted, the writable layer is also deleted. The underlying image remains unchanged. Because each container has its own writable container layer, and all changes are stored in this container layer, multiple containers can share access to the same underlying image and yet have their own data state. The diagram below shows multiple containers sharing the same Ubuntu 15.04 image.

![](https://github.com/alikmli/Docker/blob/main/wiki_images/sharing-layers.jpg)


***Creating A Dockerfile***

let's assume we have a simple App as below:

```py
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello World, From Container!!'
 
if __name__ == '__main__':
    app.run(debug=True,host='0.0.0.0')

```

After that for creating a docker image we need a docker file. our docker file can be someThing like this:

```docker
FROM python:3.9.17-alpine3.17 
RUN pip3 install flask
CMD [ "python3","/app01.py"]
COPY app01.py /app01.py
```

then we can make an image using the command bellow :

```docker
docker build -t flask-app .
```
and in the final stage, we can run this app using:

```docker
docker run  -p 5001:5000 flask-app
```
now u can log in to hub using:

```docker
sudo docker login
docker tag image-name username/app-name(image-name)
docker push username/app-name(image-name) -- tag name
```
