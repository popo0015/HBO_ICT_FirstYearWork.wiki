# Docker

* [Containers](#Containers)
* [Multi-container applications](#Multi-container-applications)
* [Persist your data between containers](#Persist-your-data-between-containers)
* [Containerize your application](#Containerize-your-application)

**Docker:** It is a set of platform as a service products that use OS-level virtualization to deliver software in packages called containers. The service has both free and premium tiers. The software that hosts the containers is called Docker Engine.

**WSL:** Windows Subsystem for Linux is a feature of Microsoft Windows that allows developers to run a Linux environment without the need for a separate virtual machine or dual booting. There are two versions of WSL: WSL 1 and WSL 2.

**Ubuntu:** Ubuntu is a Linux distribution based on Debian and composed mostly of free and open-source software. Ubuntu is officially released in multiple editions: Desktop, Server, and Core for Internet of things devices and robots.

We will use it in the 4th block for the IT Development portfolio. And it is quite a useful platform for you to start using.

How to install Docker (specifically on Windows).
1. Download WSL
* Open your terminal as an admin
* Type `wsl --install`
* It should directly install Ubuntu with it as well
![Screenshot 2024-04-18 114449](https://github.com/popo0015/HBO_ICT_FirstYearWork/assets/140910613/4734e8d0-0f55-453a-9b02-343549b24b64)
* Restart your laptop

2. Set up Ubuntu
* Open the Ubuntu application - it is a terminal
* It will require you to add your new username and password
![Screenshot 2024-04-18 115303](https://github.com/popo0015/HBO_ICT_FirstYearWork/assets/140910613/4f13b267-3c8d-4a91-9485-7ad181e3aa09)

3. Install Docker
* Using this [website](https://www.docker.com/products/docker-desktop/) install Docker
* Then create an account and log in from the desktop version
* In the Settings icon -> Resources -> WSL Integration you have to tick Ubuntu
![image](https://github.com/popo0015/HBO_ICT_FirstYearWork/assets/140910613/36854cf3-92f1-4e52-bc39-304ce7d2426a)

# Some Docker Information
## Containers
A Docker container is a standardized, encapsulated environment that runs applications. A container is managed using the Docker API or CLI. It is a process created from an image (blueprint). A Docker image is a read-only template used to build containers. Images are used to store and ship applications. SIMPLY SAID Containers are an isolated environment to run any code. Docker isolates all content, code, and data in a container from your local filesystem. This means, that when you delete a container within Docker Desktop, all the content within it is deleted.

![image](https://github.com/popo0015/HBO_ICT_FirstYearWork/assets/140910613/395759da-5609-41d5-a78c-808b45b87233)


* `cd ~` - This takes you to your home directory, which is typically /home/your_username/, where your_username is your WSL username - here you can clone the repo you want
* Cloning a repository happens in the same manner, but this time you run the `git clone` command in the Ubuntu terminal.
* Then you have to specify the container's name - `cd welcome-to-docker` if you want to work in this folder in the terminal.
* To open this repo in an IDE - there is a `Remote Development` option - there you need to make the connection to WSL and you can visualize your folder there. It will be in `\\wsl.localhost\Ubuntu\home\your-user-name\welcome-to-docker`. Then your IDE will reboot and it will open your repo in a separate window that now is running your repo on Linux.
* A `Dockerfile` is needed for a project to be run in Docker (to create an image). Here is an example `Dockerfile`:
```sh
# Start your image with a node base image
FROM node:18-alpine

# The /app directory should act as the main application directory
WORKDIR /app

# Copy the app package and package-lock.json file
COPY package*.json ./

# Copy local directories to the current local directory of our docker image (/app)
COPY ./src ./src
COPY ./public ./public

# Install node packages, install serve, build the app, and remove dependencies at the end
RUN npm install \
    && npm install -g serve \
    && npm run build \
    && rm -fr node_modules

EXPOSE 3000

# Start the app using serve command
CMD [ "serve", "-s", "build" ]
```
* You need to run a `build` command in the terminal. This command builds a Docker image with the tag `welcome-to-docker` from the `Dockerfile` in the current directory:
```sh
docker build -t welcome-to-docker .
```
* To run the app you need to use the following command:
```sh
docker run -d -p 8088:3000 --name welcome-to-docker welcome-to-docker
```
_-d_ runs the container in detached mode (in the background). <br>
_-p 8088:3000_ maps port 3000 inside the container (Linux) to port 8088 on your host machine (Windows). This allows you to access the application via port 8088 on your localhost -> `http://localhost:8088/`). <br>
_--name welcome-to-docker_ gives your running container a name, making it easier to reference.). <br>
_welcome-to-docker_ at the end specifies the image to use.

OR you can directly run it from Docker Desktop. Once the build is complete, an image will appear in the Images tab. Select the image name to see its details. Select Run to run it as a container. In the Optional settings remember to specify a port number (something like 8089 - the port that you will use in Windows to access the application). 
* When you're done, you can stop the container with:
```sh
docker stop welcome-to-docker
```

## Multi-container applications
Imagine how great it would be if a tool could start multiple containers with a single command. That tool is Docker Compose. A key document to review is `compose.yaml` file - this file tells Docker how to run your application.
An important command you need to run in the terminal is `docker compose up -d`. This command builds and runs all the services listed in the compose file.
* if you want to view real-time changes to your application you can run `docker compose watch`.

## Persist your data between containers
Sometimes you may want to persist data that a container generated. This is when you can use volumes. In other words, if you want to persist data even after a container is deleted, you can use a volume. A volume is a location in your local filesystem, managed by Docker. To add a volume to your project, simply go to the `compose.yaml` file and uncomment the the volumes lines, for example:
```sh
todo-database:
    # ...
    volumes:
      - database:/data/db
                      
# ...
volumes:
  database:
```
Now, no matter how often you delete and restart the container, your data is persisted and accessible to any container on your system by mounting the database volume. Docker will check for a volume and create one if there is none present.

## Containerize your application
When working with containers, you usually need to create a `Dockerfile` to define your image and a `compose.yaml` file to define how to run it.

To help you create these files, Docker has a command called `docker init`. Run this command in a project folder, and Docker will create all the required files needed. `docker init` walks you through a few questions to configure your project with sensible defaults. Once you have answered all the questions, you may run `docker compose up` to run your project. There is a chance, however, that the `Dockerfile` and `compose.yaml` file created for your project need additional changes. In this case, you may need to look up the [Dockerfile reference⁠](https://docs.docker.com/engine/reference/builder/) and [Compose file reference⁠](https://docs.docker.com/compose/compose-file/) in Docker's documentation.