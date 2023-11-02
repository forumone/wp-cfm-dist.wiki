This page will guide you through the process of setting up the plugin development environment on your local machine. It should work on Linux, macOS, or Windows 10 with the Linux Subsystem.

## Pre-requisites
Before starting, make sure you have the following software installed and working on your machine:

1. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to clone the plugin repository (or your fork of the plugin repository).
2. [Docker](https://docs.docker.com/get-docker/) & Docker Compose(separate [download on Linux](https://docs.docker.com/compose/install/))

## IDEs

### Visual Studio Code
Make sure to have the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension installed. For details concerning using the Dev Container with Visual Studio Code please reference the guides on the [Dev Containers Extension listing](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

### Codespaces
You can use a GitHub Codespace via a browser with no local setup. See the guide on [Developing in a Codespace](https://docs.github.com/en/codespaces/developing-in-a-codespace/developing-in-a-codespace?tool=webui).

### PhpStorm
The Dev Container support in JetBrains products is in early beta and doesn't work out of the box. In order to use the Dev Container with PhpStorm you'll want to install the [DevPod](https://devpod.sh/docs/getting-started/install) application which will start up and manage the Dev Container. At that point you'll be able to use an ssh terminal in PhpStorm to work inside the running Docker environment. This is the simplest way to get started, there is also support for [running PhpStorm directly from DevPod](https://devpod.sh/docs/getting-started/quickstart-jetbrains) which is also an option.

## Accessing the Local Development Services

- WordPress: http://localhost:8080 (username: `admin`/password: `password`)
- MariaDB: Available via port 3306 using any compatible database tool. (username: `wordpress`/password: `wordpress`)
- phpMyAdmin: http://localhost:8081 (username: `wordpress`/password: `wordpress`)
- Mailhog: http://localhost:8026