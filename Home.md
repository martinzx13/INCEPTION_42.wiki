Welcome to the INCEPTION_42 wiki!

In this page I will try to put all my knowledge and learnings from this project. 

First of all all of this concepts of docker, and containers and images, is all new for me.
so I start with the simplest part of what is Docker. 

Docker is an open-source platform that automates the deployment, scaling, and management of applications using containerization. Containers are lightweight, portable, and self-sufficient units that include everything needed to run a piece of software, including the code, runtime, libraries, and system tools.

 Key Concepts of Docker

    Docker Engine:

        The core part of Docker that provides the ability to create and run containers. It consists of a server (dockerd), a REST API, and a command-line interface (docker).

    Images:

        Immutable, read-only templates that contain the application code, libraries, and dependencies needed to run an application. Images are built from Dockerfiles and serve as a blueprint for containers.

    Containers:

        Lightweight, portable, and isolated environments that run applications. Containers are created from Docker images and share the host operating system's kernel, making them efficient and fast.

    Dockerfile:

        A text file that contains a set of instructions for building a Docker image. Each instruction in a Dockerfile creates a new layer in the image.

    Docker Compose:

        A tool for defining and running multi-container Docker applications. You use a docker-compose.yml file to configure your application's services, networks, and volumes.

    Volumes:

        Persistent storage that can be shared between containers or with the host machine. Volumes are used to store data that should not be lost when a container stops or is removed.

    Networks:

        Docker provides networking features that allow containers to communicate with each other and the outside world. Docker networks can be created and managed to suit different needs, such as isolated networks for security or bridge networks for simplicity.

    Registry:

        A storage and distribution system for Docker images. Docker Hub is the default public registry where you can find and share Docker images. Private registries can also be set up for proprietary applications.

    Environment Variables:

        Variables that are passed to a container to customize its behavior. They are used to configure settings like database credentials, API keys, or other application-specific data.

    Docker Compose File (docker-compose.yml):

        A YAML file that defines the services, networks, and volumes for a multi-container Docker application. It allows you to manage and orchestrate multiple containers easily.

How Docker Works

    Building an Image:

        You write a Dockerfile with the necessary instructions to build your application.

        You use the docker build command to create an image from the Dockerfile.

    Running a Container:

        You use the docker run command to create and start a container from an image.

        The container runs as an isolated process on the host machine.

    Managing Containers:

        Docker provides various commands to manage containers, such as docker ps to list running containers, docker stop to stop a container, and docker rm to remove a container.

    Networking:

        Docker automatically creates a bridge network for containers to communicate. You can also create custom networks and connect containers to them.

    Persistent Storage:

        You can create volumes and mount them to containers to ensure data persistence.

Useful Commands

    docker build -t <image_name> . - Build an image from a Dockerfile.

    docker run -d -p <host_port>:<container_port> <image_name> - Run a container in detached mode with port mapping.

    docker ps - List running containers.

    docker stop <container_id> - Stop a running container.

    docker rm <container_id> - Remove a container.

    docker-compose up -d - Start all services defined in docker-compose.yml in detached mode.

    docker-compose down - Stop and remove all containers defined in docker-compose.yml.

Understanding these concepts will give you a strong foundation to start working with Docker and set up your project. 

Docker Images

Imagine you have a recipe book. Each recipe in the book tells you how to make a delicious dish, like cookies or spaghetti. A Docker image is like one of these recipes. It has all the instructions and ingredients (software, libraries, etc.) you need to make something special (your application).
Docker Containers

Now, let's say you actually follow the recipe and bake some cookies. The cookies you made are like a Docker container. They are real, running things created from the recipe (Docker image). Containers are the actual instances of the applications running, just like the cookies you can eat.
Dockerfile

A Dockerfile is like writing your own special recipe in the recipe book. It tells the oven (Docker) exactly how to make the cookies (application). You write down all the steps and ingredients needed to create your Docker image.
Docker Compose

Imagine you want to throw a big party, and you need to make lots of different dishes—cookies, spaghetti, and lemonade. Docker Compose is like a party planner. It helps you organize all the recipes (Docker images) and make sure they are all prepared at the right time, in the right way. You create a special list (docker-compose.yml) that tells Docker Compose what dishes to make and how they should all work together.

So, in summary:

    Docker Images = Recipes in a cookbook.

    Docker Containers = The actual cookies you bake.

    Dockerfile = The special recipe you write down.

    Docker Compose = The party planner that organizes all the dishes for your party.

