This page will guide you through the process of setting up the plugin development environment on your local machine. It should work on Linux, macOS, or Windows 10 with the Linux Subsystem.

## Pre-requisites
Before starting, make sure you have the following software installed and working on your machine:

1. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) to clone the plugin repository (or your fork of the plugin repository).
2. [NPM](https://www.npmjs.com/get-npm) to install Node packages used to build assets and other tasks.
    - _NOTE_: A Node version manager, such as NVM, can be used to easily switch between versions as needed by different projects.
3. [Composer](https://getcomposer.org/download/) to install PHP packages required by the plugin & WordPress. It's also necessary to use the PHP CodeSniffer that ensures your code follows code standards.
4. [Docker](https://docs.docker.com/get-docker/) & Docker Compose(separate [download on Linux](https://docs.docker.com/compose/install/))
