# Docker

* [Containers](#Containers)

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
A Docker container is a standardized, encapsulated environment that runs applications. A container is managed using the Docker API or CLI. It is a process created from an image (blueprint). A Docker image is a read-only template used to build containers. Images are used to store and ship applications. SIMPLY SAID Containers are an isolated environment to run any code.

![image](https://github.com/popo0015/HBO_ICT_FirstYearWork/assets/140910613/395759da-5609-41d5-a78c-808b45b87233)

* Cloning a repository happens in the same manner, but this time you run the `git clone` command in the Ubuntu terminal.
* Then you have to specify the container's name - `cd welcome-to-docker`.
* A `Dockerfile` is needed for a project to be run in Docker. Here is an example `Dockerfile`:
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
* It will be pulled in the Images tab. You need to run it and it will appear in the Containers.
* You have to open it in your IDE